# Agent instructions for better-dpad

Guidance for any coding agent (Claude Code, Codex, Cursor, Gemini, etc.) working in this repo.

## Project

Android app (minSdk=27, targetSdk=36). Jetpack Compose UI. Core logic lives in an
`AccessibilityService` (`app/src/main/java/com/dpadwarrior/betterdpad/accessibility/AccessibilityService.kt`)
that intercepts hardware key events for d-pad navigation, Quick Jump/hint mode, and click
injection, plus overlay windows (`QuickJumpOverlay.kt`, `FocusHighlightOverlay.kt`) drawn via
`TYPE_ACCESSIBILITY_OVERLAY`.

## Testing key-interception changes

Whenever you change `AccessibilityService.onKeyEvent`, `QuickJumpOverlay`,
`FocusHighlightOverlay`, or anything else that intercepts hardware key events, verify it
end-to-end on a real device or emulator before calling it done — these bugs don't show up in
unit tests and `adb shell input keyevent` gives false negatives (it never reaches
`onKeyEvent()`'s accessibility filter pipeline).

See [`docs/testing/accessibility-key-verification.md`](docs/testing/accessibility-key-verification.md)
for the reliable verification technique (`adb shell sendevent` against the real keyboard device
node) and its pitfalls.
