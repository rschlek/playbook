# A project moves to another tracker in pieces

Question: How does a project that started on one tracker move to another, and must it move all at once?

A move has two moments. First the project is pointed at its new tracker, and new work goes there from then on. Then its open tickets are carried across, all at once or in pieces and later, on one yes each time. Nothing is deleted in the old place.

## What was decided

1. Where it lives. `adopt` follows it, since it already sets up a project's tracker, and it runs tracker setup for the new tracker first. There is no skill of its own. `adopt`'s description gains the phrases a person would say, such as "move this project to another tracker", "we are switching trackers", and "this project outgrew my list". The detail goes in a reference file, not in the skill body.
2. Pointing the project. Its `tracking` names the new tracker, whose doc is set up or pointed at as tracker setup already does. From then on new work for the project goes there.
3. Carrying the open tickets. They are shown as one list, all ticked. The person unticks any to leave behind, and one yes carries the rest. This may be done in pieces, and later.
4. Each ticket:
   - carried and still the person's, from their own list: created on the new tracker, and their item stays as the pointer to it, gaining the `Link:` line;
   - carried and handed to someone else: created on the new tracker, and their item closed with a line saying where it went;
   - carried from one project tracker to another, as when a team changes tools: every open ticket may come across, whoever holds it, with who holds it, and the old ticket is closed the way the old tracker's doc says, with a line `Moved to:` and the new ticket's address;
   - left behind: unchanged;
   - finished: never carried.
5. Structure is kept. A plan with the tickets under it, a map with its questions, and what waits on what come across together: parents first, relations in a second pass.
6. Safe in pieces. Each carried ticket is written one at a time, and a failed write stops the run. Every carried ticket leaves a pointer or a `Moved to:` line, so the carry looks for those first and never creates a second copy. A carry that stopped halfway is finished by running it again. It reports what was carried and what was not.
7. Other people's lists. A teammate's item that points at a ticket closed with `Moved to:` is repointed at their next refresh, which offers the new address in its one summary.
8. The review. It lists every ticket by title and names who holds each, any ticket's full text is shown on request, and a ticket the person marked private is unticked by default. When other people hold some of the tickets, the person is told first that those tickets change. In a shared project this is how the record rule holds.
9. Nothing is ever deleted in the old place. A request to delete the old tickets is declined.
10. A project cannot be moved onto a person's own list.
11. It ships in release 2.

## Options considered

- Leaving it for a later release: not taken. With the project tracker holding the project, a project that starts on one person's list or one team's tool needs a way to reach the tracker it belongs on.
- All or nothing: not taken. A person may want to leave some tickets behind, and a move that has to finish in one go cannot recover from stopping halfway.

## What settled it

- The owner's case: a project starts on one tracker and needs to move, or be copied, to another, and not all at once.
- The decision that the project tracker holds the project's state and a personal list is a view of it.
- The decision that sharing later moves only open work, on request, and leaves finished items behind.

## Not settled here

- The text of the reference file, of tracker setup, and of `adopt`'s description. It is written with the rework.

## Replaces

Nothing. It builds on 2026-11-24-sharing-later-moves-the-open-work-on-request.md, which moves single items, plans, and maps on request.
