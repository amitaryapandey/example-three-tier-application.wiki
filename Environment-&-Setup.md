<!-- forge-wiki -->
## Required .env Keys

The application reads the following environment variables:

- **`DATABASE_URL`**: PostgreSQL connection string. Example: `postgres://app:app@postgres:5432/app` (used by `src/api/db.js` and `src/db/Dockerfile`).
- **`PORT`**: Port for the API (default `3001`) and web (default `3000`). Set in `docker-compose.yml`.
- **`API_URL`**: Internal URL for the Next.js server to call the Express API. Example: `http://api:3001` (`docker-compose.yml`).
- **`POSTGRES_DB`**: Database name for the Postgres container (default `app`).
- **`POSTGRES_USER`**: Database user (default `app`).
- **`POSTGRES_PASSWORD`**: Database password (default `app`).
- **`NODE_ENV`**: Set to `production` in the web Dockerfile runner stage (`src/web/Dockerfile`).

No `.env.example` file exists in the repository; the above values are taken from `docker-compose.yml`.

## Local Infrastructure Prerequisites

- **Docker Desktop** (or Docker Engine + Compose plugin): Required to run `docker compose up`.
- **Node.js 22**: If running services outside Docker, install Node.js 22 to match the runtime in `node:22-alpine` images.
- **PostgreSQL 17**: The `postgres:17-alpine` image is used (`docker-compose.yml`). The database listens on port 5432 inside the Docker network (not exposed to the host by default).
- **Ports**: 3000 (web, exposed to host), 3001 (API, internal only), 5432 (Postgres, internal only).

## Database Initialization & Migrations

1. **Start Postgres**: `docker compose up postgres -d` (or let `docker compose up` start it automatically).
2. **Wait for health check**: The `postgres` service has a healthcheck that runs `pg_isready` every 5 seconds.
3. **Run migrations**: `docker compose up migrate` or manually:
   ```bash
   cd src/db
   DATABASE_URL=postgres://app:app@localhost:5432/app npm run migrate
   ```
4. **Rollback**: To undo the last migration:
   ```bash
   cd src/db
   DATABASE_URL=postgres://app:app@localhost:5432/app npm run migrate:down
   ```

When running `docker compose up`, the `migrate` service runs automatically after Postgres is healthy and exits on success (`depends_on` with `service_completed_successfully`).

## Database Schema

The application uses the following database tables:

### Core Tables
- **`tasks`**: Original to-do list items (created by initial migration)

### Student Management Tables
The migration `src/db/migrations/1718500002000_create-students.js` creates five additional tables:

- **`students`**: Student records with name, email, student_id (unique), major, year, and GPA
- **`courses`**: Course catalog with code (unique), name, credits, instructor, and semester
- **`enrollments`**: Many-to-many relationship between students and courses, with grade, status (enrolled/completed/dropped), and enrolled_at timestamp. Unique constraint on (student_id, course_id) with cascade deletes
- **`assignments`**: Course assignments with title, description, due_date, and max_points. Foreign key to courses with cascade delete
- **`submissions`**: Student assignment submissions with points_earned, submitted_at, and status (submitted/graded/late). Foreign key to both assignments and students. Unique constraint on (student_id, assignment_id) with cascade deletes

The migration includes sample data: 3 students, 4 courses, 6 enrollments, 4 assignments, and 5 submissions.

---
_Synced from Forge Wiki: `environment-setup` v2, last updated by agent (PR #6). Edit it in Forge; changes made here are overwritten._
