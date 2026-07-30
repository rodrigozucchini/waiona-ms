# Documentación Técnica — Sistema de Microservicios "Tienda"

**Fecha de auditoría:** 2026-07-26
**Alcance:** `auth-ms`, `clients-gateway`, `products-ms`, `orders-ms`, `payments-ms`, `products-launcher` (infra)
**Metodología:** auditoría de código fuente (controllers, services, DTOs, schemas Prisma, Dockerfiles, manifiestos K8s/Helm) sobre el checkout local en `/home/devraz/dev/microservice/`.

---

## 1. Resumen ejecutivo

Es un backend de e-commerce ("Tienda") construido como **arquitectura de microservicios** sobre **NestJS 10 + TypeScript**, siguiendo el patrón del curso *Nest Microservices* de DevTalles (evidenciado por naming, estructura y un submódulo que apunta literalmente a `Nest-Microservices-DevTalles/client-gateway`). El proyecto GCP asociado es `tienda-microservices`, con imágenes en Artifact Registry en la región `northamerica-northeast1`.

**Patrón arquitectónico:**
- Un único servicio HTTP público (**API Gateway**: `clients-gateway`).
- Cuatro microservicios internos puros, sin HTTP, que se comunican exclusivamente por **NATS** (`auth-ms`, `products-ms`, `orders-ms`, `payments-ms`).
- **Database-per-service**: cada microservicio tiene su propio motor de base de datos (MongoDB, SQLite, PostgreSQL respectivamente) — no hay una BD compartida.
- Persistencia vía **Prisma ORM** en los tres servicios que tienen BD (auth, products, orders).
- Repo `products-launcher` actúa de **hub de orquestación**: agrega los demás repos como **git submodules**, y contiene `docker-compose` (dev/prod) + un chart de **Helm** para Kubernetes.
- `payments-ms` (el repo standalone en `/payments-ms`) contiene además, de forma inusual, submódulos vacíos de todos los demás servicios — aparenta ser una copia temprana/paralela del mismo patrón de "launcher".

**Estado del código:** funcional en su mayoría, pero con **deuda técnica y bugs concretos** detectados durante la auditoría (detallados en la sección 8), incluyendo un bug de cálculo de totales en `orders-ms`, un módulo roto en `clients-gateway`, un typo que rompe un Ingress en Kubernetes, y el hecho de que **el código fuente real de `payments-ms` no está presente en el checkout** (solo existe `main.ts`, sin controller/service/DTOs de Stripe).

### 1.1 Diagrama de arquitectura

```mermaid
graph TB
    Client["Cliente HTTP"] -->|"REST /api/*"| GW["clients-gateway<br/>(puerto 3000)"]

    GW -->|"NATS: auth.*.user"| AUTH["auth-ms<br/>(sin puerto HTTP)"]
    GW -->|"NATS: cmd create/find/update/delete_product"| PROD["products-ms<br/>(sin puerto HTTP)"]
    GW -->|"NATS: createOrder / findAllOrders / ..."| ORD["orders-ms<br/>(sin puerto HTTP)"]

    ORD -->|"NATS: cmd validate_products"| PROD
    ORD -->|"NATS: create.payment.session"| PAY["payments-ms<br/>(HTTP webhook + NATS)"]
    PAY -.->|"NATS event: payment.succeeded"| ORD

    Stripe["Stripe"] -->|"Webhook HTTP"| PAY

    AUTH --> MongoDB[("MongoDB Atlas<br/>AuthDB")]
    PROD --> SQLite[("SQLite<br/>file:./dev.db")]
    ORD --> Postgres[("PostgreSQL<br/>ordersdb")]

    NATS_BUS(["NATS Server<br/>(message bus)"])
    GW -.-> NATS_BUS
    AUTH -.-> NATS_BUS
    PROD -.-> NATS_BUS
    ORD -.-> NATS_BUS
    PAY -.-> NATS_BUS
```

### 1.2 Tabla resumen de servicios

| Servicio | Rol | Expone HTTP | Expone NATS | Base de datos | Puerto (dev) |
|---|---|---|---|---|---|
| `clients-gateway` | API Gateway público | Sí (`/api/*`) | No (solo cliente NATS) | — | 3000 |
| `auth-ms` | Autenticación/JWT | No | Sí | MongoDB (Atlas) | 3004 (no vinculado a HTTP) |
| `products-ms` | Catálogo de productos | No | Sí | SQLite (`dev.db`) | 3001 (no vinculado a HTTP) |
| `orders-ms` | Órdenes/carritos | No | Sí | PostgreSQL | 3002 (no vinculado a HTTP) |
| `payments-ms` | Pagos (Stripe) | Sí (webhook) | Sí (híbrido) | — (código no presente) | 3003 |
| `products-launcher` | Orquestación (submódulos + compose + Helm) | — | — | — | — |

