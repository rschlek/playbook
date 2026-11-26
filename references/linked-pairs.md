# A personal tracker beside a project tracker

The working rules every skill follows when a person keeps a personal tracker, their own list, beside a project's tracker, and the rule for what goes on a project tracker. "Trackers" in `references/conventions.md` states the rules; `references/tracker-lookup.md` finds both trackers' docs. Paths here are relative to the plugin's root folder.

The project tracker is the one everyone on the project sees; it answers what state the project is in and who is working on what. The personal tracker is one person's own list across every project; it answers what that person needs to do today. A link is the line on a personal item that points at one project ticket. To the user, the personal tracker is "your own list" and the project tracker goes by its own name or "the team's tracker"; the check is said in plain words, such as checking that your own list still matches the team's tickets; "linked pair", "pair check", "out of step", and "personal tracker" are not said to the user unexplained; and a tracker doc is called a tracker doc, never a recipe.

A person with no personal tracker: lookup finds one tracker, and nothing here applies except points 1, 2, and 9 of "Where a new ticket goes". On a project tracker whose doc has no `What goes here`, or says `everything` with no `Never` line, those points change nothing, and every skill reads and writes exactly as before. With no personal tracker and nothing in the doc keeping a ticket off the project tracker, a skill says nothing about a list of the person's own.

## Where a new ticket goes

1. Read `What goes here` in the project tracker's doc. Empty or missing means `everything`. The level comes from the doc; never ask ticket by ticket.
2. Apply the level first, then `Always` and `Never`, which win over the level for the kinds of ticket they name.
   - `everything`: the project's work goes in the project tracker, planning included: maps, plans, their steps, and single tickets. This holds for a person with a personal tracker too.
   - `outcomes`: the project tracker gets one ticket for each outcome of a plan, or a link to an outcome ticket that already exists. An outcome is a result someone outside the work would notice is finished; a step toward it is tracked only by the person doing it. The map, the plan, and its steps go in the personal tracker, under a parent linked to the outcome they serve.
