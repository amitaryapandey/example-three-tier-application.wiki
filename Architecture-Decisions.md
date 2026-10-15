<!-- forge-wiki -->
## System overview

This is a **three-tier web application** demonstrating a task manager (to-do list). The architecture follows a classic separation of concerns: browser → frontend → API → database (`README.md`).

```
Browser → Web (Next.js :3000) → API (Express :3001) → PostgreSQL
```

## Components and communication

- **Frontend (Web tier)**: Next.js 16 with React 19 and Tailwind CSS, located in `src/web/`. Runs on port 3000 and is the only service exposed to the host. Communicates with the API via the `API_URL` environment variable (`http://api:3001` in Docker Compose) (`docker-compose.yml`, `README.md`).
- **API tier**: Express 5 on Node.js 22, located in `src/api/`. Exposes REST endpoints on port 3001 but is **not exposed outside the Docker network**—all external traffic flows through the web tier (`README.md`, `agents.md`). Connects to PostgreSQL via `DATABASE_URL` (`docker-compose.yml`).
- **Database**: PostgreSQL 17, managed by Docker locally or Cloud SQL in production. Schema is version-controlled via migrations in `src/db/migrations/` using `node-pg-migrate` (`README.md`).
- **Migrations**: A separate `migrate` service runs `node-pg-migrate up` on startup, applying pending schema changes before the API starts (`docker-compose.yml`, `README.md`).

## Tech stack

| Layer | Technology | Location |
|-------|-----------|----------|
| Frontend | Next.js 16, React 19, Tailwind CSS | `src/web/` |
| API | Express 5, Node.js 22 | `src/api/` |
| Database | PostgreSQL 17 | Docker / Cloud SQL |
| Migrations | node-pg-migrate | `src/db/` |
| Infrastructure | Terraform (GCP) | `src/infrastructure/` |

(`README.md`)

## Key design decisions

### Internal API

The API is **not exposed directly** to the internet. In Docker Compose it uses `expose: ["3001"]` rather than `ports:`, keeping it internal to the Docker network. In production (GCP), the web tier proxies requests to the API (`docker-compose.yml`, `agents.md`).

### Environment variables as config boundary

All configuration—connection strings, ports, URLs—is passed via environment variables. No hardcoded values (`agents.md`). Examples: `DATABASE_URL`, `PORT`, `API_URL` (`docker-compose.yml`).

### Append-only migrations

Migrations are **never edited** after creation; schema changes require new migration files. This ensures reproducibility across environments (`agents.md`).

### Startup orchestration

Docker Compose enforces a strict startup order using `depends_on` with health checks and completion conditions:

1. `postgres` starts and waits until healthy (via `pg_isready` healthcheck)
2. `migrate` runs migrations and exits (`service_completed_successfully`)
3. `api` starts after migrations complete
4. `web` starts after API is up

(`docker-compose.yml`, `README.md`)

### Cloud deployment

The `src/infrastructure/` Terraform provisions GCP resources: VPC, Cloud SQL (PostgreSQL 17, private IP), Cloud Run services for API and web, Secret Manager for `DATABASE_URL`, and IAM bindings. Images are built in CI (`.github/workflows/deploy.yml`) and pushed to GCR, then referenced in Terraform variables (`README.md`, `.github/workflows/deploy.yml`).

---
_Synced from Forge Wiki: `architecture-decisions` v3, last updated by user. Edit it in Forge; changes made here are overwritten._
