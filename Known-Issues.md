<!-- forge-wiki -->
## Sandbox Environment Quirks

Forge Code-mode sandboxes run as non-root uid 1000:1000 (the `node` user in Node.js images), with a 2 GB memory ceiling, 2 CPUs, and commands killed after 300 seconds.

- **Docker Compose startup**: `docker compose up --build` may exceed 300 seconds if images are not cached and all four services (postgres, migrate, api, web) build from scratch. Run `docker compose build` separately first, or build one service at a time.
- **Migration service**: The `migrate` service in `docker-compose.yml` is configured with `restart: on-failure`, which can cause repeated restarts if migrations fail. In a sandbox, this may consume the 300-second budget. Check logs with `docker compose logs migrate` to diagnose.
- **PostgreSQL healthcheck**: The `postgres` service waits for `pg_isready` to succeed (5-second interval, 5 retries). This adds ~25 seconds to startup before migrations can run.

## External Dependencies to Mock in Tests

Not determined from the repository yet.

No test files or test configuration are present in the provided file list. The application depends on:

- **PostgreSQL 17**: Tests that interact with `src/api/` will require either a real PostgreSQL instance or a mock of the connection pool in `src/api/db.js`.
- **GCP services**: Terraform in `src/infrastructure/` provisions Cloud Run, Cloud SQL, Secret Manager, and VPC resources. Integration tests for deployment would need to mock or stub the GCP APIs.
- **Docker Compose**: Local development relies on Docker; tests running in CI without Docker would need alternative database setup.

## Edge Cases & Technical Debt

- **API error handling**: `agents.md` notes that the `PATCH /tasks/:id` endpoint may return 200 even when the task ID doesn't exist, instead of 404. This suggests incomplete error handling in `src/api/index.js`.
- **N+1 query risk**: `agents.md` prompts reviewers to check for N+1 queries in the API, implying this is a known concern.
- **No input validation**: `agents.md` suggests adding validation (e.g., title length limits, 422 status) as a future task, indicating it's not yet implemented.
- **Migrations are append-only**: `agents.md` states that existing migration files should never be edited; always create a new migration. This is a convention, not enforced by tooling.

---
_Synced from Forge Wiki: `known-issues` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
