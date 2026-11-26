# Writing the plan: two rules in full

Paths here are relative to the plugin's root folder, as in `SKILL.md`.

## A decision with no file yet

A decision from the conversation with no file yet is first written as one,
per "Documents" in `references/conventions.md`: always in a shared project,
on the user's yes in their own (if no, the plan states it in one line, as it
does with no repository unless the user asks for a project to keep the
records, which is the `new` skill).

## Run mode

When the tracker doc gives tickets a run mode, mark a ticket unattended (an
agent works it alone, with nobody watching) only if its `Check:` line names
a check a machine can run: a command, test, or script whose pass or fail a
machine observes with no person judging the result. Mark any other ticket
for a person, including one whose done line needs a person's eyes or
judgment ("looks right on the phone"), and say so in the ticket list.
