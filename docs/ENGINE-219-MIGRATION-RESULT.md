# FOXIK Editor 0.3.1 — local migration receipt, 2027-01-01

## Actual user Mac evidence

The initial migration correctly stopped on pending appearance-1. User reported PENDING appearance-1 installed, then accepted through the native Polish update dialog; screenshot confirms acceptance and package moved to Trash. Subsequent helper status: ACCEPTED appearance-1 installed.

Explicit --apply run reported:
- Installed 2.1.8 baseline, exact Project Guard, five native receipts/signatures ARM64, sixteen exact Lua source pins PASS.
- Official pinned 2.1.9 DMG SHA256 and size 4763136, candidate core/architecture/signature PASS.
- Branded 0.3.1 bundle, exact launcher/icon/license/guarded default template, local ad-hoc signature PASS.
- PL/Graphite 33/33 and EN/Light 33/33 isolated branded launcher integration PASS; recent history persistence and legacy temporary symlink sentinel preserved in both.
- PASS: FOXIK 0.3.1 / Lite XL 2.1.9 active; exact previous app and menu retained.
- DONE: no changes to user documents, settings, updater state, keys or catalog; app not launched.
- ROLLBACK: same migration script --rollback after quitting FOXIK.

Record local installation as PASS according to the actual receipt, not final live-profile acceptance. The migration script remains the recovery tool; preserve exact previous app/menu and receipt. No cleanup or additional activation needed. Native update acceptance dialog for the previous release was observed working before migration, not proof of updater UI on the new engine. Prior C7/C8 and updater audit accepted within their tested scope.

## First live acceptance
Launch the existing Applications FOXIK Editor LAB03.app without forcing a different project argument. Confirm previous workspace, open tabs, appearance/font and minimap preferences, and one synthetic edit/save/close cycle, no real document changes. Retain the rollback until accepted. If launch fails or session changes unexpectedly, close app, use migration script --status for read-only diagnosis; do not delete files or run a second --apply. Rollback only after saving work and quitting; may refuse modified pinned files. No further app/profile/keys/catalog changes in this documentation commit.

Remaining work: visible native menu shortcut glyphs without duplicate dispatch, native dialog localization PL/EN with OS-controlled strings documented, safe destructive file operations, accessibility and licensing audit, native updater UI on 2.1.9, then feature development including code folding and Git. Local LAB release only, not public production release. Project Guard retained; trusted projects only pending broader security qualification.
