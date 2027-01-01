# Engine 2.1.9 — LAB C4 Save As single-owner candidate

## Real C3 evidence
User clarified one Cmd+Shift+S opened a panel, then after first Cancel another panel remained/opened and required a second Cancel. Clicking File > Save As opened only one panel. Actual trace:
FIXTURE_READY -> COMMAND_OTHER -> PANEL_OPEN -> PANEL_CANCEL -> COMMAND_RETURN -> COMMAND_KEYMAP -> PANEL_OPEN -> PANEL_CANCEL -> COMMAND_RETURN -> COMMAND_OTHER -> PANEL_OPEN -> PANEL_TARGET_OK -> WRITE_BEGIN -> WRITE_CLEAN -> COMMAND_RETURN.
ERRORS 0, BLOCKED 0; SOURCE BASE 11 bytes, SAVED FULL 12 bytes. Two command invocations from separate dispatch paths confirmed in this run. The native menu queue is the likely first path (COMMAND_OTHER is not independently authenticated), and the keymap is explicitly the second. C3 remains STOP.

## Narrow candidate
Inspected exact C3 runner (SHA256 f9e3535773de9dbe27708072d8b2eb27737119000cb53e6b641f260e8cdf9edb), exact Context Menu 2 menu source (SHA256 829cb97d6bd94052aafdcae336f5bc573935b3869e1e7108f4670f362c1603f2), native Cocoa bridge and file-panel bridge. The menu row assigns Cocoa key equivalent s + Command/Shift to doc:save-as, while Lite XL already owns Cmd+Shift+S. Remove only that Cocoa equivalent in the isolated copy; preserve the clickable menu command and all other bytes apart from explanatory comment. New menu SHA256 f400174e533304048e9975cf9ea2dc596db055450de4fac9b14c0c1fc49baffa. Require keymap binding to doc:save-as as first handler and exact baseline digest; do not install into live LAB03. No timeout or suppression of legitimate consecutive commands. The verifier requires exactly one keymap cancel and one non-keymap menu write, clean exit, no external process or project execution, unchanged original synthetic source, correct saved contents. No engine upgrade or catalog changes.

Observed mixed Cancel/Save localization remains outstanding. The existing public AppKit bridge sets panel.title and panel.message to the same localized title and panel.prompt to the localized primary action. Cancel and other built-in labels are AppKit-managed; no private subview manipulation. Address localization and redundant title separately in a correctly localized bundle; do not claim a fix here.

Other overlapping menu/keymap shortcuts require audit and regression tests before migration. This candidate covers only named-document Save As. Native menu shortcut hint is temporarily absent for Save As. Real Mac runtime not verified here.

## Actual local validation
23/23 Python fixture checks passed (exact patch, untouched input, altered baseline rejection, exact accepted trace, duplicated trace rejection, wrong origin, missing/incorrect output, error/blocked receipt, original preservation and marker). Python ASCII compile and texluac syntax for the changed menu and probe passed. Script SHA256 94af293781df7ec31c1110d3f370cd8d196dd6a7d2e8427d9884cc492205726c. Continue only after C4 real runtime gate. Existing 2.1.8 app remains unchanged; trusted files/projects only.
