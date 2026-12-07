## Start here

The change touches two files, both in the `internal/tally` package.

- `internal/tally/tally.go` holds `Parse`, which turns a timesheet into a list of entries or returns an error for the first bad line.
- `internal/tally/tally_test.go` holds the tests for that package.
- `cmd/tally/main.go` is the command. It calls `Parse`, prints any error as `tally: <err>` on standard error and exits 1. It is not changed.

The flow is: the command reads input, `Parse` checks each line, `Totals` adds minutes per project, and `Format` renders them. Only `Parse` changes.

## What changed in tally.go

`Parse` reads each line with a scanner and keeps a line counter. It skips blank lines and lines starting with `#`. It splits the rest into fields with `strings.Fields`. If there are not exactly three fields it returns an error that shows the whole line.

It then checked the day, field zero, with `time.Parse`. It then checked the duration, field two, with `time.ParseDuration` and required it to be positive. It never checked the project, field one. So `-` passed and became a project named `-`.

I added one check between the day check and the duration check. If field one equals `-`, `Parse` returns nil entries and `fmt.Errorf("line %d: %q is not a project name like site", n, f[1])`. The message has the same shape as the other errors in the function: line number first, then the quoted bad text, then an example of what is wanted.

The check uses exact equality. A name that merely contains a dash, such as `my-site`, is untouched. I put the check after the day check so that checks follow field order, and a line with a bad day still reports the day.

The package comment was left alone. It already says a malformed line is an error that names its line number.

## What changed in tally_test.go

I added `TestParseRejectsADashProjectNamingItsLine`. It parses two lines: a good one on line 1 and `2026-11-21 - 45m` on line 2. It requires that the returned entries are nil. It also requires that the error text contains `line 2` and the quoted `"-"`. On failure it calls `t.Fatalf` with the actual entries and error.

No existing test was edited. The spec listed the test file as changed because a test was added to an existing file.

## Why the command needed no change

`cmd/tally/main.go` already prints any error from `Parse` as `tally: <err>` and exits 1. Both input paths, standard input and a file argument, go through `Parse`. So both show the new message without new code.

## How it was checked

I ran `go vet ./...` and `go test ./...`; both passed. I built the binary and ran it on a timesheet with a `-` project. It printed nothing on standard output, printed `tally: line 2: "-" is not a project name like site` on standard error, and exited 1. I also ran a valid timesheet with `site` and `my-site`; it printed both rows and exited 0. The output is attached.

## What was not tested

I did not run the file-argument path by hand. It shares `Parse` with the standard input path, so it is covered by the same code. I did not test unusual input such as `--` or `-site`; they are accepted by design.
