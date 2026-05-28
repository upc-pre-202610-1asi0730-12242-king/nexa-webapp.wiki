# Development Workflow

## Standard Flow

1. Pull the latest changes from the integration branch (`develop`).
2. Create a new branch using the naming convention.
3. Implement the change locally.
4. Test the change manually (verify visual stability and mock API compatibility).
5. Commit using the agreed Conventional Commits style.
6. Push the branch to the remote repository.
7. Open a pull request against `develop`.
8. Request peer review.
9. Merge only after validation and approvals.

## Recommended Working Branches

| Branch | Purpose |
|---|---|
| `main` | Stable production release version |
| `develop` | Integration branch (all feature pull requests merge here first) |
| `feature/*` | New functionality implementation (e.g. `feature/inventory-dashboard`) |
| `fix/*` | Bug fixes (e.g. `fix/login-validation`) |
| `docs/*` | Documentation changes (e.g. `docs/wiki-sidebar`) |
| `refactor/*` | Code improvements without behavior changes (e.g. `refactor/api-services`) |

## Quality Rule

Do not commit broken builds, temporary files, credentials, or unfinished changes directly to stable branches (`main` or `develop`). All integrations must undergo peer review.
