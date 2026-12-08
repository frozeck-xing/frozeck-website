# ADR-0011: Authentication and user data for portfolio apps and games

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

- Games need to save data.
- Some apps, including the cat-care app, need accounts.
- Most visitors are anonymous and won't sign up just to try a game.
- Storing passwords is a liability.
- All apps live on the same domain (ADR-0003, ADR-0007), so one session can work across all of them.

## Decision

1. **Guest-first.** Games save locally, in IndexedDB (or `localStorage` for very small state). Saves use a versioned format with a migration function for each version. No account is needed to play.
2. **Optional sign-in** lets players sync saves across devices and join leaderboards. Sign-in is **OAuth/OIDC only** (GitHub, Google); passkeys or magic links can come later. No passwords are stored.
3. **Use a maintained auth library inside the API.** Better Auth is one candidate: it supports Express, Postgres or MongoDB, and Expo (confirm the fit at implementation time). Never hand-roll session or cryptography code. A hosted provider (Clerk, Auth0, Supabase Auth) is the fallback if you'd rather not run auth yourself.
4. **Sessions:**
   - **Web:** an `HttpOnly; Secure; SameSite=Lax` cookie shared by `<domain>` and `api.<domain>`. Requests that change data and are authenticated by this cookie also need an Origin check or a CSRF token.
   - **Mobile:** bearer tokens kept in the device's secure storage.
5. **Merge guest saves into the account** on first sign-in. Either the newest save wins, or the player chooses.
6. **Data model:**
   - Saves go in `game_saves(user_id, game_slug, schema_version, data jsonb, updated_at)`.
   - Leaderboards get server-side plausibility checks and rate limits. Never trust a score submitted by the client.
7. **Authorization** is checked in the service layer, for example household membership for cat data. Tests cover insecure direct object references (IDOR), where one user reaches another user's records by changing an ID.
8. **Account deletion:** an endpoint that removes all of a user's data.

## Options Considered

| Dimension | Guest-first + optional OAuth (chosen) | Accounts required | Anonymous device IDs only |
|---|---|---|---|
| Friction for visitors | None | High | None |
| Saves across devices | After sign-in | Yes | No |
| Passwords to protect | None | Possibly | None |
| Complexity | Medium | Medium | Low |

## Trade-off Analysis

Guest-first gives a recruiter the best chance of actually playing your game. Optional sign-in still demonstrates OAuth, sessions, sync and authorization.

## Consequences

- **Easier:** demos with no friction, and no passwords to store.
- **Harder:** save versioning and merge logic, plus CSRF handling for cookie sessions.
- **Revisit:** if a public multiplayer game needs real-time features (WebSockets, presence) or stronger anti-cheat measures.

## Action Items

1. [ ] Create a shared `saves` helper package covering versioned local saves and a sync adapter.
2. [ ] Integrate the auth library in `apps/api`, and register GitHub and Google OAuth apps for development and production.
3. [ ] Configure the session cookie, add the CSRF/Origin middleware and write access-control tests.
4. [ ] Build the account deletion endpoint and its UI.
