# Appearance 2b — follow macOS appearance

Candidate: Native Settings 0.4. Add Systemowy / System to the existing native theme selector. Keep current palette and manual selection on upgrade. Opt-in stores a separate local follow-system flag; native AppKit reads NSApplication.effectiveAppearance using best-match Aqua/DarkAqua, and the editor checks once per second while its Lua scheduler runs. Light maps to FOXIK Light, Dark to Graphite. Native window chrome remains inherited from the system even with a manually selected editor palette. Manual palette commands and manual settings leave system mode. Unknown/unavailable native appearance leaves the last palette unchanged. A failed palette write is not retried on every tick.

Reuse the signed Appearance 1 plugin without changing its bytes, package receipt or catalog; patch only the existing settings Lua and native settings module. Existing 24 pt margins, row sizing and native toolbar remain unchanged. Preserve current settings, documents and geometry. Rollback restores prior native module and Lua; the follow-system flag remains inert and last concrete palette remains selected under 0.3. No new app or DMG.

Evidence: Python and Lua syntax PASS. Lua mock: 17 existing preference/theme checks, 14 system-mode checks (opt-in, runtime change, manual override, cancellation, failure, persistence/reload). Installer fixture: 7 checks including failed compile, install/repeat/rollback/reinstall, preference and palette preservation and local-edit refusal. Actual AppKit compilation and live OS appearance change, PL/EN and accessibility still pending. Appearance 2a minimap runtime acceptance not explicitly confirmed.

Installer SHA-256: 38d488030e52f9af29ace3ed18a21895531dd6fe49e6facec33ec32a90012acd.

References: https://developer.apple.com/design/human-interface-guidelines/dark-mode ; https://developer.apple.com/documentation/appkit/nsapplication/effectiveappearance ; https://developer.apple.com/documentation/appkit/nsappearance/bestmatch(from:)
