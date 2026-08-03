# Migración `gateway ↔ auth-ms`: NATS → gRPC

**Fecha:** 2026-08-03
**Alcance:** los 10 patterns de `auth-ms` que expone hacia `api-gateway` (`auth.register.user`, `auth.activate.account`, `auth.login.user`, `auth.verify.user`, `auth.refresh.token`, `auth.logout.user`, `auth.forgot.password`, `auth.reset.password`, `auth.change.password`, `auth.logout.all`). El resto del sistema (`products-ms`, y el cliente NATS de `auth-ms` hacia `notification-ms`) no se tocó.

---

## 1. Por qué

Todo el tráfico interno de `waiona-ms` usaba NATS, pero mezclaba dos patrones distintos:

- **RPC síncrono** (`ClientProxy.send()`): quien llama espera una respuesta y depende de ella para seguir. Es el caso de los 10 patterns de `auth-ms` — el gateway hace `firstValueFrom(send(...))` y bloquea hasta tener respuesta.
- **Evento fire-and-forget** (`ClientProxy.emit()`): quien emite no espera ni le importa si alguien está escuchando. Es el único caso real en `auth-ms`: `notification.activation.send` hacia `notification-ms`.

NATS resuelve bien el segundo caso (desacople, fan-out) pero el primero es, en el fondo, una llamada de función disfrazada de mensaje — paga el costo de un broker (correlación de mensajes, timeout genérico) sin aprovechar ninguna de sus ventajas. gRPC es la herramienta hecha para ese caso: contratos tipados (`.proto`), mejor latencia punto a punto, y balanceo de carga a nivel de conexión sin necesitar un broker de por medio.

**Criterio aplicado:** gRPC para lo que es RPC, NATS solo para lo que es evento real. `auth-ms` terminó con tres transportes, cada uno justificado por una razón distinta:

| Transporte | Rol | Por qué |
|---|---|---|
| gRPC (servidor) | Entrada desde `api-gateway` | Es RPC — el gateway espera respuesta |
| NATS (cliente) | Salida hacia `notification-ms` | Es un evento — a `auth-ms` no le importa si alguien escucha |
| HTTP | `/health`, `/metrics` | Nunca fue de negocio, no cambia |

`notification-ms` no se tocó: no tiene un solo `@MessagePattern`, son todos `@EventPattern` — es el caso más limpio del sistema, 100% event-driven, sin ninguna interacción RPC que migrar.

---

## 2. Diseño

### Contrato compartido

`src/proto/auth.proto` (en `auth-ms`) y `src/auth/proto/auth.proto` (en `api-gateway`) — **duplicado**, no hay paquete compartido entre los dos repos (son submódulos git independientes). Es deuda técnica reconocida: si el contrato cambia hay que actualizar los dos archivos a mano. La solución correcta a futuro es un paquete npm privado o un repo de protos compartido — no se justificaba para migrar un solo servicio.

Los campos que pueden ser `null`/ausentes (`avatar`, `role`) usan el keyword `optional` de proto3 (presencia real) en vez de un `string` plano — si no, un campo no enviado llega como `""` en vez de ausente, lo cual rompe la validación `@IsUrl()` de `CreateUserDto` en `avatar`.

### Manejo de errores (la parte más delicada)

`auth.service.ts` lanza `RpcException({status, message})` en ~20 lugares (ej. `{status: 401, message: 'Credenciales inválidas'}`). Con NATS esto viaja tal cual porque NATS serializa el objeto de error directo. gRPC no tiene ese concepto — solo un código canónico (`grpc.status`, 0–16) más `details` (string).

En vez de reescribir cada `throw` en `auth.service.ts`, se agregó:

- **`auth-ms`** (`src/auth/filters/grpc-exception.filter.ts`): un `RpcExceptionFilter` que intercepta `RpcException` en el transporte gRPC y codifica el `{status, message}` original como `details: "status|message"`, con código gRPC genérico (`UNKNOWN`) — el código canónico no importa acá porque la fuente de verdad real viaja en `details`.
- **`api-gateway`** (`src/common/filters/rpc-error.filter.ts`): detecta errores gRPC (`typeof exception.code === 'number'`), parsea `details` con la convención `status|message` y responde con ese HTTP status exacto. Si `details` no matchea la convención (error gRPC nativo — ej. `auth-ms` caído, `UNAVAILABLE`), cae a una tabla `grpc.status → HTTP status`.

