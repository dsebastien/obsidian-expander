# Release Notes

## 1.2.1 (2026-12-15)

### Fixed

- Lists keep their bullets when you export a note to PDF. The plugin's styles reset some of Obsidian's own styles. Now they apply only to the plugin itself.

## 1.2.0 (2026-09-28)

### Fixed

- **Unsaved replacement edits are no longer lost.** Adding or removing a scanned folder, or adding, deleting or moving a replacement, used to redraw the settings and silently drop the edits you had not saved yet. They now stay on screen, still unsaved, with Save available.
- **A deleted replacement can no longer come back.** Clicking Save while a delete was still being written could write the deleted key back, where it kept expanding in your notes. Saves and list changes now happen one at a time.
- **Invalid keys are never stored.** Adding, deleting or moving a replacement saves the whole list, and could store a key that Save would have refused (not kebab-case, or a duplicate). These actions now stop and tell you which key to fix first.

## 1.1.1 (2026-09-28)

### Bug Fixes

- **plugin:** keep the support block from stacking on every settings refresh

## 1.1.0 (2026-09-23)

### Features

- **build:** fail the build on a lockfile the catalog review cannot parse
- **build:** make the rule floor check that it is still wired in
- **build:** refuse commits that loosen the rules instead of fixing the finding

### Bug Fixes

- **build:** exclude bun-types alongside @types/bun from the release-age gate
- **build:** harden the release path from the template
- **build:** rebuild versions.json from the published releases
- **deps:** move the fast-uri override off the vulnerable line

## 1.0.0 (2026-08-28)

### ⚠ BREAKING CHANGES

- **plugin:** minAppVersion is now 1.13.0 (was 1.8.7). The settings pane
  uses the declarative settings API introduced in Obsidian 1.13.

* getSettingDefinitions() replaces display(): 2 toggles as declared controls,
  the 2 folder lists as native type 'list' groups (framework delete resolving
  entries BY VALUE from the live array; the add control keeps its inline
  FolderSuggest search box), the vault-wide replace action and the support
  block as render: rows, everything indexed by the settings search.
* The replacements editor deliberately keeps its draft-plus-Save semantics
  inside a render: row: replacement keys are live the moment they are stored,
  so persisting every keystroke would let a half-typed key match and expand
  text in notes. The Save button now reports success only after the write
  lands, and a failed persist keeps the draft dirty so Save can retry.
* updateSettings becomes the serialized persist-then-commit write path from
  the template: memory is swapped only after saveData() succeeds, and queued
  writes each derive from the previously committed state so overlapping edits
  cannot drop each other. saveSettings is documented as load-time-only.
* Support block and replacements editor rows get block layout via an
  unlayered .setting-item.exp-settings-embed rule (Obsidian's own flex-row
  rule is unlayered, and unlayered CSS beats layered CSS regardless of
  specificity).
* Tests: settings-guard.spec.ts (source-level guard for the two known-fatal
  render patterns) and settings-write.spec.ts (13 behavioral tests: queue,
  rollback, validation, folder-list races; mutation-checked against an
  optimistic commit and an unserialized chain — 3 tests fail under each).
* Docs: README and docs/configuration.md state the 1.13 requirement;
  AGENTS.md gains the declarative-settings section including the
  draft-plus-Save exception.

### Features

- **plugin:** declare the settings tab (Obsidian 1.13 declarative settings)
- **plugin:** show what's new in a tab instead of a modal dialog
- **plugin:** surface support CTAs everywhere users can see them

### Bug Fixes

- **build:** align with the catalog reviewer's archive, ruleset and audit
- **plugin:** harden the settings write paths after adversarial review

## 0.5.0 (2026-07-29)

### Features

- **plugin:** aggregate what's new dialogs across simultaneously updated plugins

## 0.4.0 (2026-07-29)

### Features

- **plugin:** add Knowii community to the what's new dialog and harden it
- **plugin:** add Knowii community to the what's new dialog and harden it

## 0.3.0 (2026-07-27)

### Features

- **plugin:** show a what's new dialog once after plugin updates

## 0.2.3 (2026-07-17)

## 0.2.2 (2026-05-14)

## 0.2.1 (2026-05-13)

## 0.2.0 (2026-05-13)

### Features

- **all:** improved release notes gen
- **all:** updated scripts

## 0.1.0 (2026-01-30)

### Features

- **all:** updated
- **all:** updated release

## 0.0.2 (2026-01-30)

### Features

- **all:** added release and validate scripts

## 0.0.1 (2026-01-29)

### Features

- **all:** add folder suggest to the settings screen
- **all:** added support for file.\* in values
- **all:** added support for updating note properties
- **all:** added validation script
- **all:** better handle completing incomplete expansions
- **all:** first iteration
- **all:** improve settings screen
- **all:** improved property replacements
- **all:** improved settings handling (prevent saving invalid duplicate keys)
- **all:** improves functions
- **all:** shortened the syntax
