# Playbook

How a project is set up and how work moves through it, packaged as a plugin for agent harnesses (Claude Code and Codex). It works for any kind of project, not only software: a compliance process, life admin, or a research question gets the same home and the same loop as a code base.

## Install

Playbook needs git and Python 3.9 or later on the machine (the setup skills run `scripts/sync.py`), and the `gh` command line where a project uses GitHub Issues or is kept on GitHub.

```bash
# Claude Code
claude plugin marketplace add https://github.com/rschlek/playbook.git
claude plugin install playbook@playbook

# Codex
codex plugin marketplace add https://github.com/rschlek/playbook.git
codex plugin add playbook@playbook
```

A local checkout works the same way: pass its folder to `marketplace add`. Start a new session afterwards.

## First run

1. Invoke the `setup-playbook-profile` skill. It starts by asking how you keep track of your work, and sets up a list of your own only if you want one. Then it writes the recipe for your tracker: the short file that tells the agent how to read and write it. That is all everyday work needs. With no tracker at all, it keeps each project's tasks as plain files inside that project, with nothing to install. When your own list is plain files, one it makes for you or one you already keep, it also asks which folder holds your projects.
2. Everyday tickets (an errand, a chore, a one-off task) need no project: `capture` and `tackle` work with the recipe alone.
3. When you start an initiative that produces something and has decisions worth recording, invoke `new` for it, or `adopt` for a project folder you already have. Its records (problem definitions, decisions, glossary, research) live in the project's folder.
4. Invoke `guide-me` whenever you are unsure what to do, or just say "guide me": it says where things stand, names the skill that comes next, and starts it when you say yes.

## The flow in short

```
an idea -> grill-me (sharpen it) -> wayfinder (map it, only if foggy)
        -> to-tickets (plan and work tickets) -> tackle (do each one)
        -> close the parent
at any time: capture a stray item, untangle when lost, guide-me when unsure
```

Work you already understand skips the map; a single small job is just `capture` and `tackle`. [docs/flow.md](docs/flow.md) walks the whole flow with a worked example, a table of every skill, and how to set up.

A project keeps three things apart (a standalone ticket lives only in the tracker):

- **The project's folder** (a git repository) holds the work itself and the project's own context: its documents, its problem definitions, its decisions (one file each), and its research.
- **The tracker** holds the items of work, including the plan for a piece of work, which lives in the parent ticket. Its **recipe** tells an agent how to read and write tickets in that tracker and what each step of the loop means there. A team keeps one recipe, as the file `docs/tracker.md` in one project it shares; each of its other projects names that project with `doc` on its tracker entry in `project.yaml` and carries no copy.
- **Agent memory** is outside this plugin's scope.

## What is here

- `references/conventions.md`: the standard. Every adopted project carries a copy.
- `references/trackers/`: starting recipes for Todoist, OpenProject, GitHub Issues, tickets kept as Markdown files in the repository, and a blank one for any other tracker.
- `references/tracker-setup.md`: how a recipe is set up, shared by the setup skills.
- `references/tracker-lookup.md`: how every tracker-using skill finds and reads the recipe.
- `references/profile.example.yaml`: the shape of the profile, one per user on each machine, that holds the projects root, the worktrees folder, scopes and their hosts, and the default tracker, with an optional `projects` mapping for a project whose own files cannot say where its recipe is.
- `references/changelog.md`: changes to the standard.
- `template/`: the files a new project starts from.
- `scripts/sync.py`: places, compares, and updates the base block and the conventions copy; the setup skills run it. It also migrates a repository adopted under the earlier project-guide standard.
- `docs/flow.md`: the flow, a worked example, and which skill to use when.
- `agents/standards.md`: an agent that runs the heavy phases of the setup skills across many repositories, for harnesses that load agents from a plugin; elsewhere the skills do the same work inline.

## Skills

Set up a project:

- `setup-playbook-profile`: set up playbook for the user, once per machine: ask how they keep track of their work, create, show, or change the profile, and connect the tracker by writing its recipe, checked against the live tracker. A list of their own is never required.
- `new`: create a new project to the standard and set up its tracker, with a recipe of its own when it needs one.
- `adopt`: bring an existing repository up to the standard in place, and set up its tracker. A project can be moved to another tracker later, in pieces.
- `sync`: bring every adopted project's base block and conventions copy up to date in one run, migrating project-guide repositories.

The work loop:

- `wayfinder`: chart a large or foggy piece of work as a decision map in the tracker, one question ticket per open question, and resolve them one at a time. Started when the user asks for it or agrees to `guide-me`'s offer, never on the agent's own initiative. When the last question is answered it asks whether to create the tickets now.
- `to-tickets`: turn a finished plan into a parent ticket holding the plan and the work tickets under it, in order, with blocking, then close the map. It shows everything first and creates nothing before the user's yes. When the user keeps a list of their own, the same review says in one line that the tickets that are theirs will also show there.
- `capture`: add one well-formed ticket to the right tracker and place, and say which; with a list of the user's own, project work still goes on the project's tracker and shows on their list when it is theirs, and what is only theirs goes on their list alone.
- `tackle`: do a ticket the user names, or pick one worth doing now, and close it out honestly. With a list of the user's own, picking starts from that list, once it is brought up to date with the project's tracker under one yes.
- `guide-me`: say where the work stands in the flow, name the one skill that fits next, and start it on the user's yes; it changes nothing itself. With a list of the user's own, it shows in full what has changed on the project's tracker since they were last there, every line one yes would write, and on that yes starts `tackle` to bring the list up to date.

Thinking:

- `define`: write a problem down as a problem definition in `docs/problems/`; it starts only when the user asks for it by name.
- `grill-me`: stress-test a plan by being asked about it, one question at a time.
- `glossary`: pin down the project's words in its glossary, and record a hard-to-reverse decision when one comes up.
- `research`: investigate one question from primary sources and write the findings, cited, as a dated document under `docs/`.
- `prototype`: build something rough and throwaway to react to, so one design question gets answered.
- `untangle`: when the user is lost, say it plainly and turn a pile of findings into small decisions, one at a time.

## Profile

The skills find the user's profile on this machine through the environment variable `PLAYBOOK_PROFILE`, which when set is the only place they look, or else a one-line file `.playbook` in the home folder containing the profile's path. When neither exists they fall back to the older `PROJECT_GUIDE_PROFILE` and `.project-guide`, so a profile written for project-guide keeps working; the `setup-playbook-profile` skill offers to write the new pointer. The `setup-playbook-profile` skill creates the profile from a few questions; or start from `references/profile.example.yaml`. The user's recipes sit beside the profile file, in `trackers/<kind>.md`. A repository someone else owns cannot carry a pointer to its recipe, so its entry under the profile's `tracker.projects` carries the `tracking` block instead: with `doc` naming the project that holds the recipe, or with an optional `name`, whose recipe is then `trackers/<name>.md` beside the profile.

## Upgrading from project-guide

Playbook replaces the project-guide plugin. Run the `sync` skill once: it replaces each adopted repository's `project-guide:base` block and project-guide conventions copy with the playbook ones. Existing `docs/plan/` files and a single `docs/decisions.md` stay as history.

## Credit

The `wayfinder`, `grill-me`, `glossary` (upstream `domain-modeling`), `research`, `prototype`, and `to-tickets` skills are adapted from Matt Pocock's skills (https://github.com/mattpocock/skills), MIT licensed. Each adapted skill's README names its source, and [LICENSE](LICENSE) reproduces the upstream copyright and permission notice.
