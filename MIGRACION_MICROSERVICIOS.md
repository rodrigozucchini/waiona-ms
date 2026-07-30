# Waiona Core → Microservicios: Guía de Migración

**Fecha:** 2026-07-29
**Propósito:** documento de referencia completo para decidir, en un repositorio nuevo, cómo partir Waiona Core (hoy un monolito modular NestJS) en microservicios. No prescribe tecnologías finales — cataloga el sistema actual desde la óptica de "qué se puede separar y qué no", identifica los puntos duros específicos de este dominio, y presenta las opciones tecnológicas disponibles en cada capa (comunicación, datos, infraestructura, observabilidad) con sus trade-offs, para que la elección la hagas vos con toda la información sobre la mesa.

---

## 0. Cómo usar este documento

1. **Sección 3** es el inventario: los 24 módulos actuales, qué poseen, de qué dependen y qué tan acoplados están. Es la base objetiva para cualquier decisión de partición.
2. **Sección 4** son los problemas reales que esta migración va a encontrar — no genéricos de "microservicios en general", sino específicos de cómo está construido Waiona Core hoy (verificados contra el código).
3. **Sección 5** propone 2-3 formas de agrupar los módulos en servicios, con lo que se gana y se pierde en cada una.
4. **Sección 6** es la guía tecnológica: para cada capa (comunicación, datos, gateway, cloud, orquestación, observabilidad, CI/CD) se listan las opciones disponibles, cómo se comparan, y cuándo tiene sentido cada una. No hay una fila marcada como "elegí esto".
5. **Sección 7** es una estrategia de migración incremental (Strangler Fig) ordenada según el acoplamiento real medido en la sección 3.
6. **Sección 8** es un checklist de auto-evaluación: las preguntas que determinan qué casillero de la sección 6 te conviene (tráfico, equipo, presupuesto, experiencia operativa).

Este documento complementa (no reemplaza) los que ya existen en este repo — ver sección 9.

---

## 1. Resumen ejecutivo

Waiona Core es un **monolito modular** de e-commerce/delivery: NestJS 11 + TypeScript + TypeORM + PostgreSQL 15 (una única base), Redis 7 (cache + BullMQ), 24 módulos de negocio, 30 entidades, desplegado como un único contenedor en Render.

La arquitectura interna ya está bien particionada por límites de dominio (Nest `imports: []` reales, no un "god module"), lo cual es una buena noticia para una migración: el 90% del trabajo de "encontrar los límites" ya está hecho por el diseño actual. El desafío real no es identificar los módulos — es lo que hoy resuelve gratis **una sola base de datos con transacciones ACID** y que en microservicios hay que resolver a mano: la creación de una orden toca stock, cupón y motor de precios en una transacción atómica; eso se convierte en un problema de consistencia distribuida (sección 4.1).

El sistema tiene además una dependencia real de infraestructura compartida (Redis para cache + colas) y algunas inconsistencias de acoplamiento ya detectadas (sección 4.2-4.3) que hoy son "deuda técnica menor" pero se vuelven bloqueantes al separar bases de datos.

---

## 2. Radiografía del sistema actual (as-is)

| Capa | Hoy |
|---|---|
| Runtime / framework | Node 24, NestJS 11, TypeScript |
| Persistencia | PostgreSQL 15, **una sola base**, TypeORM, `synchronize: true` en dev / migraciones en prod |
| Cache / colas | Redis 7 — `cache-manager-redis-yet` (cache global) + BullMQ (una sola cola, `MAIL_QUEUE`) |
| Auth | JWT + Passport, payload `{ sub, role }`, sin query a DB por request (`RolesGuard` lee el rol directo del token) |
| Integraciones externas | MercadoPago (pagos + webhook HMAC), Resend (email vía cola), Cloudinary (imágenes) |
| Despliegue | Docker multi-stage → Render (PaaS), sin Kubernetes, un solo proceso HTTP |
| Observabilidad | `nestjs-pino` (logs estructurados + `x-request-id`), `@nestjs/terminus` (un único `/health`), sin métricas ni tracing distribuido |
| Seguridad HTTP | helmet, compression, CORS restringido, `@nestjs/throttler` (único guard global, 30 req/60s) |

