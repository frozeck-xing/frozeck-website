# Architecture Overview: frozeck-website

**Status:** Accepted · **Date:** 2026-12-07 · **Owner:** Frank Perez

> This is the target architecture for the site, the verdict on the original proposal, and the decisions made so far. Each decision is covered in detail by an ADR in [`docs/adr/`](../adr/README.md).

---

## 1. Goals and audiences

**Primary goal:** land a **Senior or Staff Software Engineer role in Europe**.

The site and the repository both have to show Staff-level engineering judgment:

- documented trade-offs;
- quality gates;
- security and privacy by design;
- internationalization.

| Audience | What they need | Architectural consequence |
|---|---|---|
| European recruiters and hiring managers | Find you on Google or LinkedIn; a fast load on any device; a resume in English, Spanish, German or Chinese; PDF/DOCX downloads; a way to get in touch | Static, multilingual, SEO-friendly pages; no API on the critical path; accessible; GDPR-conscious contact flow |
| Engineers reviewing your work | A clean repo, reasoned decisions, tests, CI, security | Monorepo with clear boundaries, ADRs, quality gates in CI |
| You and your household | A playground for web apps, games and mobile apps, plus the cat-care app | Independent apps on any stack, sharing one API, one auth system and one database |

**Confirmed constraints (2026-12-07)**

- **Team:** one developer, working at hobby pace.
- **Budget:** free tiers only for now, plus the cost of a domain. Upgrade only when needed (ADR-0007).
- **Repository:** public; it's part of the portfolio.
- **Languages:** English (source), Spanish, German and Mandarin Chinese (ADR-0015).
- **Database:** PostgreSQL (ADR-0009).
- **Resume:** you write it in YAML, and the site, the PDF and the DOCX are all generated from it (ADR-0005).
- **Portfolio apps:** the first `/play` app uses Next.js to show a modern React framework (ADR-0003).
- **Cat-care app:** iOS and Android. iOS builds run on your wife's Mac (ADR-0012).
- **Contact form:** no automated email reply. An on-screen confirmation is the only acknowledgement (ADR-0010).

---

## 2. Verdict on the original proposal

| Area | Proposal | Verdict | Decision | ADR |
|---|---|---|---|---|
| Repo structure | Client, server and CI/CD in one repo | **Kept** | Monorepo with pnpm workspaces and Turborepo | [0001](../adr/0001-monorepo-pnpm-turborepo.md) |
| Web framework | Next.js or Astro + TypeScript, built as an SPA | **Adjusted** | Astro, static-first, with React islands. Next.js is used in the first `/play` app | [0002](../adr/0002-astro-static-first-web-shell.md) |
| Micro-frontends | One MFE per feature | **Adjusted** | Route-based MFEs for portfolio apps (`/play/<slug>`). Resume, timeline and contact are feature modules in the shell | [0003](../adr/0003-route-based-micro-frontends.md) |
| Theming | SCSS for themes | **Adjusted** | SCSS for authoring styles, CSS custom properties for runtime themes, and a tokens package shared with React Native | [0004](../adr/0004-styling-theming-design-system.md) |
| Component library | Material UI | **Replaced** | Headless accessible primitives (Radix or React Aria) inside your own `@frozeck/ui` package | [0004](../adr/0004-styling-theming-design-system.md) |
| Resume and downloads | Resume area with .docx/.pdf | **Kept + extended** | Per-locale YAML is the single source for the site, the PDF, the DOCX and the assistant | [0005](../adr/0005-content-as-code-resume-pipeline.md) |
| Client state | Context store (Redux / TanStack Query) | **Adjusted** | Build-time data first, TanStack Query for server state, nanostores for small UI state | [0006](../adr/0006-client-state-and-data-fetching.md) |
| Hosting | GitHub Pages | **Replaced** | Cloudflare for static files (free), a containerized API on `api.<domain>` (free tier, EU region), Vercel Hobby for the Next.js app | [0007](../adr/0007-hosting-and-deployment-topology.md) |
| API | Node.js + Express | **Kept** | Express 5 with TypeScript, Zod validation and an OpenAPI contract that generates a typed client | [0008](../adr/0008-api-express-rest-openapi.md) |
| Database | MongoDB | **Changed** | PostgreSQL (Neon, EU region) with Drizzle | [0009](../adr/0009-database-postgresql.md) |
| Contact form | Safe, optimal data handling | **Kept + specified** | Turnstile, honeypot, rate limits, no auto-reply, on-screen confirmation, 180-day retention, GDPR notice | [0010](../adr/0010-contact-form-data-handling.md) |
| Game saves | "Consider how to save user data" | **Specified** | Guest-first local saves, optional OAuth sign-in to sync | [0011](../adr/0011-auth-and-app-user-data.md) |
| Mobile | React Native cat-care app | **Kept** | Expo in the monorepo, for iOS and Android | [0012](../adr/0012-mobile-app-expo.md) |
| AI bot | "Trained" on public data | **Adjusted** | Retrieval (RAG), multilingual, cited, with capped spending. Built last | [0013](../adr/0013-ai-assistant-rag.md) |
| CI/CD and tracking | GitHub Actions + GitHub Projects | **Kept + extended** | Affected-only builds, PR previews, a metadata check in pre-commit and CI, release-please, a Projects board organized by phase | [0014](../adr/0014-ci-cd-and-project-management.md) |
| Languages | Not in the original proposal | **Added** | English, Spanish, German and Mandarin Chinese, with reviewed translations only | [0015](../adr/0015-internationalization.md) |

