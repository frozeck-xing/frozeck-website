# ADR-0010: Contact form: data handling and security

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The contact form lets recruiters reach you, and it also shows that you handle data safely. It collects personal data: name, email and message.

Threats:

- spam bots and floods of submissions;
- injection: HTML in messages, or email header injection;
- abuse of auto-replies to email-bomb third parties (an attacker submits a victim's address);
- personal data leaking into logs or error trackers;
- scrapers harvesting your email address from the page.

Obligations: the site targets European employers, so plan for the GDPR from day one. That means notice, purpose limitation, data minimization, retention limits and deletion on request. (This is not legal advice.)

## Decision

### Client (React island)

- Fields: name, email, company (optional) and message (about 5,000 characters maximum). Nothing else.
- A hidden honeypot field, plus Cloudflare Turnstile (free, privacy-friendly and usually invisible to the visitor).
- Client-side validation with the shared Zod schema. This only improves the user experience; the server validates again.
- Each submission carries an `Idempotency-Key` (a UUID), so retries during an API cold start never create duplicates.
- Validation messages appear in the visitor's language (ADR-0015).
- On success, show a confirmation on screen, in the visitor's language. It is the **only** acknowledgement the sender gets (owner decision, 2026-12-07). Draft English copy: *"Thanks! Your message has been received, and I'll get back to you as soon as possible."*
- Link to a short privacy notice, available in every published language.

### API (`POST /v1/contact`)

1. Apply a CORS allowlist (`<domain>` only), a 10 KB body limit and a rate limit (for example, 5 submissions per hour per IP).
2. Verify the Turnstile token on the server: check `success`, the hostname and the action.
3. If the honeypot is filled, respond `202` and discard the submission silently, so bots learn nothing.
4. Validate and normalize the input with Zod. Strip control characters, and never render the content as HTML.
5. Store a minimal record: `name`, `email`, `company`, `message`, `created_at`, `idempotency_key`.
6. Notify you through the transactional email provider:
   - plain text;
   - sent to a dedicated alias;
   - `Reply-To` set to the submitter's address.
7. Send **no auto-reply** to the submitted address (confirmed by the owner). The on-screen message is the acknowledgement.
8. Respond `202 Accepted`.

### Data lifecycle

- **Retention:** a scheduled job deletes records after 180 days. The email in your inbox is your long-term copy.
- **Logs:** only the request ID and the outcome; email addresses and message text are redacted.
- **Error tracking:** Sentry is configured to scrub personal data.
- **Your email address:** never appears in the page source. Offer the form, LinkedIn and (optionally) a Cal.com booking link instead.

## Options Considered

| Dimension | Own API (chosen) | Form service (Formspree, Web3Forms…) | `mailto:` link |
|---|---|---|---|
| Shows off your skills | Yes | No | No |
| Spam control | Turnstile + rate limit + honeypot | The provider's | None |
| Control over data and retention | Yours | The provider's | Your inbox |
| Exposes your email address | No | No | Yes |
| Effort | Medium | Very low | None |

## Trade-off Analysis

A form service would be faster to set up. This flow, however, is exactly the "handles data properly" evidence the site is meant to show. It also exercises the whole stack: shared schema, API, database, email and a scheduled job.

## Consequences

- **Easier:** one well-tested template for every future form, such as leaderboard submissions.
- **Harder:** you own email deliverability (SPF, DKIM, DMARC) and spam tuning.
- **Revisit:** if spam gets past Turnstile; add content heuristics or a moderation queue.

## Action Items

1. [ ] Add a `ContactRequest` schema to `packages/schemas`.
2. [ ] Build the endpoint, with tests for each rejection path: bad token, rate limited, honeypot filled, invalid input, duplicate idempotency key.
3. [ ] Write an end-to-end test using Turnstile's test keys (one always passes, one always fails).
4. [ ] Add the privacy notice page (in every published language), the retention job and the email DNS records.