Para el detalle exhaustivo (grafo de dependencias entre módulos, diagramas ER por dominio, flujos de negocio con sequence diagrams, superficie completa de rutas) ver **`ARQUITECTURA.html`** en este mismo repo — es el mapa de arquitectura completo generado sobre el código real al 2026-07-26 y sigue vigente (los commits posteriores son solo tests). Este documento reutiliza y reinterpreta esa información con foco específico en la decisión de microservicios.

---

## 3. Catálogo de módulos orientado a microservicios

Organizado por clúster de dominio. "Acoplamiento" mide dependencias reales de import de Nest (no solo llamadas a la misma DB). "Candidato natural" es una primera lectura basada solo en el grafo de dependencias — se cruza con las opciones de la sección 5.

### 3.1 Identidad

| Módulo | Entidades propias | Depende de | Lo consumen | Acoplamiento |
|---|---|---|---|---|
| `AuthModule` | `RefreshTokenEntity` | `UsersModule`, `MailModule` | — (es la puerta de entrada) | Medio — dispara email de activación |
| `UsersModule` | `UserEntity`, `ProfileEntity`, `RoleEntity` | — | `AuthModule` | Bajo — hoja del árbol |
| `SeedModule` | — (siembra roles + superadmin) | `UsersModule` (implícito, escribe sus entidades) | — | Bajo, solo corre en bootstrap |

**Nota:** `UserEntity` es referenciada por FK desde `Order`, `CouponUsage`, `StockWriteOff` (esta última sin relación TypeORM declarada). Cualquier servicio de Identidad necesita exponer al menos un endpoint/evento de "usuario existe / rol actual" para que el resto del sistema no dependa de leer la tabla `users` directamente.

### 3.2 Catálogo

| Módulo | Entidades propias | Depende de | Lo consumen | Acoplamiento |
|---|---|---|---|---|
| `ProductsModule` (agrupa `product`, `combos`, `categories`, `product-images`, `combo-images`) | `ProductEntity`, `ComboEntity`, `CategoryEntity`, `ComboItemEntity`, `ProductImageEntity`, `ComboImageEntity` | — | `ShopModule` | Bajo saliente, alto entrante (todo el sistema referencia `Product`/`Combo` por FK) |
| `ShopModule` | — (solo lectura compuesta) | `CalculationModule`, `StocksModule` | público (cliente final) | Alto — agrega precio + stock en tiempo real para la vista pública |

**Nota:** `Product`/`Combo` son las entidades más referenciadas del esquema (Pricing, Taxation, Discounts, Coupons, Stock, Orders todas tienen FK hacia acá). Es, con diferencia, el módulo cuya extracción como servicio independiente **más impacto en cascada** tiene — todo lo demás necesita "saber" de productos/combos.

### 3.3 Pricing & impuestos

| Módulo | Entidades propias | Depende de | Lo consumen | Acoplamiento |
|---|---|---|---|---|
| `PricingModule` (`product-pricing`, `combo-pricing`) | `ProductPricingEntity`, `ComboPricingEntity` | `CalculationModule` | — | Bajo |
| `CalculationModule` | — (sin entidades, servicio de cómputo puro) | — | `ShopModule`, `PricingModule`, `OrdersModule` | Alto entrante, cero salida |
| `TaxationModule` (`taxes`, `product-taxes`) | `TaxEntity`, `ProductTaxEntity` | — | leído indirectamente por `CalculationModule` (vía query directa, no import de módulo) | Bajo formal, alto real |

**Nota clave:** `CalculationModule` no persiste nada — es una función pura (`salePrice → descuento → impuestos → cupón`) que hoy corre in-process. Es el mejor candidato de todo el sistema para convertirse en **librería compartida** (paquete npm interno) en vez de servicio de red: no tiene estado, así que llamarlo por RPC solo agrega latencia sin ganar nada, salvo que quieras centralizar la lógica de pricing en un único proceso por razones de gobernanza.

### 3.4 Descuentos & cupones

| Módulo | Entidades propias | Depende de | Lo consumen | Acoplamiento |
|---|---|---|---|---|
| `DiscountsModule` (`discount`, `discount-product-target`, `discount-combo-target`) | `DiscountEntity` + 2 targets | — | leído por `CalculationModule` (query directa) | Bajo formal |
| `CouponsModule` (`coupon`, `coupon-product-target`, `coupon-combo-target`, `usage`) | `CouponEntity` + 2 targets + `CouponUsageEntity` | — | **debería** ser importado por `OrdersModule` — no lo es (ver 4.2) | Bajo formal, con un bug de diseño activo |

