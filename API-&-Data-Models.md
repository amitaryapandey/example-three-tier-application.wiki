<!-- forge-wiki -->
## Core API Routes

The Express API (`src/api/index.js`) exposes the following endpoints:

- **`GET /health`** — health check  
  Response: status 200

- **`GET /tasks`** — list all tasks  
  Response: JSON array of task objects

- **`POST /tasks`** — create a new task  
  Request body: `{ "title": "..." }`  
  Response: created task object

- **`PATCH /tasks/:id`** — update a task  
  Request body: `{ "completed": true }` or `{ "title": "..." }`  
  Response: updated task object

The API runs on port 3001 and is internal-only; it is not exposed outside the Docker network. All external traffic flows through the web tier (`src/web/`) on port 3000.

## Database Tables & Unique Constraints

The database schema is managed by node-pg-migrate migrations in `src/db/migrations/`. Based on the README description, the application is a simple task manager (to-do list).

Expected schema (not fully visible in provided files):

- **`tasks`** table with at least:
  - `id` — primary key
  - `title` — task description (string)
  - `completed` — boolean flag

The exact column types, constraints, and indexes are defined in the migration files in `src/db/migrations/`, which are not included in the provided file excerpts.

The PostgreSQL connection pool is configured in `src/api/db.js` and connects via the `DATABASE_URL` environment variable.

---
_Synced from Forge Wiki: `api-contracts` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
