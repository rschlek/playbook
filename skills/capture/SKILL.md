---
name: capture
description: >-
  Add one new, well-formed ticket to the user's tracker, in the right tracker
  and place, with a title that states the outcome and a line saying what done
  means. Use when the user says "add a ticket", "capture this", "put this on
  my list", "add this to my to-dos", "remind me to ...", "file a follow-up",
  "make a ticket for that", or when something in the conversation clearly
  needs to become a ticket. Works with any tracker that has a tracker doc. Do
  NOT use to sort or clear an inbox, to turn a whole plan into tickets (that
  is to-tickets), to do an existing ticket (that is tackle), or to add a
  question to a decision map (that is wayfinder).
---

# Capture

Turn one thing to do into one well-formed ticket. The conversation usually
holds more than the words given: use it to propose a real description, not a
copy of the title.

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

Find and read the tracker doc as `references/tracker-lookup.md` says, before
the first tracker call, any profile by its gated steps (`PLAYBOOK_PROFILE`
alone first; when it is set, look nowhere else):
it covers where the doc is, empty roles, House rules (they can narrow this
skill, never remove a confirmation), a split project tracker, and what to
do when no doc is found. A repository's own `docs/tracker.md` needs no
profile. When the repository has none, read its `project.yaml` next, when
it has one: its `tracking` names the project's tracker, such as a `doc`
naming the project that holds the team's doc, and it comes before anything
in the profile. A profile's entry for the project that holds only a `ref`
is where its items sit on the person's own list, never the project's
tracker. A profile, when there is one, may add the person's own list, as
that file's "The personal tracker" says. With one tracker, say nothing about lists, not even that the person
keeps none.

## Procedure

1. **Take the input**: what the user said and the context around it. When it
   holds several independent outcomes, say so and capture each as its own
   ticket, one at a time. A whole plan with ordered pieces is for the
   `to-tickets` skill; say so and offer it. When you could simply do the
   thing now in this session, say so and offer that instead. When the user
   asks to share an item from their own list with the project, follow
   "Sharing later" in `references/linked-pairs.md`.
2. **Pick the tracker.** With a split project tracker, use the part the doc
   assigns this kind of ticket to; ask only when the doc does not settle it.
   When lookup also found the person's own list, follow "Where a new ticket
   goes" in `references/linked-pairs.md`: it says whether the ticket goes on
   the project's tracker or only on their own list, and when a project
   ticket also gets an item on their own list. When the project's tracker
   cannot be reached, its description not on this machine included, say so
   in the one plain line "When a tracker cannot be reached" there gives,
   then go on to the draft as that section says.
3. **Check for an existing ticket** that already covers it, with Mechanics'
   Find by name and its quirks. With the person's own list too, search only
   the tracker the ticket goes to. When a search matches whole phrases,
   search one distinctive word; when it comes back empty, list the likely
   place (titles only, within the tool's limit) and compare titles by
   meaning. A recurring ticket or the same outcome in other words counts.
   On a match, show it and ask: add a Note to it, skip, or create anyway.
   With no match, say nothing about the search, in this turn or a later one.
4. **Draft the ticket.**
   - Title: the outcome as a short action ("Renew the car registration",
     not "registration").
   - Description: enough for someone else to pick it up cold: why it
     matters, what is already known, where the materials are, what it waits
     on. Nothing the title already says.
   - A last line `Done when: <the result anyone could check>`.
   - Place and fields exactly as the Layout's New ticket says. When New
     ticket is empty, ask the user where in the doc's Where it goes. A field
     the input does not settle (a date, a priority) is a question for the
     user, never an invented value; give a date only when something must
     happen by then. Ask each such question in a turn of its own, before
     the draft is shown; the draft and its yes come only once nothing is
     left to ask, so a question and the yes never share a turn.
   - Links: when it belongs to a larger piece of work, it is a child of that
     work's parent ticket (Layout's Parent and children); when the parent is
     in the other tracker, the ticket carries a link to the parent in its
     description instead and the parent's body gets a line listing it with
     its link (Mechanics' Edit), never a copy. When it cannot start until
     another ticket closes, it is blocked by that ticket (Layout's Blocking).
     The item on the person's own list for a project ticket holds only the
     ticket's title and its `Link:` line, as "The link" there says.
5. **Keep shared text clean.** In a shared project (`project.yaml` has
   `shared: true`, or a `visibility` other than private), the ticket
   holds project facts only: no personal details, nothing about people
   beyond their role in the work, no record of who said what, and no
   personal reasoning.
6. **Show the draft**: the tracker, the title, description, and done line as
   they will be written, and, in plain words, only what the ticket gets beyond
   every new ticket's defaults (a date, a person, a plan it sits under), with
   a near-duplicate only when step 3 found one; never a default state, or a
   field or link it does not have. Mark what you inferred, in plain words,
   with no file path or header line. Wait for a yes or changes. With the
   person's own list too, name the tracker as "your own list" or by the
   project tracker's name, and when a project ticket also gets an item on
   their own list, say so in a few words ("and a short item on your own
   list"): one yes covers both, and when they change the tracker or drop the
   item, the whole draft is shown again before the yes. Skip this only when
   the user dictated the ticket word for word and nothing goes on their own
   list beside it, and never in a shared project.
7. **Create it**, its text exactly as the draft showed (the tracker's own
   header lines aside), with Mechanics' Create, then the links with Link
   parent and child (or the parent's listing line) and Link blocking, by
   the new ticket's real id; an item on their own list the draft named
   goes there, with the new ticket's address in its `Link:` line.
8. **Confirm** what was written: that it was created, by its title with
   its id or link, where in plain words (the tracker by its plain name,
   the place or plan it sits under), and any item added on their own list;
   never its state, a folder's name, or a field or link it does not have.

## Notes

- One capture, one ticket. Never re-shape other tickets while capturing
  (a parent's listing line, and an item being shared, aside); a
  near-duplicate is reported, not merged.
- Capture files work; it does not start it. Doing a ticket is the `tackle`
  skill.
- Capture does not bring the person's own list up to date with the
  project's tracker, so adding one ticket stays quick.
