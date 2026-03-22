---
estimated_steps: 3
estimated_files: 1
skills_used: []
---

# T01: Add zone-aware tap navigation to Reader.vue handleGesture

**Slice:** S01 — Tap zone page navigation
**Milestone:** M001

## Description

Modify the `handleGesture()` method in `Reader.vue` to detect which horizontal zone a short tap lands in and dispatch `prev()`, `next()`, or `toggleToolbar()` accordingly. Add the `tapToNavigate` boolean to `ereaderSettings` defaults so S02 can wire a settings toggle later.

This is a ~15-line change in one file. The existing short-tap branch (`touchDistance < 30`) currently always calls `toggleToolbar()`. We replace that with zone detection: left 25% → `prev()`, right 25% → `next()`, center 50% → `toggleToolbar()`.

## Steps

1. In `Reader.vue` data, add `tapToNavigate: true` to the `ereaderSettings` object (after the existing properties like `spread`, around line 148-155). The existing `initEreaderSettings()` and `settingsUpdated()` methods already handle persistence of all `ereaderSettings` keys to localStorage — no additional persistence code needed.

2. In `handleGesture()`, find the `if (touchDistance < 30)` block (around line 404). The current code is:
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
   Replace the `else` block with:
   ```js
   } else if (this.ereaderSettings.tapToNavigate) {
     const ratio = this.touchstartX / screen.width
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

3. Verify the change with grep checks and visual code inspection.

## Must-Haves

- [ ] `tapToNavigate: true` in `ereaderSettings` data defaults
- [ ] Zone detection uses `this.touchstartX / screen.width` (matching existing `screenX` usage)
- [ ] Left ≤0.25 calls `this.prev()`, right ≥0.75 calls `this.next()`, center calls `this.toggleToolbar()`
- [ ] Zone logic gated by `this.ereaderSettings.tapToNavigate`
- [ ] `showSettingsModal` close behavior unchanged (still first in the if-chain)
- [ ] Swipe branch (touchDistance ≥ 60) completely untouched

## Verification

- `grep -q "tapToNavigate" /tmp/abs-app/components/readers/Reader.vue` — setting added
- `grep -q "0.25" /tmp/abs-app/components/readers/Reader.vue` — left zone threshold
- `grep -q "0.75" /tmp/abs-app/components/readers/Reader.vue` — right zone threshold
- `grep -q "screen.width" /tmp/abs-app/components/readers/Reader.vue` — correct denominator
- Visual inspection: the swipe branch (`touchDistanceX < 60`) is unchanged

## Inputs

- `/tmp/abs-app/components/readers/Reader.vue` — existing Reader component with `handleGesture()` and `ereaderSettings`

## Expected Output

- `/tmp/abs-app/components/readers/Reader.vue` — modified with `tapToNavigate` setting and zone-aware tap logic in `handleGesture()`
