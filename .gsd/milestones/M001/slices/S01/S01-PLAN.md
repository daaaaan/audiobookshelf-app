# S01: Tap zone page navigation

**Goal:** Tapping left/right edges of the screen navigates pages in all reader types; center tap toggles toolbar.
**Demo:** Open any ebook in dev server browser, tap left 25% → previous page, tap right 25% → next page, tap center → toolbar toggles. Swipe still works.

## Must-Haves

- Zone detection in `handleGesture()` short-tap branch: left 25% → `prev()`, right 25% → `next()`, center 50% → `toggleToolbar()`
- `tapToNavigate: true` added to `ereaderSettings` defaults (S02 will wire the settings toggle)
- Zone logic gated behind `this.ereaderSettings.tapToNavigate`
- Works for all reader types (epub, mobi, comic, PDF) — no per-reader changes needed
- Swipe navigation unaffected (swipe branch is separate from tap branch)
- No visual indicator on tap (silent page turn)

## Verification

- `grep -q "tapToNavigate" /tmp/abs-app/components/readers/Reader.vue` — setting exists in ereaderSettings
- `grep -q "0.25" /tmp/abs-app/components/readers/Reader.vue` — zone thresholds present
- `grep -q "this.prev()" /tmp/abs-app/components/readers/Reader.vue` — prev() called from tap zone logic
- `grep -c "this.toggleToolbar()" /tmp/abs-app/components/readers/Reader.vue` returns >= 2 — center zone and fallback both toggle toolbar

## Tasks

- [ ] **T01: Add zone-aware tap navigation to Reader.vue handleGesture** `est:20m`
  - Why: This is the entire slice — add tap zone detection to the existing short-tap branch and the `tapToNavigate` setting property
  - Files: `/tmp/abs-app/components/readers/Reader.vue`
  - Do: (1) Add `tapToNavigate: true` to the `ereaderSettings` data object at ~line 148. (2) In `handleGesture()` at ~line 404, replace the `else { this.toggleToolbar() }` block inside `if (touchDistance < 30)` with zone detection: when `tapToNavigate` is enabled, compute `ratio = this.touchstartX / screen.width`, then left ≤0.25 → `this.prev()`, right ≥0.75 → `this.next()`, center → `this.toggleToolbar()`. When `tapToNavigate` is disabled, fall through to existing `this.toggleToolbar()`. Use `screen.width` as denominator since existing code uses `screenX`. Keep the `showSettingsModal` close behavior unchanged.
  - Verify: `grep -q "tapToNavigate" /tmp/abs-app/components/readers/Reader.vue && grep -q "0.25" /tmp/abs-app/components/readers/Reader.vue && grep -q "0.75" /tmp/abs-app/components/readers/Reader.vue`
  - Done when: `handleGesture()` short-tap branch dispatches prev/next/toggleToolbar based on tap X position, gated by `tapToNavigate` setting

## Files Likely Touched

- `/tmp/abs-app/components/readers/Reader.vue`
