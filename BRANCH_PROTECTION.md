# Branch Protection Rules

To maintain the integrity of the project, please enforce the following via your Git Hosting Provider (e.g., GitHub, GitLab):

### `main` Branch
- **Require a pull request before merging.**
- **Require approvals:** At least 1 reviewer must approve the PR.
- **Require status checks:** CI/CD pipeline (Lint, Build, Test) must pass successfully before merging.
- **Do not allow bypassing the above settings.**

### `develop` Branch
- **Require a pull request before merging.**
- **Require conversation resolution before merge.**

*Do not commit directly to `main` or `develop`. All work must be conducted in `feature/*` or `bugfix/*` branches.*
