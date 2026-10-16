<!-- forge-wiki -->
## Branch Naming

Not determined from the repository yet.

The repository has a `main` branch (`.github/workflows/deploy.yml` triggers on `push` to `main`). No branch naming convention is documented in the repository.

Forge Code-mode sessions push to their own `forge-ai/<session>-<sandbox>` branches and never directly to the base branch (`main`).

## Commit Message Format

Not determined from the repository yet.

No commit message convention (e.g., Conventional Commits with `feat:`, `fix:`, `refactor:`) is enforced by tooling. No `commitlint` or similar configuration exists in the repository.

## Merge Expectations

The CI/CD workflow in `.github/workflows/deploy.yml` runs on every push to `main`, suggesting that commits are merged (or pushed directly) to `main` and then deployed automatically.

- **Required checks**: Not specified in the repository. No branch protection rules or required status checks are visible in the workflow file.
- **Reviews**: Not specified.
- **Merge strategy**: Not specified. GitHub's default merge commit, squash, or rebase strategies may be used.

The workflow also supports manual dispatch (`workflow_dispatch`) with an `environment` input (`dev`, `staging`, `prod`), allowing deployments to different environments on demand.

---
_Synced from Forge Wiki: `git-conventions` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
