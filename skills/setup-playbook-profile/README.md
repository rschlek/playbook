# setup-playbook-profile

- Maintainer: the playbook plugin maintainers
- Origin: written for this plugin (first released in project-guide as `profile`; renamed `setup-playbook-profile` in playbook 1.0.1)

Sets up playbook for the user, once per machine. Creates, shows, or changes the user's profile: the one file per machine holding the projects root, the worktrees folder, scopes with their hosts, and the default tracker, plus an optional free-form `metadata` mapping the plugin never reads. It asks only what the user's request needs. It also sets up the user's tracker doc for the default tracker, `trackers/<kind>.md` beside the profile, by the shared procedure in `references/tracker-setup.md`. The other setup skills invoke it when no profile exists.

It starts by asking how the person keeps track of their work, one plain question per turn, and sets things up from the answer. A list of their own is never required: a person who uses only a team's tracker, or only one tool of their own, hears nothing about a second tracker. A to-do tool the person already uses becomes their own list (`personal: true`). A person with no tool who says they want a list is offered a small private project made through `new`, holding the list as plain files, which may stay on this machine only. Beside a team's tracker, it asks where each project's to-dos go and proves the link on one test item.

## Maintainer notes

- The profile is found through `PLAYBOOK_PROFILE`, the only place looked when it is set, or the `.playbook` pointer, falling back to the older `PROJECT_GUIDE_PROFILE` or `.project-guide`; when only an old pointer exists, the skill offers to write the new one.
- The tracker setup steps live in `references/tracker-setup.md`, shared with new and adopt; change them there, not here.
- Shared files are named by their path from the plugin root; the SKILL.md says so once.
- The opening conversation, its exact questions, and the plain words used in place of playbook's terms live in "Starting from how the person works" in `references/tracker-setup.md`. A person who wants no list ends with the profile setup wrote before personal lists existed.