### 3.5 Stock

| Módulo | Entidades propias | Depende de | Lo consumen | Acoplamiento |
|---|---|---|---|---|
| `StocksModule` (`stock-item`, `stock-locations`, `stock-movement`, `stock-writeoff`) | `StockItemEntity`, `StockLocationEntity`, `StockMovementEntity`, `StockWriteOffEntity` | `MailModule` (alertas) | `ShopModule`, `OrdersModule` | Alto entrante — es invocado en el hot path de checkout |

**Nota:** es el módulo con más lógica de concurrencia real (reserva/liberación con locks, log de movimientos append-only). Candidato fuerte a servicio propio, pero es el que más sufre si la transacción con `Orders` deja de ser ACID (ver 4.1).

### 3.6 Órdenes & pagos

| Módulo | Entidades propias | Depende de | Lo consumen | Acoplamiento |
|---|---|---|---|---|
| `OrdersModule` | `OrderEntity`, `OrderItemEntity` | `StocksModule`, `CalculationModule`, `MailModule` (+ lee `CouponEntity` sin import formal) | `PaymentsModule` | Alto — es el nodo central del grafo de dependencias |
| `PaymentsModule` | `PaymentEntity` | `OrdersModule` (lee/muta estado de orden) | webhook externo (MercadoPago) | Alto — necesita mutar estado ajeno |

**Nota:** `Orders` es el módulo con más aristas salientes de todo el sistema (3 dependencias formales + 1 informal). Es, junto con `Products`, el que define el "centro de gravedad" del dominio — cualquier partición tiene que decidir explícitamente qué hacer con este nodo primero.

### 3.7 Transversales (sin dependencias de negocio)

| Módulo | Rol | Nota |
|---|---|---|
| `MailModule` | Cola BullMQ + Resend, consumida por `Auth`, `Orders`, `Stocks` | Candidato natural a servicio de "Notifications" — ya está desacoplado por cola |
| `StorageModule` | `@Global()`, Cloudinary | Sin estado propio en DB — candidato a librería o servicio delgado |
| `AnalyticsModule` | Solo lectura agregada sobre otras tablas | Hoja del árbol — buen primer candidato de extracción (ver sección 7) |
| `HealthModule` | `@nestjs/terminus` | Se replica por servicio, no se "extrae" |

---

## 4. Los puntos duros de esta migración (específicos de Waiona Core)

### 4.1 La transacción de creación de orden deja de ser atómica

Hoy, `POST /orders` hace, dentro de **una transacción de Postgres**: calcula precio (`CalculationModule`), reserva stock (`StocksModule`, con lock), y si viene cupón, valida vigencia/límite y registra el uso (`pessimistic_write` sobre la fila del cupón). Si algo falla, todo se revierte gratis porque es la misma base.

En microservicios, si `Orders`, `Stocks` y `Coupons` pasan a tener bases separadas, **esto se convierte en un problema de transacción distribuida**. Las dos familias de solución estándar:

- **Saga orquestada**: un coordinador (puede ser el propio `OrdersService`) llama en secuencia a `Stocks.reserve()` → `Coupons.registerUsage()`, y si el segundo paso falla, dispara una compensación explícita (`Stocks.release()`). Más fácil de razonar y debuggear, acopla el orquestador a conocer el flujo completo.
- **Saga coreografiada**: `Orders` emite un evento `OrderCreated`, `Stocks` y `Coupons` reaccionan cada uno por su lado y emiten sus propios eventos de éxito/fallo; `Orders` escucha y decide el estado final. Menos acoplamiento explícito, más difícil de trazar ("¿quién reacciona a qué?" vive distribuido en el código).

Cualquiera de las dos requiere aceptar una ventana de **consistencia eventual** que hoy no existe (la orden puede quedar en un estado intermedio visible mientras se resuelve). Esto es lo primero que hay que decidir antes de partir `Stocks` u `Orders` en servicios separados.

### 4.2 El wiring incompleto Coupons↔Orders se vuelve bloqueante

