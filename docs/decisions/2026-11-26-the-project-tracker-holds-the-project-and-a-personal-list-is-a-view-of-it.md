# The project tracker holds the project, and a personal list is a view of it

Question: What does each tracker hold when a person keeps a list of their own beside a project tracker, and how are the two kept in step?

The project tracker holds the project's state: everything needed to finish it, and who is doing what. The person's own list holds their workload: what is theirs and what is coming to them, readable anywhere, even where the project tracker cannot be reached. When the two disagree, the project tracker is right. No setting keeps anything off a project tracker, and the check for pairs out of step becomes one summary with one yes.

## What was decided

1. Two jobs, one rule. The project tracker holds the project. The personal tracker shows the person their part of it, and stands alone. Where the two disagree, the project tracker is right, and the skills change the personal side to match or propose the change to the project ticket.
2. No setting on a project tracker. A tracker doc has no `What goes here` role: its levels `everything` and `outcomes`, its `Always` and `Never` lists, and setup's question about finished results or every step are removed. A team has no switch. In a shared project the record rule still holds. For a tracker other people use, setup proposes three house rules instead: show the exact text before writing anything to it, never offer a ticket held by someone else, and never offer a started ticket that names no one holding it.
3. Where a new ticket goes. Everything about the project goes on the project tracker: single tickets, plans and their work tickets, maps and their questions. For a person with a list of their own, the list also gets an item for each new project ticket that is theirs or coming to them: assigned to them, or made by their own planning and assigned to no one else. A ticket created for another person gets none. Each work ticket of a plan gets an item and the plan's parent none; a map gets one item and its questions none. What is only the person's own still goes only on their list. Each tracker's doc says who the current user is, and a ticket is the person's only by that.
4. The item is short: the ticket's title and the `Link:` line, nothing else. The state of the work lives on the project tracker. The review is still one review with one yes. It shows what goes on the project tracker and, in one line with a count, that the same tickets will show on the person's list. Before the yes the person may say which are for someone else, or that none go on their list.
5. Maps follow the project. A map goes on the tracker the project has defined, with no branch on whether the team uses playbook. For a person with a list of their own, `wayfinder` says in one line, before creating the map, which tracker it goes on. The person may keep it on their own list instead and share it later on request. A map kept on the person's own list stays out of the project until they share it: its research findings and answers are recorded on the map's own tickets on their list, and nothing is written into the project's repository for it. Sharing later has no `outcomes` branch: an item that stays the person's becomes the pointer to the new ticket, and one handed to someone else is closed with a line saying where it went.
6. The refresh replaces the check for pairs out of step. It runs at the first tracker use in a session by `tackle`, `to-tickets`, `wayfinder`, or `guide-me`, inside a project, when both trackers can be reached; `capture` does not run it, and a person may ask for it for everything at any time. It makes one `Find all` search of the person's list and one batch read per part of the project tracker that also returns the tickets assigned to the person. It compares four things:
   - a project ticket assigned to the person with no item: add the item;
   - an item whose ticket is now someone else's, or closed: close the item, with a line saying why;
   - an item started away from the project tracker, whose ticket is the person's or held by nobody, and not started: start the ticket;
   - every item for a ticket of theirs finished, the ticket still open: close the ticket, with a one-line note.
7. How the refresh is said. One summary in plain words with counts, the closing notes shown, and one yes that applies all of it. The person may say all but some, or ask to see the list. It is the first thing in the turn and the only question in it; what the person asked for follows in the next turn. When nothing differs it says nothing. When the person asks where things stand and their list has fallen behind, `guide-me` shows the full summary, with every closing note, and asks the one yes. It still writes nothing itself: on the yes, `tackle` applies exactly what was shown, without asking again.
8. Before starting a ticket, the skill reads that one project ticket when the project tracker can be reached. Held by someone else, or closed: it says so, does not start it, and offers to close the item.
9. When the project tracker cannot be reached, the skill says so in one plain line and works from the person's list as it stands. For a person with a list, a project tracker whose doc is not on the machine counts as one that cannot be reached. Starts and finishes are recorded on the list, and the next refresh that reaches both carries them across. This is ordinary, not an error. Picking starts from the list; unclaimed work on the project tracker is shown when the list has nothing ready, or when the person asks.
10. A list of one's own is still never required. A person without one sees every skill behave as in the released version, hears nothing about lists, links, or refreshes, and every ticket goes to the one tracker. A project may still leave the list out with `personal: false`.
11. Release 2 is not released until the owner has used it on their own trackers.

## Options considered

- A team setting that keeps planning off the project tracker: built, then removed. A person with no list of their own, on such a team, had nowhere to plan.
- Offering a private list on the spot, when the project tracker keeps planning out: not taken.
- A plan kept as a checklist on the project ticket: not taken.
- New tickets on the person's list until they ask to share: not taken. The project tracker would stop showing the project's state.
- Items on the list only for tickets the person has already taken: not taken. The list must show upcoming work where the project tracker cannot be reached.
- Maps on the person's list first when the team does not use playbook: not taken. It is a hidden branch a newcomer cannot see.

## What settled it

- Tests of the first build of release 2 in scratch projects.
- A walk through the built behaviour with the owner, held to the bar of one smooth first try for a newcomer: fewer rules, no hidden branches, one question per turn. The check as a queue of offers, one per turn before any work, did not meet it.
- Two concerns the design had to answer: not taking over a team's tracker, and keeping work on the person's own items aligned with the project and quick to do.
- The case of a project tracker reachable from only one machine: the person's list has to show their work everywhere else.

## Not settled here

- The text that changes in the conventions, the shared reference on linked pairs, each skill, each shipped tracker doc, the flow page, and the README. It is written with the rework.
- The version numbers, set at the release.

## Replaces

As a whole: 2026-11-24-what-goes-on-a-project-tracker-is-set-in-its-doc.md. In part: 2026-11-20-project-work-goes-to-the-project-tracker.md (points 2 and 5), 2026-11-19-linked-pair-in-step.md (points 6, 7 and 9, and points 2 and 3 of "Where planning lives"), 2026-11-24-a-linked-pair-is-two-tickets-kept-in-step.md (points 2 and 5), 2026-11-24-picking-starts-from-the-personal-list.md (point 4, the `wayfinder` and `to-tickets` rows of its table, and the last sentence of point 9), 2026-11-24-sharing-later-moves-the-open-work-on-request.md (points 6 and 7), 2026-11-20-nothing-runs-between-sessions.md (point 2), 2026-11-20-how-a-guide-me-session-goes.md (point 11), 2026-11-20-setup-starts-from-how-the-person-works.md (point 4), and 2026-11-25-the-tracker-work-is-built-in-two-releases.md (point 2, and the `guide-me` and "Outcome" defaults in point 4).
