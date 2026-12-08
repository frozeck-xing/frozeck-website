# ADR-0001: Monorepo with pnpm workspaces and Turborepo

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The project will contain:

- a web shell;
- a REST API;
- a React Native app;
- a growing set of independent web apps and games;
- shared libraries (schemas, design tokens, API client);
- CI/CD.

One person builds and maintains all of it. The open question was whether the client, the server and the pipeline should live in one repository or be split across several.

Forces:

- The web shell, the API and the mobile app share one contract: request and response shapes, and validation rules. Keeping that contract in sync is the main source of work that crosses project boundaries.
- With a single developer, the overhead of each extra repo (CI, tooling, dependency updates, issue tracking) adds up quickly.
- The repo is itself a portfolio piece, and reviewers should be able to browse everything in one place.
- A future app might need different visibility or a different license.

## Decision

Use a **single monorepo** managed with **pnpm workspaces** and **Turborepo**:

- `apps/*`: deployable units (`web`, `api`, `mobile`, `play-<slug>`).
- `packages/*`: shared libraries that are not deployed on their own (`schemas`, `api-client`, `tokens`, `ui`, `content`, `config`).
- `.github/workflows/*`: CI/CD for everything. Turborepo filters ensure only the affected apps are built, tested and deployed.

A portfolio app can move to its own repository later if it needs private source code, a different license or very large assets.

## Options Considered

### Option A: Monorepo with pnpm workspaces + Turborepo (chosen)

| Dimension | Assessment |
|---|---|
| Complexity | Low–Medium (one-time tooling setup) |
| Cost | Free; a remote cache is optional |
| Scalability | Handles dozens of packages comfortably, thanks to task caching |
| Team familiarity | Common in industry; a good resume signal |

**Pros:**

- One PR can change a schema, the API and both clients together.
- Lint, TypeScript and test configuration is shared.
- One CI setup and one project board.
- pnpm keeps each package's dependencies strictly isolated.

**Cons:**

- Tooling has to be set up front.
- CI must build only what changed, or it gets slow.
- React Native's Metro bundler needs monorepo-aware configuration (Expo handles most of it).
- Visibility is all-or-nothing: the whole repo is public or private.

### Option B: Polyrepo (separate web, api, mobile repos, plus one per app)

| Dimension | Assessment |
|---|---|
| Complexity | Low per repo, High across repos |
| Cost | Free |
| Scalability | Fine, but coordination cost grows with every repo |
| Team familiarity | Common |

**Pros:** each repo can have its own visibility and permissions; each pipeline is small and simple.

**Cons:**

- Shared types must be published as a versioned package and updated everywhere.
- A change that touches several layers becomes several PRs.
- CI and tooling are duplicated in every repo.
- Tasks are spread across repos.

### Option C: Monorepo with Nx

| Dimension | Assessment |
|---|---|
| Complexity | Medium–High |
| Cost | Free; Nx Cloud is optional |
| Scalability | Excellent (project graph, code generators, module-boundary rules) |
| Team familiarity | Common in enterprise Angular and React shops |

**Pros:** code generators, enforced module boundaries and detailed tooling for finding affected projects.

**Cons:** more concepts and configuration than this project needs today.

## Trade-off Analysis

The shared contract decides it. In a polyrepo, `schemas` and `api-client` would have to be published as versioned packages, and for a solo developer that versioning is pure overhead.

Turborepo wins over Nx because it is a thin layer on top of pnpm workspaces, which makes it easy to understand and easy to remove. Nx's extra features (generators, boundary enforcement) can be approximated with ESLint rules and aren't needed at this size.

## Consequences

- **Easier:** changes across the stack land together; tooling is shared; reviewers and the backlog have one place to look.
- **Harder:**
  - CI needs Turborepo's `--filter` / affected logic and path filters to stay fast.
  - If the repo is public, everything in it is public; ADR-0005 covers how to handle personal content.
- **Revisit:** if a portfolio app needs private source or a separate license, or if builds take more than a few minutes even with caching.

## Action Items

1. [ ] Initialize `pnpm-workspace.yaml`, the root `package.json` (pinned `packageManager` and `engines.node`) and the `turbo.json` pipeline (`lint`, `typecheck`, `test`, `build`, `dev`).
2. [ ] Create `packages/config` with shared presets: strict `tsconfig`, ESLint, Prettier and Vitest.
3. [ ] Pin the Node LTS version with `.nvmrc` / `.node-version`.
4. [ ] Add `docker-compose.yml` for a local Postgres.
5. [ ] Configure Dependabot (or Renovate) to group updates per workspace.