`ARQUITECTURA.html` (hallazgo 01) ya detectó que `OrdersModule` nunca importa `CouponsModule` formalmente — opera contra `CouponEntity` con su propio repositorio, en paralelo al camino "oficial" vía `coupon-usage`. Hoy esto "funciona" porque ambos caminos pegan contra la misma tabla en la misma base. En microservicios, si `Coupons` tiene su propia base, **el camino informal deja de poder existir** — `Orders` no puede seguir leyendo/escribiendo la tabla de cupones directamente. Este bug de diseño, hoy cosmético, es works-as-is-hoy-pero-rompe-en-microservicios: hay que resolverlo (formalizar el contrato Orders→Coupons) antes de separar esos dos módulos, no después.

### 4.3 Integridad referencial validada en el service, no en la DB

Cuatro columnas del esquema (`CouponProductTargetEntity.productId`, `CouponComboTargetEntity.comboId`, `OrderItemEntity.locationId`, `StockWriteOffEntity.reportedBy`) son columnas `int` simples sin `@ManyToOne` real — la integridad se valida a mano en el service. Hoy es solo una inconsistencia de estilo dentro de la misma base. En microservicios **todas** las FKs cruzadas van a tener que perder la relación de DB de todas formas (no hay FK entre bases distintas), así que esto deja de ser una inconsistencia y pasa a ser el patrón general — pero hay que decidir con qué se reemplaza la garantía de integridad: validación síncrona contra el servicio dueño en cada escritura, o aceptar datos eventualmente consistentes y reconciliar con jobs.

### 4.4 Catálogo compartido: `Product`/`Combo` como fuente de verdad leída por todos

`Shop`, `Pricing`, `Taxation`, `Discounts`, `Coupons`, `Stock` y `Orders` todos necesitan datos de producto/combo (nombre, categoría, precio) para operar o para mostrar. Hoy es un `JOIN` o una FK. Separado en un `CatalogService`, cada consumidor necesita elegir entre:

- **Llamar al servicio de catálogo en cada request** (síncrono) — simple, pero acopla la disponibilidad de todo el sistema a la de `Catalog`, y agrega latencia en cascada (el caso más sensible es `Shop`, que hoy ya agrega precio + stock en tiempo real).
- **Mantener una copia de solo-lectura local** (vista materializada) sincronizada por eventos (`ProductUpdated`, `ProductPriceChanged`) — más resiliente y rápido, pero cada servicio duplica datos y hay que aceptar que esa copia puede estar unos segundos desactualizada.

### 4.5 Lo que ya está bien preparado

No todo es un problema nuevo — algunas decisiones actuales ya son compatibles con microservicios sin cambios:

- **Precio snapshoteado en `OrderItem`**: la orden no recalcula el precio después de creada, guarda el valor al momento de compra. Esto es exactamente el patrón que se necesita cuando `Catalog`/`Pricing` puede estar temporalmente inconsistente — la orden no depende del estado *actual* de otro servicio.
- **JWT sin query a DB** (`RolesGuard` lee `{ sub, role }` directo del token): se replica gratis en un gateway o en cada servicio, no necesita que `Auth` esté disponible en cada request para autorizar.
- **Notificaciones ya desacopladas por cola** (BullMQ): `MailModule` ya no bloquea el flujo síncrono — extraerlo como servicio de notificaciones es el cambio de menor riesgo de todo el catálogo.

---

## 5. Candidatos de límites de servicio

Tres formas de agrupar, de más agresiva a más conservadora. Ninguna es "la respuesta" — se cruzan con la sección 8 (tamaño de equipo, tráfico esperado) para elegir.

### Opción A — Partición fina (6-7 servicios)

```mermaid
flowchart LR
    GW[API Gateway]
    ID[Identity<br/>auth+users]
    CAT[Catalog<br/>products+combos+categories+pricing+taxation]
    PROMO[Promotions<br/>discounts+coupons]
    INV[Inventory<br/>stocks]
    ORD[Commerce<br/>orders+payments]
    NOTIF[Notifications<br/>mail]
    GW --> ID & CAT & PROMO & INV & ORD
    ORD -.eventos.-> INV
    ORD -.eventos.-> PROMO
    ORD -.eventos.-> NOTIF
    CAT -.eventos.-> INV
```

