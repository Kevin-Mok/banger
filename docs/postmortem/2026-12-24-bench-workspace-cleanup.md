# Bench wiped its own workspace mid-run

Date: 2026-12-24

## Symptom

`scripts/bench` passed the first speed row, then every later row failed with hundreds of
`pane.txt: No such file or directory` errors. Rows 2, 3 and 6 reported `0 of 10 runs timed`,
and row 4 reported 19 of 20 runs timed while printing no values.

## Impact

No benchmark number could be trusted. The run took 335 seconds instead of about a minute,
most of it waiting for frames that could never appear.

## Evidence

- Run log had 56,619 redirect errors at `cap()`.
- The kept temp workspace held only `pane.txt` and `previews/`, created late in the run. The
  built `banger` binary, `home/`, and `fixtures/` were gone.
- The first row passed, then the workspace disappeared at the first command substitution
  after it (`COUNT_MARKER="$(find ...)"`).
- Adding `[[ $BASHPID == $$ ]] || return 0` at the top of `cleanup()` made the same run
  produce zero redirect errors and real numbers for every measurable row.

## Root cause

`cleanup()` was installed as an `EXIT` trap. A subshell inherited that trap and ran
`cleanup()` on exit, calling `session_down` and `rm -rf "$tmp"` while the parent still
needed the temp workspace, the built binary and the fixtures.

## Resolution

`cleanup()` now returns immediately unless it is running in the main shell. The same guard
covers `session_down`, so a subshell cannot kill the private tmux server either.

## Verification

`scripts/bench --json` after the fix: 0 redirect errors, about 90 seconds, 4 PASS, 1 FAIL
(100,000-file first screen at 415 ms against 300 ms), 2 SKIP. Unit tests were not affected:
`blood test core app/tui app/gui` ran 784, passed 784.

## Follow-up

- The 100,000-file row remains a real miss; track it in `plans/banger.md`.
- `scripts/bench` needs a shellcheck pass and its own test before the bench card is done.
