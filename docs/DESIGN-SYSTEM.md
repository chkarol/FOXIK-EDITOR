# FOXIK Editor — design system and delivery baseline 0.1

Status: design specification, not a released UI. Current baseline: LAB03 0.3.0, Lite XL 2.1.8, native menus, Open/Save panels, update alerts and signed distribution. Preserve the observed working window restoration and collapsed/pinnable minimap.

## Product direction
Sublime Text = functionality, workflow, density and responsiveness. Apple macOS HIG = visual and interaction language. FOXIK = own identity, orange accent used selectively.

## Workspace
- Primary hierarchy: code editor, project sidebar, document tabs, optional minimap, status bar; no gratuitous dashboard.
- Native window and menu bar; View commands to show/hide sidebar and minimap. Keep keyboard navigation and fast quick-open/palette. Toolbar only for frequently used workspace actions; reserve space for code.
- First fresh launch: target 1100 × 700 pt, centered and clamped to available display; existing sessions retain geometry. No change to existing restoration.
- Typography: system UI fonts, configurable monospaced editor font, current syntax theme retained separately from chrome.
- Appearance: system Light/Dark chrome, semantic colors; optional editor themes, no translucency over source text. Orange brand accent does not replace system focus or status semantics.

## Settings — first native UI milestone
Separate native settings window, reachable from application menu and Cmd+,; AppKit bridge to current preference state, not a second store. Use standard tab/toolbar navigation, labels and native controls; verify symbol availability before implementation.
1. General / Ogólne: language, opening behavior. Candidate symbol gearshape.
2. Editor / Edytor: code font, size, indentation, line spacing, whitespace. Candidate symbol text.alignleft.
3. Appearance / Wygląd: appearance, editor theme, tabs, minimap. Candidate symbol paintbrush.
4. Files & Projects / Pliki i projekty: existing limits and project behavior. Candidate symbol folder.
5. Updates / Aktualizacje: current version, check, status. Candidate symbol arrow.triangle.2.circlepath.
Use only controls backed by implemented behavior. Keep the existing Lua preferences as the single source of truth. If the bridge is unavailable, the existing settings remain usable. Keyboard focus, localized labels, safe close, immediate effects for non-destructive preferences. No automatic theme reset.

## Distribution
Catalog currently signed for the accepted relative-path package; expires 2027-01-30 17:04:03 UTC. Renew with the existing encrypted local private key, strictly increasing sequence, same package hash, compare-and-swap remote blob SHA. No private key or passphrase in GitHub/CI; no unattended signing. A check/reminder can be automated, publishing requires local signature and explicit approval. Keep main/channel unchanged during documentation or design tasks.

## Acceptance
Functional regression: files, tabs, project, palette, minimap, native menu, update install/rollback; PL/EN and Light/Dark; keyboard/pointer, VoiceOver and custom-rendered accessibility limitations; Retina and small windows; no user preferences reset. Record actual runtime results separately from mocks. Avoid new app copies, DMGs and unrelated projects.

References: https://developer.apple.com/design/human-interface-guidelines/designing-for-macos ; https://developer.apple.com/design/human-interface-guidelines/settings ; https://developer.apple.com/design/human-interface-guidelines/toolbars ; https://developer.apple.com/design/human-interface-guidelines/sidebars
