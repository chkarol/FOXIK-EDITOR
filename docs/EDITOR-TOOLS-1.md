# Editor Tools 1 — selected-line operations

Candidate. Add five working commands to native Edit > Line and the command palette: ascending and descending text sort, case-insensitive stable sort, reverse line order, trim trailing spaces/tabs. PL/EN labels, no new hotkeys. Use explicit single selection in a real DocView; expand partial selection to touched lines, excluding the next line if selection ends at its first column. Sorting/reverse require two or more lines; trim allows one. Multiple cursors are not supported in this candidate. Case-insensitive sort uses Lite XL string.ulower and is not locale-aware Polish dictionary sorting. Max 50,000 lines / 2 MiB selection. No implicit whole-document operation or file save. Use engine Doc:replace_cursor, retain internal newline sentinel, reselect changed lines. Engine undo/redo integration still requires real runtime validation.

Baseline: Lite XL v2.1.8 core/doc/init.lua blob 3033c30f267a4dacd19c40a866c0cfa657759a7f; known native menu Lua SHA-256 5a5442461a9246f296339cdd8b5d621215f942e2ceb2f5c9ea4bbaf9fc00d200. In-place installer adds a user plugin and updates exact known menu Lua; verifies native binary receipt, does not recompile or modify the app bundle, settings, documents, signed channel. Known interrupted states retryable; rollback restores original menu bytes and moves only exact plugin to Trash.

Actual Linux evidence: texluac syntax for plugin and menu, Python ASCII syntax, 47 Lua mock assertions (including selection boundaries, no-op, ASCII case-insensitive stability, UTF-8 byte preservation, trim, limits, PL/EN), 11 installer fixture checks (install, repeat, rollback, repeat, reinstall, local edits, symlink, unknown menu and recovery from intermediate states). Unicode lowercasing and actual engine undo/redo were not run in mocks. Native menu/command palette, runtime behavior, accessibility and Workspace 2 acceptance remain pending.

Installer SHA-256: 178964ccf596ddd6076904cf1a619522d4e60f4c0314a751496de071157d6180.

HIG: https://developer.apple.com/design/human-interface-guidelines/the-menu-bar ; https://developer.apple.com/design/human-interface-guidelines/edit-menus
