# Launching Jev computer-use from a global hotkey

Use when the person wants to fire a GUI command from a keyboard shortcut (typed or spoken) instead of chat.
Two launchers share one script, `~/.hermes/scripts/raycast/jev-do.sh`: a Raycast script command (typed)
and the JevOrb menu bar app (voice, `~/Developer/apps/MacOS/JevOrb`, see its AGENTS.md). Extend the
script rather than forking it.

## The shared script (`jev-do.sh`)

- Raycast header: `@raycast.schemaVersion 1`, `@raycast.mode compact` (the last stdout line becomes the
  toast), one `@raycast.argument1 {"type":"text"}` for the command.
- Launchers run it with a bare or foreign environment: use absolute paths (`/usr/bin/python3`, the
  installed runner under `~/.hermes/skills/jev/jev-computer-use/scripts/`) and load keys from
  `~/.hermes/.env` **by name** inside the script (`grep -E "^NAME="` then `export`), never echo
  them. Only export what the runner needs: `TYPESAFE_API_KEY`, the planner key, `JEV_PROVIDER`.
  The planner is Codex-subscription first, gateway fallback — see `planner-endpoints.md`.
- Pin `CUA_DRIVER_BIN=/Applications/CuaDriver.app/Contents/MacOS/cua-driver` when it exists. An app
  started with `open` from a shell inherits that shell's PATH, which can find an older bundled
  `cua-driver` first; that one fails the MCP handshake and the runner exits 2.
- Target: if the caller passes `JEV_FRONT_PID`, use it. Otherwise wait until `lsappinfo front` is no
  longer the launcher (poll ~0.1 s, up to 1 s), take its pid with
  `lsappinfo info -only pid "$asn" | tr -cd '0-9'`, and pass `--plan --pid <pid>`. The app name is the
  first quoted string of `lsappinfo info -only name`. `lsappinfo` needs no permission prompt, unlike
  System Events.
- Bash 3.2 + `set -u`: expand an optional array as `${ARR[@]+"${ARR[@]}"}` or it dies with
  "unbound variable" when empty.
- Map the result to a one-line message from the JSON, not the exit code alone (no `--expect` means
  exit 4 on success): all `plan.steps` ok → "done"; first failing step → "stopped at <kind
  target>: <detail>"; exit 6 → "needs you"; exit 2 → the runner's `FAIL:` line, also appended to
  `jev-do.err` so a launcher-only failure is diagnosable.
- Log the result JSON with `goal` removed to `~/.hermes/logs/jev-do.log`; stderr to `jev-do.err`.

## Voice + orb menu bar app (native Swift, no Xcode project)

What worked, in build order:

1. **Single-file AppKit + SwiftUI app**, `LSUIElement` true, built with
   `swiftc -O -swift-version 5 -parse-as-library` into a hand-made `.app` (Info.plist with
   `NSMicrophoneUsageDescription` and `NSSpeechRecognitionUsageDescription`). `-swift-version 5`
   avoids Swift 6 strict-concurrency errors in Carbon/AVFoundation callbacks.
2. **Sign with the Apple Development identity** (`codesign --force --sign "Apple Development"`), not
   ad-hoc: TCC keys Microphone/Speech grants to the designated requirement, so ad-hoc rebuilds
   re-prompt every time. Install to `~/Applications` (needed for `SMAppService.mainApp` login item).
3. **Hotkey**: Carbon `RegisterEventHotKey` (no Accessibility grant). Second press = send now;
   register Esc as a hotkey only while listening so it is not stolen otherwise.
4. **Capture the target before anything shows**: `NSWorkspace.shared.frontmostApplication` at hotkey
   time; if that is the app itself (menu click), use the last other app from
   `didActivateApplicationNotification`. Show the orb in an `NSPanel` with
   `[.nonactivatingPanel, .borderless]`, `ignoresMouseEvents`, level `.statusBar`, so the person's app
   stays in front. Pass the pid to the script as `JEV_FRONT_PID`.
5. **STT**: `SFSpeechRecognizer` + `AVAudioEngine` input tap, `requiresOnDeviceRecognition` when
   supported, partial results shown live. Level = RMS of the tap buffer → dB → normalise about
   -52..-12 dB, smoothed fast-attack/slow-release. End on ~1.4 s of silence after speech, 6 s with no
   speech, 30 s cap; after `endAudio()` fall back to the best partial if no final arrives in 1.5 s.
6. **Orb**: `TimelineView(.animation)` with angular-gradient circles scaled by level. Do not
   `.blur` + `.scaleEffect` a large glow: the blurred view's rendering rect shows as a visible square
   edge. Use an unblurred `RadialGradient` whose `endRadius` follows the level instead.
7. **Test hooks** so it can be verified without a mic: `--demo-orb` (synthetic level + caption, for
   screenshots) and `--say "<text>"` (skip STT, run the pipeline). Verify with the fixture window as
   below, screenshots (`screencapture -x` + crop) of the orb, and a synthetic ⌘J
   (`osascript ... keystroke "j" using command down`) to prove the hotkey opens the orb. The orange
   mic indicator in the menu bar confirms mic access. Real speech needs the person.

## The person does the last step

- Raycast hotkeys and script directories can't be set from a script. Tell them: Raycast Settings →
  Extensions → + → Add Script Directory → the scripts folder, then Record Hotkey on the command.
- First run of the voice app shows Microphone and Speech Recognition prompts only they can approve.
- A crowded menu bar may hide the status icon behind the overflow control; the hotkey still works.

When they name a plain ⌘-letter (⌘J), say once that a global hotkey steals it from every app
(⌘J is Downloads in Chrome/Safari and used in Xcode, Finder, Notes) and suggest ⌥⌘ or ⌃⌘,
then build what they choose.

## Testing it

Test the way the launcher runs it: `env -i HOME=$HOME PATH=/usr/bin:/bin:/usr/sbin:/sbin
<script> "<command>"`, and for the app `open ~/Applications/<App>.app --args --say "<command>"`,
with the disposable fixture window brought to front (System Events
`set frontmost of (first process whose unix id is <pid>)` is fine for a test harness only).
Check the fixture's event log for the activation, then run one command naming a control that
does not exist and confirm it stops without clicking anything else. A run that works from the
shell but exits 2 from the app is an environment difference: read the `FAIL:` line in `jev-do.err`.
