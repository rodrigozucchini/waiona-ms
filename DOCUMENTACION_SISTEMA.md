# Waiona Microservicios — Documentación del sistema completo

**Fecha:** 2026-07-30
**Alcance:** los 3 microservicios (`waiona-auth-ms`, `waiona-notification-ms`, `waiona-api-gateway`) + el launcher (`waiona-ms`, este repo) que los orquesta con Docker Compose, NATS compartido, y observabilidad (Prometheus + Grafana).

> **Desactualizado (2026-08-03):** este documento describe el sistema como era antes de las migraciones a gRPC. Hoy `gateway ↔ auth-ms` y `gateway ↔ products-ms` (agregado después de esta fecha, tampoco cubierto acá) usan **gRPC**, no NATS — NATS sobrevive únicamente para el evento fire-and-forget `auth-ms → notification-ms`. Ver `MIGRACION_GRPC_AUTH.md` para el estado actual, el porqué del cambio, y el diseño. El resto de este documento (arquitectura de servicios, base de datos, ejemplo de flujo de registro) sigue siendo válido salvo donde dice "NATS" en el tramo `gateway → auth-ms`.

Este documento es el mapa completo del sistema tal como está hoy — arquitectura, cómo se comunican los servicios entre sí, cada uno en detalle, y un ejemplo real de punta a punta con los payloads exactos que viajan en cada paso.

---

## 1. Resumen ejecutivo

Waiona es un backend de e-commerce que se está migrando de un monolito NestJS (`waiona-core`) a microservicios, siguiendo el patrón documentado en `MIGRACION_MICROSERVICIOS.md`. Hoy existen 3 servicios reales, extraídos en este orden (Strangler Fig — primero lo más simple y desacoplado):

1. **`waiona-notification-ms`** — envío de emails transaccionales. Primer servicio extraído (hoja del árbol, sin dependencias de negocio entrantes).
2. **`waiona-auth-ms`** — autenticación, usuarios, roles. Segundo servicio, y el primero en tener base de datos propia y en validar comunicación real entre microservicios.
3. **`waiona-api-gateway`** — único punto HTTP público. Traduce REST a NATS y viceversa.

Cada uno vive en su **propio repositorio de GitHub** (polyrepo), y este repo (`waiona-ms`) los une como **git submodules**, actuando de "launcher": no tiene lógica de negocio propia, solo el `docker-compose.yml` que levanta todo junto, la config de Prometheus/Grafana, y esta documentación.

**Patrón de comunicación:** todos los servicios internos (`auth-ms`, `notification-ms`) son **NATS-only** — no exponen HTTP de negocio, solo un `/health` mínimo para Docker/K8s. El único servicio con HTTP real es el `api-gateway`. Es el mismo patrón que usa el proyecto de referencia auditado en `DOCUMENTACION_TECNICA.md`.

---

## 2. Arquitectura

```mermaid
graph TB
    Cliente["Cliente HTTP<br/>(curl, Postman, frontend)"] -->|"REST /api/*"| GW["api-gateway<br/>puerto 3000<br/>(único expuesto al host)"]

    GW -->|"NATS: auth.*.* (request/response)"| AUTH["auth-ms<br/>sin HTTP de negocio"]

    AUTH -->|"NATS: notification.* (evento, fire-and-forget)"| NOTIF["notification-ms<br/>sin HTTP de negocio"]

    AUTH --> PG[("Postgres<br/>waiona_auth")]
    NOTIF --> REDIS[("Redis<br/>cola BullMQ")]
    NOTIF -->|"HTTPS"| RESEND["Resend API<br/>(externo)"]

    NATS_BUS(["NATS<br/>broker compartido"])
    GW -.-> NATS_BUS
    AUTH -.-> NATS_BUS
    NOTIF -.-> NATS_BUS

    GW -.->|"/metrics"| PROM["Prometheus"]
    AUTH -.->|"/metrics"| PROM
    NOTIF -.->|"/metrics"| PROM
    PROM --> GRAF["Grafana<br/>puerto 3001"]
```

**Punto clave:** hay **un solo NATS compartido** para todo el sistema (no uno por servicio) — sin esto, `auth-ms` podría emitir eventos que `notification-ms` nunca escucharía, porque estarían en brokers distintos. Esto lo resolvimos recién cuando armamos el launcher; antes cada servicio tenía su propio NATS aislado para pruebas individuales.

---

## 3. Inventario de servicios

