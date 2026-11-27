# guide-me

- Maintainer: the playbook plugin maintainers
- Origin: grew from this plugin's `next` skill, written for playbook 1.0.0; renamed `guide-me` in playbook 1.0.3

Tells the user where the current work stands in the playbook flow, names the one skill that fits next and why, and on the user's yes starts it. It looks first, reading only: whether a profile, a `project.yaml`, and a tracker doc exist; any decision map and its open question tickets; any plan's parent ticket and its open work tickets; what is started or blocked; and, for a person who keeps a list of their own, the ready items on it and what differs between it and the project's tracker. It answers in about five plain lines, not a list (where it stands, what is open as counts with at most three tickets named by title, the one skill that fits and why), then asks one yes-or-no question about that next step in everyday words. On a skip it names the next skill that fits. When the started skill ends in the same session, it looks again and offers the following one.

It is the `next` skill with an offer and a start added: the look is the same, and so is the rule of one skill, not a menu.

## Maintainer notes

- The promise: it changes nothing until the user's yes, and after the yes the started skill does the changing, not this one. The yes covers starting the skill only; every confirmation inside that skill stays with it.
- The "loose want" row of the ladder (a want with no map and no plan) goes to `grill-me`. It looks for no problem definitions and never offers `define`, which starts only when the user asks for it by name.
- The trigger list deliberately excludes a bare "I want to ...": it would fire on ordinary requests. Only phrases about being unsure where to start or what comes next are listed.
- It never picks a ticket (`tackle`) or walks decisions (`untangle`); it offers those skills. It does not choose which question on a map comes next either: that is `wayfinder`'s Frontier query.
- The Look is kept to about five tracker calls with no subagent and no per-ticket fetches: a first real use spent four list calls, a search, a get, and a subagent on it, and later test runs fetched each question's links one by one. The map's Frontier query is one of those calls and is never skipped: without it the Point cannot say how many questions can be taken now. When a tracker's Frontier query needs links read ticket by ticket and the tool cannot list them in one call, the Point gives open and claimed counts only.
- A map whose Frontier query returns nothing is waiting on its claimed questions, so `wayfinder` is not offered for it; the next row that fits is.
- It never calls a claim stale: a ticket started under the user's own name may be another session's live work.
- Answers are worded for a person who has never used the plugin: `plain-words.md` gives the everyday words, says the next step by what will happen before naming the skill, and asks about that action, never "Start <skill> now?". A first test had a newcomer unable to tell what a yes would commit them to.
- The tracker doc is found through `references/tracker-lookup.md`, like every tracker-using skill.
- A personal tracker (the user's own list) is handled in `own-list.md`, which Look step 6 reads only when lookup finds one beside the project tracker. It makes the refresh's reads from "The refresh" in `references/linked-pairs.md` and, when the project has a `ref` place on the list, the one search of it that "The link" names, and nothing more; it counts the list's ready items as ready work and shows what differs as the refresh's full summary and asks one yes, on which it starts `tackle` to apply exactly that without asking again, so the person says yes once. It writes nothing itself. When nothing differs it says nothing about it, and when the project's tracker cannot be reached it says so in one line and answers from the list. Keeping all of it in that file, and the ladder text unchanged, is what keeps a person with no personal tracker seeing the skill exactly as before.
- Its idea of the flow must match `docs/flow.md` and the flow lines in the base block of `template/AGENTS.md`.
- Model-invocable on purpose: "what's next" and "which skill do I use" are asked mid-conversation, in plain words.
