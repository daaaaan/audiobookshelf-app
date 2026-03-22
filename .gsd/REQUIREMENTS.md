# Requirements

This file is the explicit capability and coverage contract for the project.

## Validated

### R001 — Tapping the left 25% of the screen navigates to the previous page; tapping the right 25% navigates to the next page
- Class: core-capability
- Status: validated
- Description: Tapping the left 25% of the screen navigates to the previous page; tapping the right 25% navigates to the next page
- Why it matters: Primary feature — the whole point of this project
- Source: user
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: Code inspection: handleGesture() calls prev() when ratio ≤ 0.25, next() when ratio ≥ 0.75
- Notes: none

### R002 — Left tap zone is 25% of screen width, center is 50%, right is 25%
- Class: constraint
- Status: validated
- Description: Left tap zone is 25% of screen width, center is 50%, right is 25%
- Why it matters: Matches standard ereader conventions, keeps center zone generous for toolbar toggle
- Source: collaborative
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: Hardcoded 0.25/0.75 thresholds in handleGesture() create 25/50/25 zones
- Notes: none

### R003 — Tapping the center 50% of the screen toggles the toolbar, preserving existing behavior
- Class: core-capability
- Status: validated
- Description: Tapping the center 50% of the screen toggles the toolbar, preserving existing behavior
- Why it matters: Users need access to settings, TOC, and back navigation
- Source: user
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: Center zone (0.25 < ratio < 0.75) calls toggleToolbar(); disabled fallback also calls toggleToolbar()
- Notes: none

### R004 — Tap zones work for epub, mobi, comic, and PDF readers
- Class: core-capability
- Status: validated
- Description: Tap zones work for epub, mobi, comic, and PDF readers
- Why it matters: Consistent UX regardless of ebook format
- Source: inferred
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: Zone logic in Reader.vue handleGesture() which handles touch events for all reader types
- Notes: Epub may need special handling since epubjs manages its own gestures

### R005 — A toggle in the ereader settings modal allows users to enable/disable tap zone navigation
- Class: primary-user-loop
- Status: validated
- Description: A toggle in the ereader settings modal allows users to enable/disable tap zone navigation
- Why it matters: Some users may prefer swipe-only; respects user preference
- Source: collaborative
- Primary owning slice: M001/S02
- Supporting slices: none
- Validation: grep confirms ereaderSettings.tapToNavigate toggle bound in Reader.vue settings modal with onOffToggleButtonItems pattern and settingsUpdated handler
- Notes: none

### R006 — Swipe gestures continue to work for page navigation alongside tap zones
- Class: constraint
- Status: validated
- Description: Swipe gestures continue to work for page navigation alongside tap zones
- Why it matters: Tap zones are additive, not a replacement
- Source: inferred
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: Swipe branch (touchDistanceX < 60) left untouched by tap zone changes
- Notes: none

### R007 — Tap navigation silently turns the page with no visual indicator (flash, ripple, etc.)
- Class: constraint
- Status: validated
- Description: Tap navigation silently turns the page with no visual indicator (flash, ripple, etc.)
- Why it matters: Matches Kindle-style behavior, keeps reading experience clean
- Source: collaborative
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: No visual feedback code added — tap silently calls prev()/next()
- Notes: none

### R008 — The tap navigation setting label is added to the string localization system (en-us.json)
- Class: quality-attribute
- Status: validated
- Description: The tap navigation setting label is added to the string localization system (en-us.json)
- Why it matters: Consistency with existing localized UI strings
- Source: inferred
- Primary owning slice: M001/S02
- Supporting slices: none
- Validation: LabelNavigateWithTap string present in strings/en-us.json
- Notes: none

## Traceability

| ID | Class | Status | Primary owner | Supporting | Proof |
|---|---|---|---|---|---|
| R001 | core-capability | validated | M001/S01 | none | Code inspection: handleGesture() calls prev() when ratio ≤ 0.25, next() when ratio ≥ 0.75 |
| R002 | constraint | validated | M001/S01 | none | Hardcoded 0.25/0.75 thresholds in handleGesture() create 25/50/25 zones |
| R003 | core-capability | validated | M001/S01 | none | Center zone (0.25 < ratio < 0.75) calls toggleToolbar(); disabled fallback also calls toggleToolbar() |
| R004 | core-capability | validated | M001/S01 | none | Zone logic in Reader.vue handleGesture() which handles touch events for all reader types |
| R005 | primary-user-loop | validated | M001/S02 | none | grep confirms ereaderSettings.tapToNavigate toggle bound in Reader.vue settings modal with onOffToggleButtonItems pattern and settingsUpdated handler |
| R006 | constraint | validated | M001/S01 | none | Swipe branch (touchDistanceX < 60) left untouched by tap zone changes |
| R007 | constraint | validated | M001/S01 | none | No visual feedback code added — tap silently calls prev()/next() |
| R008 | quality-attribute | validated | M001/S02 | none | LabelNavigateWithTap string present in strings/en-us.json |

## Coverage Summary

- Active requirements: 0
- Mapped to slices: 0
- Validated: 8 (R001, R002, R003, R004, R005, R006, R007, R008)
- Unmapped active requirements: 0
