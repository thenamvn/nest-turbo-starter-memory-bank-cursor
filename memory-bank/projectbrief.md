# Project Brief

## Project Name

**Nest Turbo Starter** (repo: `nest-turbo-starter-memory-bank`)

## Overview

A high-performance, monorepo microservices platform built with NestJS, optimized for speed using Turborepo and pnpm. The system is containerized with Docker and uses Apache APISIX (default) or Kong as the API gateway for routing, security, and policy enforcement.

## Core Goals

1. Provide a production-ready starter template for NestJS microservices in a monorepo
2. Enforce service autonomy — each microservice owns its PostgreSQL database
3. Enable efficient inter-service communication via TCP (with optional Kafka for async events)
4. Centralize cross-cutting concerns in shared libraries (`@app/common`, `@app/core`)
5. Support both Docker-based and manual local development workflows

## Scope

### In Scope

- Three core microservices: **auth-service**, **user-service**, **notification-service**
- Shared libraries: **common**, **core**, **email-template**
- API gateway integration (Apache APISIX default, Kong alternative)
- Infrastructure: PostgreSQL, Redis, Kafka (optional), Docker Compose
- JWT-based authentication, RBAC guards, Swagger documentation
- Database migrations via MikroORM (user-service)

### Out of Scope (Current)

- ProductService (enum exists in `MicroserviceName` but not implemented)
- Full Kafka event-driven pipeline (config present, largely commented out)
- Bull queue dashboard (commented out in notification-service)

## Success Criteria

- Developers can clone, configure `.env`, run `docker compose up`, migrate, and start all services
- External clients access services through APISIX at `http://localhost:9080/{service-name}/api`
- Sign-up and login demo flows work end-to-end via auth-service
- Memory Bank and Cursor rules maintain project context across AI sessions

## Key Constraints

- Node.js ≥ 20 (README specifies 22.15), pnpm 10.x as package manager
- Environment variables required at root and per-service; root vars must be listed in `turbo.json` `globalEnv`
- Services communicate internally over TCP; HTTP is for external/gateway-facing endpoints
