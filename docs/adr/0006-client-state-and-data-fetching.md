# ADR-0006: Client state and data fetching

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The original proposal was a context store (Redux, TanStack Query) to hold client data and avoid repeated API calls. Those tools solve different problems:

- **Server state** is data the server owns, with a cached copy on the client. TanStack Query, RTK Query and SWR handle it. This is what "avoid repeated API calls" needs: caching, deduplication of identical requests, background refresh and retries.
- **Client state** is data the browser owns: the theme, which panels are open, an in-progress game. Redux Toolkit, Zustand, nanostores and plain React state handle it.
- **React Context** is a way to pass values down the component tree, not a store or a cache. Every component that reads a Context re-renders when its value changes.

Astro adds one constraint: each island is a separate React root, so a React Context provider in one island is invisible to the others.

## Decision

1. **The cheapest API call is the one you never make.** The resume, timeline and projects are built in at build time (ADR-0005).
2. **Server state → TanStack Query**, in the React islands, the `/play` apps and the mobile app.
   - Islands on the same page share one module-level `QueryClient`.
   - Retries with backoff also smooth over API cold starts (ADR-0007).
   - The mobile app persists its query cache so data can be read offline.
3. **Client state:**
   - In the shell, **nanostores** holds the small amount of state shared between islands: theme, toasts and the assistant panel. It works with any framework, and Astro recommends it.
   - In `/play` apps, use local React state or **Zustand**.
   - Use **Redux Toolkit** only in an app with complex client state that benefits from it, such as a game with undo/redo or replays. That is also where it demonstrates well.
4. **Typed data access:** `packages/api-client` exposes typed functions generated from the API's OpenAPI spec (ADR-0008), plus thin TanStack Query hooks on top of them.

## Options Considered

| Dimension | TanStack Query (chosen for server state) | Redux Toolkit + RTK Query | React Context as a store | SWR |
|---|---|---|---|---|
| What it's built for | Server-state cache | Both kinds, in one ecosystem | Neither: it passes values down the tree | Server-state cache |
| Bundle size / boilerplate | Small / low | Larger / medium | None / low | Small / low |
| Works across Astro islands | Yes, via a shared client | Needs a shared store wired into each island | No | Yes |
| React Native | Yes, with persistence | Yes | Yes | Yes |
| Mutations / optimistic updates | First-class | First-class | Manual | Basic |

## Trade-off Analysis

TanStack Query plus a tiny client-state store separates the two concerns clearly, with the least code. Redux Toolkit is excellent, but it pays off in apps with complex client-side state, and the shell doesn't have any.

## Consequences

- **Easier:** no hand-written caching; consistent loading and error states; offline reads on mobile.
- **Harder:** two small libraries instead of one, and developers need to know which kind of state they're handling. Document this in the `packages/api-client` README.
- **Revisit:** if a `/play` app needs offline-first sync; consider a sync engine at that point.

## Action Items

1. [ ] Create `packages/api-client` with generated types, query hooks and a shared `QueryClient` factory.
2. [ ] Add nanostores (`theme`, `toasts`) to the shell.
3. [ ] Write a short "which state goes where" guide in the client package's README.
