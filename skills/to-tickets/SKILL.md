---
name: to-tickets
description: >-
  Turn a finished plan into tickets: write the plan into its own parent
  ticket, then create the work tickets under it in order, linked by what
  blocks what, from a settled decision map or a plan agreed in the
  conversation. Use when the user says "to-tickets", "turn this plan into
  tickets", "break the plan into tickets", "file the plan", or "make tickets
  for this", or when the last question on a decision map has been answered
  and the user agrees to create the tickets. Nothing is created before the
  user's yes. Do NOT use for one ticket (that is capture), for charting or
  answering open questions (that is wayfinder; this skill stops while a map
  has any), or for doing a ticket (that is tackle).
---

# To tickets

Write the plan once, in the tracker, then create the tickets that carry it
out. The plan lives in the body of its own parent ticket; the work tickets sit
under that parent, never under a map.

## Talk first

Your first command, unless this session already ran it, reads the profile
setting and nothing else: `printenv PLAYBOOK_PROFILE`, or
`$env:PLAYBOOK_PROFILE` in PowerShell, alone in its call, not even beside
the read of the talk file. Nothing runs before it, beyond your tool's own
read of this skill: no listing or search of any folder (`ls`,
`Get-ChildItem`, `rg --files`), not even to get your bearings. A path that
command prints is read next, by that literal path, in a read of its own (the
file-read tool where there is one), never inside `ls` or another `cat`; when
it prints none, go on as "Find the profile" in
`references/tracker-lookup.md` says. Then, before any other step, read
`references/talk.md` and keep to it in every turn, reports included. Paths
such as these are relative to the plugin's root folder, two levels above
this skill's folder. In short: while working, nothing beyond what its first
rule allows, never a note to yourself; plain words, never a file path,
header line, "profile", "repo", "template", or version-control word; a
ticket by its title; one question per turn, the last thing in it and the
only ask, with no other request, offer, or suggestion anywhere in the turn;
nothing about a team ticket not read this turn; never guess who the person
is; name only what differs, never what stays as it is; one write per
command; never amend, rebase, filter, or reset saved changes, and never
offer to.

## The tracker doc

"The decision map" in `references/conventions.md` defines the map. Find and
read the tracker doc as `references/tracker-lookup.md` says, before the first tracker call, any
profile by its gated steps (`PLAYBOOK_PROFILE` alone first; when it is set, look nowhere else): it
covers where the doc is, empty roles, House rules (they can narrow this
skill, never remove a confirmation), a split project tracker, and what to
do when no doc is found. The plan's parent ticket goes in the primary tracker; each
work ticket goes in the tracker the doc assigns its kind to. When lookup
also finds the person's own list, `references/linked-pairs.md` adds three
things: at this skill's first tracker use, bring their own list up to date
as "The refresh" says, the plan waiting for the next turn; give items as
"Where a new ticket goes" says; and when a tracker cannot be reached,
follow the section for it. With one tracker, say nothing about lists: not
that the person keeps none, nor that nothing will be added anywhere else.

## 1. Find the input and guard it

- **A map**, when the user names one or the conversation is about one:
  recognise and fetch it as the Wayfinding operations and Mechanics say,
  children included. If any child question ticket is still open (claimed or
  blocked ones too), stop: list them by name with links, say the plan waits
  on them, and point the user to the `wayfinder` skill. What is left under
  Not yet specified is settled as `skills/wayfinder/MAP.md` says (plain
  work into the plan, a question back to `wayfinder`). If the body already
  links a plan ticket, show it and ask whether this replaces it, or whether
  only closing the map is left (then close it as in step 3 on a yes); never
  create a second plan silently.
- **Otherwise the plan agreed in this conversation.** Name any open question
  (an option not chosen, an "it depends", a fact still to find) and why the
  plan needs it, then ask last whether to map it first with the `wayfinder`
  skill or go ahead. One per turn, never announcing several ("two things to
  settle first"); the plan is shown only once none is left.
- **A plan on the person's own list** that they ask to share with the
  project: follow "Sharing later" in `references/linked-pairs.md`.

## 2. Write the plan

- What is being done and why: the destination in a sentence or two.
- The pieces of work in order, one line each, with what each waits on as
  the agreed plan says: a wait it does not state is asked as an open
  question in step 1 or left out, never added on your own. Size each for
  one sitting: one person finishes it in one working session. Split
  anything bigger; fold a piece too small for its own ticket into a
  neighbour. Example: "Gather three years of receipts into one folder".
  Look for an existing ticket for each piece, as the `capture` skill's
  duplicate check does. When any match, ask in a turn of its own, before
  the review, whether to move them under the plan instead of creating new
  ones; the review shows the answer, and no offer rides beside its yes.
  When none match, say nothing about the search, in any turn.
- What "done" means for the whole.
- The decisions it rests on, each a link to its file in `docs/decisions/`,
  never restated; one with no file yet is first written as `PLAN.md` says.
- A link to the map, when there is one.

The plan carries no progress and no statuses. Write it and any decision file
by the record rule in "Documents" of `references/conventions.md`. Mark any
run mode as `PLAN.md` says.

Show the user the exact plan text, word for word as it will be written, any
decision file text, and the ticket list (title, what done means, how a machine
checks it, any run mode, tracker, what it waits on), in plain words as
`references/tracker-lookup.md` says, with no file path or quoted header line
such as `Check:`; where the plan will list a ticket with its link, show the
place, as "(its link, once it exists)", and say that the map, if there is one,
closes once the plan is linked. With the person's own list too, add one line
saying how many of these tickets will also show on their own list, never which
will not, and take the changes "Where a new ticket goes" allows. The review
shows what will be written, and nothing about what it leaves out, such as a
detail kept off a tracker other people see. Ask for a yes as the review's last
sentence; that one yes covers every step below. On changes, show it again.

## 3. Create, after the yes

Write exactly the text the review showed. Nothing is added after the yes:
no file name, path, or note, beyond each new ticket's link where the review
showed its place. The steps below run in silence: nothing is said between
writes, not a line for a ticket, a link, or what comes next, and never a
step's name. The report is the only thing said after the yes.

1. **The plan's parent ticket**: titled `Plan: <the destination>`, placed
   and given fields as the Layout's New ticket says, the plan as its body.
   It is not a child of the map; fill the map body's `Plan:` line with it
   (Mechanics' Edit).
2. **Work tickets**: create each in plan order (or move the
   existing ticket the user agreed to reuse) as a child of the plan's parent
   ticket (Link parent and child), with a title stating the outcome, a
   description someone could pick up cold, a line
   `Done when: <the result anyone could check>`, then, when a machine can
   check it, a last line
   `Check: <the command or commands a machine runs; passing means done>`,
   and fields as New ticket says. When Parent and children is empty, or the
   ticket belongs in the secondary tracker, it carries a
   `Plan: <title and link>` line in its description instead, and the plan's
   body lists it with its link (Mechanics' Edit). Links, never copies. With
   the person's own list, add each ticket's item there once it exists.
3. **What each waits on**, once every work ticket exists: link each
   ticket to what it waits on, using the real ids, as the Layout's
   Blocking says: the tracker's native blocking where it has one, else
   what Mechanics' Link blocking describes.
4. **Close the map**, when there is one, as the Layout's Done says.

If a create fails partway, stop, say what already exists, and do not start
over: a rerun would duplicate tickets.

## 4. Report

List the tickets created, in order, by name with id or link, each with what
it waits on. Say which are ready to start now (nothing open blocks them).
With the person's own list, say how many items were added there.
