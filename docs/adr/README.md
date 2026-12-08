# Architecture Decision Records

This folder records the significant architectural decisions for this project. Each record follows a lightweight format: Context, Decision, Options Considered, Trade-off Analysis, Consequences, and Action Items.

- An ADR starts as **Proposed** and becomes **Accepted** once the owner signs off.
- An Accepted ADR is never rewritten. To change a decision, write a new ADR that **supersedes** the old one, and mark the old one as Superseded.
- Number ADRs sequentially (`NNNN-kebab-title.md`) and list each one below.

See [`../architecture/overview.md`](../architecture/overview.md) for the big picture, the verdict on the original proposal and the roadmap.

| # | Title | Status |
|---|---|---|
| [0001](0001-monorepo-pnpm-turborepo.md) | Monorepo with pnpm workspaces and Turborepo | Accepted |
| [0002](0002-astro-static-first-web-shell.md) | Astro as a static-first web shell with React islands | Accepted |
| [0003](0003-route-based-micro-frontends.md) | Route-based micro-frontends for portfolio apps; feature modules for the shell | Accepted |
| [0004](0004-styling-theming-design-system.md) | Styling, theming and design system | Accepted |
| [0005](0005-content-as-code-resume-pipeline.md) | Content as code: one source of truth for resume, timeline and projects | Accepted |
| [0006](0006-client-state-and-data-fetching.md) | Client state and data fetching | Accepted |
| [0007](0007-hosting-and-deployment-topology.md) | Hosting and deployment topology | Accepted |
| [0008](0008-api-express-rest-openapi.md) | API: Express 5 + TypeScript, REST with an OpenAPI contract | Accepted |
| [0009](0009-database-postgresql.md) | Database: managed PostgreSQL with Drizzle ORM | Accepted |
| [0010](0010-contact-form-data-handling.md) | Contact form: data handling and security | Accepted |
| [0011](0011-auth-and-app-user-data.md) | Authentication and user data for portfolio apps and games | Accepted |
| [0012](0012-mobile-app-expo.md) | Cat-care mobile app with Expo (React Native) | Accepted |
| [0013](0013-ai-assistant-rag.md) | AI assistant: retrieval-augmented, built last | Accepted (approach); deferred to Phase 5 |
| [0014](0014-ci-cd-and-project-management.md) | CI/CD, releases and project management on GitHub | Accepted |
| [0015](0015-internationalization.md) | Internationalization: English, Spanish, German and Mandarin Chinese | Accepted |

## Template

```markdown
# ADR-NNNN: Title

**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-NNNN
**Date:** YYYY-MM-DD
**Deciders:** Frank Perez (owner)

## Context
## Decision
## Options Considered
## Trade-off Analysis
## Consequences
## Action Items
```