| Servicio | Repo | Rol | HTTP | NATS | Base de datos |
|---|---|---|---|---|---|
| `api-gateway` | `waiona-api-gateway` | Único punto público | Sí (`/api/*`, `/health`, `/metrics`) | Cliente (llama a `auth-ms`) | — |
| `auth-ms` | `waiona-auth-ms` | Auth + Usuarios + Roles | Solo `/health`, `/metrics` | Server (`@MessagePattern`) + Cliente (emite a `notification-ms`) | Postgres propio |
| `notification-ms` | `waiona-notification-ms` | Envío de emails | Solo `/health`, `/metrics` | Server (`@EventPattern`) | — (usa Redis para la cola, no persistencia relacional) |
| `waiona-ms` (este repo) | `waiona-ms` | Launcher — orquesta todo | — | — | — |

---

## 4. El launcher — infraestructura compartida

`docker-compose.yml` en la raíz de este repo levanta 8 contenedores:

| Contenedor | Imagen | Expuesto al host |
|---|---|---|
| `nats` | `nats:2-alpine` | `8222` (solo monitoring) |
| `auth-postgres` | `postgres:16-alpine` | no |
| `auth-ms` | build de `./waiona-auth-ms` | no |
| `notification-redis` | `redis:7-alpine` | no |
| `notification-ms` | build de `./waiona-notification-ms` | no |
| `api-gateway` | build de `./waiona-api-gateway` | **`3000`** |
| `prometheus` | `prom/prometheus` | `9090` |
| `grafana` | `grafana/grafana` | `3001` |

Solo `api-gateway`, `prometheus` y `grafana` publican puerto al host — el resto vive únicamente en la red interna de Docker, accesible por nombre de servicio (`nats:4222`, `auth-postgres:5432`, etc.).

**Variables de entorno del launcher** (`.env`, no versionado): `JWT_SECRET`, `RESEND_API_KEY`, `MAIL_FROM`, `FRONTEND_URL`, `SUPERADMIN_EMAIL`, `SUPERADMIN_PASSWORD` — se inyectan a los contenedores vía `environment:` en el compose, pisando lo que cada servicio tenga en su propio `.env` local (que está pensado para correrlo standalone, no dentro del launcher).

**Levantarlo:**
```bash
docker compose up --build -d
```

---

## 5. Mapa de comunicación NATS

Todos los patterns que existen hoy en el sistema:

| Pattern | Tipo | Emisor | Receptor | Uso |
|---|---|---|---|---|
| `auth.register.user` | `@MessagePattern` (request/response) | api-gateway | auth-ms | Crear usuario |
| `auth.activate.account` | `@MessagePattern` | api-gateway | auth-ms | Activar cuenta con token |
| `auth.login.user` | `@MessagePattern` | api-gateway | auth-ms | Login, devuelve tokens |
| `auth.verify.user` | `@MessagePattern` | api-gateway (`AuthGuard`) | auth-ms | Verificar JWT en rutas protegidas |
| `auth.refresh.token` | `@MessagePattern` | api-gateway | auth-ms | Rotar access/refresh token |
| `auth.logout.user` | `@MessagePattern` | api-gateway | auth-ms | Revocar un refresh token |
| `auth.logout.all` | `@MessagePattern` | api-gateway | auth-ms | Revocar todos los refresh tokens del usuario |
| `auth.forgot.password` | `@MessagePattern` | api-gateway | auth-ms | Pedir reset de password |
| `auth.reset.password` | `@MessagePattern` | api-gateway | auth-ms | Resetear password con token |
| `auth.change.password` | `@MessagePattern` | api-gateway | auth-ms | Cambiar password (autenticado) |
| `notification.activation.send` | `@EventPattern` (fire-and-forget) | auth-ms | notification-ms | Disparar email de activación |
| `notification.password_reset.send` | `@EventPattern` | auth-ms | notification-ms | Disparar email de reset |
| `notification.order.confirmed/dispatched/cancelled/delivered` | `@EventPattern` | *(sin productor todavía)* | notification-ms | Esperan a que exista `commerce-service` |
| `notification.stock.critical` | `@EventPattern` | *(sin productor todavía)* | notification-ms | Espera a que exista `inventory-service` |

**Por qué dos tipos de pattern:** `@MessagePattern` es request/response — quien pregunta necesita la respuesta ya (ej. login necesita el token de vuelta). `@EventPattern` es fire-and-forget — quien dispara el evento no espera nada (ej. "mandá este mail" no bloquea el registro).

