# S02: Tap navigation settings toggle

**Goal:** User can enable/disable tap zone navigation from the ereader settings modal, with the preference persisting across sessions.
**Demo:** Open settings modal → tap navigation toggle is visible → toggling it off disables tap zones → reloading preserves the choice.

## Must-Haves

- Toggle row for `tapToNavigate` in the settings modal using the existing `onOffToggleButtonItems` pattern
- `LabelNavigateWithTap` localization string in `strings/en-us.json`

## Verification

- `grep -q "LabelNavigateWithTap" strings/en-us.json`
- `grep -q "tapToNavigate" components/readers/Reader.vue && grep -c "onOffToggleButtonItems" components/readers/Reader.vue | grep -q "3"`

## Tasks

- [x] **T01: Add tap navigation toggle to settings modal and localization string** `est:15m`
  - Why: Completes the entire slice — wires the UI toggle and adds the localized label
  - Files: `components/readers/Reader.vue`, `strings/en-us.json`
  - Do: (1) Add `"LabelNavigateWithTap": "Navigate with tap zones"` to `strings/en-us.json` near line 202 alongside other `LabelNavigateWith*` entries. (2) In `Reader.vue`, add a toggle row after the `keepScreenAwake` row (after line 120), copying the exact pattern: a `div.flex.items-center.mb-6` containing a `div.w-32` with `<p class="text-sm">{{ $strings.LabelNavigateWithTap }}</p>` and a `<ui-toggle-btns v-model="ereaderSettings.tapToNavigate" name="tap-navigate" :items="onOffToggleButtonItems" @input="settingsUpdated" />`.
  - Verify: `grep -q "LabelNavigateWithTap" strings/en-us.json && grep -q "ereaderSettings.tapToNavigate" components/readers/Reader.vue && test $(grep -c "onOffToggleButtonItems" components/readers/Reader.vue) -eq 3`
  - Done when: All three grep checks pass — string exists, toggle bound to tapToNavigate, three toggle instances in Reader.vue

## Files Likely Touched

- `components/readers/Reader.vue`
- `strings/en-us.json`
