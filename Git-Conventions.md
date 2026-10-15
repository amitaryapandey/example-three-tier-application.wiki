<!-- forge-wiki -->
## Branch Naming

The repository's default branch is `main`. The GitHub Actions workflow (`.github/workflows/deploy.yml`) triggers on pushes to `main` and on manual `workflow_dispatch` events.

Forge Code-mode sessions push to their own `forge-ai/<session>-<sandbox>` branches and never directly to the base branch.

No branch naming convention (e.g., `feature/`, `fix/`) is enforced by configuration in the provided files.

## Commit Message Format

Not determined from the repository yet. No Conventional Commits configuration (e.g., `commitlint.config.js`) or commit message linter is present in the provided files.

## Merge Expectations

The GitHub Actions workflow in `.github/workflows/deploy.yml` runs on every push to `main`, executing three jobs in sequence:

1. **build** — builds and pushes Docker images for api, web, and db (migrations) to `gcr.io`
2. **infrastructure** — runs `terraform plan` and `terraform apply` in `src/infrastructure/`
3. **migrate** — runs database migrations (job definition cut off in provided excerpt)

The workflow uses Workload Identity Federation to authenticate to GCP and requires the following secrets:

- `GCP_WORKLOAD_IDENTITY_PROVIDER`
- `GCP_SERVICE_ACCOUNT`
- `GCP_PROJECT_ID`
- `TF_STATE_BUCKET`

No branch protection rules, required reviews, or status checks are visible in the provided files.

---
_Synced from Forge Wiki: `git-conventions` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
