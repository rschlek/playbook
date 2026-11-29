# A list of your own beside a project's tracker

The working rules every skill follows when a person keeps a personal tracker, their own list, beside a project's tracker. "Trackers" in `references/conventions.md` states the rules; `references/tracker-lookup.md` finds both docs. Paths are relative to the plugin's root folder.

The project tracker holds the state of the project: what is left to finish it, and who is doing what. It stands alone. The personal tracker is one person's view of their own part of that work, across every project, readable anywhere, even where the project tracker cannot be reached. When the two disagree, the project tracker is right.

A person with no personal tracker, or a project whose entry in the profile says `personal: false`: lookup finds one tracker, every ticket goes there, nothing in this file applies, and a skill says nothing about lists, links, or the refresh: not even that the person keeps no list, that nothing will be added anywhere else, or that no one's list will be touched.

The person, on the project's tracker, is who that tracker's doc says the current user is, under its `Who the current user is` label in Mechanics. When a skill is unsure who the person is (that read gives nothing or fails, the profile cannot be read, or more than one holder could be them), it asks once, in a turn of its own, before any summary, and goes by the answer. It never guesses: not from a name that looks like theirs, the folder a list sits in, or who holds the most tickets; it never takes one person for another, and never reads another person's list to work it out.

Words to the user: the personal tracker is "your own list"; the project tracker goes by its own name, or "the team's tracker", or "the project's tracker"; the refresh is "bringing your own list up to date" with the team's tracker. "Personal tracker", "linked pair", "pair check", "out of step", "out of sync", and "refresh" are never said to the user, explained or not: say that their own list differs from the team's tracker, or has fallen behind it. No file, folder, path, or header line is shown, and no version-control word (commit, remote, branch, repo, git) is said, unless the person asks; a change is "saved". One question per turn, with nothing riding beside it.

## Where a new ticket goes

1. Everything about the project goes on the project's tracker: single tickets, plans and their work tickets, decision maps and their questions.
2. The person's own list also gets a short item for each new project ticket that is theirs or coming to them: assigned to them, or made by their own planning and assigned to no one else. The item is the ticket's title and its `Link:` line; nothing else is copied. A plan's work tickets each get an item and its parent ticket gets none; a decision map gets one item, for the map, and none for its questions. A ticket created assigned to another person gets no item.
3. What is only the person's own goes on their own list, with no link: reminders, routines, learning, preparation, and anything they call private. So does their own breakdown of a ticket they hold, when they say it is theirs: its steps go under that ticket's item. When their list has no item for that ticket yet, the item is added first, in the same draft and under the same yes, when the ticket is theirs; when the ticket is not theirs, each step goes on their list with its own `Link:` line. When unsure whether something is project work or the person's own, it goes on their own list: say so, and that it can be shared later.
4. On the person's list, a project's items go in the project's `ref` place (its entry in the profile's `tracker.projects`); with no `ref`, where the personal tracker doc's New ticket role puts them.
5. One review, one yes. The skill's usual review shows what goes on the project's tracker and, in one line with a count, that the same tickets will show on the person's own list. Before the yes, the person may say which tickets are for someone else (those get no item) or that none should go on their list; show the review again with the change, and ask again. A ticket the person says is for someone else, with no name given, is created unassigned and gets no item on their list.
6. A decision map: before creating it, `wayfinder` says in one line which tracker it goes on. When the person answers to keep it on their own list, the map and its questions are created there instead, with no link, and can be shared later. With any other answer, or a plain yes, the map goes on the project's tracker. For a map kept on the person's own list, research findings and answers are recorded on the map's own tickets on their list, and nothing is written into the project's repository for that map (no research document, no decision file, no glossary entry) until the person shares it; records for every other map are unchanged.
7. In a shared project, the record rule in "Documents" of `references/conventions.md` holds: text for the project's tracker is shown in full first and holds project facts only. The check for a duplicate searches only the tracker the new ticket goes to.

## The link

