# Workspace 1a — active document indicators

Candidate, not yet deployed. User screenshots after Typography 1 show the editor with Graphite and the Polish save confirmation. Menlo rendering and persistence after a full restart are not independently established by those screenshots.

Scope: paint-only Lua extension. Active document tabs get an inset 2 pt bottom indicator, drawn after the existing tab renderer. The current file in the project sidebar gets a 2 pt leading indicator and, where not already selected/hovered, a theme-aware background. Existing tab names, unsaved-file display, close hit targets, drag/drop, keyboard commands, selection, sidebar icons and hover behavior remain delegated to the original methods. Uses live style colors and guards narrow/short frames. No new UI strings. No changes to the status bar yet. Custom SDL rendering is not native AppKit or proof of accessibility.

Baseline: Lite XL v2.1.8 core/node.lua Git blob 6327257d15357861fc5774c138649e2e078b9301 and plugins/treeview.lua Git blob 63c0fd46fc5087ad615771741389371f8cd6eb84. Installer checks those files and app identity/version. It creates only foxik_workspace_chrome.lua in the existing user plugins directory and refuses to replace modified files. Rollback moves exact plugin to local Trash. No native compile, app bundle changes or signed channel publication.

Actual Linux evidence: Lua syntax PASS, Python ASCII syntax PASS, 25 mocked rendering/delegation assertions PASS (active/inactive, drag preview, narrow frames, scale, live palette change, selected/hovered sidebar item, file switch), 9 installer fixture checks PASS (install, repeat, rollback, repeat rollback, reinstall, local modification, symlink, preference preservation). macOS runtime layout, integration, appearance, contrast, keyboard and VoiceOver remain pending. No new app or DMG.

Installer SHA-256: e58df8092ac70bcf650e50a4d40ebb606a016c2a2e039611695ec526b2eb239b.

HIG reference: https://developer.apple.com/design/human-interface-guidelines/sidebars ; https://developer.apple.com/design/human-interface-guidelines/the-menu-bar
