# ADR-0012: Cat-care mobile app with Expo (React Native)

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

A mobile app for you and your wife to manage your cats:

- profiles;
- feeding;
- medication;
- vet visits;
- weight tracking;
- reminders.

The first audience is one household (two users); a public release is optional. Health and household data are private.

React Native's own documentation recommends starting new apps with a framework such as Expo.

## Decision

- **Expo** (managed workflow, Expo Router, strict TypeScript) in `apps/mobile`.
- **Shared code:** `packages/schemas`, `packages/api-client` and `packages/tokens`, the same packages the web uses.
- **Data:**
  - Lives in the main API (`/v1/households`, `/v1/cats`, …).
  - Access is limited to members of the household (ADR-0011).
  - The app authenticates with bearer tokens kept in secure storage.
- **Reminders:** local notifications scheduled on the device, so no push server is needed at first.
- **Offline:**
  - Reads come from a persisted TanStack Query cache.
  - At first, writes need a connection; an offline queue for writes can come later if needed.
- **Photos:**
  - Stored in object storage (for example Cloudflare R2) behind signed URLs.
  - EXIF metadata is stripped on upload.
- **Platforms:** iOS and Android (owner decision, 2026-12-07).
- **Builds and distribution:**
  - **iOS:** build locally on your wife's Mac with Xcode, using `npx expo run:ios` or `eas build --local`. Local builds also save your EAS cloud-build quota.
    - A free Apple ID can install development builds on your own iPhones, but each install expires after 7 days.
    - Once the app is in daily use, join the Apple Developer Program (about $99 a year) for TestFlight or ad hoc builds that don't expire.
  - **Android:** sideloading an APK is free. Either a local build or EAS internal distribution works.
  - **App stores:** only if you go public. Google Play has a one-time fee of about $25.
- **Languages:** uses the shared i18n setup (`expo-localization` plus the message catalogs from ADR-0015). Ship the languages your household uses first.
- **Optional link to the website:**
  - Each cat has a `public` flag.
  - When it is on, a `/cats` gallery on the website shows only the cat's name, photo and fun facts.
  - Health data and locations are never shown.

## Options Considered

| Dimension | Expo (chosen) | React Native CLI (bare) | PWA | Flutter |
|---|---|---|---|---|
| Setup effort | Low | High | Lowest | Medium |
| Shares TypeScript code with the web and API | Yes | Yes | Yes (most of it) | No (Dart) |
| Native features (notifications, camera) | Yes, via Expo modules | Yes | Limited on iOS | Yes |
| Build and distribution | EAS cloud builds | Xcode / Android Studio | A URL, or install to the home screen | Flutter tooling |
| Demonstrates React Native | Yes | Yes | No | No |

A PWA would be the cheapest way to get "an app on our phones". You specifically want to demonstrate React Native, though, and Expo is the lowest-friction way to do that well.

## Consequences

- **Easier:**
  - Types and the API client are shared with the web.
  - You have a Mac for local iOS builds, and EAS cloud builds remain a backup.
- **Harder:** configuring Metro in the monorepo, and app-store logistics if you ever go public.
- **Revisit:** if offline editing becomes important (consider a sync engine), or if you publish publicly. A public release needs a privacy policy, store review and in-app account deletion.

## Action Items

1. [ ] Scaffold `apps/mobile` with Expo Router, and confirm that Metro resolves the workspace packages.
2. [ ] Model households, members, cats and events in the API (ADR-0009), with access based on household membership.
3. [ ] Implement local reminder scheduling.
4. [ ] Set up EAS Build profiles (`development`, `preview`, `production`), local iOS builds on the Mac, and an internal distribution flow to both your phones.
5. [ ] Enroll in the Apple Developer Program once the 7-day re-installs get in the way of daily use.
