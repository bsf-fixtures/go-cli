## Start here

This repository holds `tally`, a small Go program that totals hours per project from a timesheet. The factory is the automated system that builds changes for it. Before each run, the factory's agents read a folder of notes at `.factory/definition/context/`. One of those notes, `fundamentals.md`, lists conventions that no automated check enforces by itself.

Only one file changes: `.factory/definition/context/fundamentals.md`. No Go code changes. The factory's policy allows this pipeline, called `definition`, to edit files under `.factory/definition/`. That is why the note lives there.

The work item came from a review of earlier runs. It said an agent "did not know" something that a context change could fix. The runs it names failed the static gate, the check that runs gofmt and `go vet`.

The facts behind the note were checked in the checkout. `file` reports CRLF line terminators on `cmd/tally/main.go`, `cmd/tally/main_test.go`, `internal/tally/tally.go` and `internal/tally/tally_test.go`. `gofmt -l .` lists all four. `.factory/guardrails/baselines.json` has an empty `rules` object. So every gofmt finding counts as a rise from 0.

## .factory/definition/context/fundamentals.md

This file is a list of working rules for agents, one bullet each. The bullets sit under a heading about how to make changes. Each is a bold rule followed by a short reason.

Before, nothing in it mentioned line endings. An agent that touched a Go file left the CRLF endings in place. It could not know that gofmt would then fail the gate.

Now there is one new bullet, placed just before the bullet about preferring to extend `Parse` over adding a flag. It says four things.

- The Go files are checked in with CRLF, and gofmt rejects that.
- It names the four files and says `gofmt -l .` lists them on main.
- It explains that the static gate counts a violation of 0 to 1 per touched file, because the baseline is empty.
- It gives the action: run `gofmt -w` on each Go file changed or added, then confirm `gofmt -l` lists none of them.

The last sentence warns that the diff will show the whole file as changed. Without that, a reviewer might read a full-file rewrite as an unrequested refactor.

The bullet was inserted in the file's own style. The file already uses CRLF, so the new line was written with CRLF to match. Mixing endings in one file would make a messy diff.

## Order of events for a later agent

1. The agent reads `fundamentals.md` at the start of its run.
2. It makes its change.
3. It runs `gofmt -w` on the Go files it touched.
4. It runs `gofmt -l .` to check.
5. The gate runs gofmt on the pull request and finds nothing new.

## What was left alone

The four Go files stay CRLF. Converting them is a separate change. The baselines file and the policy are untouched, because loosening them needs a person.

If the files are later converted to LF, this bullet becomes false and should be deleted.

## What was not tested

No program ran, because no program changed. I did not run the factory's static gate on a later agent's change to confirm the note prevents the failure. I did not check that agents act on the note. There is nothing to click, so I recorded no video or screenshot. The commands above that I ran were `file`, `gofmt -l` and `gofmt -d`, and they only read.
