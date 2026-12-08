# ADR-0002: Astro as a static-first web shell with React islands

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The web shell hosts the landing page, the resume, the timeline, the contact page and the projects index. It is content-heavy and mostly read-only.

Visitors are often recruiters arriving from Google, LinkedIn or a job application. For them, the first impression and load speed matter more than app-like interactivity.

A few parts are interactive:

- the theme switcher;
- the timeline;
- the contact form;
- later, the AI assistant.

The original proposal was "Next.js or Astro with TypeScript for a SPA". Neither framework is primarily an SPA framework, and an SPA fits this site poorly: the HTML stays empty until JavaScript runs, which delays the first paint and weakens crawling and social-link previews.

## Decision

- Use **Astro** with static output (SSG) and **TypeScript in strict mode**.
- Build the interactive islands with **React**.
- Use Astro's View Transitions so navigating between pages feels app-like.
- Content comes from typed content collections at build time (ADR-0005), not from the API.

Next.js still gets showcased, as one of the `/play/*` apps (ADR-0003). There, its strengths (server rendering, server actions, route handlers) actually apply.

## Options Considered

### Option A: Astro, static with islands (chosen)

| Dimension | Assessment |
|---|---|
| Complexity | Low |
| Cost | Free on any static host, GitHub Pages included |
| Scalability | Excellent: pure CDN |
| Team familiarity | Growing; fewer job postings than Next.js |

**Pros:**

- Ships almost no JavaScript by default, which gives excellent Core Web Vitals.
- Content collections with schema validation suit the resume and timeline data.
- Islands can use React, and other frameworks too if you want to demo them.
- The static output runs on any host.

**Cons:**

- `.astro` components and React are two different component models.
- React Context doesn't reach across islands, so shared state needs nanostores (ADR-0006).
- Not suited to heavily dynamic, logged-in UIs; those live in `/play` apps.

### Option B: Next.js (App Router)

| Dimension | Assessment |
|---|---|
| Complexity | Medium–High |
| Cost | Free on Vercel Hobby (non-commercial use); static export elsewhere |
| Scalability | Excellent on Vercel or Node hosts |
| Team familiarity | The most in-demand React framework |

**Pros:** the most marketable React framework; offers React Server Components, server actions, route handlers and ISR.

**Cons:**

- Its distinguishing features need a server runtime. A static export (which GitHub Pages requires) drops SSR, ISR, route handlers, middleware and the default image optimization.
- Content pages ship more JavaScript.
- It pulls the project toward Vercel.

### Option C: Vite + React SPA

| Dimension | Assessment |
|---|---|
| Complexity | Low |
| Cost | Free |
| Scalability | Excellent (static) |
| Team familiarity | High |

**Pros:** the simplest mental model.

**Cons:**

- The HTML is blank until JavaScript loads, which weakens SEO and slows the first paint.
- Link previews are poor unless you add prerendering.
- Routing and `<head>` management have to be built by hand.

## Trade-off Analysis

The shell is a content site, and Astro is built for exactly that. Next.js's advantages appear in dynamic apps that render per request, which is what the `/play` apps are for. The plan therefore demonstrates both frameworks, each where it fits. The cost is learning two component syntaxes, which is small.

## Consequences

- **Easier:** top Lighthouse scores, typed content, deployment to any host.
- **Harder:** sharing state between islands (solved with nanostores). Interactive widgets must be React components; purely presentational ones can be `.astro` components.
- **Revisit:** if the shell itself needs per-request rendering, such as a logged-in area. Then either add an Astro server adapter for those routes or move that feature into a `/play` app.

## Action Items

1. [ ] Scaffold `apps/web` with Astro, the React integration, strict TypeScript and SCSS.
2. [ ] Connect content collections to `packages/content` using the glob loader with an external base path.
3. [ ] Add a sitemap, canonical URLs, an Open Graph image per page and JSON-LD `Person` structured data.
4. [ ] Enable View Transitions and add the inline script that prevents a flash of the wrong theme (ADR-0004).
5. [ ] Add a Lighthouse CI budget for the shell (ADR-0014).