---

## 6. Cada servicio, en detalle

### 6.1 `api-gateway`

```
src/
├── main.ts              bootstrap HTTP: prefijo /api (excepto /health y /metrics),
│                         ValidationPipe global, RpcErrorFilter global
├── app.module.ts         ThrottlerModule (guard global 30 req/60s) + módulos
├── auth/
│   ├── auth.controller.ts   10 rutas REST, traduce a los 10 patterns NATS de auth-ms
│   ├── auth.module.ts       ClientsModule (NATS) + AuthGuard como provider
│   ├── guards/auth.guard.ts extrae Bearer token, llama auth.verify.user
│   └── dto/                  duplicados a mano de los de auth-ms (atajo conocido)
├── common/filters/rpc-error.filter.ts   traduce errores NATS ({status,message}) a HTTP
├── health/                GET /health
└── metrics/                interceptor global: http_requests_total, http_request_duration_seconds
```

**Rutas expuestas** (prefijo `/api`):

| Método | Ruta | Protegida | Rate limit |
|---|---|---|---|
| POST | `/auth/register` | No | 5/60s |
| GET | `/auth/activate?token=` | No | — |
| POST | `/auth/login` | No | 5/60s |
| POST | `/auth/refresh` | No | — |
| POST | `/auth/logout` | No | — |
| POST | `/auth/forgot-password` | No | 3/60s |
| POST | `/auth/reset-password` | No | — |
| PATCH | `/auth/change-password` | **Sí** (`AuthGuard`) | — |
| POST | `/auth/logout-all` | **Sí** (`AuthGuard`) | — |

Más `GET /health` y `GET /metrics`, sin prefijo `/api`. Guard global de throttling: 30 req/60s en cualquier ruta no listada arriba.

### 6.2 `auth-ms`

```
src/
├── main.ts              bootstrap híbrido: HTTP solo /health y /metrics + microservicio NATS
│                         (con inheritAppConfig:true — importante, ver sección 8)
├── app.module.ts         TypeOrmModule (Postgres) + módulos
├── auth/                 lógica de autenticación
│   ├── controllers/auth.controller.ts   10 @MessagePattern
│   ├── services/auth.service.ts          bcrypt, JWT, RpcException en todos los errores
│   ├── entities/         TokenEntity (activación/reset), RefreshTokenEntity
│   └── auth.constants.ts  token NOTIFICATIONS_SERVICE (cliente NATS hacia notification-ms)
├── users/                 UserEntity, ProfileEntity, RoleEntity + UsersService (trimeado,
│                         sin remove()/update()/findAll() — Auth solo usa create/find/updatePassword)
├── seed/                  SeedService (OnApplicationBootstrap) — crea los 3 roles y el
│                         superadmin si no existen, cada vez que arranca el contenedor
├── common/                BaseEntity, BaseAuditEntity, RoleType — compartidos entre auth/ y users/
├── health/                GET /health
└── metrics/                interceptor global RPC: nats_messages_total, nats_message_duration_seconds
```

**Entidades en Postgres:** `users`, `profiles`, `roles`, `tokens` (activación/reset), `refresh_tokens`. `synchronize: true` — las tablas se crean solas, sin migraciones (válido para este proyecto de práctica, no para producción real).

### 6.3 `notification-ms`

Documentado en detalle en `waiona-notification-ms/DOCUMENTACION.md` (flujo completo, cada archivo de `mail/` explicado). Resumen:

```
src/
├── main.ts              bootstrap híbrido: HTTP solo /health y /metrics + microservicio NATS
├── app.module.ts         BullModule (Redis) + PrometheusModule + módulos
└── mail/
    ├── controllers/mail.controller.ts   7 @EventPattern → llaman a MailService
    ├── services/mail.service.ts          arma URLs, encola en BullMQ
    ├── processors/mail.processor.ts      consume la cola, llama a Resend,
    │                                     incrementa emails_sent_total{type,status}
    └── templates/                        6 templates HTML
```

**Sin base de datos relacional** — solo usa Redis como cola de trabajo (BullMQ). No persiste nada de forma permanente.

---

## 7. Observabilidad

