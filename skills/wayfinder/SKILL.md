---
name: wayfinder
description: >-
  Chart a piece of work whose way is not yet clear, too big for one agent
  session, as a decision map in the tracker (one map ticket naming the
  destination, one child ticket per open question), then work its questions one
  at a time until the way to the destination is clear. Works for any kind of
  project: software, a compliance process, research, a personal project. Use
  when the user asks for it ("wayfinder", "chart a map for X", "make a
  decision map", "map out this idea", "work the map", "take the next question
  on the map"), or agrees when the guide-me skill offers it. Do NOT use to
  stress-test a plan in one sitting (that is grill-me), to turn a finished map
  into work tickets (that is to-tickets), to do a ticket (that is tackle), or
  to add one ticket (that is capture).
---

# Wayfinder

A loose idea has arrived, too big for one agent session and wrapped in fog: the way from here to the **destination** is not visible yet. This skill charts the way as a **decision map** in the project's tracker, then works its **question tickets** (each resolved by a decision, not by a slice of the work) one at a time until the route is clear.

The destination varies: a spec to hand off, a choice to lock before planning, a process to settle before it is written down. Naming it is the first act of charting, because it fixes the scope. `MAP.md` sits beside this file and holds the map body format, the ticket types, and the fog and scope rules.

## Talk first

Your first command, unless this session already ran it, reads the profile setting and nothing else: `printenv PLAYBOOK_PROFILE`, or `$env:PLAYBOOK_PROFILE` in PowerShell, alone in its call, not even beside the read of the talk file. Nothing runs before it, beyond your tool's own read of this skill: no listing or search of any folder (`ls`, `Get-ChildItem`, `rg --files`), not even to get your bearings. A path that command prints is read next, by that literal path, in a read of its own (the file-read tool where there is one), never inside `ls` or another `cat`; when it prints none, go on as "Find the profile" in `references/tracker-lookup.md` says. Then, before any other step, read `references/talk.md` and keep to it in every turn, reports included. Paths such as these are relative to the plugin's root folder, two levels above this skill's folder. In short: while working, nothing beyond what its first rule allows, never a note to yourself; plain words, never a file path, header line, "profile", "repo", "template", or version-control word; a ticket by its title; one question per turn, the last thing in it and the only ask, with no other request, offer, or suggestion anywhere in the turn; nothing about a team ticket not read this turn; never guess who the person is; name only what differs, never what stays as it is; one write per command; never amend, rebase, filter, or reset saved changes, and never offer to.

## Rules

- **Started on the user's yes.** Never start this skill on your own initiative: charting creates tickets and commits an effort to several sessions. When you think a map is needed, offer it and wait for the user's yes.
- **Plan, don't do.** Each ticket resolves a decision; the map is done when nothing is left to decide. The pull to just do the work is the sign you have reached the map's edge. When no open question is left, hand off as "Check the end" says; the `to-tickets` skill writes the plan and the work tickets. Never create work tickets here.
- **Refer by name.** In everything the user reads, call a map or ticket by its title, never by a bare id or number. The link rides inside the name.
- **One ticket resolved per session**, research tickets excepted.
- **Claim before work.** Claim a ticket before touching it, so concurrent sessions skip it. Expect other sessions to edit the tracker at the same time; fetch the map fresh before writing to it. A session that stops without resolving the ticket it claimed releases the claim, as the Claim operation says, and leaves a Note saying where it stands.
- **Human in the loop or agent alone, per type** (see `MAP.md`). A ticket worked with the user resolves only through that live exchange; never answer the user's side yourself.
- **Records go in the repo.** Read "The decision map" and "Documents" in `references/conventions.md`. Decisions and research need a repository; with none, say so and offer the `new` skill. Every record holds project facts only, for a reader who opens the project cold. Before writing one into a shared project, show the user the exact text and wait for a yes; text posted to a shared project's tracker is shown first too. After that yes, write exactly the text shown: nothing added or reworded, and no ticket body, note, or line the review did not show.

## Find the tracker

Find and read the tracker doc as `references/tracker-lookup.md` says, before the first tracker call, any profile by its gated steps (`PLAYBOOK_PROFILE` alone first; when it is set, look nowhere else): it covers where the doc is, empty roles, House rules (they can narrow this skill, never remove a confirmation), a split project tracker, and what to do when no doc is found. A map lives in the project's tracker (its primary part when the tracker is split). With a list of the user's own, bring that list up to date at the first tracker use, as "The refresh" in `references/linked-pairs.md` says, and when the user asks to share a map kept on their own list, follow its "Sharing later". With one tracker, say nothing about lists, not even that the user keeps none. Do every tracker step through the doc's `## Wayfinding operations` (Map, Child ticket, Type marker, Claim, Frontier query, Resolve), with its `## Mechanics` for the calls, and obey its `## House rules`. When an operation the step needs is empty, stop and ask the user to fill it through tracker setup.

## Chart the map

The user invokes this with a loose idea.

1. **Name the destination.** Invoke the `grill-me` skill and the `glossary` skill to pin down what this map is finding its way to. The destination fixes the scope, so it is settled first.
2. **Map the frontier.** Grill again, **breadth-first**: fan out across the whole space rather than deep on one thread, surfacing the open questions and the first steps takeable now. **If this surfaces no fog** (the way is already clear and small enough for one session), you do not need a map: stop and ask the user how they would like to proceed.
3. **Create the map** with the Map operation, its body in the shape `MAP.md` gives: Destination and Notes filled in, Answers so far empty, the fog sketched into Not yet specified. No open question is listed in the body. With a list of the user's own, first, in a turn of its own that asks nothing else, name the map and its questions by title and say in one line which tracker the map goes on and, when it is the project's, that one item for it goes on their own list, as "Where a new ticket goes" in `references/linked-pairs.md` says; that yes covers what was named, the reply answers only where the map goes, and when the user answers to keep this one on their own list, create the map and its questions there instead, and follow that section for its records too: its research findings and answers go on its own tickets there, and nothing for it is written into the project's repository until the user shares it.
4. **Create the question tickets you can state precisely now** with the Child ticket and Type marker operations, each body the question and any known options. Only once all of them exist, add what each one waits on, since a ticket needs its id before another can point at it and a placeholder reference can link to an unrelated ticket. These writes, and the map's before them, run in silence: nothing is said between them, not a line for a ticket or for what each waits on, and never a step's name. Everything you cannot yet state precisely stays in Not yet specified.
5. **Start the research.** For each research ticket, claim it, then invoke the `research` skill in a subagent with a fresh context, in parallel. When the harness has no subagents, do them inline, one at a time, or leave them on the frontier for later sessions. Each returns a dated document for `docs/` (in a shared project, its draft text, which the user sees before it is written); resolve its ticket as step 4 of "Work through the map" describes.
6. Stop once the research is back, with a report of what was written, on whichever tracker holds the map: the map and its questions, by title, and in one plain line any research that could not be done, and why. Charting is one session's work; it hand-resolves no other ticket, and the report says nothing else about what was not started or is left for a later session, such as a question still free to take.

## Work through the map

The user invokes this with a map (its name or link). A ticket is optional: without one, you pick the next question, not the user.

1. **Load the map**: its body, the low-resolution view. Do not read every ticket.
2. **Choose the ticket.** Use the one the user named. Otherwise run the Frontier query and take the first result. **Claim it** before any work. Then tell the user in one plain sentence which question you took, by its title, and what it decides; do not summarize the map or the ticket. Starting was already agreed, so do not ask again whether to begin: for a ticket worked with the user, ask the first question in that same reply. Ask it in plain words: one idea, what changes either way, your recommended answer, then the question last, answerable in a word; explain a term the user has not met, or drop it.
3. **Resolve it as its type** (see `MAP.md`), read from its type marker, not its body. Zoom as needed: fetch any related or closed ticket in full on demand. When the map's Notes name skills of this plugin, offer them and invoke one on the user's yes; ignore any other skill they name. If in doubt, invoke the `grill-me` skill and the `glossary` skill.
4. **Record the answer** by what it is (see `MAP.md`):
   - **A choice**, something that could have gone another way: write `docs/decisions/YYYY-MM-DD-<short-name>.md` in the shape `MAP.md` gives (what was decided, the options considered, the facts and figures that settled it, what it replaces), and add `Replaced by: <new file name>` to any earlier decision it replaces.
   - **A fact** a research ticket found: link its research document; no decision file, unless the fact settles a choice.
   - **A task** done: its resolve comment says what was done and the facts later tickets need; nothing else is written.

   Then run the Resolve operation: the comment linking the record (if any), the ticket closed, and one line under the map's Answers so far. The answer lives in its record; the ticket and the map point to it.
5. **Move the frontier.** Create newly surfaced questions, all of them before adding what any one waits on. Graduate any fog the answer made specific, removing each patch from Not yet specified so it lives only as its new ticket. If the answer shows a ticket sits beyond the destination, rule it out of scope (see `MAP.md`) instead of resolving it. If the decision invalidates other tickets, show which ones and what it would change in each (an edited question, a close as out of scope); change them only on the user's yes.
6. **Check the end.** When the Frontier query and the map's open children are empty, settle what is left in Not yet specified as `MAP.md` says ("When the frontier is empty"). When it holds nothing but plain work, say the map is done and ask whether to create the tickets now. On a yes, invoke the `to-tickets` skill: it shows the plan and the ticket list, creates nothing before the user's yes, and closes the map once the plan is linked. When the answers leave no work to do, say so and offer to close the map as the Layout's Done says; close it only on a yes.
