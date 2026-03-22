# Requirements

## Active

### R001 — Tap zones navigate pages
- Class: core-capability
- Status: active
- Description: Tapping the left 25% of the screen navigates to the previous page; tapping the right 25% navigates to the next page
- Why it matters: Primary feature — the whole point of this project
- Source: user
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: unmapped
- Notes: none

### R002 — Zone proportions 25/50/25
- Class: constraint
- Status: active
- Description: Left tap zone is 25% of screen width, center is 50%, right is 25%
- Why it matters: Matches standard ereader conventions, keeps center zone generous for toolbar toggle
- Source: collaborative
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: unmapped
- Notes: none

### R003 — Center zone preserves toolbar toggle
- Class: core-capability
- Status: active
- Description: Tapping the center 50% of the screen toggles the toolbar, preserving existing behavior
- Why it matters: Users need access to settings, TOC, and back navigation
- Source: user
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: unmapped
- Notes: none

### R004 — Works across all reader types
- Class: core-capability
- Status: active
- Description: Tap zones work for epub, mobi, comic, and PDF readers
- Why it matters: Consistent UX regardless of ebook format
- Source: inferred
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: unmapped
- Notes: Epub may need special handling since epubjs manages its own gestures

### R005 — Settings toggle for tap navigation
- Class: primary-user-loop
- Status: active
- Description: A toggle in the ereader settings modal allows users to enable/disable tap zone navigation
- Why it matters: Some users may prefer swipe-only; respects user preference
- Source: collaborative
- Primary owning slice: M001/S02
- Supporting slices: none
- Validation: unmapped
- Notes: none

### R006 — Coexists with swipe navigation
- Class: constraint
- Status: active
- Description: Swipe gestures continue to work for page navigation alongside tap zones
- Why it matters: Tap zones are additive, not a replacement
- Source: inferred
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: unmapped
- Notes: none

### R007 — No visual feedback on tap
- Class: constraint
- Status: active
- Description: Tap navigation silently turns the page with no visual indicator (flash, ripple, etc.)
- Why it matters: Matches Kindle-style behavior, keeps reading experience clean
- Source: collaborative
- Primary owning slice: M001/S01
- Supporting slices: none
- Validation: unmapped
- Notes: none

### R008 — Localized setting label strings
- Class: quality-attribute
- Status: active
- Description: The tap navigation setting label is added to the string localization system (en-us.json)
- Why it matters: Consistency with existing localized UI strings
- Source: inferred
- Primary owning slice: M001/S02
- Supporting slices: none
- Validation: unmapped
- Notes: none

## Validated

(none yet)

## Deferred

(none)

## Out of Scope

(none)

## Traceability

| ID | Class | Status | Primary owner | Supporting | Proof |
|---|---|---|---|---|---|
| R001 | core-capability | active | M001/S01 | none | unmapped |
| R002 | constraint | active | M001/S01 | none | unmapped |
| R003 | core-capability | active | M001/S01 | none | unmapped |
| R004 | core-capability | active | M001/S01 | none | unmapped |
| R005 | primary-user-loop | active | M001/S02 | none | unmapped |
| R006 | constraint | active | M001/S01 | none | unmapped |
| R007 | constraint | active | M001/S01 | none | unmapped |
| R008 | quality-attribute | active | M001/S02 | none | unmapped |

## Coverage Summary

- Active requirements: 8
- Mapped to slices: 8
- Validated: 0
- Unmapped active requirements: 0