- **Gana:** equipos pueden trabajar en paralelo sin pisarse, cada dominio escala de forma independiente (ej: `Catalog`/`Shop` bajo carga de lectura pública vs `Orders` bajo carga transaccional).
- **Pierde:** es la que más problemas de la sección 4 activa de una — sagas, catálogo duplicado, y 6-7 bases de datos a operar desde el día uno. Requiere el equipo y la infraestructura más maduros de las tres opciones.

### Opción B — Partición por criticidad transaccional (3 servicios)

- **Commerce Core**: `Products` + `Pricing/Calculation` + `Taxation` + `Discounts` + `Coupons` + `Stocks` + `Orders` + `Payments` — todo lo que hoy participa, directa o indirectamente, en el flujo de checkout, junto en un mismo servicio con su propia base.
- **Identity**: `Auth` + `Users`.
- **Notifications**: `Mail` (+ `Storage` si se quiere, aunque `Storage` no tiene estado y podría quedar como librería).

- **Gana:** evita partir el clúster transaccional más difícil (sección 4.1-4.4 no aplican dentro de `Commerce Core`, porque sigue siendo una sola base ahí). Solo se enfrenta consistencia distribuida en los bordes (`Commerce Core` ↔ `Identity`, `Commerce Core` ↔ `Notifications`), que son los casos ya resueltos hoy (JWT stateless, cola async).
- **Pierde:** `Commerce Core` sigue siendo, en los hechos, "el monolito" — no gana independencia de escalado ni de despliegue entre catálogo y checkout.

### Opción C — Extracción incremental (empezar por las hojas)

No es una topología final, es un *orden*: extraer primero los módulos sin dependencias de negocio entrantes (`Analytics`, `Notifications`/`Mail`, `Storage`), dejar el resto como monolito, y decidir el siguiente corte con datos reales de uso en producción del nuevo repo en vez de a priori. Coincide con la estrategia de la sección 7.

---

## 6. Guía de decisión tecnológica

Cada sub-sección lista las opciones disponibles con sus trade-offs. El objetivo es que puedas cruzar esto con el checklist de la sección 8 y elegir vos.

### 6.1 Comunicación entre servicios

NestJS tiene soporte nativo (`@nestjs/microservices`) para varios transportes sin librerías de terceros: TCP, Redis, NATS, Kafka, RabbitMQ (vía `amqplib`) y gRPC. Eso reduce el costo de probar más de una opción.

| Opción | Tipo | Latencia | Complejidad operativa | Cuándo tiene sentido | Cuándo no |
|---|---|---|---|---|---|
| **REST/HTTP** | Síncrono | Media (JSON, texto) | Mínima — no requiere infra nueva | Equipos que ya conocen REST, contratos simples, debugging con curl/Postman | Alto volumen interno, contratos muy tipados, latencia crítica |
| **gRPC** | Síncrono | Baja (protobuf binario, HTTP/2) | Baja-media — requiere generar stubs desde `.proto` | Llamadas internas frecuentes servicio-a-servicio con contrato estricto (ej: `Orders` pidiendo precio a `Pricing`) | Equipos sin experiencia en protobuf, necesidad de debugging manual rápido (no es legible como JSON) |
| **NATS (core)** | Asíncrono pub/sub, sin persistencia | Muy baja | Baja — un solo binario, sin particiones que administrar | Eventos "fire and forget" (ej: `ProductUpdated`), notificar sin garantía de entrega si el consumidor está caído | Necesitás replay de eventos o garantía de entrega |
| **NATS JetStream** | Asíncrono con persistencia | Baja | Media — hay que pensar streams/consumers | Lo mismo que NATS core, pero con at-least-once y replay | Volumen muy alto sostenido (Kafka escala mejor ahí) |
| **Kafka** | Asíncrono, log distribuido | Baja (con throughput altísimo) | Alta — Zookeeper/KRaft, particiones, retención, tuning | Volumen de eventos muy alto, necesidad real de stream processing o replay histórico largo | Equipo chico, tráfico moderado — el costo operativo no se paga solo |
| **RabbitMQ** | Asíncrono, colas con routing flexible | Baja | Media | Patrones de cola clásicos (work queues, routing por tipo), equipos con experiencia previa en AMQP | Si ya vas a invertir en NATS/Kafka, sumar un tercer paradigma de mensajería no aporta |
| **AWS SQS + SNS** | Asíncrono, managed | Media | Mínima (managed) si ya estás en AWS | Querés async sin operar broker propio, ya estás en AWS | Multi-cloud o portabilidad son objetivo |

