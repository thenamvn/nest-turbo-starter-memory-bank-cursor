# Product Context

## Why This Project Exists

Teams building backend systems with NestJS often struggle to bootstrap a scalable microservices architecture with consistent patterns, shared infrastructure, and gateway integration. This starter eliminates that boilerplate by providing a working monorepo with auth, user management, and notifications already wired together.

## Problems It Solves

| Problem | Solution |
|---------|----------|
| Slow monorepo builds | Turborepo task caching and parallel execution |
| Inconsistent service patterns | Shared `@app/common` and `@app/core` libraries |
| Complex local dev setup | Docker Compose for infra + optional manual Node dev |
| Gateway configuration drift | Declarative APISIX/Kong config sync via ADC/deck |
| Cross-service auth | JWT guards, RBAC, gateway-level routing |

## How It Should Work

### User-Facing Flow (Demo)

1. Client sends sign-up/login requests to auth-service via APISIX gateway
2. Auth-service validates credentials and issues JWT access/refresh tokens
3. Auth-service calls user-service (TCP) for user CRUD operations
4. Auth-service calls notification-service (TCP) for emails (e.g., password reset)
5. Protected routes require valid JWT; RBAC guard enforces role permissions

### Developer Experience

1. Copy `.env.example` → `.env` at root and per-service
2. Start infrastructure: `docker compose up -d --build`
3. Install & build: `pnpm install && pnpm build`
4. Migrate: `pnpm migrate`
5. Run: `pnpm dev` (all services) or `pnpm dev --filter=auth-service`

## User Experience Goals

- **Developers**: Fast onboarding, clear README, filterable pnpm/turbo commands per service
- **API consumers**: Consistent `/api` prefix, Swagger at `/{service-name}/swagger`, gateway-routed URLs
- **Operators**: Containerized infra, observable via Redis Insight / Kafka UI / APISIX Dashboard

## Target Users

- Backend engineers starting new NestJS microservice projects
- Teams adopting monorepo + gateway patterns
- AI-assisted development workflows (Memory Bank + Cursor rules for session continuity)
