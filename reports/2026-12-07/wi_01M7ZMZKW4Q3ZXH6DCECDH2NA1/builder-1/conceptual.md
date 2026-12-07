# Conceptual breakdown

## The problem

tally reads a timesheet. A timesheet is a text file where each line says a date, a project and a duration. tally adds up the time for each project and prints one line per project.

A person looking at that output had no quick way to see the whole amount. They had to add the lines in their head. The issue asked for one more line at the end with the sum of everything.

## The idea

Print one last line labelled total. It looks exactly like the project lines. It has the same width for the name and the same style of duration, such as four hours fifteen minutes.

This keeps the output easy to read and easy to compare line by line.

If the person asks for one project with the single-project option, they asked a narrow question. They get only that project. A grand total there would be confusing, because it would not match the one project shown.

## How it works, step by step

1. tally reads every line of the timesheet into a list of entries.
2. If `--project` was given, it prints that project's line and stops. Nothing new happens here.
3. Otherwise it prints one line per project, largest first. This is unchanged.
4. Then it adds up the minutes of all entries. A new helper called `GrandTotal` does this.
5. It prints the result on a final line named `total`, using the same printing code shape as the other lines.

With the example timesheet, site has 3h30m and docs has 0h45m. The total is 4h15m.

## What we chose not to do

We did not add a flag to turn the total on or off. The issue did not ask for one.

We did not write a second way to format durations. The existing formatter is reused so the numbers always look the same.

We did not put the adding inside the main program file. The logic lives with the other logic, which keeps the main file a thin layer that only connects input and output.

## What to watch for

A project that is itself named `total` would look like the grand total line. The timesheet format does not stop that. The change does not handle it, and the issue did not ask.

Existing tests that print all projects now end with an extra line. Two of them were updated for that. Anyone who reads tally output in a script will now see one more line at the end.