- The form: one line, `Link:` followed by the project ticket's full web address. For a project tracker whose tickets are files in a repository, the address is the ticket file's web address on the repository's host when the repository has a remote, else exactly the repository folder's name, a slash, and the ticket file's path from the repository's root with forward slashes, and nothing else.
- Where it is kept: on the item only, where the personal tracker doc's `Link` label says under `Stored`. Nothing about the person's list is written on the project's tracker: not on a ticket, not in a note, and, for a project tracker kept as files in a repository, not in the message of a saved change, which names the ticket and what changed in words a person would write. Several items may link one project ticket; a step under an item serves through that item's link; an item with no link is the person's own, or not yet shared.
- Finding by it: `Find by ticket` returns every item whose link is a given address; `Find all` returns every item that links into a given project tracker. Whether a ticket has an item rests only on those searches, never on a listing of items: say a ticket has no item only when the search came back empty.
- A project's items are those in its `ref` place on the person's list plus every item whose link points into the project's location; with no `ref`, only the linked items. One search of the `ref` place and `Find all` find them.
- With no `Link` label in the personal tracker's doc, nothing is linked: no item is added for a project ticket, the refresh does not run, and the skill says so once.

## The refresh

The refresh brings the person's own list and the project's tracker in line: mostly the list, and a project ticket only where the person's own work on their list has moved ahead of it. These rules call it the refresh; to the user it is "bringing your own list up to date".

- When: once per session, at the first tracker use by `tackle`, `to-tickets`, `wayfinder`, or `guide-me` inside a project, when both trackers can be reached. `capture` does not run it. A person may ask for it at any time, for every project.
- What it reads: inside a project, that project's items only; everything when the person asks. One `Find all` search of the person's list, and one batch read for each part of the project's tracker that also returns the tickets assigned to the person (one more query per part where the tool cannot). Never items one by one.
- What it compares, the project's tracker being right:
  1. a project ticket assigned to the person with no item on their list: add the item;
  2. an item whose project ticket is now someone else's, or closed: close the item, with a line saying why;
  3. an item the person started away from the project's tracker, whose ticket is theirs or held by nobody and not started: start the ticket (one held by nobody is assigned to them, as the doc's Start says);
  4. every item for a ticket of theirs finished, the ticket still open: close the ticket, with a one-line note.

  An item closed under 2, or by the check before starting, takes the list's closed state for work set aside where its doc has one, else its done state, with the line saying why; when the project ticket was finished, the item closes as done.

  An item whose ticket was closed with a `Moved to:` line is repointed to the new address in the same summary, not closed. The refresh reads that line in the closed ticket's own text, where the tracker's doc says, which the batch read returns; while a project's old tracker is known (`references/tracker-move.md` says where that is recorded), `Find all` also runs once for the old tracker's address, so an item still pointing there is found and repointed in the same summary.
- How it is said: one summary in plain words with counts, such as "Since you were last here: three new tickets are yours, one was taken by a teammate, and you finished two items whose tickets are still open", with the notes for 4 shown in full, and one yes that applies all of it, closing the tickets in 4 included. The person may say "all but" some, or ask to see the list. It is the first thing in the turn and the only question in it; what the person asked for follows in the next turn.
- When nothing differs, it says nothing at all: not that the person's own list already matches the team's tracker, that nothing changed, or that the two were compared. When something differs, the summary names only what differs, never what already matches. `guide-me` writes nothing: when something differs it shows the full summary, the counts and every closing note in full, exactly what the one yes would write, and asks that one yes; on the yes it starts `tackle`, which applies exactly what was shown without asking again and then goes on to the pick. Anything `tackle`'s own reads find that was not in what was shown is not applied on that yes: it is shown and asked as a refresh of its own.
- Nothing runs between sessions. What drifted is caught at the person's next session.

## Writing to a project ticket

These hold for every write to a project ticket, the refresh's included.

