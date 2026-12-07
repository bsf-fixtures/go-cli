# Technical breakdown

## Start here

The program is a small Go command called `tally`. It has two parts that matter here.

- `internal/tally/tally.go` holds the logic. It parses a timesheet into entries, sums minutes per project, and formats minutes as text such as `1h05m`.
- `cmd/tally/main.go` is thin wiring. It reads flags, opens the input, calls the logic, and writes lines to standard output.

Tests live beside each file: `internal/tally/tally_test.go` and `cmd/tally/main_test.go`.

## What changed, file by file

### internal/tally/tally.go

I added one function, `GrandTotal(entries []Entry) Total`. It loops over every entry and adds up its `Minutes`. It returns a `Total` whose `Project` is the word `total`.

I shaped it like the existing `ProjectTotal` on purpose. That helper also returns a `Total`. So the caller can print both with the same code and the same column. The summing stays in the logic package, and `main` does not do any arithmetic.

### cmd/tally/main.go

After the loop that prints one line per project, `run` now calls `GrandTotal` and prints its row. It uses the same format string as the other rows: a left-aligned name in 20 characters, a space, then the duration from `tally.Format`.

The `--project` branch is untouched. It prints one line and returns before reaching the new code. So a single-project run never prints a total.

### internal/tally/tally_test.go

New test `TestGrandTotalSumsEveryEntry`. It gives three entries across two projects (90, 45 and 120 minutes). It checks the result is named `total` and holds 255 minutes.

### cmd/tally/main_test.go

The test for the no-flag path was renamed to `TestRunWithoutProjectFlagEndsWithGrandTotal`. Its expected output now ends with `total                4h15m`.

The test that reads a file named on the command line also expected exact output with no total. Its first case now expects `total                0h45m` after the `docs` line.

The `--project` test now also asserts the output has no `total`, next to its existing check that no other project appears. Both edits are to tests the spec lists as changed.

## Why this shape

The smallest correct change is one new function and two lines in the command. I looked for an existing place that already sums minutes and found `ProjectTotal` and the grouping inside `Totals`. Neither fits: one filters by name and the other groups. A short loop over all entries is clearer than bending either of them. Returning the same `Total` type means the printing code needs no special case. The duration text comes from the one formatter the repository already has. So hours and minutes look the same on every line.

I kept the call at the very end of the all-projects path. That way the order is fixed: per-project lines first, then the total. The early return in the single-project path means no flag or condition is needed to hide the total there.

## Behaviour notes

- An empty timesheet now prints a single `total                0h00m` line.
- Output for the example timesheet is `site 3h30m`, `docs 0h45m`, `total 4h15m`.
- Malformed input still fails before any output, so no total is printed on an error.

## What was not tested

I did not test very large timesheets or integer overflow of minutes. I did not run the app through a browser, because it has no screen. The proof is the command output and the Go tests, which pass.
