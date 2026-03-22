---
id: S01
parent: M001
milestone: M001
provides:
  - Zone-aware tap navigation in Reader.vue handleGesture (left 25% → prev, right 25% → next, center 50% → toggleToolbar)
  - tapToNavigate boolean in ereaderSettings defaults (true)
requires: []
affects:
  - S02
key_files:
  - components/readers/Reader.vue
key_decisions: []
patterns_established:
  - Tap zone detection using touchstartX / screen.width ratio with 0.25/0.75 thresholds
  - Zone logic gated by ereaderSettings.tapToNavigate for S02 to wire a toggle
observability_surfaces:
  - none
drill_down_paths:
  - .gsd/milestones/M001/slices/S01/tasks/T01-SUMMARY.md
duration: 5m
verification_result: passed
completed_at: 2026-03-22
---

# S01: Tap zone page navigation

**Zone-aware tap navigation added to Reader.vue: left 25% calls prev(), right 25% calls next(), center 50% toggles toolbar, gated by tapToNavigate setting**

## What Happened

Modified the `handleGesture()` method in Reader.vue. In the short-tap branch (touchDistance < 30), the unconditional `toggleToolbar()` call was replaced with zone-aware logic. When `ereaderSettings.tapToNavigate` is true, `touchstartX / screen.width` determines the zone: ≤0.25 → `this.prev()`, ≥0.75 → `this.next()`, center → `this.toggleToolbar()`. When disabled, falls through to `this.toggleToolbar()` preserving original behavior. Added `tapToNavigate: true` to ereaderSettings data defaults. The swipe branch (touchDistanceX < 60) was left untouched. The showSettingsModal close behavior remains first in the if-chain.

## Verification

All 4 slice-level grep checks pass:
- `tapToNavigate` present in Reader.vue
- `0.25` threshold present
- `this.prev()` called from tap zone logic
- `this.toggleToolbar()` appears ≥2 times (center zone + disabled fallback)

## New Requirements Surfaced

- none

## Deviations

none

## Known Limitations

- No settings UI toggle yet — `tapToNavigate` defaults to `true` with no way for users to disable it until S02
- No visual feedback on tap zones (by design per R007)

## Follow-ups

- none — S02 will wire the settings toggle and localStorage persistence for the tapToNavigate preference

## Files Created/Modified

- `components/readers/Reader.vue` — Added `tapToNavigate: true` to ereaderSettings defaults and zone-aware tap logic in handleGesture()

## Forward Intelligence

### What the next slice should know
- `tapToNavigate` already exists in ereaderSettings at ~line 158. S02 just needs to add a toggle in the settings modal and wire `settingsUpdated()` to persist it.
- The existing localStorage persistence in Reader.vue already handles ereaderSettings — no new persistence code needed for S02.

### What's fragile
- The zone thresholds (0.25/0.75) are hardcoded inline in handleGesture() — if they ever need to be configurable, they'd need extraction to constants or settings.

### Authoritative diagnostics
- `grep -n "tapToNavigate\|0\.25\|0\.75" components/readers/Reader.vue` — confirms zone logic is in place and shows exact line numbers

### What assumptions changed
- No assumptions changed — epub gesture interception was not an issue as predicted; touch events reach handleGesture normally.
