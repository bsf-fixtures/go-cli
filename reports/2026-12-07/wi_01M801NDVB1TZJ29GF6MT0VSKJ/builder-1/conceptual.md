## The problem

The tally tool reads a timesheet. Each line holds a day, a project name and a time spent, like 2026-11-20 site 1h30m. The tool adds up the time for each project and prints one row per project.

A line whose project was just a dash, like 2026-11-20 - 45m, was accepted. The tool treated the dash as a real project and printed a row for it. A dash is almost certainly a placeholder or a mistake. Someone forgot to fill in the name, or an export tool left a blank marker. The tool should not quietly turn that into a project that does not exist.

The tool already has a rule for bad lines. A bad day or a bad duration is an error that names the line, because a timesheet that loses an hour without saying so is worse than one that refuses to total. The dash project was a gap in that rule.

## The idea

Treat a project that is exactly a dash as a malformed line, the same as a bad day or a bad duration. The tool stops at the first such line and says which line it was. It shows the bad value in quotes and gives an example of a good project name, so the person can fix the file at once.

Nothing else changes. Every other project name still works, including names that contain a dash, such as my-site. Only the single character a dash on its own is rejected.

## How it works, step by step

1. The tool reads the file or standard input one line at a time.
2. Blank lines and comment lines are skipped, as before.
3. Each remaining line is split into three fields: day, project, duration.
4. The day is checked. A bad day is an error.
5. New: if the project is exactly `-`, the tool stops with `line N: "-" is not a project name like site`.
6. The duration is checked. A bad duration is an error.
7. The command prints any error as `tally: <message>` on standard error, prints nothing on standard output, and exits with status 1.

The new check sits between the day check and the duration check. That keeps the checks in the same order as the fields on the line.

## What we chose not to do

We did not reject other odd names, such as an empty-looking name or names made of punctuation. The request named only `-`, and a wider rule could reject names people use on purpose.

We did not change the command itself. It already prints every parse error the same way, so the new message needs no new code there.

We did not add a lenient mode that skips the bad line. The tool's rule is to fail on the first bad line and never lose time silently.

## What to watch for

Any existing timesheet that uses `-` as a project will now fail to total. That is the intended result, but a person with old files will see the new error.

Only the exact field `-` is rejected. A name like `--` or `-site` is still accepted.

The error names the first bad line only. If a file has several bad lines, the person fixes them one at a time.
