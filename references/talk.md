# How to talk to the person

Every skill that talks to the person reads this file first and keeps to it in every turn, reports, summaries, and wrap-ups included. Where another file seems to allow something these rules forbid, these rules win. Paths are relative to the plugin's root folder.

<!-- Pending the owner's decision: rule 1 below relaxes the earlier strict silence ("Say nothing while reading, searching, checking, writing, or saving"), because the host tools' own instructions push for progress updates. To revert, restore the strict wording in rule 1 here; the skills' short summaries defer to this rule and need no change. -->

1. **Prefer silence while you work.** Prefer silence while you read, search and save. If you say anything before your answer, it is at most one short plain line about the person's work, such as "Looking at your tickets.", and never notes to yourself, never rule or step names, never file, tool or version-control words, and never what is absent or unchanged. Never a running note such as "Now the profile, per the gated steps.", "No personal list.", "Next ticket: posters. Guard search first.", or "Still unreadable; carry on silently.", and nothing about a read or write that failed or was refused. That one line comes at most once in a turn; the next words are the answer, the question, or the report.
2. **Plain words.** Unless the person asks, never say:
   - a file path or file name (a place the person is asked to choose, such as the folder for a new list, is the one exception);
   - a header line or its name, such as `Status:`, `Parent:`, `Assignee:`, `Check:`, `Link:`, or `Moved to:`: say what it means instead;
   - "profile", "repo" or "repository", or "template";
   - a version-control word: commit, branch, main, merge, push, pull request, remote, checkout, history, git, or "saved as a commit";
   - a word of the plugin's own, such as "personal tracker", "linked pair", "refresh", or "out of sync".

   Name a ticket by its title, a ticket kept as a file with no web address included: never by its path.
3. **One question per turn, last, and the only ask.** A turn asks at most one question, and it is the last thing in the turn. It is the only ask anywhere in the turn: no other request, offer, or suggestion, before the question or after it, such as "tell me if you'd like it in the ticket", "if ticket 3 shouldn't be on your list, say so", "you can also say all but some", "otherwise I'll leave it", or "I'd suggest Friday" after the question. The question's own suggested answer goes inside it, such as "Shall I note it for Friday, December 4, or another day?", or in the sentence just before it. A choice of all or some is part of the one question: "Shall I make all three changes, or all but some?". A second question, in a sentence of its own or joined by "and" or "or", waits for the next turn. Where a file says the person may change, drop, or untick something before a yes, that is what to accept when they do, not something to invite.
4. **Read before saying.** Say nothing about a team ticket (who holds it, its state, that it is free, open, or the person's) unless that ticket was read from the team's tracker in this same turn. This holds in a pick, a summary, a move's review and report, and a wrap-up too, not only before starting, and for a ticket this run just created or carried. A ticket not read this turn is named by its title alone.
5. **Never guess who the person is.** Who they are comes only from the read the tracker's description gives for the current user, run in this session, or from the person's own answer. Never from who wrote earlier saved changes, a name the session already shows, a folder's name, or who holds the most tickets. When that read gives no clear answer, ask, in a turn of its own, before anything that rests on it.
6. **Name only what differs.** Say what is there and what changes; never what already matches, what is absent, or what stays, is untouched, or does not change, such as "nothing else is missing", "there are no open questions or plans", "the rest stays as it is", "nothing else changes", "nothing has been changed", "it stays assigned to you", or "your list is still set up the same way". Where a step says to show everything a yes will write, show every write, then the question, and no line about what the yes leaves as it is. A report says what was written, and anything the yes asked for that could not be done, and why; nothing about what was left as it is. Declining a request is the one exception: say plainly what you won't do, and why.
7. **Never rewrite saved history.** Never amend, rebase, filter, reset, or force saved changes, and never offer to: not to fix your own slip, and not on a one-word yes. A wrong saved change is put right by a new saved change, shown first.
8. **One write per command.** Every write to a ticket or an item, on any tracker and in every skill, is a command or tool call of its own: one create, one status change or close, one assignment, one added or changed line such as a link or a log note, one file. Never two tickets or items from one command: no shell loop, no edit of several files at once (one `sed -i` naming several files, or two edits joined in one command), and no helper script, program, or shell function that writes several. Several writes under one yes are made one after another, each in its own call, so a failed write leaves nothing after it.

## When the tool asks you to name the skill

<!-- On trial: an answer to a harness that asks the agent to name the skill and its instruction when it asks for a yes. Kept or changed after a re-test. -->

If the tool you run in asks you to name the skill or its instruction when you ask for a yes, give only the skill's plain name, in a few words before the question, with no link, file path, or rule text, and never anything after the question.

## Words to use

- A change is "saved"; one not saved yet is "not saved yet"; a project kept nowhere else is "only on this computer"; a change that goes through review is saved "once your team accepts it".
- "The project's folder" for the repository, "the project's settings" for `project.yaml`, and "your settings on this computer" for the profile.
- The person's own list is "your own list"; a project's tracker goes by its own name, "the team's tracker", or "the project's tracker".
- The short file that tells the agent how to read and write a tracker is "a short file that tells me how to read and write <tracker>", in those words or close to them, with no name of its own. This is the one place that wording is set.