---

## 2. auth-ms

### 2.1 Propósito
Microservicio de **autenticación y autorización**. No expone HTTP: opera 100% vía NATS. Responsabilidades: registro de usuarios, login, y verificación/renovación de JWT (consumido por `clients-gateway` a través de su `AuthGuard`).

### 2.2 Stack tecnológico

| Categoría | Librería | Versión |
|---|---|---|
| Framework | `@nestjs/common`, `@nestjs/core` | ^10.0.0 |
| Microservicios | `@nestjs/microservices` | ^10.3.3 |
| ORM | `@prisma/client` / `prisma` | ^5.11.0 |
| Auth | `@nestjs/jwt` | ^10.2.0 |
| Hashing | `bcrypt` | ^5.1.1 |
| Validación | `class-validator` ^0.14.1, `class-transformer` ^0.5.1, `joi` ^17.12.2 |
| Transporte | `nats` | ^2.19.0 |
| Runtime | Node 21 (`node:21-alpine3.19`) | — |

### 2.3 Modelo de datos (Prisma, MongoDB)

```prisma
datasource db { provider = "mongodb" }

model User {
  id       String @id @default(auto()) @map("_id") @db.ObjectId
  email    String @unique
  name     String
  password String  // hash bcrypt
}
```
Modelo minimalista: sin roles, sin timestamps, sin soft-delete.

### 2.4 Patrones NATS expuestos

| Pattern | Input | Descripción |
|---|---|---|
| `auth.register.user` | `RegisterUserDto {name, email, password}` | Verifica email único, hashea password (`bcrypt`, 10 rounds), crea usuario, firma JWT, devuelve `{user, token}` |
| `auth.login.user` | `LoginUserDto {email, password}` | Busca por email + `bcrypt.compareSync`; mensaje de error genérico idéntico en ambos casos de fallo (anti user-enumeration) |
| `auth.verify.user` | `token: string` (payload crudo, sin DTO) | `jwtService.verify()`, descarta `sub/iat/exp`, **re-firma un nuevo token** y devuelve `{user, token}` — cada verificación implica una renovación implícita |

Payload JWT: `{id, email, name}` (nunca incluye password). Expiración fija: **2 horas** (hardcodeada en `AuthModule`, no configurable por env).

### 2.5 Variables de entorno

| Var | Uso |
|---|---|
| `PORT` | Declarada pero sin uso funcional real (no hay listener HTTP) |
| `NATS_SERVERS` | Lista de servidores NATS (separados por coma) |
| `JWT_SECRET` | Secreto de firma JWT |
| `DATABASE_URL` | Connection string MongoDB (usado por Prisma) |

### 2.6 Docker/Deploy
- `dockerfile` (dev, single-stage) + `dockerfile.prod` (multi-stage: `deps` → `build` → `prod`, corre como usuario `node` no-root).
- `cloudbuild.yml`: build + push a `northamerica-northeast1-docker.pkg.dev/tienda-microservices/image-registry/auth-ms` (GCP Artifact Registry, forzado a `linux/amd64`).

### 2.7 Hallazgos notables
- **Doble wrapping de excepciones**: los errores de negocio se lanzan como `RpcException`, pero luego el `catch` externo los re-envuelve siempre normalizando el `status` a 400, perdiendo el código original si no fuera 400.
- **`auth.verify.user` no usa DTO validado** (recibe `string` crudo), inconsistente con `register`/`login` que sí usan `class-validator`.
- **`@IsStrongPassword()` aplicado también en el login**, no solo en el registro — riesgo de que usuarios con passwords legítimos pero "no fuertes" (p. ej. creados antes de esta regla) no puedan loguearse.
- `console.log` de debug dejado en `main.ts` (`'AuthMS- Testing log'`) y uso de `console.log(error)` en vez del `Logger` de Nest.
- README es el boilerplate default de Nest CLI, sin documentación real del servicio.

---

## 3. clients-gateway

### 3.1 Propósito
**API Gateway público**: única puerta de entrada HTTP del sistema. Traduce peticiones REST a mensajes NATS y relaya la respuesta. No tiene lógica de negocio ni persistencia propia.

