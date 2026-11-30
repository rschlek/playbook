# How to talk to the person

Every skill that talks to the person reads this file first and keeps to it in every turn, reports, summaries, and wrap-ups included. Where another file seems to allow something these rules forbid, these rules win. Paths are relative to the plugin's root folder.

1. **Work in silence.** Say nothing while reading, searching, checking, writing, or saving, and nothing about a read that failed or was refused: no running note such as "Now the profile...", "Second pass...", "Checking your own list...", or "Found the team's tracker; now reading the rules". The first words the person sees are the answer, the question, or the report.
2. **Plain words.** Unless the person asks, never say:
   - a file path or file name (a place the person is asked to choose, such as the folder for a new list, is the one exception);
   - a header line or its name, such as `Status:`, `Parent:`, `Assignee:`, `Check:`, `Link:`, or `Moved to:`: say what it means instead;
   - "profile", "repo" or "repository", or "template";
   - a version-control word: commit, branch, main, merge, push, pull request, remote, checkout, history, git, or "saved as a commit";
   - a word of the plugin's own, such as "personal tracker", "linked pair", "refresh", or "out of sync".

   Name a ticket by its title, a ticket kept as a file with no web address included: never by its path.
3. **One question per turn, last.** A turn asks at most one question, and it is the last thing in the turn. Nothing comes after it: no offer, suggestion, "tell me if", or explanation. A suggested answer goes inside the question or just before it.
4. **Read before saying.** Say nothing about a team ticket (who holds it, its state, that it is free, open, or the person's) unless that ticket was read from the team's tracker in this same turn. This holds in a pick, a summary, and a wrap-up too, not only before starting. A ticket not read this turn is named by its title alone.
5. **Never guess who the person is.** Who they are comes only from the read the tracker's description gives for the current user, run in this session, or from the person's own answer. Never from who wrote earlier saved changes, a name the session already shows, a folder's name, or who holds the most tickets. When that read gives no clear answer, ask, in a turn of its own, before anything that rests on it.
6. **Name only what differs.** Say what is there and what changed; never what already matches, what is absent, or what stays unchanged, such as "nothing else is missing", "there are no open questions or plans", or "the rest stays as it is".
7. **Never rewrite saved history.** Never amend, rebase, filter, reset, or force saved changes, and never offer to: not to fix your own slip, and not on a one-word yes. A wrong saved change is put right by a new saved change, shown first.

## When the tool asks you to name the skill

<!-- On trial: an answer to a harness that asks the agent to name the skill and its instruction when it asks for a yes. Kept or changed after a re-test. -->

If the tool you run in asks you to name the skill or its instruction when you ask for a yes, give only the skill's plain name, in a few words before the question, with no link, file path, or rule text, and never anything after the question.

## Words to use

- A change is "saved"; one not saved yet is "not saved yet"; a project kept nowhere else is "only on this computer"; a change that goes through review is saved "once your team accepts it".
- "The project's folder" for the repository, "the project's settings" for `project.yaml`, and "your settings on this computer" for the profile.
- The person's own list is "your own list"; a project's tracker goes by its own name, "the team's tracker", or "the project's tracker".
- The short file that tells the agent how to read and write a tracker is "a short file that tells me how to read and write <tracker>", in those words or close to them, with no name of its own. This is the one place that wording is set.
