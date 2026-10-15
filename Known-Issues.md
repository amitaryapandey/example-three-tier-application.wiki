<!-- forge-wiki -->
## Prerequisites

- **Docker Desktop** (or Docker Engine + Compose plugin) is required to run the stack locally (`README.md`).

## Version pins

- **Node.js 22** and **PostgreSQL 17** are the canonical versions. Match these in any new Dockerfiles or dependencies (`agents.md`, `README.md`).
- **Terraform ~1.5** is used in CI (`.github/workflows/deploy.yml`).
- **PostgreSQL image**: `postgres:17-alpine` (`docker-compose.yml`).

## Environment variables

### Local development (Docker Compose)

All required environment variables are defined in `docker-compose.yml`:

- `POSTGRES_DB=app`, `POSTGRES_USER=app`, `POSTGRES_PASSWORD=app` (postgres service)
- `DATABASE_URL=postgres://app:app@postgres:5432/app` (migrate, api services)
- `PORT=3001` (api), `PORT=3000` (web)
- `API_URL=http://api:3001` (web service)

(`docker-compose.yml`)

### Production (GCP)

Terraform requires these variables:

- `project_id` (GCP project ID)
- `api_image`, `web_image` (container image URIs, e.g., `gcr.io/PROJECT/api:TAG`)
- `region` (default: `us-central1`)
- `environment` (default: `dev`; options: `dev`, `staging`, `prod`)

(`README.md`, `.github/workflows/deploy.yml`)

## Startup order and dependencies

Docker Compose enforces a strict startup sequence:

1. `postgres` must be **healthy** (via `pg_isready` healthcheck) before `migrate` starts.
2. `migrate` must **complete successfully** before `api` starts.
3. `api` must be running before `web` starts.

(`docker-compose.yml`, `README.md`)

**Gotcha**: If the `migrate` service keeps restarting, check that the `DATABASE_URL` is correct and that the postgres service is healthy (`agents.md`).

## API exposure

The API is **not exposed outside the Docker network** locally. It uses `expose: ["3001"]` in `docker-compose.yml`, not `ports:`. To test the API directly, either:

- Exec into the `web` container and use `curl http://api:3001/health`
- Temporarily add `ports: ["3001:3001"]` to the `api` service

(`README.md`, `agents.md`)

## Data persistence

PostgreSQL data is stored in a Docker volume named `postgres_data` (`docker-compose.yml`).

- `docker compose down` stops containers but **keeps the volume** (data persists).
- `docker compose down -v` stops containers and **deletes the volume** (data is lost).

(`README.md`)

## Rebuilding after code changes

Run `docker compose up --build` to rebuild images after modifying source code (`README.md`).

## Migration rules

- **Never edit an existing migration file**. Migrations are append-only. Create a new migration for schema changes (`agents.md`).
- Migrations are applied automatically by the `migrate` service on startup in Docker Compose (`README.md`).

## CI/CD secrets

The GitHub Actions workflow requires these secrets:

- `GCP_WORKLOAD_IDENTITY_PROVIDER`
- `GCP_SERVICE_ACCOUNT`
- `GCP_PROJECT_ID`
- `TF_STATE_BUCKET`

(`.github/workflows/deploy.yml`)

**Gotcha**: Workload Identity Federation must be configured in GCP before the workflow can authenticate.

## Terraform state

Terraform state is stored remotely in a GCS bucket specified by `TF_STATE_BUCKET`, with a prefix per environment (`terraform/$ENV`) (`.github/workflows/deploy.yml`). Ensure the bucket exists and the service account has access before running `terraform init`.

## Docker Buildx caching

The CI workflow uses registry-based caching (`type=registry,ref=gcr.io/.../cache`) to speed up builds. The first build in a new project will be slower until the cache is populated (`.github/workflows/deploy.yml`).

---
_Synced from Forge Wiki: `known-issues` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
