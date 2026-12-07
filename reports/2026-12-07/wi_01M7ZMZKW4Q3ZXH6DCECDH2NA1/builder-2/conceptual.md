# Conceptual breakdown

## The problem

The tally tool reads a timesheet and shows how much time went into each project. A person who reads that list often wants one more number: how much time in all. Before this change they had to add the lines up by hand. That is slow and easy to get wrong, especially when durations like 3h30m and 0h45m must be combined.

## The idea

Add one extra line at the end of the list. It is labelled "total", and it shows the sum of every project. It looks exactly like the other lines, so the output stays easy to read and easy for other tools to read.

When someone asks for a single project with a single-project filter, they asked a narrow question. They get only that project's line, and no total.

## How it works, step by step

1. The tool reads the whole timesheet and turns each valid line into an entry with a project and a number of minutes.
2. Without `--project`, it groups entries by project and prints one line each, largest first.
3. A new helper then adds the minutes of every entry together.
4. The tool prints that sum as a line named `total`, using the same column width and the same hours and minutes style.
5. With `--project`, the tool prints that one project's line and stops before step 3.

For a sheet with `site` at 3h30m and `docs` at 0h45m, the output ends with `total` at 4h15m.

## What we chose not to do

- We did not add a new flag to switch the total on or off. The request did not ask for one, and the narrow `--project` case already leaves it out.
- We did not write a second way to format durations. The total goes through the same formatter as every other line, so the two can never drift apart.
- We did not do the arithmetic in the command wiring. The summing sits with the other summing code, where it can be tested alone.
- We did not add dependencies or new documents.

## What to watch for

- A project actually named `total` in a timesheet would look like the grand total line. The request fixed the label, so we kept it.
- Empty input now prints a `total` line of zero, where it used to print nothing. Anyone parsing the output should expect that.
- Errors in the timesheet still stop the tool before anything prints, so a partial total is never shown.
