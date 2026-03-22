# M001: Tap Zone Navigation

**Gathered:** 2026-03-22
**Status:** Ready for planning

## Project Description

Adding tap-to-navigate zones to the audiobookshelf-app ereader. The upstream app (github.com/advplyr/audiobookshelf-app) is a Nuxt 2 + Capacitor hybrid mobile app. The ereader supports swipe gestures for page navigation; this adds left/right tap zones as an additional navigation method.

## Why This Milestone

The ereader currently requires swipe gestures to turn pages. Tap zones are the standard navigation method in dedicated ereader apps (Kindle, Apple Books). Adding them makes the reading experience feel natural on mobile without removing swipe support.

## User-Visible Outcome

### When this milestone is complete, the user can:

- Tap the left edge of the screen to go back a page while reading any ebook format
- Tap the right edge to go forward a page
- Tap the center to toggle the toolbar (unchanged behavior)
- Enable/disable tap navigation from the ereader settings modal

### Entry point / environment

- Entry point: Open any ebook in the audiobookshelf-app reader
- Environment: Capacitor mobile app (iOS/Android) or Nuxt dev server in browser
- Live dependencies involved: none — all changes are client-side UI

## Completion Class

- Contract complete means: tap zones dispatch prev/next correctly, settings toggle persists, swipe still works
- Integration complete means: works across epub, mobi, comic, PDF reader components
- Operational complete means: none — no server/lifecycle concerns

## Final Integrated Acceptance

To call this milestone complete, we must prove:

- Tapping left/right zones navigates pages in at least epub and one other format
- Center tap toggles toolbar
- Swipe navigation still works
- Settings toggle enables/disables tap zones and persists across reader sessions

## Risks and Unknowns

- **Epub gesture conflict** — epubjs may intercept tap events before Reader.vue's handler. The existing code skips swipe nav for epub (`if (!this.isEpub)`) but touch events are still emitted. Need to verify tap events reach the handler.

## Existing Codebase / Prior Art

- `components/readers/Reader.vue` — Parent reader shell. Handles all touch events, dispatches `prev()`/`next()` to child components. `handleGesture()` is the key method to modify.
- `components/readers/EpubReader.vue` — Epub reader using epubjs. Has own `prev()`/`next()` methods. Emits `touchstart`/`touchend` events.
- `components/readers/ComicReader.vue` — Comic reader, `prev()`/`next()` expected.
- `components/readers/MobiReader.vue` — Mobi reader, `prev()`/`next()` expected.
- `components/readers/PdfReader.vue` — PDF reader, `prev()`/`next()` expected.
- `strings/en-us.json` — Localization strings. Follow `LabelNavigateWithVolume` pattern for new strings.

> See `.gsd/DECISIONS.md` for all architectural and pattern decisions.

## Relevant Requirements

- R001-R004 — Core tap zone navigation (S01)
- R005-R008 — Settings toggle and localization (S02)

## Scope

### In Scope

- Tap zone detection in Reader.vue's handleGesture method
- 25/50/25 left/center/right zone proportions
- Settings toggle using existing ereaderSettings pattern
- Localized string for the setting label
- All four reader types (epub, mobi, comic, PDF)

### Out of Scope / Non-Goals

- Configurable zone proportions (always 25/50/25)
- Visual feedback on tap (no flash, ripple, or highlight)
- Changing swipe behavior
- Any server-side changes

## Technical Constraints

- Must work within existing Nuxt 2 / Vue 2 component patterns
- Touch handling lives in Reader.vue, not in child components
- Epub reader emits touch events but Reader.vue currently skips swipe nav for epub — tap zones should work for epub too
- Settings stored as JSON in localStorage under `ereaderSettings` key

## Integration Points

- `Reader.vue` ↔ child reader components via `prev()`/`next()` method calls
- `Reader.vue` ↔ `localStorage` via `ereaderSettings` key
- `strings/en-us.json` for localized labels

## Open Questions

- Will epubjs internal gesture handling interfere with tap zone navigation? Current code emits touch events from epub, so likely fine, but needs verification during implementation.
