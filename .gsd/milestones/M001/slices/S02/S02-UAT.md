# S02: Tap navigation settings toggle — UAT

**Milestone:** M001
**Written:** 2026-03-22

## UAT Type

- UAT mode: artifact-driven
- Why this mode is sufficient: Toggle is a simple UI addition following an established pattern; code inspection confirms wiring

## Preconditions

- Dev server running (`npm run dev`)
- Open any ebook in the ereader
- Tap center of screen to open toolbar, then open settings modal

## Smoke Test

Settings modal contains a "Navigate with tap zones" toggle row with On/Off buttons.

## Test Cases

### 1. Toggle visible in settings

1. Open any ebook
2. Tap center to show toolbar
3. Open settings modal
4. **Expected:** "Navigate with tap zones" label visible with On/Off toggle, defaulting to On

### 2. Toggle disables tap navigation

1. In settings modal, set "Navigate with tap zones" to Off
2. Close settings modal
3. Tap the right 25% of the screen
4. **Expected:** Page does NOT turn — tap is ignored (or toggles toolbar if in center)

### 3. Toggle re-enables tap navigation

1. Open settings, set "Navigate with tap zones" back to On
2. Close settings
3. Tap right 25% of screen
4. **Expected:** Page turns forward

### 4. Setting persists across sessions

1. Set "Navigate with tap zones" to Off
2. Close the reader completely
3. Reopen the same or different ebook
4. Open settings modal
5. **Expected:** Toggle still shows Off

## Edge Cases

### Swipe still works when taps disabled

1. Set tap navigation to Off
2. Swipe left to go forward
3. **Expected:** Page turns — swipe is unaffected by tap toggle

## Failure Signals

- "Navigate with tap zones" label missing from settings modal
- Toggle present but not bound (toggling has no effect on tap behavior)
- Setting resets to On after reopening reader

## Not Proven By This UAT

- That tap zones correctly dispatch prev/next (covered by S01 UAT)
- Behavior on all four reader formats (epub, mobi, comic, PDF) — only toggle presence is verified here

## Notes for Tester

The toggle follows the exact same pattern as "Keep screen awake" and "Navigate with volume while playing" — visually it should look identical.
