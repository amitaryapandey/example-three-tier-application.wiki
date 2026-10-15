<!-- forge-wiki -->
## Required .env Keys

The application reads the following environment variables:

- **`DATABASE_URL`** — PostgreSQL connection string  
  Example: `postgres://app:app@localhost:5432/app`
- **`PORT`** — server listen port  
  API default: `3001`  
  Web default: `3000`
- **`API_URL`** — internal URL for the web tier to reach the API  
  Example: `http://api:3001` (Docker Compose) or `http://localhost:3001` (local)

No `.env` file is committed; create one locally or rely on `docker-compose.yml` environment blocks.

## Local Infrastructure Prerequisites

- **Docker Desktop** (or Docker Engine + Compose plugin) — required to run the stack
- **Node.js 22** — if running services outside Docker
- **PostgreSQL 17** — managed by Docker Compose; the `postgres` service exposes no host port by default
- **Ports** — `3000` (web, exposed to host), `3001` (api, internal only), `5432` (postgres, internal only)

The `docker-compose.yml` defines a `postgres_data` volume to persist database state across restarts.

## Database Initialization & Migrations

When using Docker Compose, the `migrate` service automatically applies all pending migrations on startup:

```bash
docker compose up --build
```

To run migrations manually (e.g., for local development without Docker):

```bash
cd src/db
DATABASE_URL=postgres://app:app@localhost:5432/app npx node-pg-migrate up
```

To roll back the last migration:

```bash
DATABASE_URL=postgres://app:app@localhost:5432/app npx node-pg-migrate down
```

Migrations live in `src/db/migrations/` and use [node-pg-migrate](https://salsita.github.io/node-pg-migrate/).

---
_Synced from Forge Wiki: `environment-setup` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
