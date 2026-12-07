## The problem

A person asks the factory to change the timesheet tool. An agent does the work and edits one of its Go files. The change is correct. The factory's style check then fails it.

The check is gofmt, the standard tool that decides how Go code must be laid out. It fails because every Go file in this repository ends its lines with the two-character Windows ending, called CRLF. gofmt wants the single-character Unix ending, called LF. No note anywhere told the agent this. Three runs failed for the same reason, and each run guessed again.

This is a gap in what the agent knew. The code was fine. The factory records such a gap as missing evidence.

## The idea

Think of a house rule that is not written on the door. Every guest breaks it once. The fix is to write it on the door.

The factory keeps a short set of notes that every agent reads before it starts. This change adds one sentence to those notes. The sentence says the Go files use CRLF, that gofmt rejects them, and what to run before finishing.

## How it works, step by step

1. A later agent reads the notes first, as it always does.
2. It sees that four named Go files fail gofmt on main today.
3. It learns the static check counts a violation for each touched file, because the saved baseline of allowed violations is empty.
4. It edits the files the task needs.
5. Before finishing, it runs `gofmt -w` on each file it changed. That rewrites the endings to LF.
6. It runs `gofmt -l .` and checks that none of its files are listed.
7. The check passes. The note also warns that the diff will show those files as fully rewritten, so a reviewer is not surprised.

## What we chose not to do

We did not convert the four files in this change. A mass line-ending rewrite is a separate piece of work, and it would bury a one-line note under hundreds of changed lines.

We did not add a `.gitattributes` rule to force LF. That file is a repository setting outside the notes this item may change.

We did not raise the baseline to excuse the violations. Loosening a rule needs a person.

## What to watch for

The note is true only while the files stay CRLF. If someone converts them, the note should be removed.

The note only helps agents that read it. A rule the checker enforces on its own would be stronger, and converting the files would remove the need for the note entirely.
