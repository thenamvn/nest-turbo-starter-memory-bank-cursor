# Tech Context

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Runtime | Node.js | 22.15 (README) / ≥20 (package.json engines) |
| Framework | NestJS | 11 |
| Language | TypeScript | 5.7.x |
| Monorepo | Turborepo + pnpm workspaces | pnpm 10.17.0 |
| Database | PostgreSQL | 16 |
| ORM | MikroORM | 6.x |
| Cache | Redis | 8.0 |
| Messaging | Kafka (optional) | 4.x |
| API Gateway | Apache APISIX (default) | 3.14 |
| Alt Gateway | Kong | 3.12 |
| Containerization | Docker Compose | latest |

## Workspace Packages

### Apps
- `auth-service` — authentication microservice
- `user-service` — user management (MikroORM + migrations)
- `notification-service` — email notifications

### Libs
- `@app/common` — shared configs, decorators, DTOs, exceptions, pipes, middleware
- `@app/core` — microservice factory, Redis, AWS S3, Firebase, Google Auth
- `email-template` — React-based email templates

## Development Setup

### Prerequisites
- Node.js ≥ 20, pnpm 10.x
- Docker & Docker Compose (for infra or full containerized dev)

### Environment
```bash
# Root
cp .env.example .env

# Per service
cd apps/<service-name> && cp .env.example .env
```

Root env vars used by turbo must be in `turbo.json` → `globalEnv`.

### Common Commands

| Task | Command |
|------|---------|
| Install | `pnpm install` |
| Build all | `pnpm build` |
| Build one | `pnpm --filter=auth-service build` |
| Dev all | `pnpm dev` |
| Dev one | `pnpm dev --filter=auth-service` |
| Migrate all | `pnpm migrate` |
| Migrate one | `pnpm --filter=user-service migrate:up` |
| Lint | `pnpm lint` |
| Test | `pnpm test` |

### Docker Workflow
```bash
docker compose up -d --build
docker compose exec node pnpm install
docker compose exec node pnpm build
docker compose exec node pnpm migrate
docker compose exec node pnpm dev
```

### Manual Dev (infra in Docker, Node on host)
```bash
docker compose -f docker-compose-dev.yml up -d --build
pnpm install && pnpm build && pnpm migrate && pnpm dev
```

### Gateway Sync
```bash
# APISIX
docker compose run --rm adc adc sync -f apisix-dev.yaml

# Kong (alternative)
docker compose run --rm kong-deck gateway sync /app/kong-dev.yaml
```

## Access URLs

| Resource | URL |
|----------|-----|
| APISIX Gateway | `http://localhost:9080` |
| Auth via gateway | `http://localhost:9080/auth-service/api` |
| Swagger (auth) | `http://localhost:9080/auth-service/swagger` |
| Redis Insight | `http://localhost:5534` |
| Kafka UI | `http://localhost:18082` |

## Technical Constraints

- Package manager is **pnpm only** (workspaces in root `package.json`)
- Turbo caches build outputs; `start:dev` / migrations are non-cached persistent tasks
- Inter-service calls use TCP host/port from env (`TCP_*_SERVICE_HOST/PORT`)
- AWS SES required for notification-service email delivery
- Husky + lint-staged run pre-commit checks

## Key Dependencies (Root Dev)

- ESLint 9 + typescript-eslint
- Prettier with import sorting plugin
- Jest + ts-jest for testing
- `@nestjs/cli`, `@mikro-orm/cli`

## AI / Documentation Tooling

- Cursor rule: `.cursor/rules/memory-bank.mdc` (`alwaysApply: true`)
- Memory Bank: `memory-bank/` (6 core Markdown files)
