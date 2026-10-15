<!-- forge-wiki -->
## Required .env Keys

The application reads the following environment variables (from `docker-compose.yml` and `README.md`):

**PostgreSQL (postgres service)**:
- `POSTGRES_DB=app`
- `POSTGRES_USER=app`
- `POSTGRES_PASSWORD=app`

**Migrations (migrate service)**:
- `DATABASE_URL=postgres://app:app@postgres:5432/app`

**API (api service)**:
- `PORT=3001`
- `DATABASE_URL=postgres://app:app@postgres:5432/app`

**Web (web service)**:
- `PORT=3000`
- `API_URL=http://api:3001`

For local development outside Docker, create a `.env` file with:

```
DATABASE_URL=postgres://app:app@localhost:5432/app
PORT=3001
API_URL=http://localhost:3001
```

(Never commit real secrets; these are safe defaults for local development.)

## Local Infrastructure Prerequisites

- **Docker Desktop** (or Docker Engine + Compose plugin) — required to run `docker compose up`.
- **Node.js 22** — if running services outside Docker (e.g., for local development or testing).
- **PostgreSQL 17** — if running the database outside Docker, it must listen on port 5432.
- **Ports**: Ensure port 3000 (web) and optionally 5432 (PostgreSQL) are available on the host.

The `docker-compose.yml` file orchestrates four services: `postgres`, `migrate`, `api`, and `web`. The `postgres` service uses a named volume `postgres_data` to persist data between runs.

## Database Initialization & Migrations

**With Docker Compose** (automatic):

```bash
docker compose up --build
```

The `migrate` service runs `node-pg-migrate up` automatically after the `postgres` service is healthy.

**Manual migration** (outside Docker):

```bash
cd src/db
DATABASE_URL=postgres://app:app@localhost:5432/app npx node-pg-migrate up
```

**Roll back the last migration**:

```bash
cd src/db
DATABASE_URL=postgres://app:app@localhost:5432/app npx node-pg-migrate down
```

**Create a new migration**:

```bash
cd src/db
npx node-pg-migrate create <migration-name>
```

Migrations live in `src/db/migrations/` and are applied in timestamp order.

---
_Synced from Forge Wiki: `environment-setup` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