- **Prometheus** (`:9090`) scrapea `/metrics` de los 3 servicios cada 15s (`prometheus.yml`).
- **Grafana** (`:3001`, login `admin`/`admin`) con el datasource de Prometheus y el dashboard **"Waiona - Overview"** ya provisionados como código (`grafana/provisioning/`) — no hace falta configurar nada a mano.
- **Panel más importante:** "Notifications: emails fallidos (total)" — cuenta real de emails que Resend rechazó, no solo jobs de BullMQ "completados" (ver el bug de la sección 9.1, que es justo lo que este panel hubiera hecho visible).

---

## 8. Ejemplo completo end-to-end

Trazamos un registro de usuario real, tocando los 3 servicios + Postgres + Redis + NATS + Resend.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant GW as api-gateway
    participant A as auth-ms
    participant PG as Postgres
    participant N as notification-ms
    participant R as Redis (BullMQ)
    participant RS as Resend API

    C->>GW: POST /api/auth/register<br/>{email, password, name, lastName}
    GW->>A: NATS send: auth.register.user (espera respuesta)
    A->>PG: INSERT users, profiles (transacción)
    A->>PG: INSERT tokens (token de activación)
    A-->>N: NATS emit: notification.activation.send<br/>{to, name, token} (fire-and-forget, no espera)
    A-->>GW: {message: "Registration successful..."}
    GW-->>C: 201 {message: "Registration successful..."}

    N->>N: MailController.handleActivation()
    N->>N: MailService.sendActivationEmail() → arma activationUrl
    N->>R: encola job "send-activation" en cola "mail"
    N->>R: MailProcessor toma el job
    N->>RS: POST /emails (HTML armado con el template)
    RS-->>N: {data:null, error:{...}} si la key es inválida
    N->>N: emailsSentCounter.inc({type, status})
```

### Paso a paso con los payloads reales

**1. Cliente → Gateway:**
```http
POST /api/auth/register
{"email":"user@example.com","password":"Password123","name":"Juan","lastName":"Pérez"}
```
El `ValidationPipe` global valida el DTO acá — si falla, ni siquiera toca NATS, responde `400` directo.

**2. Gateway → Auth (NATS, request/response):**
```js
authClient.send('auth.register.user', dto)
```

**3. `AuthService.register()`:**
- `usersService.create(dto)` → transacción: crea `ProfileEntity` + `UserEntity` (password hasheado con bcrypt en el `@BeforeInsert()` de la entidad), le asigna el rol `CLIENT` (ya existe gracias al `SeedModule`).
- `createToken(userId, ACCOUNT_ACTIVATION, 24)` → genera un token random, lo hashea (SHA-256), lo guarda en `tokens`.
- Emite el evento hacia `Notifications`:
```js
notificationsClient.emit('notification.activation.send', {
  to: user.email, name: user.profile.name, token, // token crudo, sin hashear
});
```

**4. Auth → Gateway → Cliente:**
```json
{"message": "Registration successful — check your email to activate your account"}
```
HTTP `201`.

**5. Notification recibe el evento** (en paralelo, no bloquea nada de lo anterior):
```js
@EventPattern('notification.activation.send')
handleActivation(@Payload() data) // {to, name, token}
```
`MailService.sendActivationEmail()` arma `activationUrl = FRONTEND_URL/auth/activate?token=...` y encola un job en BullMQ.

**6. `MailProcessor` consume el job:**
- Arma el HTML con `activationTemplate(name, url)`.
- Llama a `resend.emails.send(...)`.
- Si `result.error` existe, incrementa `emails_sent_total{type:"send-activation",status:"error"}` y tira excepción (BullMQ reintenta 3 veces). Si no, incrementa con `status:"success"`.

**7. Activar la cuenta** (con el token real, que en este ejemplo de práctica sacamos del job de Redis porque no hay email de verdad configurado):
```http
GET /api/auth/activate?token=<token-crudo>
```
→ Gateway → `auth.activate.account` → `AuthService.activateAccount()` marca `isActive: true`.

**8. Login:**
```http
POST /api/auth/login
{"email":"user@example.com","password":"Password123"}
```
→ `auth.login.user` → `validateUser()` (bcrypt.compare) + `login()` (genera `access_token` JWT + `refresh_token` random) → responde con ambos tokens y el usuario (con `role: "client"`, gracias al seed).

**9. Ruta protegida:**
```http
PATCH /api/auth/change-password
Authorization: Bearer <access_token>
```
→ `AuthGuard` extrae el token, llama `auth.verify.user` por NATS, cuelga `req.user = {sub, role}` → el controller usa `req.user.sub` como `userId`, sin confiar en nada que mande el cliente.

Todo esto queda visible en tiempo real en Grafana: el panel de requests del gateway muestra el `POST /register` y el `POST /login`, el de `auth-ms` muestra `auth.register.user`/`auth.login.user` con su latencia, y el de `notification-ms` muestra el intento de envío (éxito o error, según si `RESEND_API_KEY` es una key real o el placeholder de pruebas).

---

## 9. Bugs reales encontrados durante el desarrollo

Vale la pena documentarlos porque los tres comparten el mismo patrón — **fallas silenciosas**, cosas que "parecían andar" hasta que se probó el flujo completo de verdad:

### 9.1 Resend no tira excepción en error
El SDK de Resend (v6.x) resuelve con `{data:null, error:{...}}` en vez de rechazar la promesa cuando la API key es inválida. Sin chequear ese campo, `mail.processor.ts` dejaba que BullMQ marcara el job como "completado" aunque el email nunca se mandó. **Fix:** chequear `result.error` explícitamente y tirar excepción si existe.

### 9.2 `@MessagePattern` que devuelve `void` rompe al que espera respuesta
`auth.logout.user` y `auth.logout.all` no devolvían nada (`Promise<void>`). Un handler NATS que no emite ningún valor hace que cualquier cliente esperando respuesta (`firstValueFrom`, o el propio gateway) reciba `EmptyError: no elements in sequence` — que termina como `500` genérico. **Fix:** todo `@MessagePattern` que se usa con request/response tiene que devolver algo, aunque sea un ack `{message: "..."}`.

### 9.3 `connectMicroservice()` sin `inheritAppConfig` no hereda config global
Sin `{ inheritAppConfig: true }`, los `ValidationPipe`/interceptors/guards globales registrados del lado HTTP **no se aplican** al lado NATS del mismo proceso híbrido. Esto hacía que el `MetricsInterceptor` de `auth-ms` nunca viera los mensajes NATS. **Fix:** agregar esa opción en el `connectMicroservice()` de `main.ts`, en los dos servicios híbridos.

**Lección general:** en un sistema con comunicación async (NATS, colas), "no hay error en los logs" no significa "funcionó" — hay que verificar el resultado real (¿se guardó en la base? ¿se mandó el email de verdad? ¿el contador subió?), no solo que no explotó nada.

---

## 10. Cómo levantar y probar todo

```bash
cd waiona-ms
docker compose up --build -d

