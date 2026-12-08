# ADR-0008: API: Express 5 + TypeScript, REST with an OpenAPI contract

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The API will serve:

- the contact form;
- game saves and leaderboards;
- the cat-care app;
- later, the AI assistant.

Its consumers are the web shell, the `/play` apps and the mobile app.

Part of the goal is to demonstrate full-stack skills, so the API should look like production work: validated input, a typed contract, security middleware, tests and a container image.

## Decision

- **Express 5**, which forwards errors from async handlers natively, with **strict TypeScript** and ES modules.
- **REST**, versioned under `/v1`. Errors are returned as RFC 9457 `application/problem+json`.
- **Contract first, with Zod:**
  - request and response schemas live in `packages/schemas` and are validated by middleware;
  - an OpenAPI 3.1 spec is generated from them and served at `/docs`;
  - `packages/api-client` is generated from that spec for the web and mobile apps.
- **Layers:** routes → controllers → services → repositories. The database sits behind repository interfaces, which keeps the database decision (ADR-0009) reversible.
- **Middleware:**
  - `helmet` for security headers;
  - a CORS allowlist;
  - request body size limits;
  - rate limiting, using a shared store (Postgres or Redis) once more than one instance runs;
  - request IDs;
  - structured logging with `pino`, with personal data redacted;
  - a central error handler.
- **Configuration:** environment variables are validated with Zod at startup, so the API fails fast when a secret is missing.
- **Testing:** Vitest + Supertest, with integration tests against a real Postgres (a CI service container or Testcontainers).
- **Packaging:**
  - a multi-stage Dockerfile running as a non-root user on a minimal base image;
  - health endpoints `/healthz` and `/readyz`.
- **Scheduling ("calendars"):** don't build a scheduler. Integrate Cal.com (open source, with an API and an embeddable widget) or Google Calendar for availability and booking.

## Options Considered

| Dimension | Express 5 (chosen) | Fastify | NestJS | Hono |
|---|---|---|---|---|
| Recognition with recruiters | Highest | Medium | High (enterprise) | Growing |
| Built-in structure | Minimal | Plugins and schemas | Strong (dependency injection, modules) | Minimal |
| TypeScript experience | OK, with Zod | Good | Good | Very good |
| Performance | Good enough | Higher | Good | High |
| Runs on the edge (e.g. Cloudflare Workers) | No | No | No | Yes |

REST + OpenAPI was chosen over tRPC and GraphQL:

- tRPC is excellent inside a TypeScript monorepo.
- REST + OpenAPI works with any client: the mobile app, the AI assistant's tools and third parties.
- REST is also easier to discuss in interviews.

## Trade-off Analysis

Express's weaknesses are its lack of structure and weak typing. Zod and the layering convention cover both, and you keep the most recognizable Node framework on your resume. Fastify or NestJS would be good choices for a second service later if you want to show them off.

## Consequences

- **Easier:** one contract for every client, generated documentation, and type errors whenever a client and the server disagree.
- **Harder:** you have to keep the layering discipline yourself, through lint rules and review.
- **Revisit:** if you need to deploy to the edge (Hono) or the codebase grows enough to need more structure (NestJS).

## Action Items

1. [ ] Scaffold `apps/api` with the folder layout, error handler, logger, config loader and `/healthz`.
2. [ ] Set up OpenAPI generation from Zod and serve it at `/docs`.
3. [ ] Generate `packages/api-client` in the build pipeline, and fail CI if the generated client is out of date.
4. [ ] Write the Dockerfile and a Supertest smoke test.
