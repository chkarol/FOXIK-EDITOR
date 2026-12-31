# Native Settings 0.3 — editor theme selector

Status: candidate, macOS acceptance pending. Adds Original, Graphite and Light to the existing native Appearance pane (PL/EN). Retains the working Appearance 1 plugin and its palette persistence API; does not rewrite the signed package or its receipt. Preference file remains the source of truth for existing settings, palette file for theme choice. Save and Cancel remain explicit; if theme selection fails after a preference write, attempt restoration and report an unconfirmed rollback clearly.

Layout: keep native category toolbar and content boundary; 24 pt margins, 12 pt label-control gap, 36 pt row step with 26 pt controls, 228 pt Appearance content pane when theme selector is present. No appearance plugin at runtime: omit the selector. No change to native system appearance, minimap styling or syntax palette definitions.

Evidence: Python syntax and ASCII script verified, Lua syntax verified; 9 existing preference mock cases plus 8 theme integration mock cases pass. Installer simulation verifies failed compilation leaves baseline unchanged, installation, existing settings and palette preservation, idempotency, rollback, reinstall and blocking local modifications. Actual AppKit compilation, layout, VoiceOver, theme persistence and PL/EN runtime still pending. Native Settings 0.2 visual acceptance has not yet been confirmed.

Deployment: in-place local native module update with checked Lua and appearance plugin hashes and native module receipt, ad-hoc signing and previous settings module backup. No changes to main, signed catalog, signing keys, application bundle or documents. The online updater cannot currently install native modules.