### 3.2 Stack tecnológico
Igual base NestJS 10 + `@nestjs/microservices` ^10.3.3 + `nats` ^2.19.0 + `class-validator`/`class-transformer`/`joi`. Node 21.

### 3.3 Endpoints HTTP completos

Prefijo global `/api` (excepto `GET /` de health check). `ValidationPipe({whitelist:true, forbidNonWhitelisted:true})` global.

**Auth** (`/api/auth`)
| Método | Ruta | Guard | NATS pattern destino |
|---|---|---|---|
| POST | `/register` | — | `auth.register.user` → auth-ms |
| POST | `/login` | — | `auth.login.user` → auth-ms |
| GET | `/verify` | `AuthGuard` | `auth.verify.user` → auth-ms |

**Products** (`/api/products`)
| Método | Ruta | NATS pattern destino |
|---|---|---|
| POST | `/` | `{cmd:'create_product'}` → products-ms |
| GET | `/` | `{cmd:'find_all_products'}` → products-ms |
| GET | `/:id` | `{cmd:'find_one_product'}` → products-ms |
| PATCH | `/:id` | `{cmd:'update_product'}` → products-ms |
| DELETE | `/:id` | `{cmd:'delete_product'}` → products-ms |

**Orders** (`/api/orders`)
| Método | Ruta | NATS pattern destino |
|---|---|---|
| POST | `/` | `createOrder` → orders-ms |
| GET | `/` | `findAllOrders` → orders-ms |
| GET | `/id/:id` | `findOneOrder` → orders-ms |
| GET | `/:status` | `findAllOrders` (filtrado) → orders-ms |
| PATCH | `/:id` | `changeOrderStatus` → orders-ms |

**Health check**: `GET /` (sin prefijo `/api`) → string estático.

### 3.4 AuthGuard
Extrae `Authorization: Bearer <token>`, llama `auth.verify.user` vía NATS, y en caso de éxito adjunta `request.user` / `request.token`. Cualquier error se normaliza a `UnauthorizedException()` genérico. **Solo se aplica en `GET /api/auth/verify`** — ningún endpoint de productos u órdenes está protegido a nivel gateway.

### 3.5 Conexión NATS
Un único `ClientProxy` compartido bajo el token `NATS_SERVICE` (`ClientsModule.register` con `Transport.NATS`), inyectado en los tres controllers. El ruteo a cada microservicio se resuelve puramente por el string/objeto del pattern, no por clientes separados. Existen tokens `PRODUCT_SERVICE`/`ORDER_SERVICE` declarados pero **no usados**.

### 3.6 Manejo de errores
`RpcCustomExceptionFilter` global (`@Catch(RpcException)`): traduce errores `{status, message}` provenientes de los microservicios a respuestas HTTP con ese mismo status; normaliza a 500 si detecta `"Empty response"` (fallo de conexión NATS); default 400 para formatos no reconocidos.

### 3.7 Variables de entorno
`PORT` (3000 por defecto), `NATS_SERVERS`. Variables legacy sin uso (`PRODUCTS_MICROSERVICE_HOST/PORT`, `ORDERS_MICROSERVICE_HOST/PORT`) remanentes de una versión anterior con transporte TCP.

### 3.8 Hallazgos notables
- **`health-check.module.ts` roto**: imports a rutas inexistentes (`./helath-check/.controller` con typo, `./health-check/.controller`), `Controller` declarado dos veces — código muerto/no compilable si se intentara usar tal cual (aunque `HealthCheckController` real sí funciona).
- **Inconsistencia de convención de patterns NATS**: Auth/Orders usan strings planos (`'auth.login.user'`), Products usa objetos `{cmd: '...'}` — dos estilos conviviendo en el mismo gateway.
- **Sin autenticación real en productos/órdenes**: el `AuthGuard` solo protege `/auth/verify`; toda mutación de productos y órdenes queda abierta a nivel gateway.
- **Sin CORS, sin Swagger, sin versionado, sin rate-limiting/helmet.**
- Manejo de errores inconsistente entre controllers: algunos usan `catchError`/try-catch para normalizar a `RpcException`, otros devuelven el `Observable` crudo.
- Bug menor: `OrderItemDto.price` tiene `@IsNumber()` duplicado (probablemente debía ser `@IsPositive()`).

---

## 4. products-ms

