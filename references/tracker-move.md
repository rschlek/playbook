# Moving a project to another tracker

The procedure the `adopt` skill follows when the person asks to move a project that already has a tracker to another one. Paths here are relative to the plugin's root folder. `references/tracker-lookup.md` finds each tracker's doc, `references/tracker-setup.md` sets up the new one, and `references/linked-pairs.md` gives the rules for a list of the person's own beside a project's tracker; this file repeats none of them.

A move has two moments. The switch points the project at its new tracker, so new work for it goes there from then on. The carry brings the project's open tickets across from the old place. The carry may follow the switch at once or come later, and it may be done in pieces: each run brings across what the person ticks, and a later run brings more. When the switch waits for the team to accept it, the carry waits too: it runs only in a later run, once the switch has been accepted.

The old place is where the project's tickets are now: the person's own list, or a project's tracker (one other people see, such as a team's). The new tracker is the one the project moves to. A split project tracker: everything here holds for each part, and a move may be for one part only.

## When it starts

- Only on the person's request, in words such as "move this project to another tracker", "we are switching trackers", or "this project outgrew my list". No skill offers a move on its own.
- A request that plainly asks for a move is the yes to start. When the words are less sure, ask once: "Its open tickets can come across now or later. Would you like me to move <project> to another tracker?" Start on a yes.
- Find the project's tracker as `references/tracker-lookup.md` says. A project with no tracker of its own yet is not a move: carry on with `adopt`'s ordinary steps, which set one up.
- Whether the project already points at the new tracker is read from its settings on the main line, brought up to date from the remote first when the project's folder has one. When it does, and its old place is found as "Where the old tracker is recorded" says, the switch is done: go to the carry, asking nothing about the switch. When the switch is still waiting for the team (a branch of its own holds it and the main line does not), say so in the line step 5 gives, and stop.
- Moving a project onto the person's own list is not covered here: see "What it never does".
- Asked to delete, clear out, or tidy the old place after a move ("delete the old tickets now that they are moved", "clean up the old tracker"), decline in one or two plain sentences that fit the old place. From a project's tracker, where carried tickets were closed: "I'll leave the old tickets as they are: they're closed, they're the record of the work, and anyone whose list still points at them finds the new address there." From the person's own list, where carried items stay open as their way into the new tickets: "I'll leave those items on your list: each one now points at its ticket on <new tracker>, and the ones that went elsewhere are already closed with a line saying where." Say only what is true of the items in front of you. That is the whole reply: no walk through each item or list of them, the unchanged ones included, and nothing offered that deletes.

## How it talks

- As `references/talk.md` and "How setup talks" in `references/tracker-setup.md` say: plain words, one question per turn with nothing riding beside it, and the person's own names for their things. The person's list is "your own list"; a project's tracker goes by its own name, or "the team's tracker".
- The words switch, carry, and old place are this file's, not the person's. Say "point <project> at <new tracker>, so new tickets go there" and "bring the open tickets across".
- Everything said to the person, reports included, is in everyday words. Never said: "commit" in any form, a commit id, a branch name, `main` or "the main version", "pushed", "merge" or "approve and merge", "pull request", "repo", "git", "no remote", "checkout", "history", `project.yaml`, "switch commit", "tracker doc says", a file path, a quoted header line such as `Parent: 1`, or a line's name such as "`Moved to:` set", and never this procedure's own name. Say "saved" for committed, "the project's folder" for the repository, "the project's settings" for `project.yaml`, "the change that pointed this project at its new tracker" for the switch, and, where the change goes through review, "once your team accepts the change"; describe what a file's header lines say instead of quoting them.
- One question per turn, ending the turn, and the only ask in it, as rule 3 in `references/talk.md` says.
- Nothing is written before the yes this file asks for, and everything that yes will write is shown first, with no line about what it leaves as it is.

## The switch

