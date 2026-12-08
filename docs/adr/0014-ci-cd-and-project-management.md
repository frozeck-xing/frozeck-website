# ADR-0014: CI/CD, releases and project management on GitHub

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

GitHub Actions will test, release and deploy the project, and GitHub Projects will track the backlog.

Two forces shape the setup:

- In a monorepo, naive pipelines rebuild everything on every push.
- In a public repo, the workflows and the dependencies are part of what an attacker can target.

## Decision

### Workflows (`.github/workflows/`)

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | Each PR, and pushes to `main` | Install with pnpm (cached). Run the metadata check on binary files (ADR-0005) and the translation parity and staleness checks (ADR-0015). Then run `turbo run lint typecheck test build` for the affected packages. Then run Playwright end-to-end tests with axe accessibility checks, and Lighthouse CI budgets for the shell |
| `preview.yml` | Each PR | Deploy a web preview to Cloudflare and post its URL as a PR comment. Optionally create a Neon database branch for an API preview |
| `deploy-web.yml` | Pushes to `main` that touch web, play or content paths | Build all the static apps, assemble the output tree and deploy it |
| `deploy-api.yml` | Pushes to `main` that touch api or schemas paths | Build the image and push it to GHCR, tagged with the commit SHA. Then run migrations, deploy, and smoke-test `/healthz` |
| `release.yml` | Pushes to `main` | Run release-please: it reads Conventional Commits and produces a changelog and version tags per app. Attach the resume PDF and DOCX to the release |
| `mobile.yml` | Manual run, or a tag | Run an EAS Build for the chosen profile |
| `scheduled.yml` | Cron | Trigger the data-retention job and check for broken links |

### Security and hygiene

- **Ruleset on `main`:**
  - Pull requests required.
  - Required status checks.
  - Squash merges.
  - No force pushes.
- **Dependency and code scanning** (all free for public repos):
  - Dependabot security and version updates, grouped.
  - CodeQL code scanning.
  - Secret scanning with push protection.
- **Workflow permissions:**
  - Third-party actions are pinned to full commit SHAs.
  - Workflows default to `permissions: contents: read`; individual jobs get more only where they need it.
- **Secrets:**
  - GitHub Environments (`preview`, `production`) hold scoped secrets.
  - Deploys to cloud providers use OIDC instead of long-lived keys.
  - Only `.env.example` is committed, never a real `.env` file.

### Conventions

- Conventional Commits, enforced with commitlint.
- Pre-commit hooks (lefthook, or husky + lint-staged) for formatting, linting and the **metadata check**.
  - The metadata check scans staged images, PDFs, Office documents and videos with exiftool.
  - It blocks the commit if it finds GPS or personal metadata (ADR-0005).
  - In a public repo this hook is the real gate, because CI only runs after the file has been pushed.
- A PR template with a checklist:
  - tests;
  - accessibility;
  - privacy (no personal data; GPS and other metadata stripped from every file);
  - translations updated, or marked for review;
  - whether an ADR is needed.
- A `CODEOWNERS` file, ready for future collaborators.

### GitHub Projects

- **Project:** one project with three views:
  - Board, by Status;
  - Roadmap, by Phase;
  - Table.
- **Custom fields:**
  - Area: `web`, `api`, `mobile`, `play`, `content`, `i18n`, `infra`, `ai`.
  - Phase: 0–5.
  - Priority.
  - Size.
- **Built-in workflows:**
  - Automatically add issues and PRs from this repo.
  - Set Done when an issue is closed or a PR is merged.
- **Issue forms:** feature, bug, ADR proposal, content entry (timeline or project).
- **Milestones:** mirror the phases in [`docs/architecture/overview.md`](../architecture/overview.md).

## Options Considered

| Dimension | GitHub Actions + release-please (chosen) | GitHub Actions + Changesets | External CI (CircleCI, GitLab CI…) |
|---|---|---|---|
| Fit for deployable apps (not published libraries) | Good: versions come from commits | Better suited to packages published on npm | No better fit |
| Extra accounts | None | None | Yes |
| Integration with Projects and PRs | Native | Native | Partial |

## Trade-off Analysis

Everything stays inside GitHub, which is where reviewers will look anyway. release-please suits deployable apps whose versions come from commit history. Changesets only matters if you start publishing packages to npm.

## Consequences

- **Easier:**
  - Fast pipelines that only build what changed.
  - Quality gates reviewers can see, through status badges.
  - Automatic changelogs.
- **Harder:** keeping Conventional Commits disciplined, and maintaining a handful of workflows.
- **Revisit:** if build minutes or cache limits become a problem (consider Turborepo remote caching), or if hosting changes.

## Action Items

1. [ ] Write `ci.yml` first (Phase 0), then `deploy-web.yml` (Phase 1), then the API workflows (Phase 2).
2. [ ] Enable the ruleset, Dependabot, CodeQL, and secret scanning with push protection.
3. [ ] Create the GitHub Project with its fields, views and issue forms, and seed the Phase 0 and Phase 1 issues.
4. [ ] Add status badges to the README.
