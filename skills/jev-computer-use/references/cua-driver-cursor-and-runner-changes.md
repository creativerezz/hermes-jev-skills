# cua-driver agent cursor, and changing the bundled runner

Use this when someone wants the Jev/agent cursor to look or behave differently, or when you extend `jev_gui_agent.py`.

## Cursor facts (cua-driver 0.28.x, verified live)

- The overlay belongs to a **session**. It appears with the session label (`jev-<pid>`, `cursor-probe`) and is removed by `end_session` or when the transport closes. Nothing keeps a cursor on screen between runs.
- `set_agent_cursor_motion` needs a named `session`. `idle_hide_ms` is clamped to **60000**; the default is 20000. The default `glide_duration_ms` is 0, which is why AX clicks only snap and pulse.
- `move_cursor` with `scope: "window"` and a `{"kind":"window","pid","window_id"}` target moves **only the overlay**. Its x/y are **screen points**, the same space as AX element frames and `get_cursor_position`, not window-local. The call blocks for about the glide duration.
- **Never** send `move_cursor` a `{"kind":"desktop"}` target or `scope: "desktop"` while probing: that moves the person's real pointer (the reply says "Moved the real desktop pointer").
- `get_agent_cursor_state` currently returns `isError` with `tool_output_invalid`. The real state (position, motion, enabled) is still inside `structuredContent.invalid_output`, so read it from there.
- There is no built-in "follow the user's pointer" mode. Faking one takes a permanent daemon, a held session and a ~30 Hz poll that keeps the overlay on top of the real pointer. Recommend instead: keep the cursor visible for the run, start it at the user's pointer, and glide it to each target. The runner now does all three (see SKILL.md "Agent cursor").

## Probing a driver behaviour

1. `cua-driver describe <tool>` for the schema. `cua-driver list-tools | grep -i <word>` to find tools.
2. Drive the driver from Python through the runner's own client, so it uses the same transport: `sys.path.insert(0, <skill>/scripts); import jev_gui_agent as g; d = g.Driver(g._find_driver()); d.tool(name, args)`. Always `end_session` + `d.stop()` in `finally`.
3. Aim at a disposable window, not the user's apps. Compile the fixture with `swiftc <checkout>/tests/fixtures/JevGuiFixture.swift -o JevGuiFixture`, run it, and find its window by pid with `g.list_windows(d)`.
4. To verify anything visual, run `screencapture -x shot.png` while the run is going, then look at it with `vision_analyze`. The overlay's position and label show up in the capture; the real pointer does not. A tool reply saying `effect: unverifiable` proves nothing.

## Changing `jev_gui_agent.py`

- Edit the **source checkout** (`~/Developer/agents-tools/hermes-jev-skills/skills/jev-computer-use/scripts/`) on a branch. The installed copy under `~/.hermes/skills/jev/jev-computer-use/scripts/` is a plain copy: `cp` it across and confirm with `cmp` after tests pass. Docs go into both `SKILL.md` files; the installed one carries extra local sections, so patch it instead of copying over it. `jevkit/` changes go to the vendored copy at `~/.hermes/plugins/hermes-jev/jevkit/` instead (see `planner-endpoints.md`).
- Tests use unittest, not pytest: `python3 -m unittest tests.test_gui_agent`, then `python3 -m unittest discover -s tests`. `MainTests` drive `main()` with a `FakeDriver` that records every tool call. Some tests assert the exact set of calls a code path makes, so put optional behaviour behind a module flag that `main()` sets. Code paths tested directly (`run_plan`, `execute`) then see no new calls.
- Cosmetic driver calls (cursor, overlays) must be best-effort. Wrap them so they swallow exceptions and `isError` replies, give them a short timeout, and add a test showing a failing cosmetic call still lets the action through.
- Prove a change with all three: unit tests, `scripts/smoke_gui_fixture.py`, and a live run with screenshots taken mid-run.