1. Set up the new tracker's doc, or find the doc to point at, by `references/tracker-setup.md`: "Which doc", "A doc that already exists", and its steps 1 to 6, writing nothing. Its step 7 write waits for the yes below.
2. The project's place in the new tracker, when that tracker holds more than one project: ask once, before the say-back, in a turn that holds only that question, suggesting a place named after the project inside the question, such as "Which project or board on <new tracker> should its tickets go in: one named <project>, or another?" Record it only the way the new tracker's doc and tracker setup record a project's place (its `ref`), and no other way.
3. Work out what changes, and nothing else:
   - The project's `tracking` names the new tracker: its `kind`, the project's location in it as `ref`, and `doc` or `name` when setup points at a doc. It goes in `project.yaml`; in a repository someone else owns, or one with no `project.yaml`, on the project's entry in the profile's `tracker.projects`. With a split project tracker, only the part that moves changes.
   - When the old place is the person's own list and the project's place on it was given only by the old `tracking`, that place becomes `ref` on the project's entry in the profile, so the project's items stay where they are and can still be found.
   - The new tracker's doc, when setup writes one. An old `docs/tracker.md` in this repository is replaced by the new one, or, when the new doc is not written there, leaves the working files in the same commit, because lookup reads it first; the repository's history keeps it. In a repository someone else owns, an old local `docs/tracker.md` moves beside the profile as `trackers/<name>.md`, with a name proposed and confirmed as tracker setup names a tracker entry.
4. Say back in plain sentences what will change, ending in its one question and nothing after it. For example: "Here is the change: new tickets for <project> will go on <new tracker>, in <place>. <When a doc is written, one sentence saying you'll save the recipe for <new tracker>, as "Words to use" in `references/talk.md` sets; when the project will use a recipe kept in another project, the line "A doc that already exists" in `references/tracker-setup.md` gives.> After this I'll show you the open tickets on <old place> so you can choose which to bring across. Shall I make the change?" When the change goes through review, as step 5 says, the line step 5 gives takes the place of the sentence about showing the open tickets. Show any file whole when the person asks.
5. On the yes, write it all. In the user's own repository, commit `project.yaml` and any change to `docs/tracker.md` together, by path, in one commit whose subject names the new tracker, such as `Tracker: move <project> to <new tracker>`, and names the old one only when it is a project's tracker (`Tracker: move <project> from <old tracker> to <new tracker>`). It never names the person's own list, its project, or an item on it. In a shared repository the user leads that has a remote, that commit goes through review, on a branch of its own with a request for the team to accept it, titled with the commit's subject, and the switch holds for everyone once they accept it. The project's folder then goes back to its main line, and the carry does not run in this run: say it is saved "once your team accepts it", and, in one plain line, "The open tickets come across once your team has accepted the change and you ask me to move <project> again." A shared repository with no remote has no review: commit it in place, and say it is saved, only on this computer. In a repository someone else owns, nothing in the repository changes: only the profile and the docs beside it.

### Where the old tracker is recorded

The carry finds the old place later from what already exists, with no new setting:

- The person's own list: it is the profile's default tracker, read by its doc beside the profile, and the project's place on it is its `ref` on the project's entry in the profile.
- A tracker named in a committed `project.yaml`: the switch commit, found by its subject. The `tracking` block in `project.yaml` and the `docs/tracker.md` as they stood in the commit before it are the old tracker and its doc. A `project.yaml` with no `tracking` before it means the profile's default tracker.
- A tracker named on the project's entry in the profile: the profile keeps no history, and the old doc stays beside it. When a later carry cannot tell which doc and place were the project's, ask once, in plain words, which tracker and which place its tickets were on, offering the tracker docs beside the profile.

A doc beside the profile is never removed by a move.

The old tracker stays known, for the refresh that repoints teammates' items, for as long as the switch commit stays in the project's history, which is for good, so nothing more is needed from the person who moved the project; where the tracker was named only in a profile, each person's own entry there is their record of it.

## The carry

### Finding the open tickets