Se evaluó usar el `GrpcExceptionFilter` que trae `@nestjs/microservices` por default, pero usa el `status` numérico del error tal cual como código gRPC (ej. `401`), lo cual no es un código canónico válido (0–16) y podría romper con clientes gRPC estrictos. Por eso el código propio.

### Nombres de campo: `keepCase`

**Bug real encontrado durante la verificación:** `@grpc/proto-loader` convierte por default los nombres de campo a camelCase (`access_token` → `accessToken`). El login devolvía el `user` pero `access_token`/`refresh_token` desaparecían silenciosamente — grpc-js descarta al serializar cualquier clave del objeto de respuesta que no matchee el nombre de campo esperado, sin tirar error.

Fix: `loader: { keepCase: true }` en las opciones de transporte gRPC de **ambos** lados (`auth-ms/src/main.ts` y `api-gateway/src/auth/auth.module.ts`), para que los nombres viajen tal cual están en el `.proto` (`access_token`, no `accessToken`) — coincide con lo que ya usa el resto del sistema (DTOs, la respuesta REST que el gateway le da al browser).

### Métricas

`metrics.interceptor.ts` de `auth-ms` leía `rpcContext.getSubject()` para etiquetar cada métrica por pattern — API específica de NATS, que con gRPC devuelve `undefined` siempre (todo caía en `'unknown'`, perdiendo granularidad). Se cambió a `context.getHandler().name`, agnóstico de transporte.

Las métricas se renombraron de `nats_messages_total`/`nats_message_duration_seconds` a `grpc_messages_total`/`grpc_message_duration_seconds` — **solo en `auth-ms`** (`products-ms` sigue en NATS, no se tocó). De paso se corrigió el dashboard de Grafana: el panel "Auth: mensajes NATS" agregaba sin filtro por `job`, mezclando sin querer las métricas de `auth-ms` y `products-ms` bajo un solo panel. Ahora son cuatro paneles separados por `job`.

---

## 3. Infra

- Puerto interno nuevo: `AUTH_GRPC_URL` (`0.0.0.0:50051` bind en `auth-ms`, `auth-ms:50051` target en `api-gateway`). No se publica al host — mismo criterio que ya usaban con NATS, todo por red interna de Docker.
- `nest-cli.json` en ambos repos necesitó `compilerOptions.assets` para copiar el `.proto` a `dist/` en el build (el Dockerfile de producción solo copia `dist`, no `src`).
- Dependencias nuevas en ambos repos: `@grpc/grpc-js`, `@grpc/proto-loader`.

---

## 4. Verificación

Probado end-to-end vía `docker compose up --build` + `curl` contra `api-gateway` (`:3000`), los 10 endpoints:

- `register` → 201, dispara el evento NATS a `notification-ms` sin cambios
- `login` con password incorrecta → **401** con el mensaje correcto (no 500 genérico) — valida la cadena completa de mapeo de errores
- `login` correcto → tokens presentes (post-fix de `keepCase`)
- `change-password` (ruta protegida) sin token → 401 del guard; con token → pasa por `AuthGuard.verify()` vía gRPC y llega a la lógica de negocio (400 "contraseña actual incorrecta" con password mala — otra vuelta completa del mapeo de errores)
- `refresh`, `logout-all`, `forgot-password` → 200
- `activate` con token inválido → 400 "Token inválido o expirado"
- `grpc_messages_total` en `/metrics` de `auth-ms` muestra granularidad por pattern (`login`, `verify`, `changePassword`, `refresh`, `logoutAll`, `forgotPassword`, `activate`) — confirma el fix de `getHandler().name`

No hay tests automatizados end-to-end para estos endpoints (tampoco los había antes de esta migración) — la verificación fue manual.

---

## 5. Cómo replicarlo en `products-ms`

`products-ms` está en la misma situación que estaba `auth-ms`: ~30 `@MessagePattern` (`products.*`, `taxes.*`, `discounts.*`, `combo-images.*`, etc.), todos RPC. Por el mismo criterio, el módulo entero es candidato a migrar a gRPC — no tiene ningún evento real que deba quedarse en NATS. El proceso es el mismo: un `.proto` por controller (o uno solo grande), `@GrpcMethod` en vez de `@MessagePattern`, el mismo `GrpcExceptionFilter` (se puede extraer a un paquete compartido si se migra un segundo servicio — ya deja de ser prematuro), y ojo con `keepCase: true` desde el principio para no repetir el bug de esta migración.
