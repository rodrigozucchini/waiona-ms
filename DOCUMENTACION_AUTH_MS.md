# `waiona-auth-ms` — Documentación

**Rol:** identidad — registro, login, tokens, usuarios, roles. Es la puerta de entrada de autenticación para todo el sistema; el resto de los servicios confía en el JWT que este emite.

## Transporte

Tres transportes, cada uno con un rol distinto:

| Transporte | Dirección | Uso |
|---|---|---|
| gRPC | Servidor (entrada) | Los 10 métodos de `AuthService`, llamados por `api-gateway` — es RPC síncrono, el gateway espera respuesta |
| NATS | Cliente (salida) | Un solo evento fire-and-forget: `notification.activation.send` hacia `notification-ms` cuando se registra un usuario |
| HTTP | Servidor (entrada) | Solo `/health` y `/metrics`, nunca rutas de negocio |

No hay HTTP de negocio: `auth-ms` no es alcanzable directamente desde fuera de la red interna de Docker, `api-gateway` es el único punto de entrada.

## Contrato gRPC

`src/proto/auth.proto` — paquete `auth`, servicio `AuthService`, `keepCase: true` (los nombres de campo viajan tal cual están en el `.proto`, sin conversión a camelCase).

| RPC | Ruta REST expuesta por el gateway | Request | Response |
|---|---|---|---|
| `Register` | `POST /api/auth/register` | `email, password, name, lastName, avatar?` | `{message}` |
| `Activate` | `GET /api/auth/activate?token=` | `token` | `{message}` |
| `Login` | `POST /api/auth/login` | `email, password` | `{user, access_token, refresh_token}` |
| `Verify` | usado internamente por `AuthGuard` en cada ruta protegida del gateway | `token` | `{sub, role?}` |
| `Refresh` | `POST /api/auth/refresh` | `refresh_token` | `{access_token, refresh_token}` (rotación) |
| `Logout` | `POST /api/auth/logout` | `refresh_token` | `{message}` |
| `ForgotPassword` | `POST /api/auth/forgot-password` | `email` | `{message}` (siempre OK, no revela si el email existe) |
| `ResetPassword` | `POST /api/auth/reset-password` | `token, password` | `{message}` |
| `ChangePassword` | `PATCH /api/auth/change-password` (protegida) | `userId, currentPassword, newPassword` | `{message}` |
| `LogoutAll` | `POST /api/auth/logout-all` (protegida) | `userId` | `{message}` |

`User` (devuelto por `Login`) trae `profile {id, name, lastName, avatar?}`, `role?`, `createdAt`/`updatedAt` como string ISO. Los campos que pueden ser nulos (`avatar`, `role`) usan `optional` de proto3 — ausentes de verdad, no `""`/valores por default.

## Manejo de errores

`auth.service.ts` lanza `RpcException({status, message})` en cada validación de negocio (ej. `{status: 401, message: 'Credenciales inválidas'}`). Como gRPC no tiene ese shape — solo un código canónico + `details` (string) —, `src/auth/filters/grpc-exception.filter.ts` traduce eso a `details: "status|message"`, y el filtro del lado del gateway (`rpc-error.filter.ts`, en `waiona-api-gateway`) lo desarma para devolver el HTTP status y mensaje exactos. Un error gRPC nativo (ej. `auth-ms` caído) que no pasó por este filtro cae a un mapeo genérico `grpc.status → HTTP status` del lado del gateway.

## Estructura relevante

```
src/
├── proto/auth.proto
├── auth/
│   ├── controllers/auth.controller.ts   10 @GrpcMethod, uno por RPC
│   ├── filters/grpc-exception.filter.ts
│   ├── services/auth.service.ts         lógica de negocio, JWT, tokens de activación/reset
│   ├── auth.constants.ts                token NOTIFICATIONS_SERVICE (cliente NATS)
│   └── auth.module.ts
├── users/                                 UsersModule — entidades User/Profile/Role
├── metrics/                                grpc_messages_total, grpc_message_duration_seconds
└── main.ts                                 bootstrap híbrido: gRPC + NATS (cliente) + HTTP (/health, /metrics)
```

## Variables de entorno

| Variable | Uso |
|---|---|
| `AUTH_GRPC_URL` | bind del servidor gRPC (`0.0.0.0:50051` en Docker) |
| `NATS_SERVERS` | broker para el cliente hacia `notification-ms` |
| `POSTGRES_*` | base propia (`waiona_auth`) |
| `JWT_SECRET` | firma de access tokens |
| `SUPERADMIN_EMAIL` / `SUPERADMIN_PASSWORD` | seed inicial |
