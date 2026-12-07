## The problem

An agent was asked to change the timesheet program. It did the work. The factory then ran its checks, and the formatting check failed. It said the number of formatting problems had gone from 0 to 1 in four files. The agent had no way to know why. Its own edits were tidy.

A later review looked at that run and named the cause as missing evidence. The agent did not know something about the repository. Nothing told it. So the next agent would hit the same wall.

## The idea

Think of a notebook kept at the door of a workshop. Each time someone gets hurt on a loose floorboard, they write it down. The next person reads the notebook before walking in.

The factory has such a notebook. It is a file of lessons from past failures. This change adds the first entry.

## How it works, step by step

1. The agent edits a Go file in the timesheet package.
2. The formatting gate runs `gofmt` on that file.
3. Every Go file in this repo uses Windows-style line endings, called CRLF. `gofmt` wants Unix-style endings, called LF. So it flags the file.
4. The gate compares the count of flagged files with its recorded baseline, which is zero. Any touched file raises it, and the gate fails.
5. The new entry, in `.factory/definition/context/history.md`, tells the next agent this. It says to run `gofmt -l` on each touched file and `gofmt -w` on any that appear.

## What we chose not to do

We did not convert the Go files to LF here. That is a code change, and this kind of work item may only change the factory's own notes.

We did not raise the baseline to accept the flagged files. That would weaken a guardrail, which needs a human.

We did not add a new rule. A rule would live in the guardrails folder, which this kind of change may not touch. A note that every agent reads is enough.

We did not write a new file. The history file already exists for exactly this kind of lesson.

## What to watch for

The note is true only while the files stay CRLF. If someone converts them to LF, the note becomes noise. Whoever does that should delete the row.

The note is advice, so nothing enforces it. If agents keep failing this gate, a stronger fix is better. One option is a line-ending setting that makes checkouts use LF. That needs a person's approval.

The cause was read from the gate summary and the files, not from the failed run's transcript. If that run failed for another reason too, this row will not cover it.