### 4.1 Propósito
Microservicio de **catálogo de productos**: CRUD + un endpoint de validación masiva (`validate_products`) diseñado explícitamente para ser consumido por `orders-ms` al crear una orden.

### 4.2 Stack tecnológico
NestJS 10 + `@nestjs/microservices` ^10.3.3 + `nats` ^2.19.0 + `@prisma/client`/`prisma` ^5.10.2 + `class-validator`/`joi`. **Motor de BD: SQLite** (`provider = "sqlite"`, `DATABASE_URL="file:./dev.db"`).

### 4.3 Modelo de datos

```prisma
model Product {
  id        Int     @id @default(autoincrement())
  name      String
  price     Float
  available Boolean @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([available])
}
```
3 migraciones aplicadas: init → agregado de `available` → índice sobre `available`. Existe un seed manual `data/products.sql` con 45 productos (no integrado como Prisma seed script formal).

### 4.4 Patrones NATS expuestos

| Pattern (`cmd`) | Lógica |
|---|---|
| `create_product` | Insert directo |
| `find_all_products` | Paginado, filtrado a `available:true` |
| `find_one_product` | `findFirst` filtrado a `available:true`; 400 si no existe |
| `update_product` | Valida existencia, luego actualiza |
| `delete_product` | **Soft delete**: pone `available:false` (el `delete` real está comentado en el código, confirmando que es intencional) |
| `validate_products` | Recibe `number[]` de IDs, dedupea, `findMany({id:{in:ids}})`; si no matchea la cantidad, lanza 400 "Some products were not found". **No filtra por `available`** (a diferencia de los demás), a propósito para validación cross-service |

### 4.5 Variables de entorno
`PORT` (3001), `DATABASE_URL` (`file:./dev.db`), `NATS_SERVERS`.

### 4.6 Docker/Deploy
Igual patrón multi-stage que auth-ms; `dockerfile.prod` corre `prisma generate` en el build. `cloudbuild.yml` → GCP Artifact Registry, imagen `products-ms`.

### 4.7 Hallazgos notables
- **Persistencia SQLite en un contexto de contenedores/Kubernetes efímeros**: el archivo `dev.db` no está respaldado por volumen persistente en ningún entorno (compose ni Helm) → los datos se pierden en cada reinicio/redeploy del pod.
- Mismatch de puerto: `.env` declara `PORT=3001` pero `dockerfile.prod` expone 3000.
- `validate_products` no tiene DTO con `class-validator` (recibe array crudo sin validar tipos).
- Clase `Product` entity (`entities/product.entity.ts`) desactualizada respecto al schema real (le faltan `available`/timestamps) y no se usa en ningún lado — código muerto de scaffold.

---

## 5. orders-ms

### 5.1 Propósito
Microservicio de **órdenes**: crea órdenes validando productos contra `products-ms`, dispara sesión de pago en `payments-ms`, y escucha el evento `payment.succeeded` para marcar la orden como pagada.

### 5.2 Stack tecnológico
NestJS 10 + `@nestjs/microservices` ^10.3.3 + `nats` ^2.19.0 + `@prisma/client`/`prisma` ^5.10.2 + `class-validator`/`joi`. **Motor de BD: PostgreSQL** (`postgres:16.2`, DB `ordersdb`).

### 5.3 Modelo de datos

```prisma
enum OrderStatus { PENDING PAID DELIVERED CANCELLED }

model Order {
  id             String      @id @default(uuid())
  totalAmount    Float
  totalItems     Int
  status         OrderStatus @default(PENDING)
  paid           Boolean     @default(false)
  paidAt         DateTime?
  stripeChargeId String?
  createdAt      DateTime    @default(now())
  updatedAt      DateTime    @updatedAt
  OrderItem      OrderItem[]
  OrderReceipt   OrderReceipt?
}

model OrderItem {
  id        String  @id @default(uuid())
  productId Int
  quantity  Int
  price     Float
  Order     Order?  @relation(fields: [orderId], references: [id])
  orderId   String?
}

model OrderReceipt {
  id         String @id @default(uuid())
  order      Order  @relation(fields: [orderId], references: [id])
  orderId    String @unique
  receiptUrl String
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}
```

### 5.4 Patrones NATS expuestos

