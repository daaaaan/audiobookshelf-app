# S02 — Research

**Date:** 2026-03-22

## Summary

This is straightforward work. S02 requires adding a toggle row to the existing settings modal in Reader.vue and a localization string to `en-us.json`. The pattern is already established — `keepScreenAwake` uses the exact same `onOffToggleButtonItems` + `ui-toggle-btns` pattern with a boolean value. `tapToNavigate` is already in `ereaderSettings` defaults (line 158) and already persisted via `settingsUpdated()` → `localStorage.setItem`. The only work is: (1) add the UI toggle row in the template, (2) add the `LabelNavigateWithTap` string.

## Recommendation

Follow the `keepScreenAwake` toggle pattern exactly. Add the toggle row after the `keepScreenAwake` row (line ~119-123). Use `onOffToggleButtonItems` for on/off values. Add `LabelNavigateWithTap` to `strings/en-us.json` near the other `LabelNavigateWith*` entries (line ~202).

## Implementation Landscape

### Key Files

- `components/readers/Reader.vue` — Settings modal template (lines 56-125). Add a `ui-toggle-btns` row for `ereaderSettings.tapToNavigate` using `onOffToggleButtonItems`. No script changes needed — `tapToNavigate` already exists in data defaults (line 158), `settingsUpdated()` already persists all ereaderSettings to localStorage (line 350).
- `strings/en-us.json` — Add `"LabelNavigateWithTap": "Navigate with tap zones"` near line 202 alongside other `LabelNavigateWith*` entries.

### Build Order

Single task — both changes are trivial and coupled. Add the string first, then the template row (or simultaneously).

### Verification Approach

1. `grep -n "LabelNavigateWithTap" strings/en-us.json` — string exists
2. `grep -n "tapToNavigate" components/readers/Reader.vue` — appears in both template (v-model) and data defaults
3. `grep -c "onOffToggleButtonItems" components/readers/Reader.vue` — count increases by 1 (from 2 to 3)
4. Manual: open settings modal in dev server → tap navigation toggle visible, toggling it persists across page reload
