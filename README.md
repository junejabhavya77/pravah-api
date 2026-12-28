# Pravah API Foundation (Task 2)

Core backend service (`apps/api`) for **Pravah**, built with **NestJS, TypeScript, PostgreSQL, Prisma, Firebase Auth, Swagger (OpenAPI), Pino, and Jest/Supertest**.

## Core Modules

* **`auth`:** Firebase ID token exchange (`/auth/exchange`) to Pravah JWT access token (15 min) + rotating refresh token (`/auth/refresh`), role guards, and ownership checks.
* **`users`:** Current user profile (`/me`) and role management (`PUT /me/role`).
* **`services`:** Service catalog endpoints (`GET /services`).
* **`pros`:** Pro profile CRUD (`GET`/`PUT /pros/me`) and portfolio uploads via Cloudflare R2 pre-signed URLs (`POST /uploads/presign`).
* **`search`:** Pro discovery powered by the PostgreSQL `search_pros` function.
* **`bookings`:** Booking creation, centralized state machine transitions, status history logging, and database overlap protection (`409 Conflict`).

## Booking State Machine

| From | Allowed Transitions | Actor |
|---|---|---|
| `Requested` | `Accepted`, `Declined`, `Cancelled` | Pro accepts/declines; Customer cancels |
| `Accepted` | `On the way`, `Cancelled` | Pro updates; either side cancels |
| `On the way` | `Arrived` | Pro |
| `Arrived` | `Started` | Pro |
| `Started` | `Completed` | Pro |
| `Completed` | *(Final — review allowed)* | Customer |
| `Declined` / `Cancelled` | *(Final)* | — |

## API Standards & Observability

* **API Contract:** Swagger UI at `/docs` and committed OpenAPI spec at `docs/api/openapi.yaml`.
* **Error Format:** Unified exception filter returning `{ code, message, details }` across all routes.
* **Logging & Health:** Structured `pino` logs with request IDs and a `/health` endpoint.
* **Testing:** 20+ automated Jest + Supertest specs covering auth, ownership guards, and all allowed/forbidden state transitions.

## Quick Start (Local)

```bash
cp .env.example .env
docker compose up -d
pnpm install && pnpm prisma migrate deploy && pnpm start:dev
```

## Run Tests

```bash
pnpm test
```

## Documentation & Tooling

* **OpenAPI Spec:** `docs/api/openapi.yaml`
* **Bruno Collection:** Configured with `local` and `staging` environments
* **Prompt Library:** `docs/prompts/backend.md`
* **AI Log & Reflection:** `docs/ai-logs/bhavya.md`
