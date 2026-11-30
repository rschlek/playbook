---
name: new
description: >-
  Create a new project to the playbook standard, for any kind of work: a
  named folder under the projects root from the template, the standard files
  including a local copy of the conventions, project.yaml filled, the
  project's tracker set up, git initialized, worktrees ignored, a remote
  created (private unless the user decides it is internal or public), and a
  first commit pushed. Use when the user says "new project", "start a
  project", "create a repo for X", "set up a project for X", "scaffold a
  project to the standard", or when work that needs records has no
  repository yet. Do NOT use for an existing repository (that is adopt), for
  adding a worktree to a project, for adding a ticket (that is capture), or
  for setting up playbook itself or a tracker (that is
  setup-playbook-profile).
---

# New project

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
3. Ask what follows one question per turn, each with its suggested answer
   inside the question or in the sentence just before it, never after it,
   and nothing riding beside it, never several in one turn, and skip what the
   user already said. Ask for the scope (from the profile's list), the subject, a human-readable
   title, a one-sentence summary saying what it is and who it is for, and
   whether it is private, internal, or public (private unless the user
   decides otherwise). Unless the user chose internal or public, which
   already counts as shared, ask once whether other people work on the
   project. For a project that will run as a service, ask for its owner.
   Ask which tracker holds its work (the profile's default unless the user
   names another) and the project's location in it. Build the name per the
   naming rule. Stop if a folder of that name already exists under the
   projects root. When `setup-playbook-profile` sends a person's private
   list here, ask only what it did not pass, take scope `none` when the
   profile has no scopes, leave its tracker doc to setup, and with no host
   for its scope keep the project on this machine with no remote, which a
   private list allows.
4. Copy the plugin's `template` folder to `<projects_root>/<name>`.
5. In `project.yaml`, set `project` to the name, and `title`, `summary`, and
   `scope`, `owner` when the user named one, plus `visibility: internal` or
   `visibility: public` for an internal or public project. For a private
   project, add `shared: true` when other people work on it; otherwise leave
   that line out. Set `tracking` when the tracker is not the
   profile's default or its location is known; else leave it empty. Put the
   title and the summary in `README.md`.
6. Fill the base block and write the conventions copy with Python 3.9 or
   later: `python scripts/sync.py --repo <projects_root>/<name> --add
   --worktrees-dir <worktrees_dir>` (the script's path is from the plugin
   root), with the profile's worktrees folder (default `.claude/worktrees`).
   It sets the worktrees folder in the `AGENTS.md` block and writes
   `docs/project-conventions.md` at the standard version.
7. Set up the tracker by following `references/tracker-setup.md`: write
   `docs/tracker.md` when the project is shared or its tracker or layout
   differs from the user's default; otherwise make sure the user's doc for
   its kind exists. Before writing `docs/tracker.md`, ask in plain words
   whether another project already holds the description of this tracker
   (its `docs/tracker.md`, the file that tells agents how to read and write
   its tickets); a team with several projects usually keeps it in one of
   them. On a yes, set
   `doc` to that project's slug on the tracker entry in `tracking`, check
   that its doc can be read, and write no `docs/tracker.md`.
8. Check that no `<...>` placeholder remains in `README.md`, `project.yaml`,
   `AGENTS.md`, `docs/tracker.md`, or the copy's first line (the rules and
   the tracker templates use `<...>` in examples).
9. Initialize git on `main`. Add to the `.gitignore` copied from the
   template a line that ignores the profile's worktrees folder. Then read
   the name and email saved changes will carry: `git config user.name` and
   `git config user.email`, run in the new folder. When either gives
   nothing and the skill that sent the user here passed none, ask, in a
   turn of its own, "What name and email should your saved changes carry?",
   and set the answer in the new folder only. Never borrow them from
   another project, from earlier saved changes, or from the computer's
   account or name, and never set them for the whole computer.
10. For a public project, first run the cleaning pass from the conventions:
    nothing identifying in the files, the commit identity the user wants
    published, and a license the user picks. For an internal project, check
    the files against the internal rule. Then confirm with the user and
    create the remote, with the visibility the user chose, named after the
    folder, on the host and namespace the profile gives for the scope, and
    add it as `origin`.
11. Make the first commit, whether or not a remote exists. Push only when
    `origin` exists and the user confirms.
12. When another skill sent the user here because its work had no
    repository, return to that skill with the new project's path.

## Notes

- Creating the remote and pushing are outward-facing; each needs the user's
  go, for a public project too, after the cleaning pass. If the user
  declines the remote, leave the project local and say, in everyday words,
  that it is only on this computer for now, and that the standard asks for a
  copy kept elsewhere.
- Never write credentials or data extracts into the new project.