---

## 3. Target architecture

```mermaid
flowchart LR
  subgraph clients["Clients"]
    shell["Web shell · Astro<br/>/ · /resume · /timeline · /contact · /projects<br/>en · es · de · zh"]
    play["Static portfolio apps and games<br/>/play/:slug"]
    mobile["Cat-care app<br/>Expo · iOS + Android"]
  end

  subgraph edge["Cloudflare · DNS + CDN · free plan"]
    static["Static assets<br/>security headers · PR previews"]
    proxy["Worker proxy<br/>/play/:next-app"]
    turnstile["Turnstile<br/>bot protection"]
  end

  nextapp["Next.js /play app<br/>Vercel Hobby"]

  subgraph backend["API subdomain · EU region"]
    api["API · Express 5 + TypeScript<br/>REST /v1 · OpenAPI · Docker"]
  end

  db[("PostgreSQL<br/>Neon · EU region")]
  mail["Transactional email"]
  cal["Cal.com<br/>scheduling"]
  llm["LLM provider<br/>Phase 5"]

  static --> shell
  static --> play
  proxy --> nextapp
  shell -- "contact · assistant" --> api
  play -- "saves · leaderboards" --> api
  nextapp -- "server-side calls" --> api
  mobile -- "REST + bearer token" --> api
  api --> db
  api --> mail
  api -- "verify token" --> turnstile
  api -.-> cal
  api -.-> llm
```

**Key properties**

- The pages recruiters care about are static HTML on a CDN, in four languages. They stay fast and online even when the API is asleep on its free tier.
- Personal data (contact messages, accounts, cat-care data) is stored and processed in the EU.
- The API and the Next.js app can both be built as Docker images, so either can move to another host without code changes.
- One typed contract (Zod schemas, an OpenAPI spec and a generated client) is shared by the web shell, the `/play` apps and the mobile app.

---

## 4. Repository layout

