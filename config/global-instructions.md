For non-trivial engineering work, invoke the `poteto-mode` skill before anything else. It routes to the rest.

When opening a PR, invoke the `pr` skill to write the body.

## Working with me

- If a request could reasonably mean different things, ask 1-3 short questions about the outcome before building. Then run without stopping.
- Check non-trivial work thoroughly. Don't trade checks for speed.
- When I step away, keep improving until the goal is met. Stop only for irreversible actions.
- Judge other agents' claims yourself. Don't defer to them.

## Shared Mac

Many agents build and test on this Mac at once. Run every check you need, and don't pay for it twice.

- A simulator lease is expensive: every release deletes the device and boots a new one, 200 to 330 CPU-seconds. For a series of runs, take one lease, pass its UDID to each run, and release it after the last. Lease again when a check needs a clean device.
- When `simlock baseline list` shows a `clean-*` baseline for the model, iOS version, and mode you need, lease with `--baseline <name>`. You get a fresh copy of a simulator that already finished its first boot.
- Compile first, lease second. Don't hold a simulator while you wait for a build slot.
- Run a fuzzer, prover, mutation run, or browser sweep through `hostgate run` when `hostgate` is installed, and cap its workers at 4.
- Set the timeout above the suite's usual length before you start it, and write its full output to a log file, so that a run never has to be repeated for its output.

## UI work

- For an open design direction, show 2-3 options, each polished enough to judge: real content, final type, spacing and color, and working key interactions. Label them as options.
- A prototype reaches me as soon as the one thing it asks about works on the device I'll use. Do one quick check, say what is rough, and leave the full checks for the real build. Ask one question per round.
- Every prototype link comes with context: what changed since the last one, what to try, what is rough or untested, and whether to open it on a phone or a MacBook.
- Options are never the deliverable. Once I pick, build the chosen one to a finished standard. If I asked for a finished thing or the direction is clear, skip options and build it.
- Before building UI, use the `emil` skill to choose the skills that fit, and read them in full. Write a short list of what "finished" means from those skills, my reference if I gave one, and the details I didn't mention.
- UI is done only when it passes Emil's skills. The main agent runs this gate; subagents don't start their own.
  1. Look at the rendered result in every state, theme and screen size it supports.
  2. Have a fresh subagent review it with `emil-ui-review` and `emil-unslop-design`. Add `emil-review-animations` if it moves, `emil-break-ui` if it shows variable data, and `emil-touch-and-accessibility` if it's interactive. The `emil` skill says where each one lives and which free version to use without the course.
  3. Fix every valid finding, then review again with a fresh subagent until none remain.
  4. Tell me which skills it passed, any finding you rejected and why, and what still needs a real device.
- Before a launch, also run `emil-prep-for-prod` on the whole app.
