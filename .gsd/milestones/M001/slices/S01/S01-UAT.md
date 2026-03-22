# S01: Tap zone page navigation — UAT

**Milestone:** M001
**Written:** 2026-03-22

## UAT Type

- UAT mode: artifact-driven
- Why this mode is sufficient: Changes are purely in handleGesture() logic — code inspection confirms correct branching. Runtime testing requires a device/browser with touch events.

## Preconditions

- audiobookshelf-app dev server running
- An ebook loaded in the reader (any format: epub, mobi, comic, PDF)
- Browser dev tools open to simulate touch events (or use a touch-capable device)

## Smoke Test

Tap the right edge of the screen while reading an epub — the page should advance forward silently.

## Test Cases

### 1. Right zone navigates forward

1. Open any ebook in the reader
2. Tap within the right 25% of the screen (short tap, no drag)
3. **Expected:** Page advances to next page silently, no toolbar appears

### 2. Left zone navigates backward

1. Navigate to page 2 or later
2. Tap within the left 25% of the screen
3. **Expected:** Page goes back to previous page silently

### 3. Center zone toggles toolbar

1. Tap in the center 50% of the screen
2. **Expected:** Toolbar toggles visible/hidden (same as before this change)

### 4. Swipe still works

1. Swipe left across the screen
2. **Expected:** Page advances forward (swipe behavior unchanged)
3. Swipe right across the screen
4. **Expected:** Page goes backward

### 5. Works across reader types

1. Open an epub — tap right edge → page forward
2. Open a PDF — tap right edge → page forward
3. Open a comic/CBZ — tap right edge → page forward
4. **Expected:** Zone navigation works identically in all formats

## Edge Cases

### Tap exactly on 25% boundary

1. Tap at exactly 25% of screen width from left edge
2. **Expected:** Navigates to previous page (ratio ≤ 0.25 triggers prev)

### Very fast repeated taps

1. Tap right edge rapidly 5 times
2. **Expected:** Advances 5 pages without errors or missed taps

### Settings modal open

1. Open the settings modal
2. Tap the right edge
3. **Expected:** Settings modal closes (showSettingsModal check runs first in the if-chain)

## Failure Signals

- Tapping left/right edges toggles toolbar instead of navigating → zone logic not reached
- Swipe navigation broken → swipe branch was accidentally modified
- Console errors on tap → handleGesture threw an exception

## Not Proven By This UAT

- Settings toggle UI (S02 scope)
- localStorage persistence of tapToNavigate preference (S02 scope)
- Localized label string (S02 scope)

## Notes for Tester

- The `tapToNavigate` setting defaults to `true` with no UI to disable it yet. To test disabled behavior, manually set `this.ereaderSettings.tapToNavigate = false` in browser console — center taps should then always toggle toolbar regardless of position.
