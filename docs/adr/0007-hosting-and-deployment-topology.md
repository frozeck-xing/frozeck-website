# ADR-0007: Hosting and deployment topology

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The original plan was to deploy to GitHub Pages and move off it later if needed. GitHub Pages only serves static files:

- It can't run the Express API or a database.
- It can't set custom HTTP response headers such as Content-Security-Policy, Permissions-Policy or `frame-ancestors`. That undermines the site's claim to handle data safely.
- It has no server-side rewrites and no preview deployment per PR.

Other forces:

- **Budget:** assumed to be about $0–10 a month, plus a domain.
- **Cookies:**
  - Login cookies must be first-party.
  - An API on someone else's hostname (for example `*.onrender.com`) would depend on third-party cookies, which Safari blocks and Firefox partitions by default.
  - So the API must live on a subdomain of your own domain.
- **Cold starts:** free API tiers usually scale to zero, so the first request after a quiet period is slow. The contact form must cope with that.

## Decision

1. **Free tiers only for now** (owner decision, 2026-12-07).
   - Phase 1 is static-only, so it runs entirely on Cloudflare's free plan.
   - When the API arrives, it runs on a free tier and accepts cold starts.
   - Move to a paid tier when either of these happens:
     - cold starts noticeably hurt the contact form or the Next.js app;
     - a free-tier quota is reached.
2. **Custom domain**, with DNS on Cloudflare. The website lives at `<domain>` and the API at `api.<domain>`.
   - **TLD preference:** `.com`, then `.dev`, then `.net`.
     - All three are global, so Google doesn't tie them to one country.
     - `.dev` only works over HTTPS (it is HSTS-preloaded), which suits a developer's site.
   - **Avoid `.com.mx`.**
     - Google treats country-code domains as targeting that country, which works against ranking in Europe.
     - Renewals cost about $24–49 a year, depending on the registrar.
   - **`.eu` is out:** it requires EU/EEA citizenship or residence.
   - **Registrar:** Cloudflare Registrar.
     - It sells at cost, and renewal costs the same as the first year: about $11 a year for `.com` as of late 2026.
     - Check Cloudflare's own price list before buying.
     - Be wary of registrars and TLDs with cheap first years and expensive renewals.
3. **Static hosting on Cloudflare** (Pages, or Workers static assets) for the shell and every `/play` app.
   - Global CDN.
   - `_headers` and `_redirects` files for security headers and redirects.
   - A preview deployment for every PR.
   - Deployed from GitHub Actions.
   - All static builds are assembled into one output tree under their path prefixes.
   - GitHub Pages is still acceptable for Phase 1 if you prefer it. The static output works on any host, so moving later only means changing CI.
4. **API as a Docker container**:
   - Built in CI and pushed to GitHub Container Registry.
   - Deployed to a container platform that scales to zero.
   - Recommended platform: **Google Cloud Run**, which has a generous free tier, short cold starts and keyless deploys from Actions via OIDC. Render, Railway or Fly.io also work.
   - The image is portable, so the platform can be replaced.
   - Deploy to an **EU region** (for example `europe-west1`, Belgium). Your audience is European and the GDPR applies, so keep personal data in the EU. Check that the region you pick is covered by the free tier.
5. **Managed database** on a free tier (ADR-0009), also in an EU region (for example Neon in Frankfurt).
6. **Server-rendered `/play` apps (the Next.js app, ADR-0003)** are hosted on Vercel's free Hobby plan.
   - Vercel is Next.js's reference platform. A personal, non-commercial project like this one qualifies for Hobby.
   - The app is reached at `<domain>/play/<slug>` through a small Cloudflare Worker that proxies that path, with `basePath` set in Next.js.
   - If proxying causes friction, fall back to a subdomain (`<slug>.<domain>`). A subdomain still shares the login cookie.
   - Running Next.js on Cloudflare's free Workers plan is not recommended, because its bundle-size and CPU limits are tight for Next.js.
   - The app keeps a `standalone` Docker build, so it could move to Cloud Run next to the API.
7. **Transactional email** through a provider (Resend, Postmark or Amazon SES), with SPF, DKIM and DMARC records configured on your domain.
8. **Observability:**
   - Sentry for errors (web, API and mobile), using its EU data region.
   - An uptime check on `GET /healthz`.
   - Cookieless analytics (Cloudflare Web Analytics, Plausible or Umami), which usually removes the need for a cookie-consent banner.
9. **Cost guardrails:** budget alerts on every cloud account from day one.

## Options Considered

### Option A: GitHub Pages only

| Dimension | Assessment |
|---|---|
| Complexity | Very low |
| Cost | Free |
| Scalability | Fine for static files |
| Fit | **Doesn't meet the requirements:** no API, no custom headers, no previews |

### Option B: Cloudflare static hosting + container API + managed database (chosen)

| Dimension | Assessment |
|---|---|
| Complexity | Medium |
| Cost | ~$0 on free tiers; ~$5–7 a month for an always-on API |
| Scalability | High; each layer scales on its own |
| Fit | Meets every requirement; every piece can be moved to another provider |

**Pros:**

- Security headers and PR previews.
- First-party cookies, thanks to the API subdomain.
- A portable Docker image.
- Cloud-deployment experience to put on the resume.

**Cons:** three providers to configure; cold starts on free tiers.

### Option C: Vercel for everything (Next.js + serverless functions)

| Dimension | Assessment |
|---|---|
| Complexity | Low |
| Cost | Free on the Hobby plan (non-commercial use) |
| Scalability | High |
| Fit | Weak for Express: serverless functions bring cold starts and make database connection pooling harder |

**Pros:** the best developer experience for Next.js, with previews built in.

**Cons:** Express fits poorly into functions that run once per request, and the architecture becomes tied to one vendor.

### Option D: A single VPS running Docker Compose + Caddy (~$5 a month)

| Dimension | Assessment |
|---|---|
| Complexity | Medium–High (you run the server) |
| Cost | ~$5 a month |
| Scalability | Only by moving to a bigger server |
| Fit | Good if you want to show off Linux and DevOps skills |

**Pros:** no cold starts; full control; strong operations learning.

**Cons:** you own OS patching, backups, TLS certificates, the firewall and uptime.

## Trade-off Analysis

Option B keeps the static site on a CDN, where it is fast and very hard to take down, and isolates the dynamic part in a portable container. Option D is only the better choice if running servers is something you want to demonstrate.

## Consequences

- **Easier:** security headers, PR previews, swapping out any single provider.
- **Harder:**
  - CORS has to be configured between `<domain>` and `api.<domain>`.
  - Secrets live in several places; keep them centralized in GitHub Environments.
  - Clients must handle cold starts, using TanStack Query retries and a "waking up the server…" message.
- **Revisit:** if traffic or new features need an always-on API, or if you want to show off Kubernetes.

## Action Items

1. [ ] Check which names are available, then register the domain (`.com` preferred) through Cloudflare Registrar.
2. [ ] Use EU regions for the API, the database and Sentry.
3. [ ] Create the Cloudflare project and add a `_headers` file with CSP, HSTS, Referrer-Policy, Permissions-Policy and X-Content-Type-Options.
4. [ ] Create the GCP project (or the chosen host's equivalent) with a budget alert. Set up Workload Identity Federation for GitHub Actions so no long-lived keys are needed.
5. [ ] Add `/healthz` and `/readyz` endpoints to the API, then configure uptime monitoring and Sentry.
