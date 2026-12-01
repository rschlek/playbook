# Tracker: Markdown files in the repository

What this tracker keeps beyond the basics, each built in, kept as a line of text in the ticket, or not kept:

- One ticket waits on another: built in, as the `Blocked by` header line.
- Tickets grouped under a plan or a map: built in, as the `Parent` header line.
- Kinds of ticket told apart: built in, as the `Type` header line.
- A link to a project ticket, and finding an item by it: a line of text in the body, as Link says.

## Mechanics

- Tool: the agent's own file tools, in the project's repository. A ticket is one Markdown file in `docs/tickets/`; the folder is the tracker. Ticket files are the tracker, not documents, so they carry a status.
  - File name: `docs/tickets/<id>-<short-name>.md`, or the same inside a subfolder of `docs/tickets/` (see As a personal list). The id is a whole number, one more than the highest id anywhere under `docs/tickets/`, subfolders included; the short name is lowercase with hyphens. A ticket file is never renamed, moved, or deleted.
  - File shape: the title, then the header lines directly under it, one per line and in this order, leaving out any that is empty; then the body; then the log of dated notes.

    ```markdown
    # <title>

    Status: open
    Type: <a kind of ticket, when Layout or a map uses one>
    Assignee: <the person working it>
    Parent: <the parent ticket's id>
    Blocked by: <ids of blocking tickets, comma separated>
    Due: <YYYY-MM-DD, only when something must happen by then>
    Created: YYYY-MM-DD
    Moved to: <the new ticket's address, only on a project's ticket carried to another tracker, never on an item of a person's own list>

    <what the ticket asks; for a parent, the plan; for a map, the map body>

    ## Log

    - YYYY-MM-DD: <note>
    ```

  - Statuses: `open`, `started`, `paused`, `waiting`, `done`, `dropped`. A ticket is closed when it is `done` or `dropped`.
  - Queries: there is no query language. Read the header lines of every `.md` file in `docs/tickets/` and every folder under it, and filter on them. Open tickets, for example: `grep -rlE "^Status: (open|started|paused|waiting)" docs/tickets/`, or in PowerShell `Get-ChildItem docs/tickets -Recurse -Filter *.md | Select-String -Pattern "^Status: (open|started|paused|waiting)" -List`. A ticket is blocked while any id in its `Blocked by` line names a ticket that is not closed. Decide what exists from these searches, which cover every folder under `docs/tickets/`, never from a listing of files, because a listing can be cut short.
  - As a personal list: these files can be one person's own list, kept in a small private project of their own. Layout's Where then names that project, and the agent, working in any other project, reads and writes the list in that project's checkout under the projects root, never in the project it is working in. A project's place of its own in the list (its `ref` on the project's entry in the profile) is a subfolder of `docs/tickets/` named for the project, such as `docs/tickets/<project slug>/`; an item that belongs to no project's place sits directly in `docs/tickets/`. When the list's project has a remote, pull before reading the list, and commit and push after each change to it; with no remote, commit each change.
- Find by name: read every title with `grep -rm1 "^# " docs/tickets/`, or `Get-ChildItem docs/tickets -Recurse -Filter *.md | Select-String -Pattern "^# " -List`, and match titles and file names by meaning; search the files' text, in every folder under `docs/tickets/`, for one distinctive word when that is not enough.
- Fetch: read the whole file, the files its `Parent` and `Blocked by` lines name, and its children (the files whose `Parent` line names its id).
- Comment: add a dated bullet under `## Log`, adding the heading when it is missing. (A map's body has its own `## Notes` section; the log is separate.)
- Change status: edit the `Status` line. A ticket carried to another tracker is closed as `Status: dropped`, with the header line `Moved to:` followed by the new ticket's address, last among the header lines.
- Assign: set the `Assignee` line to the user's own handle: the one the user gives, else the git user name (`git config user.name`). Never the project's `owner` unless that is the user.
- Who the current user is: the output of `git config user.name` in the tracker's repository, or the handle the user gave (see Assign), compared exactly with the `Assignee` line. A skill reads it before it says any ticket is or is not the person's, and never infers it from who holds the most tickets. When it gives no answer, or the answer could be more than one person, the skill asks the person who they are, and never guesses or takes one person for another.
- Create: write a new file with the next id, `Status: open`, and `Created` set to today.
- Edit: change the title line or the body text in the file; leave the header lines to the operations that own them.
- Link parent and child: a `Parent` line in the child.
- Link blocking: add the blocker's id to the blocked ticket's `Blocked by` line.
- Link: read only in a personal tracker's doc. A personal item that serves a project ticket carries one line, `Link:` followed by the project ticket's full web address. Nothing is written to the project ticket. When these files are the project tracker, the address of one of its tickets is the ticket file's web address on the repository's host when the repository has a remote, else the repository folder's name, a slash, and the ticket file's path from the repository's root with forward slashes, as "The link" in `references/linked-pairs.md` gives.
  - Stored: the first line of the body, after the header lines and the blank line under them. Never a note under `## Log`, which is this tracker's comment.
  - Find by ticket: in the list's project, `grep -rlF "Link: <address>" docs/tickets/`, or in PowerShell `Get-ChildItem docs/tickets -Recurse -Filter *.md | Select-String -Pattern "Link: <address>" -SimpleMatch -List`, both covering every folder under `docs/tickets/`, keeping the files with a line that is exactly `Link: <address>`. Plain `grep` matches case exactly: search for the address as the line holds it.
  - Find all: `grep -rlF "Link: <tracker address>" docs/tickets/`, or `Get-ChildItem docs/tickets -Recurse -Filter *.md | Select-String -Pattern "Link: <tracker address>" -SimpleMatch -List`, both covering every folder under `docs/tickets/`, where `<tracker address>` is the start that every ticket address in that project tracker shares.
- Quirks:
  - A ticket change is a file change, committed by path. In a repo only the user works in, it goes with the work it belongs to, or on its own with a message naming the ticket.
  - In a repo other people use, an everyday ticket change is saved directly, the way anyone updates a ticket in any tracker with no approval: a new ticket, a status change or close, an assignment, a log note, a link line, and a title or body edit. Pull first, commit the ticket files by path, on their own, and push them straight to the main line; with no remote, commit them in place. When the push is turned away only because the main line moved on, pull and push again. When a direct push is refused, as on a protected main line, that change goes through review instead, on a branch of its own with a request for the team to accept it, and the person hears it is saved "once your team accepts it".
  - Of the tracker's own files, only a change to how the team works goes through review, on a branch of its own with a request for the team to accept it: a change to this doc, and the change that points a project at another tracker. With no remote there is no review, and it is saved in place. A file that is not a ticket, such as a decision file, goes in the way the repo takes any other change, even beside a ticket change.
  - A ticket change's message says what changed in words a person would write, never naming the person's own list, its project, or an item on it.
  - To the person, a change is "saved" or "not saved yet": no version-control word (commit, commit id, branch, main, merge, push, remote, review branch) is said, and not whether there is a remote, unless the person asks.
  - A new ticket takes its id after the pull, so it is the next free one on the main line. A new ticket saved on a branch, with the work it belongs to or after a refused push, can take an id the main line takes meanwhile: before committing it there, check the main branch for that id and take the next free one.

## Layout

- Where: `docs/tickets/` in this repository, and every folder under it; for a personal list kept in a private project of its own, `docs/tickets/` in that project, named by its slug, with a subfolder for each project's place
- Pickable work: tickets anywhere under `docs/tickets/`, subfolders included, with `Status: open` or `started` that are not blocked, found with the search in Queries (`grep -rlE "^Status: (open|started)" docs/tickets/`, or `Get-ChildItem docs/tickets -Recurse -Filter *.md | Select-String -Pattern "^Status: (open|started)" -List`)<, narrowed further if you like, such as by Assignee>
- Ranking: `started` before `open`, then the earliest `Due` (tickets without one after), then the lowest id first
- Excluded: <what is never offered, such as tickets of Type map and the question tickets under a map, which the wayfinder skill works>
- New ticket: a new file with the next id and `Status: open`<, plus the Type and Parent it needs>
- Start: `Status: started`, and the `Assignee` line set to the user
- Note: a dated bullet under `## Log`
- Done: `Status: done`, with a note saying what was done
- Stopped partway: leave `Status: started` with a note saying where it stands; `paused` when it is set aside
- Cannot proceed: `Status: waiting`, with a note naming the blocker
- Not worth doing: propose `Status: dropped`; the user decides
- Parent and children: a `Parent` line in each child
- Blocking: a `Blocked by` line in the blocked ticket
- Close the parent: `Status: done` on the parent once every child is closed

## House rules

<!-- Example: A ticket of Type idea is never offered as work. -->

## Wayfinding operations

- Map: a ticket file titled with the destination, with `Type: map` and no `Parent` line, its body holding the map body. Find maps by reading the header lines for `Type: map` and a status that is not closed. Read the file again just before editing its body.
- Child ticket: a new ticket file titled with the question, with a `Parent` line naming the map's id and a `Type` line, its body holding the question and any options. Questions never name each other as `Parent`. Blocking between questions is the `Blocked by` line, added once every new ticket has its id.
- Type marker: the `Type` line, exactly one of `research`, `prototype`, `grilling`, or `task`.
- Claim: read the file and skip it if its status is `started` or its `Assignee` names someone else. Otherwise set `Assignee` to the user and `Status: started` before any work. In a shared project, save the file at once, straight to the main line as Quirks says for an everyday ticket change, so other people see the claim; in a project only the user works on, the claim needs no commit of its own and goes in with the resolve. To release a claim when a session stops without resolving the question, set `Status: open` again and clear `Assignee` if the claim set it.
- Frontier query: the ticket files whose `Parent` line names the map's id, with `Status: open`, an `Assignee` that is empty or the user, and not blocked (every id in `Blocked by` names a `done` or `dropped` ticket), lowest id first.
- Resolve: add a dated note with the answer's gist and a link to where it is recorded: its decision file for a choice, its research document for a fact, or, for a task, the note itself saying what was done and the facts later questions need. Set `Status: done`, clear the `Assignee` the claim set, add the one-line pointer under `## Answers so far` in the map's body, and commit the ticket, the map, and any decision file or research document together; in a repo other people use, the ticket and the map are saved directly as Quirks says, and a decision file or research document goes in the way the repo takes any other change. A question ruled out of scope gets `Status: dropped` with a note starting `Out of scope:`, and its line goes under `## Out of scope` instead.
