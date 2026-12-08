# ADR-0003: Route-based micro-frontends for portfolio apps; feature modules for the shell

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The original proposal gave each feature its own micro-frontend (MFE): resume, timeline, contact, portfolio and AI. The goals were to demonstrate MFE skills and to let each feature be handled differently.

Micro-frontends solve an organizational problem: several teams shipping independently, on different stacks, into one product. They come with real costs:

- versioning the dependencies the apps share;
- runtime integration failures;
- framework code duplicated across apps;
- state shared across apps;
- keeping each app's styles isolated;
- harder server-side and static rendering.

For one developer, that cost buys nothing for small content features. It does pay off for the portfolio apps and games, which genuinely differ in stack, size and release schedule.

## Decision

1. **Resume, Timeline, Contact, Projects index and Cats gallery are feature modules inside the Astro shell** (`apps/web/src/features/<name>/`). Each feature exposes a single public entry point. Lint rules forbid one feature from importing another, so any feature can be extracted later.
2. **Each portfolio web app or game is an independent micro-frontend** in `apps/play-<slug>/`. It has its own framework (React, Next.js, Svelte, Phaser…), build, tests and deploy, and is mounted under `/play/<slug>` on the same domain. Integration happens through routing at the edge, or by assembling the static builds under path prefixes.
3. **Shared code travels as packages, not runtime imports:** `tokens`, `ui` (optional per app), `schemas` and `api-client`. Because every app is on the same domain, they all share the login session cookie (ADR-0011).
4. **Optional showcase:** at most one widget composed at runtime, either with Module Federation or as a Web Component (for example, a shared site header used by every `/play` app). Document its trade-offs.
5. **The first `/play` app is built with Next.js (App Router)** (owner decision, 2026-12-07). It demonstrates a modern React framework where its server features actually matter: React Server Components, server actions, streaming and route handlers.
   - A good fit is an app whose data is rendered on the server, for example a games hub with leaderboards and player profiles.
   - Static `/play` apps are served straight from the CDN. A server-rendered app like this one runs on its own platform and is routed in under the same `/play/<slug>` path (see ADR-0007).

## Options Considered

| Dimension | A. Route-based apps + shell modules (chosen) | B. Runtime MFEs everywhere (Module Federation / single-spa) | C. Single monolithic app | D. iframes |
|---|---|---|---|---|
| Complexity | Low–Medium | High | Low | Low |
| Independent deploys | Yes, per app | Yes | No | Yes |
| Stack freedom per feature | Full, for apps | Partial (constrained by the shared runtime) | None | Full |
| Added runtime failure modes | None | Remote loading failures, version skew | None | Few |
| SEO / performance | Good | Harder with static builds; duplicated dependencies | Good | Poor for content |
| Fit for a solo developer | Good | Poor | Good, but nothing to showcase | Only for embeds |

Option D is still useful in one place: a project's detail page can embed a game preview in an iframe and link to the full version at `/play/<slug>`.

## Trade-off Analysis

Route-based composition is one of the recognized ways to integrate micro-frontends. It keeps the real benefits, an independent stack and deploy per app, without coupling apps at runtime.

In interviews, being able to explain why the resume page is *not* federated is a stronger senior signal than federating everything.

## Consequences

- **Easier:** each app picks its own stack and ships on its own schedule; the shell stays fast and simple.
- **Harder:**
  - Moving between the shell and a `/play` app is a full page load. That's acceptable; keep the header and footer visually consistent through shared tokens or a shared header Web Component.
  - Each app must be built with a base path.
- **Revisit:** if a feature ever needs to be composed inside another page at runtime, or if a second contributor joins.

## Action Items

1. [ ] Create a `play-template` app (Vite + React + TypeScript, base path, shared tokens, Vitest, Playwright) to copy for each new app.
2. [ ] Define the routing from `/play/<slug>` to each app's build output and document it in `docs/architecture`.
3. [ ] Enforce the shell's feature boundaries with ESLint (`no-restricted-imports` or `eslint-plugin-boundaries`).
4. [ ] Decide how to share the header: a Web Component in `packages/ui`, or a copy in each app.
5. [ ] Pick the idea for the first `/play` app, and scaffold it with Next.js (App Router), `basePath: '/play/<slug>'` and `next-intl` (ADR-0015).