**Patrón típico:** combinar un transporte síncrono (REST o gRPC) para comandos que necesitan respuesta inmediata ("¿hay stock?") con uno asíncrono (NATS/Kafka) para eventos de dominio ("orden creada", "stock por debajo del crítico") que otros servicios consumen sin bloquear al emisor.

### 6.2 Patrones de datos y consistencia

| Patrón | Qué resuelve | Costo |
|---|---|---|
| **Database per service** | Aislamiento real, cada equipo despliega su schema sin coordinar | Pierde JOINs y FKs cruzados gratis (ver 4.3); necesita sincronización explícita de datos compartidos |
| **Shared database (transición)** | Cero reescritura de queries mientras se separan los *procesos* pero no las *bases* | No es un destino, es un paso intermedio — sigue acoplando el schema entre equipos |
| **Saga orquestada** | Consistencia de flujos multi-servicio (ver 4.1) con lógica centralizada | El orquestador conoce todo el flujo — se vuelve un punto de acoplamiento lógico (no de infra) |
| **Saga coreografiada** | Lo mismo, sin coordinador central | Más difícil de trazar/debuggear — el flujo completo no está en un solo lugar del código |
| **Outbox pattern** | Publicar eventos de forma confiable junto con el commit de la transacción local (evita "guardé en DB pero el evento se perdió") | Requiere tabla de outbox + proceso relay (o CDC tipo Debezium) |
| **CQRS / vistas materializadas** | Servicios que solo leen catálogo (`Shop`, `Stocks`) mantienen su propia copia optimizada, sincronizada por eventos | Duplicación de datos deliberada, consistencia eventual, más piezas para operar |

### 6.3 API Gateway / Edge

| Opción | Descripción | Cuándo |
|---|---|---|
| **Gateway propio en NestJS** | Un servicio NestJS más, actúa de único punto HTTP público, traduce REST público → llamadas internas (gRPC/NATS) a los demás servicios | Equipo ya domina NestJS, querés reusar guards/interceptors/DTOs existentes. Es el patrón que usa el proyecto de referencia local en `/home/devraz/dev/microservice/` (`clients-gateway`) |
| **Kong / Traefik** | Gateway genérico, plugins para auth/rate-limit/observabilidad | Cuando el gateway necesita features de plataforma (rate limiting avanzado, WAF) más que lógica de negocio |
| **Cloud-managed (AWS API Gateway, GCP API Gateway)** | Totalmente managed, integra nativo con Lambda/ECS/IAM | Si ya se elige ese cloud como base — evita operar el gateway propio |

### 6.4 Infraestructura / Cloud

| Opción | Costo | Complejidad | Servicios managed relevantes | Lock-in |
|---|---|---|---|---|
| **AWS** | Variable, tiende a subir con la cantidad de servicios | Media-alta | RDS (Postgres), ElastiCache (Redis), MSK (Kafka managed), ECS/EKS, SQS/SNS | Alto si se usan muchos servicios propietarios |
| **GCP** | Similar a AWS | Media-alta | Cloud SQL, Memorystore, GKE (K8s muy pulido), Pub/Sub | Alto |
| **Azure** | Similar | Media-alta | Azure Database for Postgres, AKS, Service Bus | Alto |
| **PaaS (Render, Railway, Fly.io)** | Predecible, más caro por unidad de cómputo a escala | Baja | DB managed básica, poco control fino | Bajo-medio, pero menos features a medida que crece |
| **Self-hosted (VPS/bare metal)** | El más barato a escala, requiere tiempo de ingeniería | Alta (todo lo operás vos: backups, HA, seguridad de OS) | Ninguno — todo se instala/opera a mano | Ninguno |

Waiona Core ya corre hoy en Render (PaaS) — migrar a microservicios **no obliga** a cambiar de proveedor; se puede correr N servicios como N apps de Render igual que hoy corre uno, y recién moverse a AWS/K8s cuando la cantidad de servicios o el tráfico lo justifiquen (ver 6.5 y sección 8).

