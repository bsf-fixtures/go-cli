## Start here

This repository holds a small Go program called `tally`. It reads a timesheet and prints the total time per project. The factory is the automation that builds changes here and checks them with gates. One gate runs `gofmt`, Go's standard formatter, and counts files it flags.

A review of an earlier run said the agent lacked a fact it needed. That run changed code in `internal/tally`. Its static gate then failed, because `gofmt` flagged four files. The missing fact was about line endings. This change records that fact where every agent reads it.

Only one file changes: `.factory/definition/context/history.md`. It lists lessons from past failures. No Go code changes.

## .factory/definition/context/history.md

This file holds failure lessons that no automatic check can capture. Until now its Lessons table was empty, and the text under it said nothing had gone wrong.

I added one row to that table. It has three columns, as the table already did.

- What happened: the first attempt failed the static gate. The count of `gofmt` violations rose from 0 to 1 for each of the four Go files it touched. Those files are `cmd/tally/main.go`, `cmd/tally/main_test.go`, `internal/tally/tally.go` and `internal/tally/tally_test.go`.
- What to do instead: every Go file in the repo is stored with CRLF (Windows) line endings. `gofmt` expects LF, so it already lists all four files on main. Run `gofmt -l` on each file you touch. If it appears, run `gofmt -w` on it. The file then ends as LF and its count stays at 0.
- Where it came from: the gate failure of work item `wi_01M81ZB8NQBT90V9KA4MV6Z8HR`.

I also reworded the italic note under the table. It used to say the table was empty. It now says only the new row is recorded. The note's later text, about the malformed-line rule, is unchanged.

The file itself uses CRLF endings. I edited it so that those endings stay. A rewrite with LF endings would have shown up as a change on every line.

## Why a history row and not a rule

The file says a lesson belongs here only when it could not become a check. A rule for this would have to change the baselines or the formatter settings. A definition change may not touch guardrails. So the lesson is prose that agents read first.

## Evidence

`files/gofmt-state.txt` lists the four files that `gofmt -l .` flags on main. It also shows git's view of their line endings: `i/crlf w/crlf`, meaning CRLF in the index and in the working tree. This confirms the cause stated in the row.

## What was not tested

There is no program behaviour to run. I did not run the Go tests, since no Go code changed. I did not re-run the static gate. I did not check that `gofmt -w` on the four files clears the count. I only observed that `gofmt -l` lists them now. I did not read the failed run itself, only the gate failure summary recorded for it. I also did not check whether any other file in the repository has the same line-ending problem.