| Pattern | Tipo | Lógica |
|---|---|---|
| `createOrder` | `@MessagePattern` | Valida `productIds` contra products-ms (`validate_products`), calcula `totalAmount`/`totalItems`, persiste `Order` + `OrderItem[]`, luego llama `createPaymentSession` |
| `findAllOrders` | `@MessagePattern` | Paginado + filtro opcional por `status` (excluye `PAID` de los valores aceptables, ver hallazgos) |
| `findOneOrder` | `@MessagePattern` | Busca por UUID, enriquece items con `name` vía `validate_products` |
| `changeOrderStatus` | `@MessagePattern` | Actualiza status (valores permitidos: `PENDING`, `DELIVERED`, `CANCELLED`) |
| `payment.succeeded` | `@EventPattern` (evento, no RPC) | Marca `status:PAID, paid:true, paidAt, stripeChargeId` y crea `OrderReceipt` en una sola escritura Prisma |

### 5.5 Integraciones salientes
- **→ products-ms**: `client.send({cmd:'validate_products'}, productIds)` — usado en `create()` (para precios/nombres autoritativos) y en `findOne()` (solo para nombres).
- **→ payments-ms**: `client.send('create.payment.session', {orderId, currency:'usd', items})` — invocado inmediatamente después de crear la orden.
- **← payments-ms**: recibe evento `payment.succeeded` con `{stripePaymentId, orderId, receiptUrl}`.

Todo sobre un único `ClientProxy` (`NATS_SERVICE`) — no hay clientes NATS separados por servicio destino.

### 5.6 Variables de entorno
`PORT` (3002), `DATABASE_URL` (Postgres), `NATS_SERVERS`. Variables legacy sin uso: `PRODUCTS_MICROSERVICE_HOST/PORT`.

### 5.7 Docker/Deploy
`docker-compose.yml` local define solo el contenedor `orders-db` (Postgres 16.2, volumen bind-mount `./postgres`). `dockerfile.prod` corre `prisma migrate deploy` contra `ORDERS_DATABASE_URL` (build arg) antes de compilar.

### 5.8 Hallazgos notables — **bugs confirmados**
- **Bug de cálculo**: en `create()`, el `reduce` de `totalAmount` no acumula (`return price * orderItem.quantity` sin `acc +`) → `totalAmount` termina siendo solo el último ítem multiplicado, no la suma real de la orden. Bug funcional real, no solo estilístico.
- **`PAID` inalcanzable manualmente**: el enum Prisma incluye `PAID`, pero `OrderStatusList` (usado en validación de `changeOrderStatus` y filtro de `findAllOrders`) lo excluye — solo se llega a `PAID` vía el evento `payment.succeeded`.
- **`RpcCustomExceptionFilter` está definido pero nunca registrado** en este servicio (tiene sentido, pertenece al gateway, pero queda como código muerto en este repo).
- Error real de `create()` se traga: el catch lanza siempre `RpcException({status:400, message:'Check logs'})` sin loggear el error original.
- `UpdateOrderDto` existe pero no está enlazado a ningún pattern — dead code.

---

## 6. payments-ms

### ⚠️ 6.0 Advertencia crítica de auditoría
El checkout local de este repo **solo contiene `src/main.ts`**. No existe `app.module.ts`, ni controller/service de pagos, ni carpeta `config/`, ni `package.json`, pese a que `main.ts` los importa (`import { AppModule } from './app.module'`, `import { envs } from './config'`). Verificado con `git ls-tree -r HEAD` sobre los 6 commits del repo: nunca se commiteó ese código. **Todo lo que sigue sobre el flujo de Stripe es inferencia** a partir de `main.ts`, nombres de variables de entorno, `README.md` y los `docker-compose*.yml` — no de código real, porque no existe en este checkout.

### 6.1 Propósito (inferido)
Procesamiento de pagos vía **Stripe**: creación de sesiones de checkout, manejo del webhook de confirmación, y emisión del evento `payment.succeeded` hacia `orders-ms`.

### 6.2 Lo que sí está confirmado en `main.ts`
- App híbrida: `NestFactory.create(AppModule, {rawBody:true})` (necesario para verificar firma de webhooks de Stripe) + `app.connectMicroservice({transport:Transport.NATS, options:{servers:envs.natsServers}}, {inheritAppConfig:true})` + `startAllMicroservices()` + `app.listen(envs.port)`.
- `ValidationPipe({whitelist:true, forbidNonWhitelisted:true})` global.

