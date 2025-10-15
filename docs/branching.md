# Branching and Merge Policy

- Protected branches: `main` (production) and `development`.
- No direct pushes to `main`. All changes via Pull Requests.
- PRs to `main` and `development` require at least 1 code review approval.
- CI checks must pass before merge.
- Feature workflow:
  - Create branches from `development`: `feature/<short-name>` or `bugfix/<short-name>`.
  - Open PR into `development`.
  - After testing/stabilization, create PR from `development` into `main` for release.
- Merge strategy: prefer squash merge for clean history.
