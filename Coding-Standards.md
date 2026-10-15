<!-- forge-wiki -->
## Languages and frameworks

- **Frontend**: Next.js 16, React 19, Tailwind CSS (`README.md`)
- **API**: Express 5, Node.js 22 (`README.md`)
- **Database**: PostgreSQL 17 (`README.md`)
- **Migrations**: node-pg-migrate (`README.md`)
- **Infrastructure**: Terraform ~1.5 (`.github/workflows/deploy.yml`)

## Version constraints

- **Node.js**: 22 (`README.md`, `agents.md`)
- **PostgreSQL**: 17 (`README.md`, `agents.md`)
- **Terraform**: ~1.5 (`.github/workflows/deploy.yml`)

New Dockerfiles and dependencies must match these versions (`agents.md`).

## Project structure and folder conventions

```
src/
├── api/            # Express REST API
│   ├── index.js    # Route handlers
│   ├── db.js       # PostgreSQL connection pool
│   └── Dockerfile
├── db/             # Database migrations
│   ├── migrations/ # node-pg-migrate migration files
│   └── Dockerfile
├── web/            # Next.js frontend
│   ├── app/        # App Router pages and components
│   └── Dockerfile
└── infrastructure/ # Terraform for GCP deployment
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

(`README.md`)

Each tier has its own Dockerfile at the root of its directory (`src/api/Dockerfile`, `src/web/Dockerfile`, `src/db/Dockerfile`) (`README.md`).

## Database migrations

- Migrations live in `src/db/migrations/` and use `node-pg-migrate` (`README.md`).
- **Migrations are append-only**: never edit an existing migration file; create a new one for schema changes (`agents.md`).
- Apply migrations with `npx node-pg-migrate up` (requires `DATABASE_URL` environment variable) (`README.md`).
- Roll back the last migration with `npx node-pg-migrate down` (`README.md`).

## Environment variables

**Environment variables are the config boundary**—no hardcoded connection strings, ports, or URLs (`agents.md`).

Used variables (from `docker-compose.yml`):

- `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` (postgres service)
- `DATABASE_URL` (migrate, api services)
- `PORT` (api, web services)
- `API_URL` (web service)

## Testing approach

Not determined from the repository yet.

## Linting and formatting

Not determined from the repository yet.

## CI/CD practices

### Workflow triggers

The `deploy.yml` workflow runs on:

- Push to `main` branch
- Manual dispatch with environment selection (dev, staging, prod)

(`.github/workflows/deploy.yml`)

### Build and deploy pipeline

1. **Build & Push Images**: Builds Docker images for `api`, `web`, and `db` (migrations), tags them with commit SHA and `latest`, pushes to GCR. Uses Docker Buildx with registry caching (`.github/workflows/deploy.yml`).
2. **Terraform Apply**: Provisions/updates GCP infrastructure (VPC, Cloud SQL, Cloud Run, Secret Manager) using Terraform with remote state in GCS (`.github/workflows/deploy.yml`).
3. **Run DB Migrations**: Executes migrations against the provisioned Cloud SQL instance (`.github/workflows/deploy.yml`).

### Authentication

Uses Workload Identity Federation for keyless GCP authentication (`google-github-actions/auth@v2` with `workload_identity_provider` and `service_account` secrets) (`.github/workflows/deploy.yml`).

### Secrets

Required GitHub secrets: `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT`, `GCP_PROJECT_ID`, `TF_STATE_BUCKET` (`.github/workflows/deploy.yml`).

## Commit practices

Not determined from the repository yet.

---
_Synced from Forge Wiki: `coding-standards` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