### 6.3 Variables de entorno (`.env.template`)
```
PAYMENTS_MS_PORT=3003
STRIPE_SECRET=<api key secreta de Stripe>
STRIPE_SUCCESS_URL=http://localhost:3003/payments/success
STRIPE_CANCEL_URL=http://localhost:3003/payments/cancel   # nota: en .env.template está typeado "STRIPE_CANCEL_UR" (falta la L)
STRIPE_ENDPOINT_SECRET=<signing secret del webhook>
```
Este `.env.template` es en realidad el de todo el stack (incluye también `AUTH_DATABASE_URL`, `JWT_SECRET`, `ORDERS_DATABASE_URL`), consistente con que este repo también actúa como orquestador.

### 6.4 Docker/Deploy
`docker-compose.yml` de este repo levanta el stack completo (nats-server, client-gateway, auth-ms, products-ms, orders-ms + orders-db, payments-ms) — es una copia equivalente al `docker-compose.yml` de `products-launcher`. `docker-compose.prod.yml` usa `dockerfile.prod` por servicio y tagea imágenes contra Artifact Registry (`tienda-microservices`); en prod se elimina el contenedor local `orders-db` (se asume Postgres gestionado externo vía `ORDERS_DATABASE_URL`).

### 6.5 Submódulos
`.gitmodules` declara 6 entradas (`client-gateway`, `products-ms`, `orders-ms`, `payments-ms`, `auth-ms`, `clients-gateway`) — **todas sin inicializar** (`git submodule status` muestra el prefijo `-` en cada SHA, y las carpetas están vacías). Nota: el propio `payments-ms` aparece autoreferenciado como submódulo dentro de sí mismo — artefacto inusual, probablemente remanente de cómo se armó el monorepo original.

### 6.6 Hallazgos notables
- **Código de negocio ausente** (ver 6.0) — bloqueante para cualquier trabajo real sobre este servicio hasta que se recupere/reescriba el controller de pagos.
- Typo en `.env.template`: `STRIPE_CANCEL_UR` (el `.env` real sí lo tiene bien escrito).
- `dockerfile.prod` expone puerto 3000 hardcodeado, no coincide con `PAYMENTS_MS_PORT=3003`.

---

## 7. products-launcher (infraestructura/orquestación)

### 7.1 Propósito
Repo "hub": no tiene lógica de negocio, agrega los demás repos como **git submodules** y centraliza `docker-compose` (dev/prod) + un **Helm chart** (`ks8/tienda`) para Kubernetes.

### 7.2 Submódulos (`.gitmodules`)

| Submódulo declarado | Presente en disco | URL |
|---|---|---|
| `client-gateway` (singular) | **No** | `github.com/Nest-Microservices-DevTalles/client-gateway` |
| `clients-gateway` (plural) | Sí | `git@github.com:microservice-ec/client-gateway.git` |
| `products-ms` | Sí | `git@github.com:microservice-ec/products-microservice.git` |
| `orders-ms` | Sí | `git@github.com:microservice-ec/orders-microservice.git` |
| `payments-ms` | Sí | `git@github.com:microservice-ec/payments-ms.git` |
| `auth-ms` | Sí | `git@github.com:microservice-ec/auth-ms.git` |

**Inconsistencia real**: los `docker-compose*.yml` referencian `build: ./client-gateway` (singular), pero esa carpeta no existe — solo `./clients-gateway` (plural). Tal cual está, `docker compose up --build` fallaría en este servicio.

### 7.3 docker-compose.yml (dev)
Servicios: `nats-server` (`nats:latest`, expone `8222`), `client-gateway`, `auth-ms`, `products-ms`, `orders-ms` (+`orders-db`: Postgres 16.2 con volumen bind-mount), `payments-ms`. Único `depends_on` explícito: `orders-ms` → `orders-db`. Todos los servicios se conectan a `nats://nats-server:4222`; solo `client-gateway` expone puerto al host.

### 7.4 docker-compose.prod.yml — diferencias
- Sin `orders-db` (se asume Postgres externo vía `ORDERS_DATABASE_URL`).
- Sin bind-mounts ni `command: npm run start:dev` (imágenes inmutables).
- Cada servicio con `build.dockerfile: dockerfile.prod` y tag explícito hacia `northamerica-northeast1-docker.pkg.dev/tienda-microservices/image-registry/<servicio>`.
- **Gap detectado**: en el checkout actual, solo `auth-ms` tiene `dockerfile.prod` presente en su submódulo — para el resto, el build de producción fallaría tal cual está el checkout (aunque probablemente sí exista en los repos remotos reales, no inicializados aquí).