### 6.5 Orquestación de contenedores

| Opción | Cuándo se justifica | Curva de aprendizaje |
|---|---|---|
| **Docker Compose + VMs** | 1-3 servicios, sin necesidad de autoscaling ni self-healing automático | Mínima — es lo que ya usa Waiona Core en dev |
| **ECS Fargate (AWS)** | Varios servicios, querés autoscaling/self-healing sin administrar nodos ni el plano de control de K8s | Baja-media |
| **Nomad (HashiCorp)** | Alternativa más liviana que K8s, si ya usás el resto del stack HashiCorp (Consul, Vault) | Media |
| **Docker Swarm** | Orquestación simple nativa de Docker, equipos chicos que quieren algo más que Compose sin el peso de K8s | Baja |
| **Kubernetes (EKS/GKE/AKS/self-managed)** | Muchos servicios (10+), múltiples equipos, necesidad real de portabilidad multi-cloud o de un ecosistema grande de operators/Helm | Alta — Ingress, ConfigMaps/Secrets, RBAC, manifiestos o Helm charts por servicio |

El proyecto de referencia local (`/home/devraz/dev/microservice/`) ya trae un Helm chart armado — útil como punto de partida *si* se decide K8s, pero no es una razón por sí sola para elegirlo (la auditoría de ese proyecto en `DOCUMENTACION_TECNICA.md` encontró un typo que rompe uno de sus Ingress, ejemplo de que la complejidad de K8s también se paga en mantenimiento).

### 6.6 Observabilidad

Hoy Waiona Core no tiene tracing distribuido (no lo necesita, es un solo proceso) ni métricas custom — solo logs estructurados y un health check. Al pasar a microservicios, **tracing distribuido deja de ser opcional**: sin él, un request lento cruzando 4 servicios es indepurable.

| Necesidad | Opciones self-hosted | Opciones managed/SaaS |
|---|---|---|
| **Métricas** | Prometheus (scrape) + **Grafana** (visualización) — van juntos, no son alternativas entre sí | CloudWatch (si AWS), Datadog, New Relic, Grafana Cloud |
| **Logs centralizados** | Loki (mismo stack que Grafana) o ELK/OpenSearch | CloudWatch Logs, Datadog Logs |
| **Tracing distribuido** | OpenTelemetry (instrumentación, vendor-neutral) + Jaeger o Tempo (backend de trazas) | Datadog APM, New Relic, Honeycomb |

**Recomendación de forma, no de producto:** instrumentar con **OpenTelemetry** desde el día uno, independientemente de qué backend se elija — el SDK es el mismo, el backend (Jaeger/Tempo self-hosted vs Datadog/Honeycomb managed) se puede cambiar después sin re-instrumentar el código.

### 6.7 CI/CD multi-servicio

| Decisión | Opción A | Opción B |
|---|---|---|
| **Organización de repos** | Monorepo (todos los servicios en un repo, un solo pipeline con paths filtrados) | Polyrepo (un repo por servicio + repo "launcher" que los agrega como submódulos — patrón usado en el proyecto de referencia local) |
| **Contratos entre servicios** | Versionar `.proto` (gRPC) / JSON Schema o AsyncAPI (eventos) en un paquete compartido publicado a un registry interno | Copiar/pegar tipos entre repos (rápido al inicio, se desincroniza rápido) |

Monorepo simplifica cambios que cruzan servicios (un PR, un review) a costa de un pipeline más complejo (necesita build selectivo). Polyrepo da límites de ownership más claros a costa de coordinar versiones de contratos entre repos — el proyecto de referencia local usa polyrepo + submodules y ya muestra el costo típico de ese enfoque (repos que quedan desincronizados, código de un servicio ausente en el checkout de otro).

---

## 7. Estrategia de migración sugerida (Strangler Fig)

En vez de reescribir todo de una, extraer servicios en el orden que minimiza el riesgo, usando el acoplamiento medido en la sección 3:

