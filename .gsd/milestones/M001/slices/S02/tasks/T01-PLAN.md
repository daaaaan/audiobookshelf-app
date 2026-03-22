---
estimated_steps: 2
estimated_files: 2
skills_used: []
---

# T01: Add tap navigation toggle to settings modal and localization string

**Slice:** S02 — Tap navigation settings toggle
**Milestone:** M001

## Description

Add a UI toggle for `tapToNavigate` in the Reader.vue settings modal and the corresponding localization string. The `tapToNavigate` property already exists in `ereaderSettings` defaults (line 158) and is already persisted by `settingsUpdated()` via localStorage. The only work is adding the template row and the string.

## Steps

1. In `strings/en-us.json`, add `"LabelNavigateWithTap": "Navigate with tap zones"` after the `LabelNavigateWithVolumeWhilePlayingEnabled` entry (around line 206). Follow the existing comma-separated JSON format.
2. In `components/readers/Reader.vue`, add a new toggle row immediately after the `keepScreenAwake` toggle block (after line 120, before the closing `</div>` tags). Copy the exact pattern used by `keepScreenAwake`:
   ```html
   <div class="flex items-center mb-6">
     <div class="w-32">
       <p class="text-sm">{{ $strings.LabelNavigateWithTap }}</p>
     </div>
     <ui-toggle-btns v-model="ereaderSettings.tapToNavigate" name="tap-navigate" :items="onOffToggleButtonItems" @input="settingsUpdated" />
   </div>
   ```

## Must-Haves

- [ ] `LabelNavigateWithTap` string exists in `strings/en-us.json`
- [ ] Toggle row in settings modal binds to `ereaderSettings.tapToNavigate` using `onOffToggleButtonItems`
- [ ] Toggle fires `settingsUpdated` on change (persistence already handled by existing code)

## Verification

- `grep -q "LabelNavigateWithTap" strings/en-us.json` — string exists
- `grep -q "ereaderSettings.tapToNavigate" components/readers/Reader.vue` — toggle bound in template
- `test $(grep -c "onOffToggleButtonItems" components/readers/Reader.vue) -eq 3` — three toggle instances (volume-playing, keep-awake, tap-navigate)

## Inputs

- `components/readers/Reader.vue` — contains `ereaderSettings.tapToNavigate` in data defaults and `settingsUpdated()` persistence; needs template toggle row added
- `strings/en-us.json` — contains existing `LabelNavigateWith*` entries; needs `LabelNavigateWithTap` added

## Expected Output

- `components/readers/Reader.vue` — settings modal now includes tap navigation toggle row
- `strings/en-us.json` — contains `LabelNavigateWithTap` localization string
