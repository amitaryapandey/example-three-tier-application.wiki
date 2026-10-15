<!-- forge-wiki -->
## Sandbox Environment Quirks

Forge Code-mode sandboxes run as non-root uid 1000:1000 (the `node` user in Node images), with a 2 GB memory ceiling, 2 CPUs, and commands killed after 300 seconds.

- **Docker Compose startup** — `docker compose up --build` may exceed 300 seconds on first run when pulling images and building three services (postgres, migrate, api, web). Run `docker compose pull` separately first, or build individual services.
- **Terraform apply** — provisioning Cloud SQL and Cloud Run services in `src/infrastructure/` can take several minutes and may hit the timeout. Run `terraform plan` first to validate, then `terraform apply` in a separate session.
- **Database migrations** — the `migrate` service in `docker-compose.yml` is configured with `restart: on-failure` and depends on `postgres` being healthy. If migrations fail repeatedly, the service will restart indefinitely until manual intervention.

## External Dependencies to Mock in Tests

- **PostgreSQL** — the API (`src/api/db.js`) connects to a real PostgreSQL instance via `DATABASE_URL`. Tests must either use a test database or mock the connection pool.
- **Google Cloud Platform APIs** — Terraform in `src/infrastructure/` provisions Cloud SQL, Cloud Run, VPC, Secret Manager, and IAM resources. Tests or CI jobs must not call GCP APIs without authentication.
- **Container registries** — the GitHub Actions workflow (`.github/workflows/deploy.yml`) pushes images to `gcr.io`. Local tests should not attempt to push or pull from GCR without credentials.

## Edge Cases & Technical Debt

Not determined from the repository yet.

---
_Synced from Forge Wiki: `known-issues` v2, last updated by system. Edit it in Forge; changes made here are overwritten._
