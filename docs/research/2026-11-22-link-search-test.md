# Link search test: can each shipped tracker's search, through its tool, find an item by the link it carries?

Date: 2026-11-22, the date of the decision record that cites this test (`docs/decisions/2026-11-22-a-link-is-a-line-with-the-tickets-address.md`). The results were recorded in the tracker that held the question at 02:51 UTC on 2026-11-23.

## Question

`docs/research/2026-11-19-cross-tracker-link-storage.md` found that the products' documentation does not say whether search finds an item by a link stored in its description, for two of the four trackers that have a shipped template. This test tried it: in each of the four, store a link to an outside ticket on one throwaway item, in each place that research lists as searchable, then search for it through the tool the template names.

## How it was run

- One throwaway item per tracker: an OpenProject work package in an inbox project, one Todoist task, one issue in a private GitHub repository, and a Markdown ticket file in a temporary folder.
- The link was stored in the title, in the description or body, and in a comment (for a ticket file, a dated note line under `## Log`), and searched for through the tool each template names: GitHub Issues through the `gh` command line, OpenProject through a connected tool that is a client of its API, Todoist through the Todoist MCP server, and ticket files through plain text search (`grep`).
- Two forms of the link were tried: a full web address, and a short ticket id with the name of its tracker. The question also asked whether a fragment of the link was enough.
- The user was asked before any throwaway item was created. Each was closed afterwards, never deleted: the work package dropped, the task completed, the issue closed.

## Results

Found by a link stored in each place:

| Tracker and tool | Title | Description or body | Comment |
|---|---|---|---|
| GitHub Issues, `gh` | Found | Found | Found |
| OpenProject, the connected tool | Found | Not found | Not found |
| Todoist, the Todoist MCP server | Found | Found | Not found |
| Markdown ticket files, `grep` | Found | Found | Found (the note line under `## Log`) |

- OpenProject: the connected tool's search matches the title (subject) and the id only, and has no text filter, so a link in the description or a comment is not found through it.
- Both link forms, the full web address and the short ticket id, were found wherever the place was searchable.
- GitHub Issues matches whole words only, so part of an id does not match.
- Todoist: a search query fails on unescaped parentheses.
- Matching ignored case everywhere except plain `grep` over ticket files.

## What the result means for the Link label

- The description or body is the place that works most widely: three of the four trackers' tools find a link there.
- The title is the only place all four find a link.
- A comment is the wrong place: two of the four find a link there, and Todoist's documentation already says its filters cannot read comment content (see the research of 2026-11-19).
- A tracker doc has to say which place its own tool can search.

## Not tested

- OpenProject's own web search, and its API filters on description and comment, which the connected tool does not expose.

The results record nothing about a search for the part that every link into one project tracker shares, or about whether a search returns items that are already closed.
