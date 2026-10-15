<!-- forge-wiki -->
## Core API Routes

The Express API (`src/api/`) exposes the following endpoints (from `README.md`):

| Method | Path | Request Body | Response |
|--------|------|--------------|----------|
| `GET` | `/health` | — | Health check status |
| `GET` | `/tasks` | — | JSON array of all tasks |
| `POST` | `/tasks` | `{ "title": "..." }` | Created task object |
| `PATCH` | `/tasks/:id` | `{ "completed": true }` or `{ "title": "..." }` | Updated task object |

**Notes**:
- The API runs on port 3001 internally (`PORT=3001` in `docker-compose.yml`) and is **not exposed** to the host; access is via the web tier (`API_URL=http://api:3001`).
- `agents.md` notes that `PATCH /tasks/:id` may incorrectly return 200 for non-existent IDs instead of 404, indicating incomplete error handling.
- `agents.md` suggests adding input validation (e.g., title length limits, 422 status) as a future enhancement.

**Planned but not yet implemented** (from `agents.md`):
- `DELETE /tasks/:id` — delete a task.

## Database Tables & Unique Constraints

The database schema is managed by node-pg-migrate migrations in `src/db/migrations/`. Based on the `README.md` description of the task manager application:

**`tasks` table** (inferred):
- `id` — primary key (likely serial or UUID)
- `title` — text, task description
- `completed` — boolean, task completion status
- Timestamps (e.g., `created_at`, `updated_at`) may be present but are not documented.

**Planned columns** (from `agents.md` examples):
- `due_date` — date, optional due date for tasks
- `priority` — integer, default 0

No unique constraints or indexes are documented in the provided files. The actual schema is defined in migration files under `src/db/migrations/`, which are not included in the provided file contents.

**Connection details** (from `docker-compose.yml`):
- Database: `app`
- User: `app`
- Password: `app` (local development only)
- Connection string: `postgres://app:app@postgres:5432/app`

---
_Synced from Forge Wiki: `api-contracts` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
