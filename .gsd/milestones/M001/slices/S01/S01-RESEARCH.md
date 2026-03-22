# S01: Tap Zone Page Navigation — Research

**Date:** 2026-03-22

## Summary

This is straightforward work. The `handleGesture()` method in `Reader.vue` already has a clear short-tap branch (touch distance < 30px) that currently always toggles the toolbar. The modification is surgical: check the tap's X position against screen width zones before deciding whether to call `prev()`, `next()`, or `toggleToolbar()`.

The epub concern from the milestone context is a non-issue for taps. The `!this.isEpub` guard only applies to the swipe branch (distance ≥ 60px). Short taps flow through `handleGesture()` for all reader types because touch events are registered on `document.body` (lines 513-514). Tap zones will work for epub, mobi, comic, and PDF without any per-reader changes.

## Recommendation

Modify the short-tap branch in `handleGesture()` (the `if (touchDistance < 30)` block at line 404) to calculate which zone the tap landed in using `this.touchstartX / window.innerWidth`. Left 25% → `this.prev()`, right 25% → `this.next()`, center 50% → existing toolbar toggle logic. Gate the zone navigation behind `this.ereaderSettings.tapToNavigate` so S02 can wire up the settings toggle.

Add `tapToNavigate: true` to the `ereaderSettings` data object (line 148). The existing `settingsUpdated()` method already persists the entire `ereaderSettings` object to localStorage (line 349), and `initEreaderSettings()` already restores all keys (lines 463-468). No additional persistence code needed.

Single task — this is ~15 lines of changes in one file.

## Implementation Landscape

### Key Files

- `components/readers/Reader.vue` — The only file that changes. Contains `handleGesture()` (line 394), `prev()`/`next()` (lines 384-392), `ereaderSettings` data (line 148), and touch event registration on `document.body` (lines 513-514).

### Exact Change Points

1. **`ereaderSettings` data object** (line 148) — Add `tapToNavigate: true` to the defaults.

2. **`handleGesture()` short-tap branch** (lines 404-411) — Currently:
   ```js
   if (touchDistance < 30) {
     if (this.showSettingsModal) {
       this.showSettingsModal = false
     } else {
       this.toggleToolbar()
     }
     return
   }
   ```
   Replace the `else` block with zone detection:
   ```js
   } else if (this.ereaderSettings.tapToNavigate) {
     const ratio = this.touchstartX / window.innerWidth
     if (ratio <= 0.25) {
       this.prev()
     } else if (ratio >= 0.75) {
       this.next()
     } else {
       this.toggleToolbar()
     }
   } else {
     this.toggleToolbar()
   }
   ```

3. No changes to child reader components — `prev()`/`next()` are already called via `this.$refs.readerComponent.prev()` / `.next()` which works for all reader types.

### Build Order

Single task. Add the `tapToNavigate` property and modify `handleGesture()` in one pass.

### Verification Approach

- **Code inspection:** Confirm zone logic is inside the `touchDistance < 30` branch, gated by `tapToNavigate`.
- **Dev server test:** Run `npm run dev` or `yarn dev`, open an ebook in the browser, tap left/right edges → pages should turn. Tap center → toolbar toggles. This verifies R001, R002, R003.
- **Epub test:** Open an epub specifically — confirms tap events reach `handleGesture()` for epub format (R004 partial — full coverage across all formats is integration verification).
- **Swipe test:** Swipe left/right → still navigates for non-epub formats, confirming R006.
- **No visual indicator:** Taps silently call `prev()`/`next()` with no added UI feedback (R007 — satisfied by omission).

## Constraints

- Must use `window.innerWidth` (not element width) since touch events are on `document.body` and `screenX` coordinates are screen-relative. Actually, `touchstartX` uses `e.touches[0].screenX` — so zone ratio should use `screen.width` or, more reliably, use `e.touches[0].clientX` instead. Need to check: `screenX` is relative to the physical screen, `clientX` is relative to the viewport. For a full-screen mobile app they're nearly identical, but `clientX / window.innerWidth` is the correct pairing. The existing code stores `screenX` — keep using `screenX` and pair with `screen.width` for consistency with existing code, or switch both to `clientX / window.innerWidth`. Recommend keeping `screenX / screen.width` to minimize diff.

## Common Pitfalls

- **screenX vs clientX mismatch** — The existing code uses `e.touches[0].screenX`. Zone ratio must use `screen.width` as denominator, not `window.innerWidth`. Using `window.innerWidth` with `screenX` would produce wrong ratios if the app window doesn't span the full screen width (e.g., split-screen iPad). Since this is a mobile-first Capacitor app that's always full-screen, the difference is negligible in practice, but `screen.width` is the correct match.
