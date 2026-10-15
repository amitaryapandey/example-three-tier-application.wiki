<!-- forge-wiki -->
## Tech Stack & Framework Choices

- **Frontend**: Next.js 16 with React 19 and Tailwind CSS (`src/web/`). Next.js was chosen for its App Router, server-side rendering capabilities, and tight integration with React 19.
- **API**: Express 5 running on Node.js 22 (`src/api/`). Express provides a minimal, flexible REST API layer.
- **Database**: PostgreSQL 17, managed by Docker locally and Cloud SQL in production. PostgreSQL offers robust relational data guarantees for the task manager domain.
- **Migrations**: node-pg-migrate (`src/db/migrations/`) for version-controlled schema evolution.
- **Infrastructure**: Terraform provisions GCP resources (Cloud Run for API and web, Cloud SQL for PostgreSQL, VPC networking, Secret Manager) in `src/infrastructure/`.
- **Container orchestration**: Docker Compose for local development; Cloud Run for production deployment.

The stack prioritizes modern LTS versions (Node 22, PostgreSQL 17) and a clear separation of concerns across the three tiers.

## System Component Map & Data Flows

```
Browser → Web (Next.js :3000) → API (Express :3001) → PostgreSQL
```

1. **Browser** sends HTTP requests to the Next.js frontend on port 3000.
2. **Web tier** (`src/web/`) renders UI and proxies data requests to the API via `API_URL=http://api:3001` (internal Docker network).
3. **API tier** (`src/api/`) exposes REST endpoints (`/health`, `/tasks`, `/tasks/:id`) and queries PostgreSQL using a connection pool (`src/api/db.js`).
4. **Database tier** is PostgreSQL 17, initialized by the `migrate` service which runs `node-pg-migrate up` on startup (`docker-compose.yml`).

The API is **not exposed** to the host; all external traffic flows through the web tier. In production, Cloud Run services communicate over private VPC, and the database uses a private IP.

## Module Responsibilities

- **`src/api/`**: Express REST API. `index.js` defines route handlers; `db.js` manages the PostgreSQL connection pool. Dockerfile builds the API container.
- **`src/db/`**: Database migrations only. `migrations/` holds node-pg-migrate files. The Dockerfile runs `npx node-pg-migrate up` and exits.
- **`src/web/`**: Next.js frontend. `app/` contains App Router pages and components; `public/` holds static assets. Dockerfile builds the web container.
- **`src/infrastructure/`**: Terraform configuration for GCP deployment (`main.tf`, `variables.tf`, `outputs.tf`). No application logic.
- **`.github/workflows/`**: CI/CD pipeline (`deploy.yml`) that builds images, applies Terraform, and runs migrations on push to `main`.

---
_Synced from Forge Wiki: `architecture-decisions` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