3. Within what the level allows: work someone else on the project could pick up goes in the project tracker; a person's own breakdown of a ticket they already hold goes in the personal tracker, linked to that ticket.
4. What is only the person's own goes in the personal tracker at every level: reminders, routines, learning, preparation for their own planning, and anything they mark as private. It carries no link.
5. When still unsure, the personal tracker. Say where the ticket went; the person can share it later.
6. In the personal tracker, a project's items go in the project's `ref` place (its entry in the profile's `tracker.projects`); with no `ref`, where the personal tracker doc's New ticket role puts them.
7. Show the tracker in the review the skill already gives, and take one yes for every ticket in both trackers. Before the yes, the person may move any item to their own list. When the user moves an item to the other tracker before the yes, show the draft or review again with the change, and ask for the yes again. Nothing goes onto the project tracker against a `Never` line: say what the line is. The profile holds no standing personal override of the team's rule.
8. The record rule in "Documents" of `references/conventions.md` still holds: in a shared project, text for the project tracker is shown in full first and holds project facts only. `What goes here` can keep more off the tracker; it cannot put on it what the record rule keeps off.
9. `outcomes` and no personal tracker: say that the project tracker takes only outcomes and that the person has no list of their own to hold the plan, and offer to set one up through the `setup-playbook-profile` skill. Create nothing on the project tracker beyond the outcomes. A ticket that a `Never` line keeps off, with no personal tracker, is handled the same way: say what the line is, offer the list, and create nothing.
10. The check for a duplicate searches only the tracker the new ticket goes to.

## How a link is written and found

- The form: one line, `Link:` followed by the project ticket's full web address. For a project tracker whose tickets are files in a repository, the address is the ticket file's web address on the repository's host when the repository has a remote, else the repository name and the file path.
- Where it is kept: on the personal item only, where the personal tracker doc's `Link` label says under `Stored`. By default that is the first line of the item's description; a field of the tracker's own when its tool can search that field; the end of the title when the tool can search only titles; never a comment.
- One side only. Nothing is written to the project ticket. Several personal items may link the same ticket.
- Finding by it: `Find by ticket` returns every item whose link is a given address; `Find all` returns every item that links into a given project tracker.
- Which personal items carry a `Link:` line: an item that serves a project ticket directly, and the parent of a plan or map kept in the personal tracker, linked to the project ticket it serves; a step or question under that parent carries one only when it answers a different project ticket, and otherwise serves through its parent's link. An item with no link is the person's own, an idea not yet shared, or a step under a linked parent.
- A plan kept in the personal tracker counts as started when its first step starts, and as finished when it is closed. Filing a plan moves nothing in the project tracker.
- With no `Link` label in the personal tracker's doc, do not link, and say so once.

## A project's personal items

A project's personal items are the items in its `ref` place in the personal tracker, plus any item whose link points at one of the project's tickets. With no `ref`, they are only the linked items. Find them with one search of the `ref` place and the doc's `Find all`, keeping the linked items whose ticket is in the project's location in the project tracker.

## Keeping a pair in step

Compare states, never react to moments. For each project ticket that the person's items link:

- no linked item started: leave it;
- any linked item started or finished: the project ticket should be started;
- every linked item finished: propose closing the project ticket, with a short note.

Never move a ticket backwards.

- Whose tickets. Write only to a project ticket assigned to the person, or to an agent working for them. In a tracker with no assignees, and in a project whose tickets are not the person's to move, write nothing: report the difference and leave it. On a tracker whose team does not use playbook, or in a repository someone else owns, write only to the person's own tickets, in words a person would write.
- A ticket held by someone else. Write nothing to it, and say who holds it.
- At start. One yes covers the personal item and the project ticket together. Starting a project ticket nobody holds assigns it to the person, as the doc's Start says, and adds the linked personal item in the same step: show both first, and take one yes. When a personal item that links that ticket already exists, no second one is added; that item starts with the ticket. Everything the one yes will write, in both trackers, is shown first, including any note or status on the project ticket; nothing beyond what was shown is written.
- At done. Closing a personal item is the skill's ordinary close, with no extra question. Only closing the project ticket gets its own yes, with the note shown first. The person may edit the note. In a shared project the note follows the record rule.
- A complete personal list. Every project ticket assigned to the person has a personal item that links it. A ticket with none is found by setting the person's project tickets against what `Find all` returns; offer to add the missing items, on one yes.

## The check for pairs out of step

- Who runs it: `tackle`, `to-tickets`, `wayfinder`, and `guide-me`, by themselves, once per session, at their first tracker use. `capture` does not, so that adding one ticket stays quick. A person may ask for it at any time through `guide-me`.
- What it looks at: inside a project, that project's personal items only; everything only when the person asks.
- Its budget: one search of the personal tracker by link (`Find all`), and one batch read of the project tickets behind it for each part of the project tracker, which also returns the project tickets assigned to the person where the tool allows (where it does not, one more query of them for each part). It never reads items one by one. When it cannot check within that, or a tracker cannot be reached, it says so in one line and goes on.
- What it rests on: whether a project ticket has an item on the person's list rests only on the personal tracker doc's `Find all` or `Find by ticket` search, never on a listing of items, and a skill says a ticket has no item only when that search came back empty.
- One question per turn: the check's offers are made one per turn, before the step the user asked for, and a skill never asks two things in one turn.
- What it reports: each pair out of step by the states above; each linked item whose project ticket is now someone else's or closed, with who holds it and an offer to close the personal item; each project ticket of the person's with no personal item. When every pair is in step, it says nothing.
- What it changes: each difference only on the user's yes, under the rules above. `guide-me` writes nothing: it reports a count and at most three by title, and offers `tackle`, which applies the differences on the user's yes.
- Nothing runs between sessions. A pair that drifted is caught at the person's next session. A person may run the check on a schedule of their own; run with no person present it may read both trackers and prepare a list, and it writes to neither.

## Picking work

With no ticket named and a personal tracker in use, picking reads the project's personal items, then the project tickets behind the linked items in one batch for each part of the project tracker: the same read the check makes. A linked item whose project ticket is now someone else's, or closed, is not offered: say who holds it, and offer to close the item. Pickable work in the project tracker that nobody holds is shown when the personal tracker has nothing ready, or when the person asks for it. A ticket counts as taken when it is assigned to another person.

## Sharing later

- On request only. No skill shares anything on its own initiative.
- Through the skills that already create tickets: one item through `capture`, a plan through `to-tickets`, a map through `wayfinder`. Each shows its usual review, grouped by tracker, and takes one yes. In a shared project the text of every ticket is shown first.
- Only open work moves. The plan or the map, and its open steps or questions, are created in the project tracker, with one line in its body on what was already done. Finished items stay in the personal tracker and are not created again.
- Afterwards, the personal plan or map is closed with a line saying where it went. A step that stays the person's keeps its personal item, which now links the new project ticket. A step handed to someone else has its personal item closed.
- The new tickets are created unassigned, unless the person names who takes them in the review.
- Sharing follows `What goes here`. At `outcomes`, or against a `Never` line, no tickets are created: one note is added to the outcome ticket, saying what is left to do and what is done, in words a person would write, shown first and added on the user's yes. When the plan's parent links no outcome ticket, ask which project ticket the plan serves and add the note there; when there is none, say so and add nothing. The steps stay in the personal tracker, and the skill offers to close the ones handed over.
- Nothing is moved back. A shared ticket stays in the project tracker; one that should not be there is closed the way that tracker's doc says, never deleted.

## Which tracker each skill reads and writes

For a person with a personal tracker. With none, each skill uses the one tracker as before.

| Skill | Reads | Writes |
|---|---|---|
| `tackle`, picking | The project's personal items, then the project tickets behind its linked items | Nothing until a ticket is chosen |
| `tackle`, a named ticket | The tracker the ticket is in | That ticket. For a project ticket that is the person's, the personal item and the project ticket start under one yes, and closing the project ticket has its own yes |
| `capture` | The tracker the new ticket goes to, for a duplicate | One ticket in one tracker, by "Where a new ticket goes", and it says which |
| `wayfinder` | The tracker the map is in | The map and its questions in the project tracker, or in the personal tracker when the project tracker's doc keeps planning out |
| `to-tickets` | The tracker the map or plan is in, and each tracker a new ticket goes to, for a duplicate | The plan and its work tickets in the project tracker, or as the project tracker's doc says |
| `guide-me` | Both: maps, plans, and the state of the project from the project tracker; the person's ready work from the personal tracker | Nothing |

A split project tracker: everything here about the project tracker holds for each part. A ticket goes to the part that holds its kind, a link may point into any part, and each read of project tickets is one batch for each part.
