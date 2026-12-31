# Editor Tools 3 — session code bookmarks

User confirmed the immediately preceding Native Dialogs patch works. Editor Tools 2 clipboard history was installed; full clipboard history regression has not been explicitly reported.

Candidate adds Goto > Bookmarks / Przejdź do > Zakładki w kodzie: toggle, next/previous (wrap), searchable list with line preview and clear current document. PL/EN menu, command palette, and feedback; no new keyboard shortcuts. A small theme-aware marker in the existing gutter identifies a bookmarked line without relying on color alone. No document text, file saves or undo stack edits from bookmark commands. Per-document weak-key in-memory storage, 500 mark limit. Marks follow line-start positions when lines are inserted or removed; deleted anchors are dropped, reload/reset clears marks, closing the app loses them. Undo can shift surviving marks but does not restore deleted anchors. Sorting can invalidate marks in replaced lines; semantic or persistent bookmarks are not claimed. Custom SDL marker is not a native accessibility element.

Installer verifies exact Editor Tools 2 native menu, Tools 1.1 plugin, native binary receipt and engine blobs (core/doc/init.lua 3033c30f267a4dacd19c40a866c0cfa657759a7f; core/commands/doc.lua e841bb9c7d2df6833131555054b1bda4ab04bdf9; core/docview.lua 8a428b41d2094217cbdc98f45c0e184167362618). Replaces only menu Lua; rollback restores exact prior bytes. No native compile, app bundle, documents, settings or signed channel changes.

Actual Linux evidence: texluac and Python ASCII compile PASS; 141 Lua mock assertions including prior 84 menu, history and Undo/Redo checks plus bookmark navigation, filter, marker, edits, reset, isolation and theme adaptation; 10 installer fixtures PASS. Actual engine editing, marker clipping, PL/EN, Light/Dark, keyboard and VoiceOver require Mac runtime verification.

Installer SHA-256: 268f8f4695aa9a963a66f1fe30aecf3b8b39262b0ee0dc598638db2856c7d6f7.
