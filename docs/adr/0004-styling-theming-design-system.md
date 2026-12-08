# ADR-0004: Styling, theming and design system

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The original proposal: SCSS to handle multiple themes, plus a component framework with ready-made components such as Material UI.

Constraints:

- `.astro` components render to HTML without React, so a React-only component library can't style most of the shell.
- Themes (light, dark and possibly playful ones) should switch at runtime without a page reload. SCSS variables are resolved at compile time; CSS custom properties are resolved in the browser at runtime.
- The mobile app (React Native) can't use CSS or SCSS, but it should still match the brand.
- Accessibility is required, and complex widgets (dialogs, menus, tabs, comboboxes) are easy to get wrong.
- MUI styles components with Emotion (CSS-in-JS) by default and handles theming through its own JavaScript theme system. Adding SCSS theming on top would create two competing theming layers.

## Decision

1. **Design tokens** live in `packages/tokens` (color, typography, spacing, radius, shadow, motion). They are written once in TypeScript or JSON and built into two outputs:
   - CSS custom properties for each theme, for example `:root[data-theme="dark"] { --color-bg: … }`;
   - a typed theme object for React Native.
2. **SCSS modules** are used to write component styles (nesting, mixins, breakpoints).
   - Components only read colors and other themeable values through `var(--token)`; nothing is hard-coded.
   - SCSS variables are reserved for compile-time constants such as breakpoints.
3. **Runtime theming** works through a `data-theme` attribute on `<html>`:
   - the default comes from `prefers-color-scheme`;
   - the user's choice is saved in `localStorage`;
   - a tiny inline script in `<head>` applies it before the page renders, so the wrong theme never flashes on screen.
4. **An in-house design system** lives in `packages/ui`.
   - Presentational components are plain CSS classes, usable from both `.astro` and React.
   - Interactive components are built on **headless, accessible primitives** (Radix Primitives or React Aria Components) and styled with your SCSS.
5. **Accessibility checks:**
   - a token test in CI checks WCAG 2.2 AA contrast for every theme;
   - animations respect `prefers-reduced-motion`.

## Options Considered

### Option A: Tokens + SCSS + CSS custom properties + headless primitives (chosen)

| Dimension | Assessment |
|---|---|
| Complexity | Medium |
| Cost | Free |
| Scalability | High: one token source for web and mobile |
| Team familiarity | Builds design-system skills |

**Pros:**

- Works the same way in `.astro`, React islands and `/play` apps.
- Themes switch at runtime.
- The look is distinctive.
- Battle-tested primitives take care of accessibility.
- The tokens are shared with the mobile app.

**Cons:** more work up front; you own the components' bugs and documentation.

### Option B: Material UI

| Dimension | Assessment |
|---|---|
| Complexity | Low to start |
| Cost | Free (core) |
| Scalability | High inside React apps |
| Team familiarity | Very common |

**Pros:** a large set of ready-made components; fast prototyping.

**Cons:**

- React-only, so it can't style `.astro` pages.
- Its CSS-in-JS theming competes with SCSS.
- The "Material" look is instantly recognizable.
- Content pages get heavier bundles.

### Option C: Tailwind CSS + shadcn/ui

| Dimension | Assessment |
|---|---|
| Complexity | Low–Medium |
| Cost | Free |
| Scalability | High |
| Team familiarity | Very popular |

**Pros:** fast to build with; shadcn components are copied into your repo, are built on Radix, and are themed through CSS variables.

**Cons:** utility classes replace SCSS, which drops your SCSS goal; it's a very common portfolio look.

## Trade-off Analysis

A small design system built on headless primitives is the only option that styles `.astro` pages, React and (through the tokens) React Native consistently. It also demonstrates more than configuring MUI: tokens, theming, accessibility and packaging.

MUI is still a fine choice *inside* an individual `/play` app if you want to show it off there. If the design system starts blocking feature work, Option C is the fallback.

## Consequences

- **Easier:** a distinctive brand; runtime themes; consistency across web and mobile.
- **Harder:** you build and document roughly 10–15 components yourself, so a component workshop such as Storybook becomes worthwhile.
- **Revisit:** if UI work takes up most of your time for more than one phase.

## Action Items

1. [ ] Create `packages/tokens` with a build script (hand-written or Style Dictionary) that outputs the CSS variables and the React Native theme.
2. [ ] Ship three themes: `light`, `dark` and one playful theme (a cat theme?).
3. [ ] Create `packages/ui` with SCSS mixins and breakpoints and the first components: Button, Link, Card, Tag, Stack/Grid, Dialog, Menu, Tabs, Tooltip, Toast and ThemeSwitcher.
4. [ ] Add Storybook with its accessibility addon, and add the token contrast test to CI.
