# Technical breakdown

## Start here

The program is a small Go command called tally. It has two parts that matter here.

- `internal/tally/tally.go` holds the logic. It parses a timesheet into entries. It sums minutes per project. It formats minutes as text like `1h05m`.
- `cmd/tally/main.go` is the wiring. It reads flags, opens the input, calls the logic, and writes lines to stdout. It returns an exit code.

The tests sit beside each file. `internal/tally/tally_test.go` tests the logic. `cmd/tally/main_test.go` runs `run` with fake input and output and checks the exact text.

## What changed, file by file

### internal/tally/tally.go

I added one function, `GrandTotal(entries []Entry) Total`. It loops over every entry. It adds each entry's `Minutes` to a running sum. It returns a `Total` whose `Project` is the fixed string `total`.

I returned a `Total` on purpose. `ProjectTotal` already does the same for one project. Because both return a `Total`, the caller prints them with the same format string. No second renderer exists. The sum stays in the logic package and out of `main`.

The function does not take or return an error. Summing integers cannot fail. An empty timesheet gives zero minutes.

### cmd/tally/main.go

In `run`, the branch that handles `--project` is unchanged. It prints one line and returns before reaching anything new. So the grand total can never appear on that path.

After the loop over `tally.Totals(entries)`, I call `tally.GrandTotal(entries)`. I print it with `fmt.Fprintf(stdout, "%-20s %s\n", ...)` and `tally.Format`. This is the same column and duration format as every other line. The function still returns 0.

No new flag, dependency or file was added.

### internal/tally/tally_test.go

I added `TestGrandTotalSumsEveryEntry`. It passes three entries over two projects: 90, 45 and 120 minutes. It expects `Total{Project: "total", Minutes: 255}`.

### cmd/tally/main_test.go

I renamed the all-projects test to `TestRunWithoutProjectFlagEndsWithGrandTotal`. Its expected text now ends with `total                4h15m`.

The test that reads a file argument also changed. Its file holds one project line of 45 minutes. Its output now ends with `total                0h45m`. That is correct, because a file argument takes the all-projects path.

The `--project` test now also fails if the output contains `total`. That pins the second acceptance check.

## Why the order of the output matters

The per-project lines are sorted with the largest first. The total line is printed after the loop, so it is always last. A reader who scans the output top to bottom sees the parts, then the whole. The sort order is untouched, because `Totals` is not changed.

Summing twice is cheap. `Totals` already walks every entry once to group by project, and `GrandTotal` walks them once more. I chose this over changing `Totals` to also return a sum. That would have changed a function other code may use, and the extra loop costs nothing on a timesheet of this size.

## How I checked it

I ran `go vet` and `go test ./...`. Both passed. I built the binary and piped the example timesheet into it. Without a flag it printed `site 3h30m`, `docs 0h45m`, `total 4h15m`. With `--project site` it printed only the `site` line. The outputs are in the report files.

## What was not tested

There is no web page, so no browser check was made. I did not test very large timesheets. I did not test a timesheet with zero entries at the binary level, though `GrandTotal` returns zero for it by construction.
