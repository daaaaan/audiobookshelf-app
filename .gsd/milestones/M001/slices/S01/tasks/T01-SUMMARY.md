---
id: T01
parent: S01
milestone: M001
provides:
  - Zone-aware tap navigation in Reader.vue handleGesture
  - tapToNavigate setting in ereaderSettings defaults
key_files:
  - components/readers/Reader.vue
key_decisions: []
patterns_established:
  - Tap zone detection using touchstartX / screen.width ratio with 0.25/0.75 thresholds
observability_surfaces:
  - none
duration: 5m
verification_result: passed
completed_at: 2026-03-22
blocker_discovered: false
---

# T01: Add zone-aware tap navigation to Reader.vue handleGesture

**Added tap zone detection to Reader.vue: left 25% → prev(), right 25% → next(), center 50% → toggleToolbar(), gated by tapToNavigate setting**

## What Happened

Modified `handleGesture()` in Reader.vue to replace the unconditional `toggleToolbar()` call in the short-tap branch (touchDistance < 30) with zone-aware navigation. When `ereaderSettings.tapToNavigate` is true, the tap's X position is compared against `screen.width` to determine the zone. Added `tapToNavigate: true` to the ereaderSettings data defaults; existing localStorage persistence handles it automatically.

## Verification

All 4 slice-level grep checks pass. Swipe branch (touchDistanceX < 60) confirmed untouched. showSettingsModal close behavior remains first in the if-chain.

## Verification Evidence

| # | Command | Exit Code | Verdict | Duration |
|---|---------|-----------|---------|----------|
| 1 | `grep -q "tapToNavigate" Reader.vue` | 0 | ✅ pass | <1s |
| 2 | `grep -q "0.25" Reader.vue` | 0 | ✅ pass | <1s |
| 3 | `grep -q "this.prev()" Reader.vue` | 0 | ✅ pass | <1s |
| 4 | `grep -c "this.toggleToolbar()" Reader.vue` returns 2 | 0 | ✅ pass | <1s |

## Diagnostics

- No observability surfaces for this task — pure client-side UI logic with no network calls, logs, or persisted state
- To verify at runtime: `grep -n "ratio\|0\.25\|0\.75" components/readers/Reader.vue` shows zone logic at exact lines
- If tap navigation fails silently, check browser console for errors in `handleGesture()` and confirm `this.ereaderSettings.tapToNavigate` is `true` via Vue devtools

## Deviations

none

## Known Issues

none

## Files Created/Modified

- `components/readers/Reader.vue` — Added `tapToNavigate: true` to ereaderSettings defaults and zone-aware tap logic in handleGesture()
