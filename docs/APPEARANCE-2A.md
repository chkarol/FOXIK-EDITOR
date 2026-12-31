# Appearance 2a — theme-aware minimap

Native Settings 0.3: user reported all six acceptance checks PASS (theme selector, application, persistence, cancellation, layout, PL/EN). VoiceOver and separate Light/Dark accessibility checks remain unverified.

Appearance 2a: fix the previously hard-coded dark minimap rail, arrow, button and divider. Resolve current Lite XL style colors at each draw; expanded minimap uses the active editor background or explicit upstream override. Preserve original hover, shared pin, collapse, scroll and size logic. No new UI strings. Upstream minimap pinned Git blob b16e80afeff11109246c8355ca0b2bf15218e5e6. Installer SHA-256 111523988a99427c98867d3bdc6b3fe6ab2a25455c9e8c1ebe469c02c15210e0.

Evidence: Python and Lua syntax PASS; Lua mocked render/interaction 50 assertions PASS, including original/light/graphite style changes, two tabs, hover, pin, collapse and narrow view. Installer fixture 7/7 PASS (install, repeat, rollback, reinstall, locally edited file refusal, symlink rejection, upstream mismatch). Actual macOS rendering and accessibility pending. No new app, native compilation, network access or changes to signed catalog; local in-place patch, embedded exact old file for rollback. Native title bar appearance and font selector remain separate milestones.
