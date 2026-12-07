## The problem

`tally` reads a timesheet and prints the time spent on each project. A timesheet is a text file with one line per work session, such as `2026-11-20 site 1h30m`.

A user with several projects saw one line each. To get the overall time, they had to add the lines up by hand. That is slow and easy to get wrong.

## The idea

Think of a shop receipt. The items are listed first. The last line shows the sum of all items. We add that last line to the output.

## How it works, step by step

1. The user runs `tally` on a timesheet with `site` at 3h30m and `docs` at 0h45m.
2. The program prints the `site` line, then the `docs` line, largest first, as before.
3. The program adds up every session across all projects: 255 minutes.
4. It prints one more line, `total`, shown as `4h15m`. The line uses the same column layout as the others.
5. If the user runs `tally --project site`, the program prints only the `site` line. The total line is skipped, because that user asked about one project.

## What we chose not to do

We did not add a new flag to turn the total on or off. The request did not ask for one.

We did not add up the printed lines in the output code. The summing sits in the `tally` package, next to the per-project sum.

## What to watch for

The word `total` is now a reserved label in the output. A project that is itself named `total` would look like the grand total line.

An empty timesheet now prints a single `total 0h00m` line. Any later change to the output must keep the `--project` path free of this line.