curl http://localhost:3000/health   # gateway
curl http://localhost:9090/api/v1/targets   # Prometheus ve los 3 servicios "up"
# Grafana: http://localhost:3001 (admin/admin)

curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Password123","name":"Test","lastName":"User"}'
```

Como no hay `RESEND_API_KEY` real configurada, el email no se manda de verdad — pero todo el resto del flujo (Postgres, NATS, cola, reintentos, métricas) funciona igual y es verificable.

---

## 11. Estado actual / lo que falta

- ✅ `SeedModule` (roles + superadmin)
- ✅ Rate-limiting en el gateway
- ✅ Repos separados + submódulos + launcher, todo pusheado a GitHub
- ✅ Prometheus + Grafana con dashboard provisionado
- ⬜ CORS/helmet/compression en el gateway (el monolito los tenía, el gateway todavía no)
- ⬜ Tests desactualizados en los 3 servicios (excluidos del build, sin correr)
- ⬜ Volumen persistente para Grafana (hoy se resetea si se recrea el contenedor)
- ⬜ CI/CD (deliberadamente para el final)
- ⬜ Paquete de contratos compartido (hoy los DTOs del gateway están duplicados a mano de los de `auth-ms`)
- ⬜ Resto del catálogo de módulos del monolito (`Storage`, `Analytics`, `Catalog`, `Promotions`, `Inventory`, `Commerce`) — siguen sin extraer, según el orden de fases de `MIGRACION_MICROSERVICIOS.md`

---

## 12. Documentos relacionados

| Documento | Dónde | Contenido |
|---|---|---|
| `MIGRACION_MICROSERVICIOS.md` | este repo | Plan original de migración, catálogo completo de módulos del monolito |
| `DOCUMENTACION_TECNICA.md` | este repo | Auditoría del proyecto de referencia (Tienda) que inspiró varios patrones |
| `waiona-notification-ms/DOCUMENTACION.md` | submódulo | Detalle exhaustivo del código interno de `notification-ms` |
