## The problem

Before an agent changes this repo, it reads short notes about it. Two notes were wrong about one feature.

Picture a person who runs the tool on a timesheet and wants only the hours for the project "site". The tool can do that. But the notes said it had no options at all. They also never mentioned the part that adds up one project.

An agent that trusts those notes may tell a user the feature is missing. It may also add a second copy of it.

## The idea

Think of the notes as a map of a town. The town gained a street, and the map still showed an empty lot. The fix is to redraw the map. The town stays as it is.

## How it works, step by step

1. A user runs the tool with the option `--project site` and a timesheet file.
2. The program reads the whole timesheet first. A bad line anywhere is still an error, never a quiet zero.
3. It then adds up the minutes for the named project. This is the function `ProjectTotal`. A project with no entries gives zero.
4. It prints one line with that project's total.
5. The notes now describe these steps. The map of folders lists `ProjectTotal` and the option. The conventions say `--project` is the only option.

## What we chose not to do

We did not change any code. The behaviour was already right.

We did not rewrite the whole set of notes. Other lines are also stale, such as the claim that the command has no tests. We left those for a later pass to keep this change small.

## What to watch for

Notes drift when code changes and nobody updates them. A new option should come with a note edit.

The runbook still has old test counts. A later pass should fix them.
