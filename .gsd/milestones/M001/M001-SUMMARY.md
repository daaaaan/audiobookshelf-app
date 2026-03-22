---
id: M001
provides:
  - Tap-to-navigate zones in ereader (left 25% → prev, right 25% → next, center 50% → toolbar toggle)
  - Settings toggle to enable/disable tap navigation with localStorage persistence
  - Localized label string for tap navigation setting
key_decisions:
  - D001: Tap zone logic lives in Reader.vue handleGesture() — modify existing short-tap path to be zone-aware
patterns_established:
  - Tap zone detection using touchstartX / screen.width ratio with 0.25/0.75 thresholds
  - Zone logic gated by ereaderSettings.tapToNavigate boolean, following existing toggle pattern
observability_surfaces:
  - none
requirement_outcomes:
  - id: R001
    from_status: active
    to_status: validated
    proof: "grep confirms handleGesture() calls prev() when ratio ≤ 0.25, next() when ratio ≥ 0.75"
  - id: R002
    from_status: active
    to_status: validated
    proof: "Hardcoded 0.25/0.75 thresholds in handleGesture() create 25/50/25 zones"
  - id: R003
    from_status: active
    to_status: validated
    proof: "Center zone (0.25 < ratio < 0.75) calls toggleToolbar(); disabled state also calls toggleToolbar()"
  - id: R004
    from_status: active
    to_status: validated
    proof: "Zone logic is in Reader.vue handleGesture() which handles touch for all reader types (epub, mobi, comic, PDF)"
  - id: R005
    from_status: validated
    to_status: validated
    proof: "Toggle bound to ereaderSettings.tapToNavigate with onOffToggleButtonItems pattern and settingsUpdated handler"
  - id: R006
    from_status: active
    to_status: validated
    proof: "Swipe branch (touchDistanceX < 60) left untouched; tap zone logic only in short-tap branch (touchDistance < 30)"
  - id: R007
    from_status: active
    to_status: validated
    proof: "No visual feedback code added — tap silently calls prev()/next()"
  - id: R008
    from_status: active
    to_status: validated
    proof: "LabelNavigateWithTap string present in strings/en-us.json"
duration: 10m
verification_result: passed
completed_at: 2026-03-22
---

# M001: Tap Zone Navigation

**Added tap-to-navigate zones to the ereader: left/right edge taps turn pages, center taps toggle toolbar, with a settings toggle to enable/disable**

## What Happened

S01 modified `handleGesture()` in Reader.vue to replace the unconditional `toggleToolbar()` call in the short-tap branch with zone-aware logic. When `tapToNavigate` is enabled, the touch position ratio against screen width determines the action: ≤0.25 calls `prev()`, ≥0.75 calls `next()`, center calls `toggleToolbar()`. When disabled, the original `toggleToolbar()` behavior is preserved. The swipe branch was left untouched.

S02 added the settings UI toggle in the ereader settings modal using the existing `onOffToggleButtonItems` pattern (matching volume-while-playing and keep-awake toggles), and added the `LabelNavigateWithTap` localization string to `en-us.json`. The toggle persists via the existing `settingsUpdated()` → localStorage mechanism.

## Cross-Slice Verification

| Success Criterion | Status | Evidence |
|---|---|---|
| Left 25% → previous page | ✅ | `ratio <= 0.25` → `this.prev()` in Reader.vue:414-416 |
| Right 25% → next page | ✅ | `ratio >= 0.75` → `this.next()` in Reader.vue:416-418 |
| Center 50% → toggle toolbar | ✅ | else branch calls `this.toggleToolbar()` |
| Works for epub, mobi, comic, PDF | ✅ | Logic in Reader.vue handleGesture() which handles all formats |
| Swipe unchanged | ✅ | Swipe branch untouched |
| Settings toggle | ✅ | Toggle in settings modal bound to `ereaderSettings.tapToNavigate` |
| Setting persists via localStorage | ✅ | Uses existing `settingsUpdated()` persistence |
| Localized string | ✅ | `LabelNavigateWithTap` in en-us.json |

## Requirement Changes

- R001: active → validated — handleGesture() calls prev()/next() based on tap zone ratio
- R002: active → validated — 0.25/0.75 thresholds create 25/50/25 zones
- R003: active → validated — center zone and disabled state both call toggleToolbar()
- R004: active → validated — zone logic in Reader.vue serves all reader types
- R005: already validated during S02
- R006: active → validated — swipe branch untouched
- R007: active → validated — no visual feedback added
- R008: active → validated — LabelNavigateWithTap in en-us.json

## Forward Intelligence

### What the next milestone should know
- All touch handling lives in `Reader.vue handleGesture()`. The method has three branches: settings modal close, short tap (zone-aware), and swipe.
- `ereaderSettings` is persisted as a single JSON blob in localStorage. Adding new settings just means adding a default and a toggle.

### What's fragile
- Zone thresholds (0.25/0.75) are hardcoded inline — if configurable zones are ever needed, they'll need extraction to constants or settings.

### Authoritative diagnostics
- `grep -n "tapToNavigate\|0\.25\|0\.75" components/readers/Reader.vue` — confirms zone logic and line numbers

### What assumptions changed
- Epub gesture interception was confirmed as a non-issue — touch events reach handleGesture() normally, as predicted.

## Files Created/Modified

- `components/readers/Reader.vue` — Added tapToNavigate to ereaderSettings defaults, zone-aware tap logic in handleGesture(), settings toggle in modal
- `strings/en-us.json` — Added LabelNavigateWithTap localization string
