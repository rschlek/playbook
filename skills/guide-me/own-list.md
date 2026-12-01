# Guide me with a list of the user's own

Step 6 of the Look reads this file only when `references/tracker-lookup.md` finds a personal tracker, the user's own list, beside the project tracker ("The personal tracker" there). Otherwise nothing here applies and `guide-me` reads exactly as its `SKILL.md` says; with no profile, it says nothing about a profile or a list. `guide-me` still writes nothing to either tracker. Paths here are relative to the plugin's root folder.

## Look

- Make the refresh's reads, as "The refresh" in `references/linked-pairs.md` says under What it reads, and, when the project has a `ref` place on the user's list, the one search of it that "The link" there names. They are made in silence, with no line such as "I'm comparing the team's to-dos against your own list". These calls come on top of the about five in `SKILL.md`, and they are all this step adds: never read items or tickets one by one, and leave out of the Point what these reads do not show.
- From what they return, find what differs, as "The refresh" compares it, and the ready items: the project's items on the user's list that are not started and that "Picking work" there would offer.
- Maps, plans, and loose work still come from the project tracker, as steps 3 to 5 say.
- Only when the project tracker cannot be reached at all, in this step or an earlier one, is one plain line said about it, as "When a tracker cannot be reached" there says; then answer the rest from the user's own list. Any other read that fails or is refused, the user's own list included, is passed over in silence, and the Look goes on with what it has.

## Point

- Ready items on the user's own list count as work that is ready (row 6 of the ladder), said to be "on your list", never "yours" unless the read this turn shows the ticket assigned to the user. A project ticket and its item count once. An item already started is counted with what is started, never as ready.
- When anything differs, show the refresh's full summary, as "The refresh" there describes it: exactly what one yes would write, every note and closing line quoted in full. It may take more than the usual five lines. It is running prose, not bullets, except that more than three closing notes may be listed one per line. It leads to row 6, and the one question is "Shall I bring your list up to date with all of that?".
- On that yes, start `tackle` and say nothing more: this yes is the refresh's yes, and `tackle` applies exactly what was shown without asking again. `guide-me` itself still writes nothing.
- Say what differs at the first Look in a session that finds it; a later Look in the same session says it again only when the user asks.
- When nothing differs, say nothing about it at all: not that the lists match, nor that anything was compared.
- The answer still names at most three tickets in all, besides the closing notes of that summary, each by its title, and says which tracker each is in: "your own list", or the project tracker by its own name or "the team's tracker".