- Only the person's own. Write only to a project ticket assigned to the person or to an agent working for them, or to one nobody holds when the person starts it. Write nothing to a ticket held by someone else, and say who holds it. Where tickets are not the person's to move (a tracker with no assignees, a project whose tickets others move), report the difference and write nothing. On a tracker whose team does not use playbook, or in a repository someone else owns, write in words a person would write. Never move a ticket backwards. The one exception is a move: when the person asks to move a project to another tracker, the carry in `references/tracker-move.md` may close, with its `Moved to:` line, every open project ticket it carried across, whoever holds it, on the one yes to its review, which names who holds each ticket; who holds a ticket comes across with it.
- Before starting a ticket, when the project's tracker can be reached, read that one project ticket with its tracker's Fetch, in the same turn as the offer to start it. Held by someone else, or closed: say so, do not start it, and offer to close the item on the person's list. Otherwise one yes starts both: a ticket nobody holds is assigned to the person, as the doc's Start says, and its item is added when `Find by ticket` finds none; an item that exists starts with the ticket. Everything the yes will write, on both trackers, is shown first.
- Read it before saying it. Nothing is said about a project ticket (that it was read or checked, who holds it, that it is free, still open, or the person's) unless that ticket was fetched from the project's tracker in this same turn, and then only what that read returned. The item on the person's own list is not the ticket: its title, its state, and its `Link:` line say nothing about who holds the ticket now, and neither does a read from an earlier turn, the refresh's included. This holds for every wording, such as "I checked the team's ticket", "I re-read it", "it's assigned to you", "nobody has taken it", or "it's still yours". When the read was not made or failed, say nothing about the ticket's state and do not start it: say in one plain line that the team's tracker could not be reached, as "When a tracker cannot be reached" says.
- At done: closing an item on the person's list is the skill's ordinary close, with no extra question. Closing a project ticket the person is finishing with the agent, through `tackle`, gets its own yes, with its note shown first (inside the refresh, its one yes covers the closes in 4); the person may edit the note, and in a shared project it follows the record rule. When a project ticket closes, the items that link it close too.

## When a tracker cannot be reached

- The project's tracker: say so in one plain line, such as "I can't reach the team's tracker from here, so I'm working from your own list as it stands", and go on from the person's own list. The line names no file, folder, path, or project that the tracker or its description is kept in, never says "tracker doc", and says nothing of how anything is stored (no commit, remote, branch, or repository). This is ordinary, not an error: the list is meant to stand alone. Starts and finishes are recorded on the person's list only; the next refresh that reaches both carries them across (3 and 4 above). A new ticket for the project cannot be created there now: offer to keep it on the person's list, with no link, to share later. A project tracker whose doc, or the project holding it, is not on this machine counts as one that cannot be reached: the same one line may add, in a few words and not as a question, that the skill can fetch it when the person says where it is.
- The person's own list: say so in one line and work with the project's tracker alone. No item is added; the next refresh adds what is missing (1 above).

## Picking work

With no ticket named, picking reads the project's items on the person's own list, which hold what is theirs and what is coming; when both trackers can be reached, the refresh has already run. Unclaimed work on the project's tracker that has no item on the person's list is shown when their list has nothing ready, or when they ask. A ticket counts as taken when it is assigned to another person. The chosen ticket is read before it starts, as above.

## Sharing later

- On request only: no skill shares anything on its own. One item through `capture`, a plan through `to-tickets`, a kept map through `wayfinder`, each with its usual review and one yes. In a shared project the text of every ticket is shown first.
- Open work is created on the project's tracker, a shared plan's parent ticket first with its open work tickets under it, unassigned unless the person names who takes it in the review, with one line in its body on what was already done; a shared map's body carries the answers and findings recorded so far. Finished items stay behind and are not created again.
- Then each open item that was shared: one that stays the person's becomes the pointer to its new ticket, gaining the `Link:` line; one handed to someone else, or one that "Where a new ticket goes" gives no item (a plan's parent, a map's question), is closed with a line saying where it went.
- Nothing is moved back. A shared ticket stays on the project's tracker; one that should not be there is closed the way that tracker's doc says, never deleted.

## Which tracker each skill reads and writes

For a person with a list of their own; with none, each skill uses the one tracker as before. `tackle`, `to-tickets`, `wayfinder`, and `guide-me` make the refresh's reads first, once per session, and `tackle`, `to-tickets`, and `wayfinder` write its changes on its one yes (after `guide-me`, `tackle` writes them on the yes `guide-me` asked).

| Skill | Reads | Writes |
|---|---|---|
| `capture` | The tracker the new ticket goes to, for a duplicate | One ticket, by "Where a new ticket goes", and its item when it is the person's; it says which tracker |
| `tackle`, picking | The project's items on the person's list | Nothing until a ticket is chosen |
| `tackle`, a named ticket | That ticket, and its project ticket before starting | The ticket and its item, under one yes; closing a project ticket has its own yes |
| `wayfinder` | The tracker the map is in | The map and its questions on the project's tracker and one item for the map, or all of it on the person's list when they keep it there |
| `to-tickets` | The tracker the plan is in, and each tracker a new ticket goes to, for a duplicate | The plan and its work tickets on the project's tracker, and an item for each work ticket that is the person's |
| `guide-me` | The project's state from its tracker, the person's ready work from their list | Nothing; on the refresh's one yes it starts `tackle`, which writes |

A split project tracker: everything here about the project's tracker holds for each part. A ticket goes to the part that holds its kind, a link may point into any part, and each read of project tickets is one batch for each part.
