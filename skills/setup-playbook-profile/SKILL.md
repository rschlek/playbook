---
name: setup-playbook-profile
description: >-
  Set up playbook for the user, once per user on each machine: ask how they
  keep track of their work and set up where their to-dos are kept, with a
  list of their own only when they want one; connect that tracker by
  writing its tracker doc, checked against the live tracker; and create,
  show, or change the saved settings (the default tracker, and the projects
  root and scopes when a project needs them). Use when the user says
  "set up playbook", "connect my tracker", "set up my tracker", "change my
  tracker", "I want a list of my own", "show my profile", "change my
  projects root", on first use of
  the plugin with no tracker doc, and when another skill finds no profile or
  no tracker doc. Do NOT use to create a project (that is new), to bring an
  existing repository to the standard or change its project.yaml or own
  tracker doc (that is adopt), or to store credentials.
---

# Setup playbook profile

This skill creates, shows, and changes the profile; the profile file itself
keeps its name and lookup.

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
offer to. If your tool asks you to name the skill when you ask for a yes,
give only its plain name, in a few words before the question: no link or
rule text.

## Procedure

1. Read "The profile" and "Trackers" in `references/conventions.md`, and
   `references/profile.example.yaml` for the shape.
2. Find the profile by the gated steps in "Find the profile" in
   `references/tracker-lookup.md`. First read `PLAYBOOK_PROFILE` alone, in
   one plain command. When it is set, its path is the profile, even with no
   file there yet (then the profile is created at that path), and nothing
   else is looked at, in any command. Only when it is unset, go on to that
   section's step 3. When the profile was found only through an older
   pointer, offer to write `.playbook` holding the same path; write it on a
   yes and leave the old pointer in place. Then do what the user asked:
   create the profile when it is missing, show it, change one value, or set
   up the tracker.
3. Create. Start from how the person keeps track of their work: follow
   "Starting from how the person works" in `references/tracker-setup.md`,
   one question per turn in plain words. It settles `tracker`, and whether
   it is the person's own list. A personal list is never required, and a
   person who uses one tracker hears nothing about a second. Ask the rest
   only when a skill that needs it (new, adopt, sync) asks, or when the
   person's list is a project of its own, one setup makes or plain files
   they already keep in one, which needs `projects_root`, asked as "How
   setup talks" in `references/tracker-setup.md` says, never worked out
   from where a folder was found; ask them one per turn, each offering
   the example's default as the suggested answer, inside the question or
   in the sentence just before it, never after it.
   - `projects_root`: the one flat folder holding every project.
   - `worktrees_dir`: where worktrees nest inside a project (default
     `.claude/worktrees`).
   - `scopes`: for each, a name, its meaning, whether it is a name prefix,
     and the remote host and namespace its projects go to.
   - `tracker`: the default tracker's kind (a shipped template in
     `references/trackers/`, or any other name for a tracker without one)
     and its URL pattern with `{key}`; `personal: true` only when it is the
     person's own list; and, under `projects`, the place (`ref`) of each
     team project the person names for that list.
   - `shared_namespaces`, optional: remote namespaces of repos other people
     use, so sync sends their updates through review.
   Keep the file at `.config/playbook/profile.yaml` in the home folder,
   unless the environment variable names one, which is then the only
   place used, or the person asks for another place (the tracker docs go
   in a `trackers` folder beside it).
   Go on to the tracker (step 6) before writing anything. Then close in
   this order, each step a gate for the next, never reordered:
   1. The link test, for a to-do tool the person already has beside a
      tracker other people use: on its own yes, as tracker setup's step 3
      says, so what is saved is what worked.
   2. Who the person is, for a tracker other people use: nothing says it
      until its Who the current user is read has run in this session; with
      no clear name from it, ask. For a private list, the name and email
      its saved changes will carry: `git config --global user.name` and
      `user.email`; when either gives nothing, ask, and pass the answer to
      `new`. Never borrow another project's name or the computer's.
   3. The say-back, naming everything the save writes and leaving out what
      is not set, never "none yet", and nothing about what stays as it is,
      ending in "Shall I save it?".
   4. On that yes, and not before, save it all: the file in the example's
      shape and order, with only the user's answers, a projects folder
      included (and any `metadata` mapping the user gives, never read by
      the plugin); the one-line `.playbook` pointer holding its path,
      unless the environment variable already names it; a private list's
      project; and the tracker doc.
   5. For a private list only, the link test, right after the save.
4. Show. Say in plain words, as "How setup talks" in
   `references/tracker-setup.md` says, what is set up: which tool, where
   projects live (in plain words, such as "in a `projects` folder in your
   home folder", never as a path), and which trackers are described.
   Leave out what is not set rather than naming it. Say where the settings
   are saved, as a folder path, and how they were found, only when asked.
5. Change one value. Show the current value and the new one, write only that
   key, and leave every other line, comment, and the file's line endings as
   they are. A changed `projects_root` or `worktrees_dir` moves nothing on
   disk: say that the person moves existing projects and worktrees to the
   new place themselves when they want them there. A changed `tracker.kind` goes on to
   step 6 when no doc exists for the new kind.
6. Set up the tracker. Follow `references/tracker-setup.md` for the
   default tracker's kind, writing `trackers/<kind>.md` in the folder that
   holds the profile. When the profile already exists and the person asks
   to set up a tracker or a list of their own, start from how they work as
   in step 3, asking only what is new. Running it again updates that doc
   in place. When
   there is no profile and the user wants none, and the work is in a
   repository, write `docs/tracker.md` there instead.
7. When another skill called this one, return to that skill's next step
   with the profile's path.

## Notes

- One profile per user on each machine. It and the tracker docs beside it
  hold locations, names, and rules, never credentials, tokens, or
  passwords; for a tracker that needs a key, it names the location only.
- An older profile's `memory` section is left as it is; nothing reads it.
- Never create the profile or a user-level tracker doc inside a project's
  repository, and never commit either.
- Writing the profile, the pointer file, or a user-level tracker doc
  changes only those files; nothing under the projects root is touched.
