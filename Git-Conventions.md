<!-- forge-wiki -->
## Branch Naming

The repository uses `main` as the primary branch (`.github/workflows/deploy.yml` triggers on `push` to `main`).

**Forge Code-mode sessions** push to their own branches following the pattern `forge-ai/<session>-<sandbox>` and **never push directly to `main`**. Developers should create feature branches (e.g., `feature/add-delete-endpoint`, `fix/task-404`) and open pull requests to merge into `main`.

The CI/CD workflow (`.github/workflows/deploy.yml`) also supports manual dispatch with environment selection (`dev`, `staging`, `prod`).

## Commit Message Format

Not determined from the repository yet.

No commit message linter configuration (e.g., `commitlint.config.js`) or Conventional Commits enforcement is present in the provided files. The `agents.md` file does not specify a commit message format.

If Conventional Commits are adopted, messages would follow:

```
feat: add DELETE /tasks/:id endpoint
fix: return 404 when task not found in PATCH
refactor: extract database pool to db.js
chore: update Terraform to use Cloud Run v2
```

## Merge Expectations

Not determined from the repository yet.

No branch protection rules, required status checks, or merge strategy configuration are visible in the provided files. The `.github/workflows/deploy.yml` workflow runs on every push to `main`, suggesting that merges to `main` trigger automatic deployment.

Typical expectations for a three-tier application:

- **Required checks**: All tests pass, linting passes, Docker images build successfully.
- **Code review**: At least one approval before merging.
- **Merge strategy**: Squash commits to keep `main` history clean, or use rebase for linear history.

The `agents.md` file emphasizes that migrations are append-only and should never be edited after merging, which implies that migration files on `main` are immutable.

---
_Synced from Forge Wiki: `git-conventions` v1, last updated by system. Edit it in Forge; changes made here are overwritten._
