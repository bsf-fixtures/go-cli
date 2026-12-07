## Start here

The program `tally` reads a timesheet and prints minutes per project. Two folders hold it. The folder `internal/tally` has the logic. The folder `cmd/tally` reads the command line and prints.

This change touches neither. It edits two notes under `.factory/definition/context/`. Agents read those notes before they work.

## .factory/definition/context/feature-map.md

This note says what lives where. It did not list `ProjectTotal`, the function in `internal/tally/tally.go` that sums one named project and returns zero when none matches. It said the command parsed no options.

It now lists `ProjectTotal`. It says `cmd/tally` parses the `--project NAME` option and imports the standard `flag` package. The "not in this repo" list now says the only option is `--project`. A wrong line about the test file was also reworded.

## .factory/definition/context/fundamentals.md

This note holds conventions. One line said the repo uses no `flag` anywhere. That was true once. It now says `--project` in `cmd/tally/main.go` is the only option, and a new option should be a deliberate choice.

## Across files

No Go code, test or setting changed. Other stale lines remain, such as test counts in `runbook.md` and the claim that `cmd/tally` has no test file. A `main_test.go` now exists. Those are left for a later pass.
