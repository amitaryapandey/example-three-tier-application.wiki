<!-- forge-wiki -->
## Verification Commands Before Pushing

Not determined from the repository yet.

No `package.json`, test scripts, or CI test jobs are present in the provided files. The `.github/workflows/deploy.yml` workflow builds and deploys on push to `main` but does not include a test step.

Once tests are added, typical commands would be:

```bash
npm test          # Run all tests
npm run lint      # Lint code
npm run build     # Build for production
```

Run these in the relevant service directory (`src/api/`, `src/web/`, or `src/db/`).

## Unit vs. Integration Tests

Not determined from the repository yet.

No test files or test directories are present in the provided file list. When tests are added:

- **Unit tests** would likely live alongside source files (e.g., `src/api/__tests__/` or `src/api/*.test.js`) and mock the database connection pool (`src/api/db.js`).
- **Integration tests** would require a real PostgreSQL instance (either via Docker Compose or a test database) to verify end-to-end flows from API routes to the database.
- **Frontend tests** for `src/web/` would use a Next.js testing setup (e.g., Jest + React Testing Library) and mock the API calls to `API_URL`.

To run integration tests separately, you would typically:

```bash
# Start test database
docker compose -f docker-compose.test.yml up -d postgres
# Run integration tests
DATABASE_URL=postgres://app:app@localhost:5432/app npm run test:integration
```

## Long-Running Test Alerts

Not determined from the repository yet.

No test suites are present. However, based on the sandbox constraints:

- **`docker compose up --build`** can exceed 300 seconds if all images build from scratch. In a sandbox, build images separately first: `docker compose build postgres migrate api web`.
- **End-to-end tests** that start the full stack (postgres + migrate + api + web) may approach the timeout. Run services individually or use a pre-built test database snapshot.
- **Migration tests** that apply many migrations sequentially could be slow. Test migrations in isolation or against a database with migrations already applied.

---
_Synced from Forge Wiki: `testing-guide` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