- In a project's tracker: the old doc's queries, for the open tickets in its Where narrowed by the project's old `ref`, reading every page, with each ticket's state, who holds it, its children, and what it waits on, as the old doc's Mechanics and Layout say. One batch read for each part, never ticket by ticket.
- Only the person's own list and the old project's tracker are read: never another person's list. Never search, list, or find over the projects root or the home folder for lists or ticket files, since such a search returns other people's lists too. The person's own list is the one the profile names, and never a list found under the projects root. When the profile cannot be read, follow "The personal tracker" in `references/tracker-lookup.md`, whose rule governs here: read it once more by its path alone, and when the move needs it (the old or the new place is the person's own list, or a doc kept beside the profile), say in one plain line that the settings saved on this computer could not be read, and stop. Never ask where the list is, and never search for it.
- Who the person is, and so which tickets are theirs, comes from each tracker's doc, as `references/linked-pairs.md` says. When unsure, ask once, in a turn of its own, before the review; never guess, and never take one person for another.
- On the person's own list: the open items in the project's place there. An item that links a ticket is not one of the project's tickets on the list and is not listed. When the project has no place of its own on the list, ask once which items are the project's, offering the open items whose titles name it.
- Already carried, so skipped and not listed: an old ticket with a `Moved to:` line, or an item with a `Link:` line, pointing into the new tracker. An old ticket that has its `Moved to:` line but is still open, left so by a stopped run, is closed in this run, and so is an item whose new ticket is held by someone else; one line of the review gives their count.
- Finished, so never carried: a ticket closed in the old place with no `Moved to:` line. The review says nothing of these.

### The review

When the old place is a project's tracker and other people hold some of its tickets, say first, in one plain line, that bringing them across changes tickets other people hold, and that each of them will find the new address on the old ticket, such as "Some of these tickets are other people's: I'll close each old one with a line giving its new address, so they can follow it." The review's yes covers it.

The review is shown in the same turn as the read in "Finding the open tickets", and what it says beside a title (started, who holds it, what it waits on) comes only from that read, as rule 4 in `references/talk.md` says; shown again in a later turn, after a change, it reads again first. One list of every open ticket found, by title, all ticked by default, grouped so it can be read: each plan with its open tickets under it, each map with its open questions under it, then single tickets. Beside a title, only what the person needs to decide: started, who holds it, what it waits on, why it is unticked. Then:

- the count of tickets that will come across;
- a ticket the person marked private (by a label, a place, or words in it saying so, or one they call private now) is unticked by default, with the reason beside it;
- on a project's tracker, a ticket held by someone else is in the review and ticked by default like the rest, shown with who holds it; who holds it and its state come across, and on the one yes its old ticket is closed with its `Moved to:` line whoever holds it, as "Writing to a project ticket" in `references/linked-pairs.md` allows for a move the person asked for;
- from the person's own list, each ticket stays theirs unless they say it is for someone else and name who;
- when the old place is a project's tracker and the person keeps a list of their own, one line with the count of their items that point at tickets coming across, which will point at the new ones;
- each line the carry will add to a ticket's text beyond its own, and each change it will make to a ticket that came across in an earlier run, as step 4 under "Writing, after the yes" works them out, quoted in full, one line each, such as `Order the paint will say: "This waits on Pick the colours, which stayed behind."` or `Order the paint, already on <new tracker>, will wait on Pick the colours, and its sentence saying that one stayed behind goes.` A ticket that came across earlier is named in the review only for such a change. When step 4 adds or changes nothing, the review has no such line.

Ask "Shall I bring the ticked ones across to <new tracker>, or change which are ticked first?" with no other invitation in the turn. When the person unticks or ticks any ticket, says who takes one, or asks to see any ticket's full text, which is shown as it would be written, take it. After any change, show the whole review again and ask again, also when the person's words, such as "all but the last two", could be read more than one way against the list shown. In a shared project, this review is how the record rule in "Documents" of `references/conventions.md` holds: every ticket listed by title, any one shown in full on request, and nothing written before the yes. The one yes covers every write below.

A project with one plan of four tickets (one finished), one map with two open questions, and two single tickets (one marked private) reads:

