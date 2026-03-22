# Project

## What This Is

A fork/modification of the audiobookshelf-app (Nuxt/Capacitor mobile app) to add tap-to-navigate zones to the ereader. The upstream app supports swipe gestures for page navigation; this project adds left/right tap zones as an additional navigation method across all ebook formats (epub, mobi, comic, PDF).

## Core Value

Tap left/right edges of the screen to go back/forward a page while reading — the single interaction that makes the ereader feel natural on mobile.

## Current State

M001 complete and verified — all 8 requirements validated. Tap zones navigate pages in all reader types (S01), settings toggle enables/disables with localStorage persistence (S02). Two files modified: `components/readers/Reader.vue` and `strings/en-us.json`.

## Architecture / Key Patterns

- **Framework:** Nuxt 2 + Capacitor (iOS/Android hybrid app)
- **Reader architecture:** `Reader.vue` is the parent shell handling touch events, toolbar, settings. Child reader components (`EpubReader.vue`, `MobiReader.vue`, `ComicReader.vue`, `PdfReader.vue`) handle format-specific rendering and expose `prev()`/`next()` methods.
- **Touch handling:** `Reader.vue` listens for `touchstart`/`touchend` on `document.body` and via `$emit` from child components. `handleGesture()` distinguishes swipes (>60px) from taps (<30px).
- **Settings:** Stored in `localStorage` as `ereaderSettings` JSON. UI uses `ui-toggle-btns` components. Strings localized via `$strings` mapped from `strings/en-us.json`.
- **Epub special case:** epubjs handles its own internal gesture navigation; `Reader.vue` skips swipe prev/next for epub (`if (!this.isEpub)`), but tap zones will work because touch events still bubble up.

## Capability Contract

See `.gsd/REQUIREMENTS.md` for the explicit capability contract, requirement status, and coverage mapping.

## Milestone Sequence

- [x] M001: Tap Zone Navigation — Add tap-to-navigate zones and settings toggle to the ereader
