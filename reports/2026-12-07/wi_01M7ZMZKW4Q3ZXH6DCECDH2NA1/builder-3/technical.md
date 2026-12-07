## Start here

`tally` is a Go command-line program. It has two parts. The package `internal/tally` holds the logic: parse a timesheet, sum minutes, format a duration. The program `cmd/tally` handles input and output and exit codes.

A run enters at `run` in `cmd/tally/main.go`. It reads the timesheet, then prints. The change touches the printing path and adds one helper to the package.

## internal/tally/tally.go

This file holds the parsing and summing code. It already had `Totals` (one row per project, largest first) and `ProjectTotal` (the sum for one named project).

It now also has `GrandTotal`. It takes the list of entries and adds up every entry's `Minutes`. It returns a `Total` whose `Project` is `total`. The result has the same shape as other rows, so the caller prints it the same way.

## cmd/tally/main.go

This file reads the arguments and the input, then prints. With `--project`, `run` prints the result of `ProjectTotal` and returns. That branch is unchanged.

Without the flag, `run` loops over `Totals` and prints each row. After the loop it now calls `GrandTotal` and prints that row with the same format: `%-20s` for the name, and `Format` for the time, such as `4h15m`. The total is only reached on this path.

## internal/tally/tally_test.go

This file tests the package. A new test, `TestGrandTotalSumsEveryEntry`, passes three entries across two projects. It checks that the minutes are 255 and the name is `total`.

## cmd/tally/main_test.go

This file tests `run` with fake input and output. The test for the no-flag path was renamed to `TestRunWithoutProjectFlagEndsWithGrandTotal`. It now expects the extra `total` line.

The test that reads a file named on the command line now expects a `total` line too. The `--project` test now also fails if the word `total` appears.

## Across files

There are no new settings, flags or dependencies. Errors still exit before any printing, so a bad line prints nothing. An empty timesheet now prints `total 0h00m`.

## What was not tested

No test covers an empty timesheet. No test covers a project named `total`. The built program was run once on the sample timesheet; its output is in `files/output.txt`. `--project` was checked only through tests.
