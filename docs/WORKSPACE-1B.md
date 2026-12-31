# Workspace 1b — status bar localization

Candidate. Scope narrowed to the known untranslated built-in status labels (spaces, tabs, lines, files and line/column tooltip). Reuse original styled text and existing status-view item predicates, commands, layout and hit testing; translate only exact labels in the respective item, not arbitrary strings or document names. Polish grammatical plural forms; follow the current PL/EN setting on each render. Keep LF/CRLF and numeric position unchanged. No claim of full application localization, tab redesign or new native SF Symbols in this patch.

Pinned upstream baseline: Lite XL v2.1.8 core/statusview.lua Git blob af4ff0f899af96c1c103fc001a690a524d031d97. Installer requires known preferences module v0.4 or v0.5 and creates only foxik_status_labels.lua. Refuses existing modified plugin, verifies app version and baseline, supports rollback to Trash. Separate from Workspace 1a; no native compilation or signed catalog modification.

Actual Linux evidence: texluac syntax PASS, Python compile and ASCII output PASS, 46 Lua mock assertions PASS (PL/EN switch, plural forms, labels, preservation of original style, data, commands and predicate), 9 installer fixture checks PASS (install, repeat, rollback, repeat rollback, reinstall, local edits, symlink, preference preservation). macOS runtime layout, narrow window, PL/EN, accessibility pending. Workspace 1a actual visual acceptance not explicitly confirmed.

Installer SHA-256: ba64c05c650741a3ca51ee1a50b7dbe191fb3c42006f958575aea68c92fc649f.
