<!-- forge-wiki -->
## Sandbox Environment Quirks

Forge Code-mode sandboxes run as non-root uid 1000:1000 (the `node` user in Node images), with a 2 GB memory ceiling, 2 CPUs, and commands killed after 300 seconds.

- **Docker Compose startup**: `docker compose up --build` can exceed 300 seconds if pulling images or building from scratch. Run `docker compose pull` first, or build images separately.
- **Next.js build**: The multi-stage `src/web/Dockerfile` runs `npm run build`, which can be slow. The builder stage may hit memory limits on large dependency trees.
- **Migration container**: The `migrate` service is configured with `restart: on-failure` in `docker-compose.yml`, which can cause repeated restarts if migrations fail or the database is slow to become healthy.
- **File permissions**: All Dockerfiles use `node:22-alpine`, which defaults to uid 1000. No permission issues expected in the sandbox.

## External Dependencies to Mock in Tests

- **PostgreSQL**: The API and migrations require a live Postgres instance (via `DATABASE_URL`). Tests must either use a test database or mock the `pg` Pool.
- **Express API**: The Next.js web tier calls the API at `API_URL`. Integration tests for the frontend must mock or stub API responses, or run a real API instance.
- **GCP services**: Terraform provisions Cloud Run, Cloud SQL, and Secret Manager. Tests should not provision real GCP resources; use Terraform's `-target` flag or mock providers.
- **Container registries**: The CI/CD workflow pushes to `gcr.io` (`.github/workflows/deploy.yml`). Local tests should not push images.

## Edge Cases & Technical Debt

- **No DELETE endpoint**: The API supports GET, POST, and PATCH for tasks, but no DELETE route exists (`src/api/index.js`).
- **No authentication**: The `users` table exists (`src/db/migrations/1718500000000_initial-schema.js`) but is unused. No auth middleware or session management is implemented.
- **No test suite**: All `package.json` files have `"test": "echo \"Error: no test specified\" && exit 1"`. No unit or integration tests are present.
- **No input sanitization**: Task titles are trimmed but not sanitized for XSS or SQL injection (parameterized queries prevent SQL injection, but no HTML escaping is done).
- **Unhandled async errors**: The API has no global error handler; uncaught promise rejections will crash the server.
- **No rate limiting or CORS**: The API has no CORS middleware or rate limiting.

---
_Synced from Forge Wiki: `known-issues` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
