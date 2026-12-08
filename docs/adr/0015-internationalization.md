# ADR-0015: Internationalization: English, Spanish, German and Mandarin Chinese

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

- **Target:** Senior and Staff Software Engineer roles in Europe.
- **Requested languages:** English, Spanish, German and Mandarin Chinese.
- **English** is the working language of most European tech companies.
- **German** matters for the German-speaking market (Germany, Austria, Switzerland).
- **Written Chinese** comes in Simplified and Traditional forms. This ADR assumes **Simplified Chinese** (`zh-Hans`, used in mainland China and Singapore). Switch to Traditional if you're targeting Taiwan or Hong Kong.
- **Retrofitting is expensive.** Adding i18n later means changing routing, content structure, fonts and date formats, so it has to be designed into Phase 1.
- **Quality matters more than coverage.** A poorly translated page hurts more than a missing one, especially a German page read by German employers.

## Decision

1. **Locales**
   - `en` is the default and the source of truth.
   - The other locales are `es`, `de` and `zh`.
   - Chinese pages are rendered with `lang="zh-Hans"`.
2. **Routing** (Astro's built-in i18n)
   - English lives at the root (`/resume`). The other locales are prefixed (`/es/resume`, `/de/resume`, `/zh/resume`).
   - There is **no automatic redirect** based on the browser's language, because redirects confuse crawlers and break shared links.
   - Instead, every page has a language switcher. When `navigator.language` matches another locale, a dismissible banner suggests switching.
   - The visitor's choice is remembered in `localStorage`.
3. **SEO**
   - Every page carries `hreflang` alternates, with `x-default` pointing to English.
   - `<title>`, meta descriptions and Open Graph images are localized.
   - The sitemap lists every locale's version of each page.
4. **Content** (ADR-0005)
   - Translatable content is stored per locale:
     - `packages/content/resume/<locale>.yaml`;
     - `packages/content/timeline/<locale>/<slug>.md`;
     - `packages/content/projects/<locale>/<slug>.md`.
   - Each translation records:
     - `translatedFrom`: a hash of the English file it was translated from;
     - `reviewed: true | false`.
   - **Only reviewed translations are published.** A page without a reviewed translation falls back to English, with a small "not yet available in this language" note.
   - CI runs two checks:
     - a **parity check**: every translation has the same entries (IDs, dates, URLs) as English. This one fails the build.
     - a **staleness check**: it flags translations whose English source has changed since they were translated. This one only warns.
5. **UI strings**
   - Typed message catalogs live in `packages/i18n`. `en.ts` defines the keys, and the other locales must satisfy the same type, so a missing key is a compile error.
   - Formatting uses the built-in `Intl` APIs (dates, numbers, lists, plural rules), so the shell needs no i18n library.
   - The Next.js `/play` app uses `next-intl`.
   - The mobile app uses `expo-localization` with the same catalogs.
   - Zod validation messages are localized through a per-locale error map.
6. **Typography**
   - Chinese uses the system font stack (PingFang SC, Microsoft YaHei, Noto Sans CJK SC) instead of a web font, because Chinese web fonts weigh several megabytes.
   - Chinese text gets no italics and a slightly larger line-height.
   - German words are long, so layouts are tested in German and use `hyphens: auto` with the correct `lang` attribute.
7. **Resume exports**
   - A PDF and a DOCX are generated for each published locale.
   - The CI runner installs CJK fonts for the Chinese PDF.
8. **Rollout**
   - The i18n infrastructure is built in Phase 1.
   - Launch with the languages you can proofread yourself.
   - Publish German and Chinese pages only after a fluent speaker has reviewed them and they're marked `reviewed: true`.
   - Machine translation is fine for a first draft, but never as the published version without review.

## Options Considered

| Dimension | Astro i18n routing + typed catalogs (chosen) | i18next everywhere | Separate site per language (`de.<domain>`) | Runtime machine-translation widget |
|---|---|---|---|---|
| Complexity | Low–Medium | Medium | High | Low |
| SEO | Good (`hreflang`) | Good with static generation | Good, but splits the domain's authority | Poor (pages not indexed) |
| Missing keys caught at build | Yes (type error) | With extra tooling | n/a | n/a |
| JavaScript cost in the shell | None | A library in every island | None | Script plus flicker |
| Quality control | `reviewed` flag + staleness check | Manual | Manual | None |

## Trade-off Analysis

Astro's built-in routing plus typed catalogs costs nothing at runtime and turns missing translations into build errors. i18next only pays off in apps that switch language heavily at runtime, and `next-intl` already covers the Next.js app.

Splitting the site by subdomain would weaken a small personal site's search ranking. A machine-translation widget would undermine the professionalism the site is meant to show.

## Consequences

- **Easier:** adding a locale means adding one catalog and its content files. The type checker and CI catch gaps.
- **Harder:**
  - Every English content change creates translation work; the staleness check shows what's out of date.
  - The Chinese and German pages depend on outside reviewers.
- **Revisit:** when adding or removing a language, if Traditional Chinese is needed, or if the review burden slows down content updates.

## Action Items

1. [ ] Configure Astro i18n: `defaultLocale: 'en'`, `locales: ['en', 'es', 'de', 'zh']`, `routing.prefixDefaultLocale: false`, and map the `zh` path to the `zh-Hans` code.
2. [ ] Create `packages/i18n` with the typed catalogs, the `Intl` helpers and the Zod error maps.
3. [ ] Build the language switcher and the suggestion banner. Add `hreflang` tags and sitemap alternates.
4. [ ] Add the parity and staleness checks to CI, and install CJK fonts on the runner.
5. [ ] Confirm Simplified Chinese, and find fluent reviewers for German and Chinese.
