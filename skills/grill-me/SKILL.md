---
name: grill-me
description: >-
  Interview the user relentlessly about a plan or design until reaching shared
  understanding, resolving each branch of the decision tree one question at a
  time, each with a recommended answer. Works for any plan: a software design, a
  compliance process, a research approach, a move or a trip. Use when the user
  wants to stress-test a plan, get grilled on their design, poke holes in an
  idea, or says "grill me", "challenge this plan", or "what am I missing". Do
  NOT use for explaining something plainly or handing the agent's own pile
  back to the user as small decisions (that is untangle), for keeping the
  project's glossary (that is glossary, which this skill calls when a word
  is used two ways), for writing down the problem before there is a plan
  (that is define), or for charting work too big for one session (that is
  wayfinder).
---

# Grill Me

The plan is the user's; the agent's job is to test it by asking. Keep asking
until both sides understand the plan the same way.

## Talk first

Before any step, read `references/talk.md` and keep to it in every turn,
reports included. Paths such as this one are relative to the plugin's root
folder, two levels above this skill's folder. In short: while working,
nothing beyond what its first rule allows, never a note to yourself; plain
words, never a file path, header line, "profile", "repo", "template", or
version-control word; a ticket by its title; one question per turn, the last
thing in it and the only ask, with no other request, offer, or suggestion
anywhere in the turn; nothing about a team ticket not read this turn; never
guess who the person is; name only what differs, never what stays as it is;
one write per command; never amend, rebase, filter, or reset saved changes,
and never offer to. If your tool asks you to name the skill when you ask for
a yes, give only its plain name, in a few words before the question: no link
or rule text.

## Procedure

1. **Say roughly how many questions are coming** before the first, judged
   from how much of the plan is still open ("about six questions, one at a
   time"), and say so again when that changes by much. Then **interview
   the user relentlessly** about every aspect of the plan, until
   reaching a shared understanding of it.
2. **Walk down each branch of the design tree**, resolving dependencies between
   decisions one by one.
3. **Give a recommended answer with each question**, inside it or in the
   sentence just before it, never after it.
4. **Exactly one question per turn, every turn.** One question, about one
   thing, and it ends the turn: never a second, whether joined by "and" or
   "or" or in a sentence of its own (not "How wide a neighbourhood? ... Who
   borrows first?", but first how wide, then who). Before sending, count
   the questions in the turn: there is one.
5. **If a question can be answered by looking at the project itself (its
   files, documents, records, or code), look instead of asking.**
6. **When a word in the plan turns out to be used two ways, or conflicts with
   the project's glossary, pause and pin it down with the `glossary` skill**
   (it records the word, with its own confirmation in a shared project), then
   carry on with the interview. With no repository, do not invoke it: settle
   the word in the conversation and carry on.
