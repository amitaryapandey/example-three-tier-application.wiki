<!-- forge-wiki -->
## Verification Commands Before Pushing

No automated tests exist in the repository. All `package.json` files define `"test": "echo \"Error: no test specified\" && exit 1"`.

Before pushing, verify the application manually:

1. **Build and start the stack**:
   ```bash
   docker compose up --build
   ```
2. **Lint the web tier**:
   ```bash
   cd src/web
   npm run lint
   ```
3. **Type-check the web tier**:
   ```bash
   cd src/web
   npx tsc --noEmit
   ```
4. **Build the web tier**:
   ```bash
   cd src/web
   npm run build
   ```
5. **Smoke-test the API**: Open [http://localhost:3000](http://localhost:3000) and create/update a task, or use `curl`:
   ```bash
   curl http://localhost:3001/health
   curl http://localhost:3001/tasks
   ```

## Unit vs. Integration Tests

Not determined from the repository yet.

No test files (`.test.js`, `.spec.ts`, etc.) or test frameworks (Jest, Vitest, Mocha) are present in `package.json` dependencies.

To add tests:

- **Unit tests**: Would test individual functions in isolation (e.g., route handlers in `src/api/index.js`). Would not require a database; mock the `pg` Pool.
- **Integration tests**: Would test the full request/response cycle, requiring a running Postgres instance and potentially the API server. Use a separate test database or Docker Compose override.

## Long-Running Test Alerts

- **`docker compose up --build`**: Building all images from scratch (especially the Next.js web tier) can exceed 300 seconds. Pull images first (`docker compose pull`) or build incrementally.
- **Next.js build** (`npm run build` in `src/web/`): Can take 60–120 seconds depending on the size of the app and dependencies. Run separately from other commands.
- **Database migrations**: The `migrate` service typically completes in under 10 seconds, but if many migrations accumulate or the database is slow, it could approach timeout limits. Run migrations in smaller batches if needed (`node-pg-migrate up -m 1`).

---
_Synced from Forge Wiki: `testing-guide` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
