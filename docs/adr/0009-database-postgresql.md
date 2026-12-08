# ADR-0009: Database: managed PostgreSQL with Drizzle ORM

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The original proposal leaned toward MongoDB. This is the data the project needs to store:

| Data | Shape | Notes |
|---|---|---|
| Contact messages | Flat records containing personal data | Limited retention |
| Users, sessions, OAuth accounts | Relational | Auth libraries ship relational adapters |
| Game saves | One JSON blob per user per game | The shape differs per game |
| Leaderboards | Sorted, indexed rows | Top-N queries |
| Cat care: households, members, cats, medications, vet visits, feedings, reminders | Relational, many-to-many (people ↔ households) | Access depends on household membership |
| Assistant embeddings | Vectors | Similarity search |
| Resume, timeline, projects | n/a | **Not stored in the database** (ADR-0005) |

## Decision

- Use **PostgreSQL** on a managed free tier. **Neon** is recommended because it scales to zero and can create a database branch for each PR preview; Supabase is the alternative.
- Access it through **Drizzle ORM**, which is TypeScript-first, keeps the SQL visible and handles migrations with `drizzle-kit`.
- Store game saves in `jsonb` columns and embeddings with `pgvector`.
- In local development, run Postgres in Docker Compose.

**Decided by the owner (2026-12-07): PostgreSQL.** You know both databases, and Postgres fits this data better. Host it in an EU region (for example Neon in Frankfurt) because the audience is European and the GDPR applies. The repository layer (ADR-0008) still keeps data access behind interfaces.

## Options Considered

### Option A: PostgreSQL + Drizzle (chosen)

| Dimension | Assessment |
|---|---|
| Complexity | Medium |
| Cost | Free tier (Neon or Supabase) |
| Scalability | More than enough |
| Team familiarity | SQL is the most transferable database skill |

**Pros:**

- Foreign keys and constraints protect household and auth data.
- `jsonb` covers the document-shaped data.
- `pgvector` covers the assistant.
- Strong ecosystem.

**Cons:** schema changes need migrations, and the ORM takes some learning.

### Option B: MongoDB (Atlas free tier) + Mongoose or the native driver

| Dimension | Assessment |
|---|---|
| Complexity | Low–Medium |
| Cost | Free tier (Atlas M0) |
| Scalability | More than enough |
| Team familiarity | Common in MERN job posts |

**Pros:** a flexible schema, which suits game saves and fast iteration; Atlas Vector Search covers the assistant.

**Cons:** relational data such as memberships and permissions has to be kept consistent by hand, and schema enforcement lives in application code.

### Option C: Both (polyglot persistence)

**Pros:** shows off both databases.

**Cons:** doubles the setup, backups, migrations and local tooling for one person. Not worth it now.

## Trade-off Analysis

Most of this project's data is relational: users, households, cats and events all link to each other. The one document-shaped need, game saves, fits comfortably in `jsonb`. Postgres covers every row of the table above with a single engine.

## Consequences

- **Easier:** joins and constraints for the cat-care and auth data; one database for everything, vectors included.
- **Harder:** you write migrations, and free tiers have storage and compute limits.
- **Revisit:** if a specific app's data turns out to be document-heavy and changes constantly (it could get its own MongoDB store), or when free-tier limits are reached.

## Action Items

1. [ ] Add Postgres to `docker-compose.yml`, and set up the Drizzle schema and migrations in `apps/api`.
2. [ ] Run migrations in CI against a service container, and apply them to production in the deploy job.
3. [ ] Implement the contact-message retention job as a scheduled task: Cloud Scheduler, or a scheduled GitHub Action calling an authenticated endpoint.
4. [ ] Check how far back the provider's backups and point-in-time restore go, and write down a restore drill.
