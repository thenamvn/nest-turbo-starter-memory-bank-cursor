# System Patterns

## Architecture Overview

```
Client → Apache APISIX (9080) → HTTP /api → Microservices
                                      ↓
                              TCP (inter-service)
                                      ↓
                         PostgreSQL (per service DB)
                         Redis (cache/queues)
                         Kafka (optional async)
```

Services run in a private subnet (Docker network). External traffic enters only through the API gateway.

## Monorepo Layout

```
apps/
  auth-service/          # HTTP only — auth, JWT issuance, gateway-facing
  user-service/          # HTTP + TCP listener — user CRUD, MikroORM
  notification-service/  # HTTP + TCP — email (SES), send-mail consumers
libs/
  common/                # Config, guards, DTOs, filters, middleware, utilities
  core/                  # Microservice client, Redis, AWS S3, Firebase, Google Auth
  email-template/        # React email templates
config/apisix/           # Gateway routes, JWT plugins
.docker/compose/         # Modular compose fragments
```

## Key Design Patterns

### Shared Library Imports

Services import via path aliases:
- `@app/common` — cross-cutting NestJS utilities
- `@app/core` — infrastructure modules (Redis, S3, MicroserviceModule)

### Microservice Communication

- **Transport**: TCP (primary), Kafka (optional, commented in user-service `main.ts`)
- **Client registration**: `MicroserviceModule.registerAsync()` in app modules
- **Service names**: `MicroserviceName` enum in `@app/core`
- **user-service** and **notification-service** expose TCP listeners; **auth-service** is HTTP-only but calls others via TCP clients

### App Module Conventions

Every service `AppModule`:
1. Loads configs: `appCommonConfiguration`, `appConfiguration`, `tcpConfiguration`, `kafkaConfiguration`, `rabbitmqConfiguration`
2. Sets up Winston logging
3. Applies global `AppAuthGuard`, `RoleBasedAccessControlGuard`, `AllExceptionFilter`
4. Applies `HttpLoggerMiddleware` on all routes

### Bootstrap (`main.ts`)

- Helmet, CORS, `express-request-id`
- Global prefix: `api`
- `PayloadValidationPipe`, `ClassSerializerInterceptor`
- Swagger via `setupSwagger(app, appName, ['/{service-name}'])`
- Hybrid services: `connectMicroservice()` + `startAllMicroservices()` before `listen()`

### Data Access (user-service)

- MikroORM with `BaseRepository` custom entity repository
- Migrations in `src/database/migrations/`
- Entities in `src/data-access/`

### Authentication

- JWT access + refresh tokens (config in `turbo.json` globalEnv)
- Passport strategies per service (`jwt-auth.strategy`, `refresh-token.strategy`)
- RBAC via `@app/common` decorators + local guard implementations

### API Gateway

- **Default**: Apache APISIX with etcd config store, synced via ADC
- **Alternative**: Kong OSS (limited features — rate limiting, JWT rotation not available)
- Routes pattern: `http://localhost:9080/{service-name}/api/...`

## Component Relationships

| Service | Calls (TCP) | Database | Primary Role |
|---------|-------------|----------|--------------|
| auth-service | user-service, notification-service | None (stateless auth) | Login, sign-up, token management |
| user-service | — (listener) | PostgreSQL (MikroORM) | User entity CRUD |
| notification-service | user-service | None | Email sending (AWS SES) |

## Configuration Pattern

- Root `.env` loaded by turbo via `dotenv-cli` for `dev`/`prod` scripts
- Per-service `.env.example` for service-specific vars
- NestJS `ConfigModule.forRoot({ load: [...] })` with typed config factories in `src/config/`
