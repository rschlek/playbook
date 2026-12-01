# How work moves through a project

This page is for anyone opening the playbook plugin for the first time, whether or not they write software. It shows the path a piece of work takes, which skill handles each step, and what each step leaves behind.

## The flow

```
an idea
  -> grill-me      sharpen it until you can say where it ends
  -> wayfinder     only if it is still foggy: a map ticket, one child ticket
                   per open question, answered with research, prototype,
                   and grill-me
  -> to-tickets    the plan in a parent ticket, the work tickets under it,
                   in order, with what blocks what
  -> tackle        do one ticket at a time and close each honestly
  -> close the parent, offered when its last ticket closes

at any time:  capture  a stray item becomes one ticket
              untangle when you are lost in a pile of findings or options
              guide-me when you are not sure which step you are on
```

Skip what you do not need:

- Work you already understand skips `wayfinder`: go straight to `to-tickets`.
- A single small job skips the plan too: `capture` it, then `tackle` it. It needs no project, and it closes with an ordinary closing note.
- An idea that is already sharp skips `grill-me`.

## Where things live

- **The project's folder** holds the work and the project's own context: one problem definition per problem in `docs/problems/`, one file per decision in `docs/decisions/`, dated research documents under `docs/`.
- **The tracker** holds the work: maps, question tickets, the plan (in its parent ticket's body), and work tickets, each with its status. A short file, the recipe, tells the agent how to read and write that tracker. Most people use one tracker. A person who also keeps a list of their own beside a tracker the team shares reads "A list of your own beside the team's tracker" below; nobody else needs it.
- **Agent memory** is outside this plugin: nothing here reads or writes it.

## Worked example: approval for a new data pipeline

A team wants to copy customer records into a reporting store every night. Nobody is sure what approval that needs.

**The loose idea.** "We need the reporting pipeline approved." `grill-me` sharpens it into a destination: *the review board has signed off the pipeline, and every control it asks for is in place.*

**The map.** That is still foggy, so `wayfinder` makes a map ticket, "Get the reporting pipeline approved", and four question tickets under it:

| Question ticket | Type | How it was answered |
|---|---|---|
| Which rules apply to copying customer records into a reporting store? | research | `research` read the regulation and the internal data policy and wrote `docs/research/2026-03-02-rules-for-customer-data-copies.md`. It found facts (an impact assessment is required; copies may be kept at most two years), so the ticket links that document and no decision file is written. |
| Do we copy full records or masked records? | grilling | A conversation with the user, using `grill-me`. Masked won: the reports never need names, and masking shrinks the assessment. |
| How long do we keep the copies? | grilling, blocked by the first | Settled once the rules were known: two years, the maximum, because yearly comparisons need it. |
| Who reviews pipelines, and how is a request made? | task | The agent found the intake page. The resolve comment records what was done: the board meets monthly, requests go through the intake form, the next deadline is the 20th. |

The map body's **Not yet specified** held "what monitoring the board will ask for" until the intake page answered it. **Out of scope**: moving old reports onto the new store.

**Decision files left behind**, one per choice:

- `docs/decisions/2026-03-04-copy-masked-records-only.md`
- `docs/decisions/2026-03-05-keep-copies-two-years.md`

**The plan.** With no question left, `wayfinder` asks whether to create the tickets now; on a yes, `to-tickets` writes a parent ticket, "Plan: approval for the reporting pipeline", linked from the map. Its body:

```
Get the nightly reporting pipeline approved by the review board.
1. Write the masking rule for each customer field.
2. Write the impact assessment (waits on 1).
3. Set up the job that deletes copies after two years.
4. Submit the approval request with the assessment (waits on 2 and 3).
Done when: the board's sign-off is linked here.
Rests on: copy-masked-records-only, keep-copies-two-years.
```

**The work tickets**, created under that parent in order: "Write the masking rules", "Write the impact assessment", "Set up the two-year deletion job", "Submit the approval request". In a second pass, "Write the impact assessment" is marked blocked by "Write the masking rules".

**Doing the work with `tackle`.**

- "Write the masking rules" is done: the rules are in `docs/masking-rules.md`, the ticket closes with the note *Rules for 14 fields; 3 fields dropped entirely.* That unblocks the assessment.
- "Write the impact assessment" stops partway. It stays open with the note *Sections 1 to 4 drafted in docs/impact-assessment.md. Next: section 5, the risks, taken from the two decision files.* It is never marked done.

Later sessions finish the assessment and the deletion job. When "Submit the approval request" closes with the sign-off linked, `tackle` says it was the last open ticket under "Plan: approval for the reporting pipeline" and offers to close the parent. The user says yes, and the parent closes.

**What is left behind:** a research document, two decision files, the masking rules and the assessment in `docs/`, and in the tracker a closed map (to-tickets closed it once the plan was linked), a closed plan, and four closed work tickets that say what was done.

## A small example: one person, no map

Someone wants their household paperwork in one filing system before tax season. They already know what that means, so there is nothing to map. They need no project for this: they `capture` three tickets in their own tracker: "Scan last year's receipts", "Sort the scans into folders by year", "Shred the paper originals", the third blocked by the first.

Over a few evenings they `tackle` one at a time. The receipts ticket stops partway one night, with the note *January to June scanned; the July to December box is in the hall cupboard*, and finishes the next. No decision files and no research: nothing was decided that a future reader would wonder about. If the work had grown into a real choice (which filing system to buy, say), `grill-me` would sharpen it and the choice would get a decision file.

## A list of your own beside the team's tracker

Most people keep one tracker, and nothing in this section applies to them: every skill works as the rest of this page says, so skip ahead to "Which skill when". Read on only if you keep a list of your own as well as a tracker your team shares.

When playbook is set up, it asks how you keep track of your work. A list of your own is never required; a to-do tool you already use can be that list.

- **The team's tracker** holds the project: everything needed to finish it, and who is doing what. It stands on its own, and your list changes nothing about how the team uses it.
- **Your own list** is your view of your part: what you have to do and what is coming to you, across all your projects. You can read it anywhere, even where the team's tracker cannot be reached.

A ticket on the team's tracker that is yours, or coming to you, shows on your list as a short item: the ticket's title and a link to the team's ticket. Nothing else is copied, and nothing about your list is written on the team's ticket. What is only yours (a reminder, a step you keep to yourself) goes on your list alone, with no link.

```
your own list (yours, readable anywhere)     the team's tracker (everyone)

Write the welcome page  ---- link ----->     Write the welcome page
                                               (assigned to you)
Reread the style notes                       (nothing: yours alone)
```

When the two disagree, the team's tracker is right. Once a session, when you first plan or do work with the agent, it compares the two and shows you what changed, with every note and closing line it would write quoted in full; one yes brings your own list up to date, and carries your finished work across to the team's tickets that are yours. When nothing changed, it says nothing.

### Example: a week on the new members' guide

A small team is writing a guide for new members. One of them keeps a list of their own.

**Monday: a plan goes on the team's tracker, and shows on their list.** They type *Turn the guide plan into tickets.* The agent (through `to-tickets`, the skill that files a plan) shows the plan and its four work tickets for the team's tracker: "Write the welcome page", "Write the first-week checklist", "Record the tour video", and "Ask two new members for feedback". Under them, one line:

> The four work tickets will also show on your own list, each as its title and a link. Create all of this?

One yes does both.

**Tuesday: picking from their own list.** They type *What should I work on?* The agent (through `tackle`, the skill for doing work) reads their own list:

> From your own list, ready now:
>
> - "Write the welcome page": the first thing a new member reads, and the tour video waits on it. About two hours.
> - "Write the first-week checklist": short, and the feedback ticket waits on it. About an hour.
>
> Which one?

They type *The welcome page.* The agent reads that team ticket again, shows that it will be assigned to them and marked started, and the item started on their list, and asks "Shall I start it?". One yes starts both. That afternoon they start the checklist the same way.

**Tuesday: a step of their own.** They type *Remind me to reread the style notes before I write. That one is just for me.* The agent (through `capture`, the skill that adds one ticket):

> For your own list: "Reread the style notes", so the welcome page follows the team's style. It is done when you have read them through. Add it?

It stays on their list. The team never sees it.

**Wednesday: a day away from the team's tracker.** Working from somewhere the team's tracker cannot be reached, they type *The welcome page is done, and so is the checklist.*

> I can't reach the team's tracker from here, so I'm working from your own list as it stands. Both are closed on your own list.

**Thursday: back, and one yes.** They type *What's next?* Before anything else, the agent says:

> Since you were last here: you finished two items whose tickets are still open, one new ticket is yours ("Update the contact list"), and a teammate took "Record the tour video". I'll close your two tickets on the team's tracker with these notes, "Welcome page written and posted for review" and "Checklist of ten first-week steps written", add the new ticket to your list, and close the video item there with "Closed: a teammate took this ticket on the team's tracker." Shall I bring your list up to date with all of that?

One yes brings both in line, and the next turn answers *What's next?*

**Thursday afternoon: a ticket a teammate took.** They type *Start the feedback ticket.* The agent reads that one team ticket first:

> A teammate took "Ask two new members for feedback" an hour ago, so I won't start it. Close it on your own list with "Closed: a teammate took this ticket on the team's tracker."?

They say yes, and pick the contact list instead.

With no list of their own, none of this comes up: every ticket goes on the team's tracker, as in the rest of this page.

## Which skill when

| Skill | Use it when | Do not use it when | What it leaves behind |
|---|---|---|---|
| **Set up a project** | | | |
| `setup-playbook-profile` | First time on a machine, or changing the default tracker | Changing one project's settings (`adopt`) | Your settings on this computer, and the recipe for your tracker beside them |
| `new` | Starting a project from nothing | The project's folder already exists (`adopt`) | A project folder with its standard files, and a recipe of its own when it needs one |
| `adopt` | Bringing an existing project folder to the standard | Creating a project (`new`) | The missing standard files, the project's settings filled in, its tracker set up, a list of gaps |
| `sync` | The standard has a new version, or projects came from project-guide | A project that was never adopted (`adopt`) | Updated base blocks and conventions copies, sent for the team's review in projects other people share |
| **The work loop** | | | |
| `wayfinder` | The way to the goal is unclear and too big for one session | The way is already clear (`to-tickets`) | A map ticket, question tickets, decision files, research documents |
| `to-tickets` | A plan is settled and needs to become work | Questions are still open on the map (`wayfinder`) | A parent ticket holding the plan, work tickets under it with blocking |
| `capture` | One new thing needs to be a ticket | A whole plan (`to-tickets`) | One well-formed ticket in the right place |
| `tackle` | Doing a ticket, or asking what to work on | Adding a ticket (`capture`) | The work done, and the ticket closed, noted, or marked blocked |
| `guide-me` | Unsure which step the project is on, which skill comes next, or where to start | Choosing a specific ticket (`tackle`) | Nothing of its own: it looks, points, and starts the skill that fits on your yes |
| **Thinking** | | | |
| `grill-me` | Testing a plan or sharpening an idea by being questioned | You are lost in the agent's findings (`untangle`) | A shared understanding; decisions are recorded by the skill that called it |
| `research` | A decision waits on facts from outside the project | Deciding with the user (`grill-me`) | A dated, cited document under `docs/` |
| `prototype` | Seeing a rough version would settle a design question | Building the real thing (`tackle`) | A decision file; the throwaway is deleted or kept by choice |
| `untangle` | Lost, overwhelmed, or wanting something said plainly | Testing your own plan (`grill-me`) | Small decisions taken one at a time, then a short ledger |
| `glossary` | Naming and defining the project's terms | Testing a whole plan (`grill-me`) | `docs/glossary.md` and decision files for hard-to-reverse choices |

## Setting up

- **Once per machine:** run `setup-playbook-profile`. For everyday tickets it needs only your tracker. It asks for your projects folder during setup when you choose a private list of your own, which lives in that folder, or when the list you already keep is plain files of your own; otherwise it asks for the folder, and for scopes, when you first start a project.
- **Once per tracker kind:** the tracker setup inside the `setup-playbook-profile` skill (or `new` or `adopt` for a project with its own) writes the recipe, starting from one that comes with playbook. With no tracker at all, it keeps each project's tickets as plain files in the project's folder, with nothing to install. It proposes the steps, shows you what it would offer as ready to work on, and creates nothing in the tracker without your yes.
- **Once per team tracker:** a team keeps its recipe once, in one project it shares, where it is the file `docs/tracker.md`. When `new` or `adopt` sets up another of the team's projects, it asks whether another project already holds the recipe for that tracker; on a yes, the new project's settings point at that one instead of keeping a copy. For a project folder someone else owns, nothing is written in it: the pointer, or a recipe of its own when the team keeps none, goes with your settings on this computer.
- **Once per project:** only for an initiative with records to keep, `new` for fresh work or `adopt` for a project folder that already exists. A project can be moved to another tracker later, through `adopt`, its open tickets brought across in pieces.
- **Any time:** `guide-me` tells you where you are and offers the next step.
