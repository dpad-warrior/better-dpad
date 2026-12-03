# Verifying AccessibilityService key interception

How to verify `BetterDpadAccessibilityService`'s key-interception behavior (Quick Jump/hint
mode, Back-cancel, toggle bindings, overlay positioning) end-to-end on a real device or emulator,
and the pitfalls that make naive adb testing silently give false negatives.

Re-run this whenever you change `AccessibilityService.onKeyEvent`, `QuickJumpOverlay`,
`FocusHighlightOverlay`, or anything else that intercepts hardware key events.

## The pitfall: `adb shell input keyevent` doesn't reach `onKeyEvent()`

Confirmed independently on a physical Titan 2 (Android 16) and an emulator (`titan_pocket`,
Android 11): shell-injected key events are delivered to the focused app's own
`dispatchKeyEvent`/view key listeners just fine (e.g. they land correctly in BetterDpad's own
in-app "Set key binding" capture dialog), but they never trigger the accessibility key-filter
pipeline (`flagRequestFilterKeyEvents`) - `onKeyEvent` logs never appear and nothing in Quick
Jump, Back-cancel, etc. fires. This appears intentional (same rationale as not letting `adb shell
input` forge other security-filtered events) and is consistent across device classes, so don't
re-litigate it per device - route around it instead.

## The reliable technique: `sendevent` against the real keyboard device node

This simulates a genuine hardware key press (same kernel evdev path as a physical key), which
*does* pass through the accessibility filter.

1. Find the keyboard input device:
   ```
   adb shell getevent -pl | grep -E "^add device|name:"
   ```
   Look for a keyboard-ish name (on physical hardware: something like "AT Translated Set 2
   keyboard" or an OEM name; the `titan_pocket` emulator's is `qwerty2`, typically
   `/dev/input/event13` - re-check per boot, device node numbers aren't stable).

2. `sendevent` needs root. `adb root` first (works on `-no-window`/no-Play-Store emulator images
   and most debug/rooted test hardware; if it fails on real hardware you may be stuck using
   physical presses with a human's help instead - see fallback below).

3. Send a full press (EV_KEY down, SYN, EV_KEY up, SYN) using **Linux** keycodes, not Android
   ones (e.g. `KEY_M` = 50, `KEY_BACK` = 158, not Android's 41/4):
   ```
   adb shell sendevent /dev/input/<eventN> 1 <linux_keycode> 1   # down
   adb shell sendevent /dev/input/<eventN> 0 0 0                 # SYN_REPORT
   adb shell sendevent /dev/input/<eventN> 1 <linux_keycode> 0   # up
   adb shell sendevent /dev/input/<eventN> 0 0 0                 # SYN_REPORT
   ```
   A short sleep (~0.15s) between down and up is enough to avoid it reading as a single instant
   chord. Common Linux keycodes: letters A-Z = 30,48,46,32,18,33,34,35,23,36,37,38,50,49,24,25,
   16,19,31,20,22,47,17,45,21,44 (A..Z); `KEY_BACK` = 158; `KEY_HOME` = 102; arrows: LEFT=105,
   RIGHT=106, UP=103, DOWN=108; `KEY_ENTER` = 28.

4. Tail logs while sending: `adb logcat -c` then, after the press, `adb logcat -d -s
   BetterDpad:D`. Relevant log lines: `Input event received`, `Quick Jump entered with N
   targets`, `Quick Jump cancelled via back`, `Quick Jump hint N ... -> ...`.

5. `adb shell screencap -p /sdcard/x.png && adb pull /sdcard/x.png <local path>` to visually
   confirm overlay positioning (badge/highlight alignment) or that focus/foreground app didn't
   change when it shouldn't have (e.g. Back-cancel should NOT navigate the underlying app -
   compare screenshots before/after).

## Fallback when `sendevent`/root isn't available

Have someone physically press the key(s) on the real device while `adb logcat -v time
BetterDpad:D *:S > <scratch file>` runs in the background. Tell them exactly what to press and
in what order (e.g. "press your Quick Jump toggle key once, wait a beat, then press Back once" -
nothing else, to keep the log sample clean), then read the file back once confirmed. Don't mix
in unrelated navigation (home press, recents, enter) in the same sample - it makes the log hard
to attribute.

## Reading existing key bindings without driving the UI blind

Bindings live in Jetpack DataStore preferences at
`files/datastore/app_prefs.preferences_pb` inside the app's data dir. Read with:
```
adb shell run-as com.dpadwarrior.betterdpad cat files/datastore/app_prefs.preferences_pb
```
It's a small protobuf; `*_key_code` fields are varint-encoded Android KeyEvent codes (a single
byte after the `0x18` tag for values <128). Decode in Python if needed rather than guessing from
the UI.

## What to report

For each change under test: which key(s) were pressed (translated to their Android KeyEvent
name, e.g. "M (keycode 41)"), the exact log lines that appeared in order, and a screenshot
diff/description confirming the visual/behavioral expectation (overlay position, no unintended
app navigation, correct target count, etc.). Flag anything surprising (e.g. an event that should
have been consumed but wasn't) rather than silently re-running until it looks right.