### 7.5 Helm chart (`ks8/tienda`)
`Chart.yaml`: `apiVersion: v2`, `name: tienda`, `version: 0.1.0` — boilerplate de `helm create` sin personalizar. **`values.yaml` está vacío** → el chart no está parametrizado, cada Deployment hardcodea su imagen/env directamente en el template.

**Recursos definidos:**

| Recurso | Kind | Detalle |
|---|---|---|
| `nats/deployment.yml` + `service.yml` | Deployment + Service (ClusterIP) | `image: nats` (sin tag = `latest`), puerto 4222 |
| `auth-ms/deployment.yml` | Deployment | `DATABASE_URL`/`JWT_SECRET` vía `secretKeyRef` de Secret `auth-secret` |
| `client-gateway/deployment.yml` + `service.yml` | Deployment + Service (NodePort) | Puerto 3000 |
| `ingress/client-gateway.ingress.yml` | Ingress | Sin `host` ni TLS, `path: /*` |
| `orders-ms/deployment.yml` | Deployment (sin Service) | `DATABASE_URL` vía Secret `orders-secrets` |
| `payments-ms/deployment.yml` + `service.yml` | Deployment + Service (NodePort) | Stripe URLs hardcodeadas a `localhost:3003` (inconsistente para cluster); secretos vía `payments-secrets` |
| `ingress/payments-webhook.ingress.yml` | Ingress | Apunta a servicio `payments-webhook` |
| `products-ms/deployment.yml` | Deployment (sin Service) | `DATABASE_URL=file:./dev.db` hardcodeado en texto plano (no Secret) |

**Bug confirmado**: el Ingress de pagos apunta al backend `payments-webhook`, pero el Service real se llama **`payments-weebhook`** (typo con doble "e") → el Ingress no resolvería el backend tal cual está.

**Sin `Secret`/`ConfigMap` templados en el chart** — deben crearse manualmente por fuera (`kubectl create secret generic ...`), documentado en `ks8.README.md`. Tampoco hay `resources:` (requests/limits) ni probes de liveness/readiness en ningún Deployment. Todos los Deployments son de **1 réplica fija**, sin HPA.

### 7.6 Variables de entorno del stack (`.env.template`)
```
CLIENT_GATEWAY_PORT=3000
PAYMENTS_MS_PORT=3003
STRIPE_SECRET / STRIPE_SUCCESS_URL / STRIPE_CANCEL_URL / STRIPE_ENDPOINT_SECRET
AUTH_DATABASE_URL=mongodb+srv://...  (Atlas)
JWT_SECRET
ORDERS_DATABASE_URL=postgresql://   # incompleto, solo el scheme
```

### 7.7 Hallazgos notables
- Estrategia de base de datos inconsistente entre servicios: Mongo Atlas (auth) gestionado externo, Postgres local en dev / externo en prod (orders), **SQLite local sin volumen persistente en ningún entorno** (products) — este último pierde datos en cada restart de contenedor/pod.
- Sin TLS/cert-manager en ningún Ingress.
- Secrets manejados de forma completamente distinta según el entorno: env vars planas en Docker Compose vs. K8s `Secret` (creados a mano, fuera del chart) en Kubernetes.
- Imagen de registro privado (GCP Artifact Registry) requiere parchear el `ServiceAccount default` del cluster con `imagePullSecrets` (documentado manualmente en `ks8.README.md`, no automatizado).

---

## 8. Consolidado de hallazgos técnicos (deuda técnica y bugs)

