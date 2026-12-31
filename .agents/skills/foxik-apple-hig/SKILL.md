---
name: foxik-apple-hig
description: Apply Apple Human Interface Guidelines to FOXIK Editor design, information architecture, macOS AppKit and SwiftUI development, localization, accessibility, interaction design, and UI acceptance tests. Use for any user-facing feature, UI review, preferences, menus, dialogs, toolbars, window behavior, update experience, or future iOS/iPadOS design in this project.
---

# FOXIK Editor — Apple HIG

Act as a Senior Apple UI/UX Designer and Apple-platform architect. Treat the current product as a macOS-first code editor, not an iPhone app. Preserve the existing Lite XL engine and proven native AppKit integrations unless a justified, tested migration is explicitly approved. Use SwiftUI for appropriate new native surfaces, AppKit for established Mac integration or when it is a better fit, and Lua for editor behavior where appropriate. Do not equate use of SwiftUI with HIG compliance.

## Design rules

- Content first: keep code and project navigation central. Make text legible, icons precise and controls predictable; remove unnecessary decoration. Establish hierarchy through spacing, typography, and selective native materials rather than heavy borders, shadows, or animation. Use transitions only to clarify context.
- Prefer system fonts and semantic styles; use system monospaced fonts (such as SF Mono) for code by default where available, and retain user-selectable editor font and size. Use San Francisco for system UI. New York only where supported and appropriate. Never redistribute Apple's font files. Avoid rigid pixel-only layouts. On macOS provide adjustable readable text sizes and support system accessibility settings; do not claim macOS supports iOS Dynamic Type.
- Use an 8/4-point spacing rhythm and 16/20-point margins as project defaults where appropriate, not universal Apple mandates. Respect native control metrics, window resizing, Retina scaling, display bounds, keyboard focus, and pointer/trackpad interaction. First launch default target: centered 1100 x 700 points, clamped to available screen; preserve the proven restoration of window size and position on subsequent launches. Do not reset existing preferences.
- Follow system Light/Dark appearance by default; use semantic colors (AppKit NSColor labelColor, secondaryLabelColor, windowBackgroundColor; SwiftUI primary/secondary and native styles). Support increased contrast, reduced transparency, and reduced motion where applicable. Keep user-selected editor syntax themes separate from system chrome and allow customization. Use materials/vibrancy selectively, not over code if readability suffers.
- Prefer native menus, toolbar, sidebar, split views, settings windows, NSOpenPanel/NSSavePanel, sheets, alerts, context menus and standard keyboard shortcuts. Use clear enabled/disabled states and real functionality; avoid placeholder menu commands. Prefer SF Symbols for standard interface actions, with appropriate weight, accessibility labels and deployment-version checks. Do not use SF Symbols as a logo or app icon. Keep the existing FOXIK identity.
- Use localized PL/EN text throughout: menu items, actions, dialogs, settings, tooltips, accessibility labels, notifications, help, progress and errors. Keep machine-readable diagnostic codes in logs, not in place of meaningful user messages. Never translate source code, file names, paths, or technical identifiers. Use native OS language for OS-controlled elements; test/document any unavoidable difference from the chosen app language.
- Accessibility is a release gate: aim for 4.5:1 for normal text and appropriate contrast for large text and controls; do not rely on color alone. Verify focus traversal, keyboard-only operation, VoiceOver labels, roles, order and state, readable scaling, Increase Contrast, Reduce Motion and Reduce Transparency. Audit custom SDL/Lua views separately; native dialogs alone do not prove full editor accessibility.
- Preserve user work: clear save/unsaved states, safe cancellation, no silent overwrites, understandable errors with recovery actions. Routine success and progress should not use alarming red banners or intrusive alerts. Prefer inline feedback for routine actions; reserve alerts/sheets for important decisions. Cancel must be safe and destructive actions explicit.
- For future iOS/iPadOS only: apply Dynamic Type, safe areas, touch targets of at least 44 x 44 pt, appropriate navigation/tab bars, thumb reach, native sheets and meaningful optional haptics. Do not force phone-sized controls or bottom navigation into the desktop editor.

## Workflow

