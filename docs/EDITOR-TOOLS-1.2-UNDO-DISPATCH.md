# Editor Tools 1.2 — isolate Undo/Redo shortcut dispatch

User reported that Editor Tools 1.1 did not resolve Undo going back to the initial document state. Verified the menu registers Cmd+Z and Cmd+Y as Cocoa key equivalents while Lite XL v2.1.8 also binds these shortcuts. Actual duplicate event delivery on macOS is not yet demonstrated.

Candidate removes only the two Cocoa key equivalents, leaves clickable native Undo/Redo menu items, and delegates keyboard shortcuts to Lite XL. Adds Cmd+Shift+Z as a Redo alias without removing Cmd+Y. Retains the 1.1 line-operation undo-group isolation. Adds local in-memory diagnostic log entries for Undo/Redo invocation origin (menu vs keymap/other) and before/after stack indices; never logs document text, names or paths through this diagnostic. No time-based debouncing or suppression of separate intentional actions. Temporary tradeoff: native Undo/Redo items no longer display the keyboard equivalents.

Actual Linux evidence: 24 full-menu mock assertions including PL/EN and one dispatch per mocked action, 27 prior undo-group simulation assertions rerun, 8 installer fixtures (install, repeat, rollback, repeat, reinstall, local modification, symlink, unknown tools refusal), Python ASCII compilation and Lua syntax PASS. Actual Cocoa/SDL event dispatch and document runtime remain unverified.

Installer changes only the known native menu Lua file, requires exact installed Editor Tools 1.1, pinned document engine and verified native menu receipt. Rollback restores exact previous menu. No new app, native compile, network use by installer or signed channel changes. SHA-256 1af693459270a42dca7d37e14b3335164ba8fe21552ac3430bc739657d25969d.
