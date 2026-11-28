Closes #2198.

Heavy rain keeps Peig at the Letter Office on the phone, and clear weather keeps her 07:00 walk. Evidence page: https://dmooney.github.io/rundale-pages/pr/2480/ (iOS Simulator, mock Endpoint, not a physical iPhone).

![Weather behaviour in the simulator](https://dmooney.github.io/rundale-pages/pr/2480/demo.gif)

## Finding and change

- The engine already implements the rule: `limerick-npc/src/schedule.rs` `needs_weather_shelter` sends a non-farm NPC bound for an outdoor place in light rain, heavy rain or a storm to her indoor home (Peig's is the Letter Office). No schedule or weather logic changed.
- The gap was the seam. The engine's `/weather [name]` command (`limerick-core/src/ipc/commands/weather.rs`) was refused on the phone with `command_unavailable`, because `LocalCommand` (the phone's command allowlist) had no variant for it. Added `LocalCommand::Weather`, a `COMMANDS` entry (not advertised, so not in `/help` or the Commands list, no UI) and completion words, routed to the existing handler. This is exactly how `/debug`, `/flags`, `/wait`, `/pause` and `/resume` reach the phone.
- P6-04 case ungated from `living-world-pending`; it now also checks `/weather` after a relaunch (the save kept the weather the rule read) and Peig's presence and dialogue in clear weather. `living-world-weather` is marked landed (`issue` None) in `LIVING_WORLD_PROOFS`; `test_verify.py`, test plan, READMEs updated.

## Acceptance criteria and what shows each

- Heavy rain: Peig stays at the Letter Office (authoritative location): P6-04 case and recording (08:00, village `/people` empty, Letter Office `/people` lists her). Clear: she walks: case and recording (day 2, 08:05).
- `/people`, conversation availability, save/resume agree, including a relaunch while it rains: case (relaunch in both weathers, `/weather` still correct) and recording (relaunch at 08:00 in Heavy Rain).
- P6-04 passes deterministically: ran 10 times in a row, and twice per run on new games.
- Marked landed: done.
- No player-visible debug UI: the command is unadvertised, like `/debug`.

## Decisions (owner asleep)

- Option chosen: expose the existing `/weather` via the same LocalCommand path as `/debug`, rather than a new FFI call or a launch flag. Consequence, as with `/wait`: a typed `/weather clear` mutates game state in shipped builds. Say so if you want it limited to debug or tester builds.
- A new game starts at 07:02-ish with Peig already walking, so "set rain before 07:00" is impossible. The recording sets rain at 07:02 and shows she never arrives. `/wait` ticks schedules once per call, so after a long wait an NPC can be mid-walk (the recording shows `/wait 67` then `/wait 5`).
- Recording uses the app's mock Endpoint (canned reply, labelled on the page). The Swift RundaleKit completion fixture (`RundaleKitTests`) was left unchanged; it is fixture data.

## Verification actually run

- `just check` (limerick part and the rest): passed, except `just test-py` shows the 10 `test_release.py` failures seen when the whole Python suite runs together (pass when that file runs alone; also reported in #2459). Rerun of the remaining recipes passed.
- `cargo test -p limerick-core --test architecture_fitness`: 9 passed. `cargo test -p limerick-mobile-ffi`: 60 passed; `living_world::weather` 10 runs in a row.
- `just mobile-verify --phase 6`: exit 1 because #2197 gossip spread and #2308 task are still pending; weather, memory, gossip start and movement passed. One Swift test (`EngineScenarioTests.testUnadvertisedCommandsWorkAndOthersAreRefused`) failed there with a simulator launch error and passed in the later full run (a flake; it does not touch `/weather`).
- `just mobile-verify --phase all` once on the clean final commit: PASS (29 passed, 2 non-blocking pending-proof failures, 1 skipped, journeys off since no Swift GUI change); `just mobile-verify-record` recorded it.
- Local gatekeeper: approve; its non-blocking notes (README, completion assertion) fixed.

## Remaining

- Live Endpoint run and phase-end demonstration (#2199); physical-iPhone validation not done and not claimed.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
