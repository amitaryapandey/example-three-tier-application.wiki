<!-- forge-wiki -->
## Tech Stack & Framework Choices

- **Frontend**: Next.js 16 with React 19 and Tailwind CSS 4 (`src/web/package.json`). Next.js was chosen for its App Router, server-side rendering, and built-in API route capabilities.
- **API**: Express 5 on Node.js 22 (`src/api/package.json`, `src/api/Dockerfile`). Express provides a minimal, flexible REST API layer.
- **Database**: PostgreSQL 17 (`docker-compose.yml`, README). Postgres offers robust relational features and is well-supported on GCP Cloud SQL.
- **Migrations**: node-pg-migrate 8.x (`src/db/package.json`) for version-controlled schema changes.
- **Infrastructure**: Terraform for GCP provisioning (Cloud Run, Cloud SQL, VPC, Secret Manager) in `src/infrastructure/`.
- **Runtime**: Node.js 22 across all services (`Dockerfile` files use `node:22-alpine`).
- **TypeScript**: Enabled in the web tier with `strict: true` (`src/web/tsconfig.json`); API and migrations use CommonJS JavaScript.

## System Component Map & Data Flows

```mermaid
flowchart LR
  Browser -->|:3000| Web[Next.js Web]
  Web -->|:3001| API[Express API]
  API --> DB[(PostgreSQL)]
  Migrate[node-pg-migrate] -.->|schema| DB
```

- **Browser → Web (Next.js)**: User requests hit the Next.js frontend on port 3000 (`docker-compose.yml`).
- **Web → API (Express)**: Next.js server-side code calls the Express API at `http://api:3001` (via `API_URL` env var).
- **API → PostgreSQL**: Express queries the database using `pg` connection pool (`src/api/db.js`) via `DATABASE_URL`.
- **Migrate → PostgreSQL**: On startup, the `migrate` service runs `node-pg-migrate up` to apply schema changes (`src/db/Dockerfile`).

Docker Compose orchestrates startup order: `postgres` (with healthcheck) → `migrate` (runs once) → `api` → `web`.

## Module Responsibilities

- **`src/web/`**: Next.js frontend. Contains `app/` (App Router pages/components), `public/` (static assets), and multi-stage Dockerfile for production builds. Implements both the task manager interface (`app/page.tsx`) and student dashboard pages (`app/students/page.tsx`, `app/students/[id]/page.tsx`). Server actions in `app/actions.ts` handle data fetching and mutations for both domains.
- **`src/api/`**: Express REST API. `index.js` defines routes for tasks and student management endpoints, `db.js` exports the Postgres connection pool. Provides RESTful endpoints for students, courses, assignments, submissions, and comprehensive dashboard data aggregation.
- **`src/db/`**: Database schema and migrations. `migrations/` holds node-pg-migrate files including the student management schema (`1718500002000_create-students.js`); the Dockerfile runs migrations in a container.
- **`src/infrastructure/`**: Terraform configuration for GCP deployment (Cloud Run, Cloud SQL, networking, IAM).
- **`.github/workflows/`**: CI/CD pipeline (`deploy.yml`) that builds images, runs Terraform, and applies migrations on push to `main`.

## Domain Model

The application supports two primary domains:

### Task Management (Original)
- Simple to-do list with task creation, completion toggling, and persistence.
- Single `tasks` table with title, completion status, and timestamps.

### Student Management System (Added)
- **Students**: Core entity with academic profile (name, student ID, major, year, GPA).
- **Courses**: Academic courses with code, name, credits, instructor, and semester.
- **Enrollments**: Many-to-many relationship between students and courses, tracking enrollment status and grades.
- **Assignments**: Course-specific assignments with due dates and point values.
- **Submissions**: Student assignment submissions with grading status and earned points.

The student management schema is defined in `src/db/migrations/1718500002000_create-students.js` with foreign key relationships and cascade deletes. The API layer (`src/api/index.js`) provides six new endpoints including a comprehensive dashboard endpoint (`GET /students/:id/dashboard`) that aggregates student data, course enrollments, assignments, submissions, and calculated statistics. The web layer implements a multi-page student dashboard with statistics cards, assignment tracking, and course overview (`src/web/app/students/[id]/page.tsx`).

---
_Synced from Forge Wiki: `architecture-decisions` v2, last updated by agent (PR #6). Edit it in Forge; changes made here are overwritten._
