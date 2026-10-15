<!-- forge-wiki -->
## Typing & Schema Validation

Not determined from the repository yet.

## Directory & File Naming Conventions

The repository follows a three-tier architecture with clear separation:

- **`src/api/`** — Express REST API layer
  - `index.js` — route handlers and server entry point
  - `db.js` — PostgreSQL connection pool
  - `Dockerfile` — containerization config
- **`src/web/`** — Next.js frontend layer
  - `app/` — Next.js App Router pages and components
  - `public/` — static assets
  - `Dockerfile` — containerization config
- **`src/db/`** — database schema and migrations
  - `migrations/` — node-pg-migrate migration files (append-only)
  - `Dockerfile` — migration runner container
- **`src/infrastructure/`** — Terraform IaC for GCP deployment
  - `main.tf`, `variables.tf`, `outputs.tf`

Migrations are append-only; never edit an existing migration file, only create new ones.

## Formatting, Linting & Error Handling

No formatter or linter configuration files (`.eslintrc`, `.prettierrc`, etc.) are present in the repository yet.

The API is internal-only and not exposed outside the Docker network; all external traffic flows through the web tier. Environment variables serve as the configuration boundary—connection strings, ports, and URLs are passed via env vars with no hardcoded values. The stack uses Node.js 22 and PostgreSQL 17; match these versions in any new Dockerfiles or dependencies.

---
_Synced from Forge Wiki: `coding-standards` v2, last updated by system. Edit it in Forge; changes made here are overwritten._
