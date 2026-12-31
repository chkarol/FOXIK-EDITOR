# Appearance 1 — candidate
Status: laboratory candidate, not published to signed channel or accepted on macOS.

## Scope
Three commands in the existing PL/EN command palette: Original (exact loaded baseline), Graphite, Light. Graphite and Light define editor surface, sidebar, tab, status, selection, caret, line numbers and syntax colors using the Lite XL style API. Native macOS surfaces remain system-controlled. Keep current appearance by default; choose a theme explicitly. Persist only the palette choice in foxik-editor-palette.txt; no changes to current font, indentation, session, project, native preferences or source documents.

Candidate `appearance-1` targets `foxik_feature_appearance.lua`, format FOXIK-LUA-1, new-file base. Package SHA-256: `8f59f41902827ab813034c12a5b19759fd13a88007c5652f4fd32b30560e6195`. Local maintainer publisher: FOXIK-EDITOR-release-appearance.py, SHA-256 `ea8da5494c17cf351c4191ef69698a8a9ba35362a123ee46b442e0d7deecc099`.

## Recorded laboratory evidence
- Lua syntax check and 29 mocked palette checks: original preserved, both themes, language labels, font untouched, preference write failure, reload and original restoration.
- 114 sRGB WCAG contrast pairs (57 per new palette) at or above 4.5:1; minimum Graphite 4.5339:1, Light 5.1961:1. This is a color-token calculation, not rendered UI/accessibility acceptance.
- 25 tests: actual OpenSSL signature and tamper rejection, existing update engine install/rollback/accept in isolated profile, Git transaction mock with stale-head refusal.
- Real macOS appearance, keyboard, VoiceOver, minimap, startup persistence and project-specific configurations remain pending. Native Settings 0.2 runtime geometry not yet explicitly accepted. Automatic system appearance tracking and native settings theme selector are not implemented in this candidate.

## Release gate
Publisher embeds only the candidate package, verifies configured public key and existing signed catalog, checks accepted relative-path baseline, signs with the existing encrypted private key locally and publishes the package and signed catalog in a single non-force main ref update. No change until explicit --publish. New catalog sequence increments, expires in 30 days. Key never leaves the Mac. No automatic publication from assistant or CI. Publishing is distinct from installation; use the existing online update menu, restart, test, then accept. Rollback removes the new plugin, leaving prior relative-path feature unchanged. Retain the verified previous state and do not accept prematurely.

Future: integrate the selected palette into native Settings > Appearance using the same single palette choice, add genuine system appearance synchronization and test the complete UI. Preserve measured spacing tokens and do not sacrifice Sublime-like editing density.

Reference: https://developer.apple.com/design/human-interface-guidelines/dark-mode ; https://developer.apple.com/design/human-interface-guidelines/color ; https://developer.apple.com/design/human-interface-guidelines/accessibility