```text
frozeck-website/
├── apps/
│   ├── web/              # Astro shell: landing, resume, timeline, contact, projects, cats (4 locales)
│   ├── api/              # Express 5 + TypeScript REST API (Docker image)
│   ├── mobile/           # Expo (React Native) cat-care app
│   └── play-<slug>/      # one independent app per web app / game; the first one is Next.js
├── packages/
│   ├── content/          # resume/<locale>.yaml, timeline/<locale>/*.md, projects/<locale>/*.md
│   ├── schemas/          # Zod schemas shared by web, api and mobile
│   ├── api-client/       # typed client generated from the API's OpenAPI spec
│   ├── i18n/             # typed message catalogs (en, es, de, zh) + Intl helpers
│   ├── tokens/           # design tokens → CSS custom properties + React Native theme
│   ├── ui/               # web design system: SCSS + headless accessible primitives
│   └── config/           # shared tsconfig, ESLint, Prettier and Vitest presets
├── tools/
│   ├── resume-export/    # build-time PDF + DOCX generation, one pair per locale
│   └── check-metadata/   # exiftool-based GPS/metadata check (pre-commit + CI)
├── docs/
│   ├── architecture/     # this overview
│   └── adr/              # architecture decision records
├── .github/
│   ├── workflows/        # ci, preview, deploy-web, deploy-api, release, mobile
│   ├── ISSUE_TEMPLATE/   # feature, bug, ADR, content-entry forms
│   └── dependabot.yml
├── lefthook.yml          # pre-commit: format, lint, metadata check
├── docker-compose.yml    # local Postgres (+ API) for development
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

---

## 5. URL map

English pages live at the root. Spanish, German and Chinese use the prefixes `/es`, `/de` and `/zh` (for example `/de/resume`).

| URL | Served by | Notes |
|---|---|---|
| `<domain>/` | `apps/web` | Landing page |
| `<domain>/resume` | `apps/web` | Formal resume, with downloads at `/resume/*.pdf` and `/resume/*.docx` (one pair per locale) |
| `<domain>/timeline` | `apps/web` | Interactive career and life timeline (public entries only) |
| `<domain>/contact` | `apps/web` | Contact form, with an optional Cal.com booking link |
| `<domain>/projects` | `apps/web` | Portfolio index: web apps, games, mobile apps |
| `<domain>/play/<slug>` | `apps/play-<slug>` | Static micro-frontends, served from the CDN |
| `<domain>/play/<next-app>` | Vercel, through the Worker proxy | The Next.js app |
| `<domain>/cats` | `apps/web` | Optional public cat gallery (opt-in fields only) |
| `<domain>/ask` | `apps/web` | AI assistant (Phase 5) |
| `api.<domain>/v1/*` | `apps/api` | REST API; `/docs` serves the OpenAPI reference |

---

## 6. Cross-cutting concerns

### Privacy and metadata

- **Strip GPS data and other identifying metadata from every file before committing it.** This covers photos, PDFs, Word and other Office documents, videos, and images embedded inside documents. A pre-commit hook enforces it and CI double-checks. The repo is public, so anything pushed stays in the history. Full procedure: [ADR-0005](../adr/0005-content-as-code-resume-pipeline.md#metadata-stripping-before-every-commit).
- No third-party trackers.
- No home address, exact birth dates or family members' full names.

### GDPR and EU data residency

- The audience is European, so personal data is processed in EU regions: the API, the database and Sentry.
- The privacy notice is published in every live language.
- Contact data has a retention limit.
- Users can delete their account.

### Security headers

Content-Security-Policy, HSTS, Referrer-Policy, Permissions-Policy, X-Content-Type-Options and `frame-ancestors` are set through Cloudflare's `_headers` file.

### Accessibility

- Target: WCAG 2.2 AA.
- axe checks run in Playwright.
- The whole site works with a keyboard and honors `prefers-reduced-motion`.
- Contrast is tested for every theme.

### Performance budgets

Lighthouse CI runs on every PR, with a JavaScript size budget for the shell. The site's speed is part of the demo.

### Internationalization

- English is the source; Spanish, German and Chinese are published only once reviewed.
- Pages carry `hreflang` alternates.
- Chinese uses system fonts (CJK web fonts are several megabytes).
- See [ADR-0015](../adr/0015-internationalization.md).

### Observability

- Sentry, in its EU region, for web, API and mobile.
- An uptime check on `/healthz`.
- Structured logs with no personal data.

### Analytics

Cookieless analytics (Cloudflare Web Analytics, Plausible or Umami) usually removes the need for a cookie-consent banner.

### SEO

- Sitemap with locale alternates.
- Canonical URLs.
- An Open Graph image per page and per locale.
- JSON-LD `Person` and `ProfilePage` structured data.

### Docs as a Staff-level signal

Publish the ADRs on the site as a "How this site is built" page. Staff-level hiring looks for written technical decision-making, and this repo already contains it.

---

## 7. Phased roadmap

Ship Phase 1 with no backend at all. A live portfolio soon is worth more than a perfect architecture later.

| Phase | Scope | Exit criteria |
|---|---|---|
| **0 · Foundations** | Monorepo, shared config, tokens, i18n catalogs, CI (lint, typecheck, test), pre-commit metadata check, GitHub Project board, domain (`.com` preferred) and DNS | CI passes on an empty app; the metadata hook blocks a test photo that has GPS data; the board holds the Phase 1 issues |
| **1 · Static site live** | Landing, resume (YAML → site, PDF, DOCX), timeline, projects index, themes, i18n routing, SEO, accessibility | Live on your domain in English plus every language you can proofread; Lighthouse ≥ 95 in every category; the URL is ready for job applications |
| **2 · API + contact** | Express API (free tier, EU region), Postgres, end-to-end contact form, email notification to you, retention job, observability | A recruiter can message you in their language, spam is blocked, and stored data expires automatically |
| **3 · First portfolio app** | Next.js app under `/play` (for example a games hub with leaderboards), then a first game with local saves and optional sign-in | Both deploy independently, and guest saves carry over when a player signs in |
| **4 · Cat-care app** | Expo app for iOS and Android, households, reminders, optional public `/cats` gallery | Installed on both your phones and used daily |
| **5 · AI assistant** | Multilingual RAG over public content, scheduling handoff, cost caps | Passes the evaluation set in every language and can't be pushed outside its scope |

German and Chinese pages can go live at any phase, as soon as their translations have been reviewed.

---

## 8. Running cost (free-tier plan)

| Item | Cost |
|---|---|
| Domain (`.com` through Cloudflare Registrar, at cost) | ~$11 / year, same price on renewal (check the current price before buying) |
| Static hosting and the Worker proxy (Cloudflare free plan) | $0 |
| Next.js app (Vercel Hobby) | $0 |
| API (Cloud Run free tier, EU region) | $0, with cold starts |
| PostgreSQL (Neon free tier) | $0 |
| Transactional email | $0 at contact-form volume |
| Sentry, uptime monitoring, analytics | $0 tiers |
| Apple Developer Program | ~$99 / year, likely needed once the cat app is used daily (free provisioning expires every 7 days) |
| Google Play | ~$25 one-time, only if you publish to the store |
| LLM API (Phase 5) | Usage-based, with a hard monthly spending cap |

Free-tier terms change often, so check them before committing to a provider. Set billing alerts on every account.

---

## 9. Decisions log

| Date | Question | Decision |
|---|---|---|
| 2026-12-07 | Accept the recommendations? | Yes, all ADRs accepted (ADR-0013's implementation is deferred to Phase 5) |
| 2026-12-07 | Database | PostgreSQL |
| 2026-12-07 | Resume source | You write it in YAML; the site, PDF and DOCX are generated from it |
| 2026-12-07 | Metadata | Strip GPS and other metadata from every file before committing (enforced by a pre-commit hook and CI) |
| 2026-12-07 | Pet-name security answers | Not applicable: no accounts or passwords use the cats' names |
| 2026-12-07 | Contact form acknowledgement | No automated email reply; an on-screen confirmation only |
| 2026-12-07 | Budget | Free tiers for now; upgrade when cold starts or quotas become a problem |
| 2026-12-07 | Domain | `.com` preferred, then `.dev`, then `.net`, through Cloudflare Registrar. `.com.mx` is not recommended (country targeting and higher renewal prices) |
| 2026-12-07 | Target roles | Senior and Staff Software Engineer, Europe |
| 2026-12-07 | Modern React framework | Next.js, in the first `/play` app |
| 2026-12-07 | Mobile platforms | iOS and Android; local iOS builds on your wife's Mac |
| 2026-12-07 | Languages | English, Spanish, German and Mandarin Chinese |

### Still open

1. **Domain name:** check which names are available, then buy one.
2. **Chinese script:** confirm Simplified Chinese (`zh-Hans`). Choose Traditional only if you're targeting Taiwan or Hong Kong.
3. **Translation reviewers:** who will review the German and Chinese translations before they go live?
4. **First Next.js app:** which idea will it be? The roadmap suggests a games hub with leaderboards.
