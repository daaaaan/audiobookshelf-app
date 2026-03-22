# M001: Tap Zone Navigation

**Vision:** Add tap-to-navigate zones to the audiobookshelf-app ereader so users can tap the left/right edges to turn pages, with a settings toggle to enable/disable the feature.

## Success Criteria

- Tapping the left 25% of the screen navigates to the previous page
- Tapping the right 25% navigates to the next page
- Tapping the center 50% toggles the toolbar
- Tap navigation works for epub, mobi, comic, and PDF formats
- Swipe navigation continues to work unchanged
- A settings toggle enables/disables tap zone navigation
- The setting persists across reader sessions via localStorage

## Key Risks / Unknowns

- **Epub gesture interception** — epubjs may handle taps internally before Reader.vue sees them. Existing code emits touch events from epub, so likely fine.

## Proof Strategy

- Epub gesture interception → retire in S01 by proving tap zones work for epub reader (touch events reach handleGesture and dispatch prev/next)

## Verification Classes

- Contract verification: code inspection — tap zone logic in handleGesture, settings wiring
- Integration verification: manual testing across reader types in dev server
- Operational verification: none
- UAT / human verification: user tests tap zones on device

## Milestone Definition of Done

This milestone is complete only when all are true:

- Tap zones dispatch prev/next in all four reader types
- Center tap toggles toolbar
- Swipe navigation unaffected
- Settings toggle enables/disables tap zones
- Setting persists in localStorage
- Localized string added for tap navigation label

## Requirement Coverage

- Covers: R001, R002, R003, R004, R005, R006, R007, R008
- Partially covers: none
- Leaves for later: none
- Orphan risks: none

## Slices

- [x] **S01: Tap zone page navigation** `risk:medium` `depends:[]`
  > After this: tapping left/right edges of the screen navigates pages in all reader types, center tap toggles toolbar. Verifiable in dev server browser.

- [x] **S02: Tap navigation settings toggle** `risk:low` `depends:[S01]`
  > After this: user can enable/disable tap navigation from ereader settings modal, preference persists across sessions.

## Boundary Map

### S01 → S02

Produces:
- `Reader.vue` → `handleGesture()` modified with zone-aware tap logic, checks `ereaderSettings.tapToNavigate` boolean
- `Reader.vue` → `ereaderSettings.tapToNavigate` data property (defaults to `true`)

Consumes:
- nothing (first slice)

### S02

Produces:
- `Reader.vue` → settings UI toggle for `tapToNavigate` in settings modal
- `strings/en-us.json` → `LabelNavigateWithTap` localized string
- `Reader.vue` → `settingsUpdated()` persists `tapToNavigate` to localStorage

Consumes from S01:
- `Reader.vue` → `ereaderSettings.tapToNavigate` property and zone-aware `handleGesture()` logic