```mermaid
flowchart TD
    F1["Fase 1 — Hojas sin riesgo<br/>Analytics, Notifications (Mail), Storage"]
    F2["Fase 2 — Catálogo de solo lectura<br/>Products/Categories/Combos + Taxation + Discounts"]
    F3["Fase 3 — El núcleo transaccional<br/>Stocks + Coupons + Orders + Payments<br/>(requiere resolver 4.1 y 4.2 primero)"]
    F1 --> F2 --> F3
```

- **Fase 1:** no tienen dependencias de negocio entrantes (sección 3.7), su extracción no afecta el flujo de checkout. Sirve además para validar la infraestructura nueva (CI/CD, gateway, observabilidad) con el menor riesgo posible antes de tocar algo crítico.
- **Fase 2:** `Products`/`Categories`/`Combos` son leídos por todos pero mutados por pocos (solo admin) — buen terreno para probar el patrón de catálogo compartido (4.4) sin la presión de un flujo transaccional en vivo.
- **Fase 3:** el clúster `Orders`+`Stocks`+`Coupons`+`Payments` es el más acoplado y el más sensible (dinero, stock físico). Se extrae último, y solo después de haber decidido explícitamente el patrón de saga/outbox de la sección 6.2 y resuelto el wiring Coupons↔Orders (4.2) — hacerlo antes de esas decisiones es el escenario de mayor riesgo de todo el plan.

Durante la transición, el monolito actual y los servicios nuevos pueden convivir detrás de un gateway/proxy que enruta por path: lo ya extraído va al servicio nuevo, el resto sigue pegando al monolito — sin necesidad de un "big bang" de corte total.

---

## 8. Checklist de decisiones antes de empezar

Respondé esto contra las tablas de la sección 6 — son las variables que realmente determinan qué casillero conviene:

- **Tráfico esperado:** ¿cientos de requests/día o decenas de miles? Define si Kafka/K8s se pagan solos o son sobre-ingeniería.
- **Tamaño y experiencia del equipo:** ¿quién va a operar la infraestructura nueva? Un equipo de 1-2 personas rinde mejor con PaaS + NATS que con K8s + Kafka autogestionado.
- **Presupuesto de infraestructura:** self-hosted es más barato a escala pero cuesta tiempo de ingeniería; managed/cloud es más caro por unidad pero más rápido de operar.
- **Requisitos de latencia entre servicios:** si hay llamadas síncronas en el hot path de checkout, gRPC pesa más que REST; si todo puede ser async, el broker importa más que el protocolo síncrono.
- **Tolerancia a consistencia eventual:** ¿el negocio acepta que el stock se libere con unos segundos de retraso si un pago falla? Si la respuesta es no, hay que invertir más en el diseño de la saga (6.2) antes de partir `Stocks`/`Orders`.
- **Horizonte de crecimiento del equipo de ingeniería:** si vas a seguir siendo 1-2 personas, la Opción B (sección 5) es más sostenible; si el plan es escalar a varios equipos independientes, la Opción A se paga sola con el tiempo.

---

## 9. Documentos relacionados en este repo

| Documento | Contenido | Vigencia |
|---|---|---|
| `ARQUITECTURA.html` | Mapa completo del sistema actual: stack, bootstrap, grafo de módulos, modelo de datos por dominio (ER diagrams), flujos de negocio (sequence/state diagrams), infra/CI-CD, superficie de rutas, hallazgos | Vigente (2026-07-26, sin cambios de arquitectura desde entonces) |
| `DOCUMENTACION_API_FRONTEND.md` | Referencia completa de endpoints/DTOs/enums para el equipo de frontend | Vigente, complementario — no cubre la óptica de microservicios |
| `DOCUMENTACION_TECNICA.md` | Auditoría de un proyecto de microservicios de referencia (NestJS + NATS + Prisma + K8s/Helm) en `/home/devraz/dev/microservice/` — patrón real, con bugs y deuda técnica documentados | Vigente como referencia de patrón, no como recomendación |
| `DOCUMENTACION_TECNICA2.md` | Análisis previo que **descartaba explícitamente migrar a microservicios**, con foco solo en mejoras de Docker/K8s para el monolito | **Superado** — este documento (`MIGRACION_MICROSERVICIOS.md`) parte de la decisión contraria: sí avanzar con la migración. Las mejoras de Docker que ese análisis lista (usuario no-root, HEALTHCHECK, lock en migraciones) siguen siendo válidas independientemente de la decisión de microservicios |