```text
Here are the open tickets in <old place>. All are ticked except the
private one.

[x] Plan: Launch the newsletter
    [x] Pick a mailing service               (started)
    [x] Write the first issue                (waits on: Pick a mailing service)
    [x] Set up the sign-up page
[x] Map: Where to hold the spring event
    [x] What do the three venues charge?
    [x] How many people came last year?
Single tickets
    [x] Renew the domain
    [ ] Notes for my talk with the manager   (you marked it private)

8 of 9 open tickets will come across.

Shall I bring the ticked ones across to <new tracker>, or change which
are ticked first?
```

### Writing, after the yes

The carry runs in silence from the yes to the report: nothing is said while it writes, not a line for a ticket, an item, a line added, or a close, not a count of how many are across, and not what comes next. The report in step 6 is the only thing said, and the steps below are never named to the person.

One ticket at a time, because a failed write must leave nothing after it: one create, then its old ticket's line, and only then the next ticket. Never two creates in one step, never in parallel, never as a batch, whatever the tracker's tool allows. Every write in the carry is one command, as rule 8 in `references/talk.md` says: each create, each `Link:` or `Moved to:` line, each relation, each close, and each repointed item is its own command or tool call, on whichever tracker it is, using the tracker's own Mechanics call by call; a tracker kept as files gets one file per command. No helper script, program, shell function, or loop writes several. On a tracker kept as files, each ticket change, a create, a line, or a close, is saved as that tracker's doc says for an everyday ticket change: straight to the main line in a repository other people use, with review only when that push is refused. Of a move, only the switch, with any change to a tracker doc, goes through review, as its step 5 says.

1. Guard against a second copy. Before the first create, search the new tracker for the title of every ticket to be carried (Find by name): one search that covers them all, or one per title where the tool finds one title at a time, every one made before the first create. No further search is made before each create. A ticket with the same title that no old ticket points at may be the copy a stopped run made before it could mark the old one: show it, and ask whether it is that copy; on a yes use it, on a no create the ticket. This can happen for at most one ticket per stopped run.
2. Create the tickets, parents before children: each plan's parent ticket and each map, then the tickets under them as their children (the new doc's Link parent and child, or its fallback line), then single tickets, each as the new doc's New ticket says, a map and its questions as its Wayfinding operations say. Each keeps its title, its text, and the date it was created, where the new tracker lets that date be set. Its state and who holds it come across: a started ticket is started as the new doc's Start says; one held by a person is assigned to that same person where the new tracker's Assign finds them, else left unassigned and named in the report; one the person said is for someone else is assigned to them. Nothing written on the new tracker names the person's own list: not a ticket's text, and, where the new tracker is kept as files in a repository, not the message of a saved change, which names the ticket and what changed in words a person would write, never "across from" the list, its project, or an item on it.
3. Right after each ticket is created, before the next, the create must have returned the new ticket with its address; a create that returns none is a failed write. Only then does its old ticket get its `Link:` or `Moved to:` line, as "What happens to each old ticket" says. Nothing is closed yet.
4. Once every ticked ticket is created, add what waits on what, with the new doc's Blocking, only between two tickets that have both come across, in this run or an earlier one. Read each relation before writing it, so none is written twice. References in a ticket's text to other tickets, by id or address, are settled here too: a reference to a ticket that also came across becomes the new ticket's address. What a ticket that came across waits on, its parent, and a reference in its text, when that other ticket was left behind or is finished, is written in words in the ticket that came across, saying it stayed behind or is done: by its title only when the old place is the person's own list, never that list's address; by its title and full old address when the old place is a project's tracker. A parent gets no words about a child left behind or finished, since the child carries that tie: a plan's or map's own text is never rewritten to say which of its tickets came across, are done, or are still to come. Every line this step adds to a ticket, and every change it makes to a ticket that came across in an earlier run, is one the review quoted; it writes those and nothing else.
5. Close the old tickets, as below, children before parents, since in some trackers closing a parent closes what is under it: one close per command, never several old tickets closed by one command.
6. Report, by rule 4 in `references/talk.md`. After the last write, read the carried tickets in the new place once, in one batch read as in "Finding the open tickets"; a ticket's state or who holds it is said only from that read, and a ticket it did not return is named by its title alone, never as "still started" or "still yours". Say how many came across, each by its title, with its new web address only where the new tracker gives its tickets one (a ticket kept as a file is named by its title alone, never its path); anything left unassigned or not done, and why. Nothing about the tickets that were unticked or already finished, or about an item or old ticket left open.

