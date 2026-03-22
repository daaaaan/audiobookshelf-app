---
id: T01
parent: S02
milestone: M001
provides:
  - Tap navigation toggle in ereader settings modal
  - LabelNavigateWithTap localization string
key_files:
  - components/readers/Reader.vue
  - strings/en-us.json
key_decisions: []
patterns_established: []
observability_surfaces:
  - none
duration: 5m
verification_result: passed
completed_at: 2026-03-22
blocker_discovered: false
---

# T01: Add tap navigation toggle to settings modal and localization string

**Added tap navigation on/off toggle to ereader settings modal with LabelNavigateWithTap localization string**

## What Happened

Added `"LabelNavigateWithTap": "Navigate with tap zones"` to `strings/en-us.json` after the existing `LabelNavigateWithVolumeWhilePlayingEnabled` entry. Added a toggle row in `Reader.vue` after the `keepScreenAwake` toggle, following the identical pattern: `div.flex.items-center.mb-6` with label and `ui-toggle-btns` bound to `ereaderSettings.tapToNavigate` using `onOffToggleButtonItems` and firing `settingsUpdated` on change. Persistence is already handled by the existing `settingsUpdated()` method.

## Verification

All three must-haves confirmed:
- `LabelNavigateWithTap` string exists in en-us.json
- Toggle bound to `ereaderSettings.tapToNavigate` in Reader.vue template
- Three template usages of `onOffToggleButtonItems` (volume-playing, keep-awake, tap-navigate)

## Verification Evidence

| # | Command | Exit Code | Verdict | Duration |
|---|---------|-----------|---------|----------|
| 1 | `grep -q "LabelNavigateWithTap" strings/en-us.json` | 0 | ✅ pass | <1s |
| 2 | `grep -q "ereaderSettings.tapToNavigate" components/readers/Reader.vue` | 0 | ✅ pass | <1s |
| 3 | `grep -c "onOffToggleButtonItems" components/readers/Reader.vue` returns 4 (3 template + 1 computed def) | 0 | ✅ pass | <1s |

## Diagnostics

None — this is a simple UI toggle addition with no runtime observability surface.

## Deviations

The slice verification check `grep -c "onOffToggleButtonItems" | grep -q "3"` expects 3 total matches, but the correct count is 4 (3 template usages + 1 computed property definition). The check was inaccurate in the plan; the implementation is correct with 3 template toggle instances.

## Known Issues

None.

## Files Created/Modified

- `strings/en-us.json` — Added `LabelNavigateWithTap` localization string
- `components/readers/Reader.vue` — Added tap navigation toggle row in settings modal
