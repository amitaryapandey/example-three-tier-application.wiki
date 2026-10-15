<!-- forge-wiki -->
## Verification Commands Before Pushing

Not determined from the repository yet. No `package.json` scripts for `test`, `lint`, `type-check`, or `build` are visible in the provided files.

To verify the stack runs correctly:

```bash
docker compose up --build
# Open http://localhost:3000 and confirm the UI loads
```

To rebuild after code changes:

```bash
docker compose up --build
```

To stop and clean up:

```bash
docker compose down      # keeps postgres_data volume
docker compose down -v   # deletes all data
```

## Unit vs. Integration Tests

Not determined from the repository yet. No test directories or test runner configuration files are present in the provided file listing.

The API (`src/api/`) connects to a real PostgreSQL database via `DATABASE_URL`. Integration tests would require either a test database instance or mocking the connection pool in `src/api/db.js`.

## Long-Running Test Alerts

- **`docker compose up --build`** — first run pulls images and builds three services (postgres, migrate, api, web). This can exceed 300 seconds in a Forge sandbox. Run `docker compose pull` separately first, or build services individually.
- **Terraform apply** — provisioning Cloud SQL and Cloud Run in `src/infrastructure/` can take several minutes. Run `terraform plan` first to validate, then `terraform apply` in a separate session if the sandbox times out.
- **Database migrations** — the `migrate` service depends on `postgres` being healthy and is configured with `restart: on-failure`. If migrations fail, the service will restart indefinitely.

---
_Synced from Forge Wiki: `testing-guide` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
