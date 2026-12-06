# Working on this repo

## Git
- Commit and push straight to `main`. No branches, no pull requests. Render auto-deploys `main`.
- Run `npm run ci` (typecheck, tests, build) and get it green before every push.
- Never put a model name or identifier in commit messages, code or comments.

## The owner
- Wants the best possible team, picked on evidence. Never favour a player by reputation, by
  last week's points, or because the owner or a pundit likes him. The model decides.
- One free transfer a week; take a hit only when the numbers clearly pay for it.
- Fewer words in the app. Pages should be self-explanatory.
- Explain findings plainly, lead with the answer, and say when something is not established.

## Model rules
- `config/model.weights.json` holds every tunable number. Bump `modelVersion` only when the
  numbers that produce xPts change. Captaincy, chips, transfers and display must not bump it.
- The self-correction (calibration) is learned by replaying past gameweeks under the current
  model (`src/model/calibrationReplay.ts`), so a version bump no longer costs it anything.
- Replays must never see the future: `asOfEventId`/`asOfSnapshotId`, and the backtest gets
  the correction as it stood before each deadline.
- New scoring ideas ship switched OFF and are measured as candidates in the ablation
  (`src/model/ablation.ts`, Accuracy page `?ablate=1`) before being turned on.

## Testing
- Every fix gets a test that FAILS on the old code. Check it by reverting the fix and running
  the test (a mutation check). Tests that pass both ways are not evidence.
- Where a fix is wiring rather than behaviour, assert the call site too.
- Measure before claiming: write a small probe and quote the numbers.

## Environment
- The FPL API is not reachable from cloud sessions, so live data cannot be inspected here.
  Ask the owner for screenshots of the Accuracy and My Team pages.
- Production: Render, persistent disk at `/var/data`, SQLite. `FPL_AUTH` optionally password
  protects the app.