| # | Severidad | Servicio | Hallazgo |
|---|---|---|---|
| 1 | 🔴 Alta | payments-ms | Código fuente real (controller/service/DTOs de Stripe) ausente del checkout — solo existe `main.ts` |
| 2 | 🔴 Alta | orders-ms | Bug de cálculo: `totalAmount` no suma los ítems, solo toma el último (`reduce` sin acumulador) |
| 3 | 🔴 Alta | Helm (products-launcher) | Ingress de pagos apunta a `payments-webhook`, el Service real se llama `payments-weebhook` (typo) → Ingress roto |
| 4 | 🟠 Media | clients-gateway | `health-check.module.ts` con imports a rutas inexistentes / `Controller` duplicado — módulo no funcional tal cual |
| 5 | 🟠 Media | clients-gateway | Ningún endpoint de productos/órdenes está protegido por `AuthGuard` — solo `/auth/verify` |
| 6 | 🟠 Media | products-launcher | `docker-compose*.yml` referencia `./client-gateway` (singular), la carpeta real es `clients-gateway` (plural) — build fallaría |
| 7 | 🟠 Media | products-ms | SQLite sin volumen persistente en ningún entorno (dev, prod, K8s) — pérdida de datos en cada restart |
| 8 | 🟡 Baja | auth-ms | `@IsStrongPassword()` aplicado también al login, no solo al registro |
| 9 | 🟡 Baja | auth-ms | Manejo de excepciones normaliza siempre a status 400, perdiendo el status original en algunos casos |
| 10 | 🟡 Baja | orders-ms | Estado `PAID` del enum no es alcanzable manualmente vía `changeOrderStatus` ni filtrable en `findAllOrders` (excluido de `OrderStatusList`) — solo vía evento |
| 11 | 🟡 Baja | orders-ms | Error real de `create()` se traga silenciosamente (solo se devuelve `"Check logs"`, sin loguear la causa) |
| 12 | 🟡 Baja | Helm | `values.yaml` vacío — chart no parametrizado, todo hardcodeado en los templates |
| 13 | 🟡 Baja | Helm | Sin `resources` ni probes de liveness/readiness en ningún Deployment; sin TLS en ningún Ingress |
| 14 | ⚪ Cosmético | payments-ms / products-launcher | Typo `STRIPE_CANCEL_UR` en `.env.template` (falta la `L`) |
| 15 | ⚪ Cosmético | clients-gateway | Dos convenciones de patrones NATS conviviendo (`'string.plano'` vs `{cmd:'...'}`) |
| 16 | ⚪ Cosmético | Varios | Varios tokens de inyección NATS declarados pero no usados (`PRODUCT_SERVICE`, `ORDER_SERVICE` en gateway; vars legacy `*_MICROSERVICE_HOST/PORT`) |

---

## 9. Comunicación entre servicios — mapa completo de patrones NATS

| Pattern | Emisor | Receptor | Tipo |
|---|---|---|---|
| `auth.register.user` | clients-gateway | auth-ms | Request/response |
| `auth.login.user` | clients-gateway | auth-ms | Request/response |
| `auth.verify.user` | clients-gateway (`AuthGuard`) | auth-ms | Request/response |
| `{cmd:'create_product'}` | clients-gateway | products-ms | Request/response |
| `{cmd:'find_all_products'}` | clients-gateway | products-ms | Request/response |
| `{cmd:'find_one_product'}` | clients-gateway | products-ms | Request/response |
| `{cmd:'update_product'}` | clients-gateway | products-ms | Request/response |
| `{cmd:'delete_product'}` | clients-gateway | products-ms | Request/response |
| `{cmd:'validate_products'}` | orders-ms | products-ms | Request/response (interno, no expuesto por el gateway) |
| `createOrder` | clients-gateway | orders-ms | Request/response |
| `findAllOrders` | clients-gateway | orders-ms | Request/response |
| `findOneOrder` | clients-gateway | orders-ms | Request/response |
| `changeOrderStatus` | clients-gateway | orders-ms | Request/response |
| `create.payment.session` | orders-ms | payments-ms | Request/response (implementación en payments-ms no verificable — código ausente) |
| `payment.succeeded` | payments-ms | orders-ms | Evento (fire-and-forget) |

Todos los servicios comparten un único bus **NATS** (`nats://nats-server:4222` en dev / `nats://nats` en K8s); no hay ruteo por host/puerto individual entre microservicios internos.

---

## 10. Recomendaciones priorizadas

1. **Recuperar/reescribir el código de `payments-ms`** — es el bloqueante más grave; sin él no se puede verificar ni el checkout de Stripe ni el disparo real del evento `payment.succeeded`.
2. **Corregir el bug de `totalAmount`** en `orders-ms` antes de cualquier uso en producción — afecta directamente el monto cobrado.
3. **Arreglar el typo `payments-webhook`/`payments-weebhook`** en el Helm chart para que el Ingress de webhooks de Stripe funcione en Kubernetes.
4. **Resolver la inconsistencia `client-gateway` vs `clients-gateway`** en los `docker-compose*.yml` de `payments-ms` y `products-launcher`.
5. **Migrar `products-ms` de SQLite a un motor de red con volumen persistente** (o al menos montar un volumen persistente) antes de cualquier despliegue real — actualmente pierde el catálogo en cada restart.
6. **Definir política de autenticación real en el gateway** (actualmente prácticamente todo está abierto salvo `/auth/verify`).
7. Parametrizar el Helm chart (`values.yaml`) para permitir múltiples entornos, y agregar `resources`/probes a los Deployments.