1. Read the current implementation and existing decisions before proposing changes. Check relevant official Apple HIG sections and API availability for the supported OS versions. Distinguish Apple requirements from FOXIK design preferences.
2. Describe information hierarchy and content flow, native components and SF Symbols (verify names and availability), and interaction details including keyboard, mouse, focus, cancellation, loading, empty, success and error states. For code requests provide clean SwiftUI when appropriate; explain AppKit/Lua alternatives when integrating with the current architecture.
3. Choose the smallest compatible change. Do not rewrite functioning components merely to change frameworks. Keep new UI separate from the verified update engine where possible. Maintain PL/EN strings together and use native APIs rather than custom imitations where feasible.
4. Test functionality, regression, appearance and accessibility. Run local automated tests where available; record actual results and distinguish mocks from real macOS runtime tests. Test at least both languages and both appearances, different window sizes, keyboard and pointer, and VoiceOver for changed surfaces; mark untested items pending, never claim full HIG or accessibility compliance without evidence.
5. Report scope, decisions, limitations, and remaining tests. For releases, keep current plus one verified fallback; move only verified obsolete artifacts to Trash, preserve user documents/settings/dependencies, prefer in-place updates. Do not modify the signed release channel, publish executable updates, rotate keys, or change other projects without appropriate approval. Do not expose private signing keys. No global installation of this skill is required.

## Acceptance checklist

- Functional commands, save/cancel and failure paths; no data loss.
- PL and EN: text, tooltips, alerts, accessibility labels, no clipped strings or raw status codes.
- Light and Dark: semantic colors, contrast, readable code and chrome.
- Native platform conventions, keyboard shortcuts, focus, VoiceOver, resizing and display scaling.
- Preserve window state, settings, existing features, and rollback path.
- Record evidence of actual runtime tests, accessibility gaps, and any approved deviations. A failed or untested applicable gate is not PASS.

## Official references

- https://developer.apple.com/design/human-interface-guidelines/
- https://developer.apple.com/design/human-interface-guidelines/designing-for-macos
- https://developer.apple.com/design/human-interface-guidelines/typography
- https://developer.apple.com/design/human-interface-guidelines/layout
- https://developer.apple.com/design/human-interface-guidelines/the-menu-bar
- https://developer.apple.com/design/human-interface-guidelines/toolbars
- https://developer.apple.com/design/human-interface-guidelines/alerts
- https://developer.apple.com/design/human-interface-guidelines/dark-mode
- https://developer.apple.com/design/human-interface-guidelines/color
- https://developer.apple.com/design/human-interface-guidelines/sf-symbols
- https://developer.apple.com/design/human-interface-guidelines/accessibility
- https://developer.apple.com/documentation/accessibility/testing-system-accessibility-features-in-your-app

## Product direction — functional reference vs design reference

Sublime Text is the functional and workflow reference: fast startup, responsive editing, dense configurable workspace, project sidebar, tabs, minimap, command palette, multi-selection, powerful search, keyboard navigation, extensibility. Apple Design and macOS HIG are the visual and interaction reference: native chrome, semantic appearance, typography, spacing, predictable controls and accessibility. FOXIK Editor retains its own identity and orange accent. Do not copy Sublime Text artwork or UI pixel-for-pixel, import its proprietary assets, or sacrifice editing density or performance for decoration. Do not turn the Mac editor into an enlarged iOS interface. Prefer measured, incremental native integration over an unjustified engine rewrite.

## Mandatory layout and spacing review

Before accepting any changed UI, check actual control frames and screenshots in both PL/EN and Light/Dark. Use the platform's native layout guides and intrinsic control sizes; avoid hard-coded positions relative to a tab view's outer frame. In FOXIK settings, separate the native category toolbar from content, start content at least 24 pt below its content boundary, use 24 pt outer margins, 12 pt minimum spacing between label and control, at least 8 pt clear gap between adjacent control frames, and 16–24 pt between groups. These are FOXIK design tokens, not numerical Apple mandates. Adapt pane height to content, never let a control overlap the toolbar, neighboring controls, or window edge. Measure/verify the longest localized labels, focus rings, text wrapping, resizing, and Retina appearance; a layout failure blocks release. Maintain native macOS control sizing and editing density.