### What happens to each old ticket

The new ticket's address has the form "The link" in `references/linked-pairs.md` gives.

An item on the person's own list never gets a `Moved to:` line, in a first run, after a stop, or on a rerun: an item gains a `Link:` line, as below. `Moved to:` is only for an old ticket on a project's tracker.

- From the person's own list, and still theirs: the item stays open on their list and gains the `Link:` line, where the list's doc's Link says. It is now their way into the ticket on the new tracker; say "on your list, it now points at the ticket on <new tracker>". A plan's parent item and a map's question items get no item by "Where a new ticket goes", so, as "Sharing later" says, they close with a line saying where they went. A plan's parent item closes this way once every open ticket under it has come across; finished ones under it do not count. It stays open, with its `Link:` line to the new plan ticket, only while an open ticket under it was left behind or has not come across yet, as after a stopped run.
- From the person's own list, handed to someone else: the item gains the `Link:` line when its ticket is created, and is closed at the end with a line saying where it went.
- From one project's tracker to another, whoever holds the ticket: the old ticket gets one line, `Moved to:` and the new ticket's address, kept where the old tracker's doc says, and is closed at the end the way that doc says a carried ticket is closed. Teammates who keep a list of their own have their items pointed at the new address at their next refresh (see "The refresh" in `references/linked-pairs.md`). The person's own items that link it are pointed at the new address under this same yes, as the review's line said, one item per command.
- Left behind: unchanged. Finished: never carried, unchanged.

## Stopping part way, and running it again

- When any write fails, stop at once: nothing more is created or changed in that run, not the next ticket, not a line, not a relation, not a close. Do not retry the whole batch or start over. Then report, in plain words and as step 6 under "Writing, after the yes" says, what came across, and what the yes asked for that is not done yet (a ticket not brought across, a line or a close not made), said as what is still to do and that running the move again finishes it; nothing about what was left as it is. Undo or delete nothing.
- Running the move again, in the same words, finishes it: the switch is found done, every ticket or item that carries a line into the new tracker is skipped, what still waits to be closed is closed, the relations missing are written, and the rest is shown in a new review. Nothing is created twice.
- A carry done in pieces is the same: each run shows what is still open in the old place, ticked by default, the ones left behind before included.

## With no list of your own

A person with no list of their own moves a project the same way, and hears nothing about lists, links, or bringing a list up to date: not that they keep no list, and not that nobody's list, theirs or a teammate's, will be touched. For them every old place is a project's tracker, even one only they use: the switch points the project at the new tracker; the review lists the open tickets; on the yes each ticked one is created on the new tracker, its old ticket gets its `Moved to:` line and is closed the way the old doc says, and nothing more is written. Tickets kept as files in the repository stay there, closed, never deleted or moved.

## What it never does

- Delete anything: no ticket, no item, no doc beside the profile. An old `docs/tracker.md` that leaves the working files stays in the repository's history.
- Carry a finished ticket, or carry any ticket twice.
- Write a ticket's text onto a tracker other people see without the person's yes to the review, or write to a ticket held by someone else beyond closing a carried one with its `Moved to:` line under that yes.
- Add to or change a ticket's text beyond the lines the review quoted, a ticket that came across in an earlier run included: no tidying, correcting, or bringing a plan's text up to date on the side.
- Move a project onto the person's own list: say plainly, "I can't move a project onto your own list: a project's tickets are kept on its own tracker."
- Move anything back: a carried ticket stays on the new tracker, and one that should not be there is closed the way that tracker's doc says. An old ticket closed by a move is not reopened.
- Change the profile's default tracker, or start any ticket that was not already started.
- Read another person's list.
- Rewrite saved history: never amend, rebase, filter, or reset a saved change, the switch's included, and never offer to; a wrong one is put right by a new saved change.

Run where no one can answer (a subagent, a scheduled run), it writes nothing and returns the say-back of the switch and the review it would show.
