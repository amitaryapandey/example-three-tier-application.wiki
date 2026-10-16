<!-- forge-wiki -->
## Typing & Schema Validation

- **TypeScript strict mode**: The web tier uses `"strict": true` in `src/web/tsconfig.json`, enforcing null checks, strict function types, and no implicit `any`.
- **Target**: ES2017 with DOM and ESNext libs (`src/web/tsconfig.json`).
- **Type definitions**: Server actions in `src/web/app/actions.ts` define TypeScript types for domain entities including `Task`, `Student`, `Course`, `Assignment`, and `DashboardData` to ensure type safety across the web tier. These types model the database schema and API responses, with `Student` covering user profiles (name, email, student_id, major, year, gpa), `Course` representing academic courses with optional enrollment fields (grade, status, enrolled_at), `Assignment` tracking coursework with submission metadata (points_earned, submitted_at, submission_status), and `DashboardData` aggregating comprehensive student information with nested statistics and upcoming assignments.
- **API and migrations**: Written in CommonJS JavaScript (`"type": "commonjs"` in `src/api/package.json` and `src/db/package.json`); no static typing or schema validation library is present.
- **Request validation**: The API performs manual checks (e.g., `if (!title || typeof title !== 'string')` in `src/api/index.js`) rather than using a validation library like Zod or Joi.

## Directory & File Naming Conventions

- **Top-level structure**: `src/<tier>/` where tier is `web`, `api`, `db`, or `infrastructure`.
- **Next.js App Router**: Pages and components live in `src/web/app/` following Next.js 13+ conventions (file-based routing). Dynamic routes use bracket notation (e.g., `src/web/app/students/[id]/page.tsx`).
- **Migration files**: Named with Unix timestamp prefix, e.g., `1718500001000_create-tasks.js` and `1718500002000_create-students.js` (`src/db/migrations/`).
- **Dockerfiles**: Each tier has a `Dockerfile` at its root (`src/api/Dockerfile`, `src/web/Dockerfile`, `src/db/Dockerfile`).
- **Identifiers**: JavaScript uses camelCase for variables and functions; database columns use snake_case (`created_at`, `completed`, `student_id`, `course_id` in migration files).

## Formatting, Linting & Error Handling

- **Linter**: ESLint 9 with Next.js config (`eslint-config-next`) for the web tier (`src/web/eslint.config.mjs`). Ignores `.next/`, `out/`, `build/`, and `next-env.d.ts`.
- **Formatter**: No Prettier or other formatter config found in the repository.
- **Error handling**: The API uses try-catch blocks for complex operations (e.g., `GET /students/:id/dashboard` in `src/api/index.js`) and returns JSON error objects with appropriate HTTP status codes (400, 404, 500). No centralized error middleware is present.
- **Logging**: Simple `console.log` and `console.error` statements (e.g., `console.error('Error fetching dashboard:', error)` in `src/api/index.js`); no structured logging library.

---
_Synced from Forge Wiki: `coding-standards` v3, last updated by agent (PR #6). Edit it in Forge; changes made here are overwritten._
