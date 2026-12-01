---
name: adopt
description: >-
  Bring an existing repository up to the playbook standard in place: add the
  missing standard files, fill project.yaml from what the repo already shows,
  set up the project's tracker, and report every gap against the standard
  without moving or renaming anything. Use when the user says "adopt this
  repo", "bring this project up to the standard", "add a project.yaml",
  "make this repo conform", "set up the tracker for this project", or "check
  this repo against the standard"; also to move a project that already has a
  tracker to another one, when the user says "move this project to another
  tracker", "we are switching trackers", or "this project outgrew my list",
  and after a move, "delete the old tickets after a move" or "clean up the
  old tracker" (it declines to delete). Do NOT use for creating a new
  project (that is new), for updating the base block across many repos (that
  is sync), for setting up playbook itself or the user's default tracker
  (that is setup-playbook-profile), or for moving or renaming a repository.
---

# Adopt a repository

To move a project that has a tracker to another, or to delete its old
tickets after a move, follow `references/tracker-move.md` instead of the
procedure below.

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
Say this skill's things as "Words to use" there gives, the report included,
and ask as "How setup talks" in `references/tracker-setup.md` says.

## Procedure

1. Read `references/conventions.md` for the rules.
2. Find the profile by the gated steps in "Find the profile" in
   `references/tracker-lookup.md`: first read `PLAYBOOK_PROFILE` alone, in
   one plain command; when it is set, its path is the profile and nothing
   else is looked at, in any command. Only when it is unset, go on to that
   section's step 3. With no profile, invoke the `setup-playbook-profile`
   skill to create one, then continue with it.
3. Look at the repo: folder name, the `origin` remote, README, existing agent
   files, `.gitignore`, any existing `project.yaml`, and any existing tracker
   doc (`docs/tracker.md`, or a doc another tool left describing the issue
   tracker). The tree is clean when no tracked file is modified or staged;
   untracked files do not block. If it is not clean or another session
   appears to be working in the repo, stop and report before writing.
4. Decide ownership from the namespace of `origin`: the user's own repo, a
   shared repo the user leads, or a repo someone else owns (see "Repos shared
   with other people" in the conventions). When it is not evident, ask.
5. Add whichever of `README.md`, `CLAUDE.md`, and `project.yaml` are missing,
   from the plugin's `template` folder. Never overwrite an existing README
   or agent file. A `CLAUDE.md` whose only content is `@AGENTS.md`, blank
   lines aside, already conforms. If a long `CLAUDE.md` exists with no
   `AGENTS.md`, propose moving its content into `AGENTS.md` and ask first.
6. Place the base block and the conventions copy with Python 3.9 or later:
   `python scripts/sync.py --repo <path> --add --worktrees-dir
   <worktrees_dir>` with the profile's worktrees folder (default
   `.claude/worktrees`). In a repo someone else owns whose `AGENTS.md` is
   tracked, add `--copy-only` so that file stays untouched, and report the
   missing block instead. The script creates a missing `AGENTS.md`, inserts
   a missing block, replaces an older block or copy (or one from the earlier
   project-guide standard) whole, keeps line endings, and reports a newer
   one, malformed markers, or a copy without the standard header. Relay
   what it reports.
7. Fill `project.yaml` from what the repo shows. Whatever this step and the
   next must ask is asked one question per turn, each with its suggested
   answer inside the question or in the sentence just before it, never
   after it, and nothing riding beside it, never several in one turn; what
   the repo already settles is not asked. Ask who can see it as "I'd
   suggest only you. Who can see this project: only you, everyone in your
   organization, or anyone?", the suggestion fitted to the repo. `project`
   from the repo name (of `origin`, else the folder name); `title` from the
   README's first heading, left out when there is none or it only repeats
   the slug; `scope` from a scope the profile marks as a prefix when the
   folder name starts with it, else the one scope whose host and namespace
   match `origin` (when several or none match, or there is no `origin`,
   ask, the suggestion inside the question being the matches, or `none`
   when no scope matches); `summary` drafted from the README and confirmed
   (unconfirmed drafts are written and listed as such). Ask if the repo is
   private, internal, or public, and record `visibility: internal` or
   `public` as confirmed. Unless `visibility` already counts as shared or
   someone else owns the repo, ask once whether other people work on it and
   on a yes set `shared: true`. For a service, ask for `owner`. Leave
   unknown fields empty. In an existing `project.yaml`, fill only empty
   fields and propose changes: `parent` and `links` for `repo_role` and
   `repos`, and `paused` for `parked`. Leave `metadata`, and any older
   field such as `memory`, untouched.
8. Set up the tracker. Ask which tracker holds this project's work, offering,
   inside the question, what `tracking`, an existing tracker doc, or the remote suggests, and the
   project's location in it. Then follow `references/tracker-setup.md`:
   write `docs/tracker.md` when the project is shared or its tracker or
   layout differs from the user's default; otherwise make sure the user's
   doc for its kind exists. An existing tracker doc is a starting point:
   propose carrying its content over, and leave the old file as it is.
   Before writing a doc, ask whether another project already holds the
   recipe for this tracker (its `docs/tracker.md`), in the words "A doc
   that already exists" in `references/tracker-setup.md` gives. On a yes, point at
   it with `doc` on the tracker entry and write no doc. In a repo someone
   else owns, write nothing in the repository: the pointer, or else a doc
   named for the tracker entry (`trackers/<name>.md`), goes beside the
   profile, on the project's entry there, as the setup reference says.
9. If the profile's worktrees folder or `project.local.yaml` is not
   ignored, add the ignore line: in `.gitignore` in the user's own repo, in
   the local exclude file in a shared repo. In a repo someone else owns,
   also list the added standard files, the conventions copy and any
   `docs/tracker.md` included, in the local exclude file.
10. Check that no `<...>` placeholder remains in an added or changed
    `README.md`, `project.yaml`, `AGENTS.md`, `docs/tracker.md`, or the
    copy's header line.
11. Report what was added or updated and what happens to it next, in the
    everyday words above: not saved yet, in the user's own repo; not saved
    yet and waiting for the team's review, with only what is true for
    everyone, in a shared repo the user leads; kept on this computer only,
    never shared, in a repo someone else owns; and what was written beside
    the settings file. Then the gaps against the standard, each once, in
    plain words, as what can be done next, never as a list of what is
    missing and never in version-control or file words: keeping a copy
    somewhere besides this computer, for no remote; a name that follows the
    naming rule; its folder directly under the projects folder; taking out
    saved credentials; and, in a public repo, choosing a license or the
    name its saved changes carry. A shared project whose tracker entry names
    `doc` carries no `docs/tracker.md`, and that is not a gap. Never rename,
    move, or convert documents. After the save, the reply says what was
    saved and does not repeat a gap.

## Notes

- Change nothing beyond adding files, the base block, the conventions copy,
  the tracker doc, `tracking` (on the project's entry in the profile, for a
  repo someone else owns whose doc is elsewhere), and ignore lines unless
  the user agrees.
- Never move or rename the repository, or change its visibility. Added
  files follow the repo's own line-ending and formatting rules. In a shared
  repo, ignore lines go in the local exclude file, never `.gitignore`.
