---
name: clio-research
description: Search and read primary law in the vLex library, and get legal questions researched by Clio's agent — finding cases, statutes and commentary, reading a decision's text, checking whether an authority supports a proposition or a quotation is accurate, and checking the citations in a document the user supplies. Non-US work belongs here rather than with us-dockets. Don't use for US court dockets and filings (us-dockets), drafting a new document (drafting), or the firm's own records (clio-manage). When a question also asks how US courts actually handled it, answer the law here first, then offer the us-dockets search.
---

# Clio Research

Two different costs, and choosing wrong is the most common mistake.

| The user wants | Call | Cost |
| --- | --- | --- |
| **Documents** — does a case exist, find the statute, read this decision | `search_legal_documents`, then `get_legal_document` on a `vid` | one round trip, seconds |
| **Reasoning** — a question answered, authorities weighed, an argument tested | `start_research` | minutes; the agent searches for itself |

"Is there a Spanish Supreme Court decision on shared custody and relocation?" is a
lookup. "Can my client relocate with shared custody?" is reasoning. When the user
asks for both, do the lookup first — it is cheap and it grounds the question.

When they asked only for reasoning, do **not** search first. The agent does its own
searching, so a scouting lookup repeats that work — and it renders a results card
that then sits beside the answer competing for attention, for a step the user never
asked to see.

## Searching

`search_legal_documents(query=...)` takes the user's own terms. Narrow it only as
far as they did:

- `jurisdiction` — country code (`ES`, `US`, `GB`). Pass it whenever they named a
  country; never infer one from their location.
- `sub_jurisdiction` — a state or region *within* that country, and only with a
  `jurisdiction`. Note it is dropped for `posts` and `news`, which are tagged at
  country level only, so a sub-jurisdiction there would filter every hit away.
- `court` — a code from `search_courts`, not a name you composed. A guessed code
  returns nothing rather than erroring, which reads as "no such case". Caselaw only.
- `document_type` — `caselaw`, `legislation`, `posts`, `news`; leave blank for all.
- `sort_by` — `most_recent` when recency is the point, otherwise leave it.

`total_count` is how many **matched**, not how many came back. Say so: "229 match,
here are the 10 most relevant" is honest; presenting 10 as the whole answer is not.

## Reading a document

`get_legal_document(vid=...)` returns metadata plus `body_text`. An empty
`body_text` means no format yielded text — report that rather than inferring the
content from the title or headnotes.

A long decision or statute comes in parts. `body_total_chars` is the full length.
When `body_has_more` is true, read the next part with `body_offset` set to the
current `body_offset` plus the length of `body_text`. Read only as far as the
question needs, and do not say a passage is absent from a part you have not read.

Treat `snippet` and `summary` from a search as extracts, never as the document's
holding. And a hit is not authority: nothing in a search result says a case is
still good law.

## Research that needs the agent

For reasoning, `start_research` with the question in the user's own terms, the
jurisdiction as a country code, and any material state or province as
`sub_jurisdiction` (`texas`, `ontario`, `UK_SC`) as well as in the question
itself. For drafting or review, include the represented party, purpose and
priorities when known, and distinguish missing facts from assumptions.

Ask Clio for supporting authorities and links, applicable statutory versions or
effective dates, and contrary authority when it is material. Then handle the
`TurnResult` exactly as **clio** describes.

A survey across every US state is not the agent's job: see the next section.

## Surveys across every US state

A question about how every state treats something — "compare non-compete rules
across all 50 states", a 50-state survey — is Clio's 50-State Survey, and the
agent declines to build one itself. It runs on tools of its own; `start_research`
and `submit_tasks` refuse it.

1. Call `start_state_survey` with the user's question, without naming any state:
   the survey covers all 52 US jurisdictions (the states, DC and Puerto Rico).
   Set `include_federal_authority` only when the user asks for related federal
   law. The call waits while Clio reads the question, usually under a minute.
   If it refuses because this account cannot run the survey here yet, tell the
   user to run it in Clio.
2. It returns a `task_submission`: one proposed survey per legal question, since
   Clio splits a composite question into parts. Put them to the user and ask
   which to run. Clio may instead refuse a question that is not legal research;
   then tell the user why.
3. Call `run_state_survey` with the survey's `conversation_id` and the indices
   they chose as `selected`. Keep the `conversation_id`: you need it to check
   progress later. It returns within
   seconds, with `background` true, once the per-state research is queued.
4. Tell the user it takes tens of minutes and that you will not be told when it
   ends. Where the host renders cards, the survey card shows each state as it
   finishes. When
   the user asks how it is going, call `get_conversation_messages` and report
   `progress`; a `failed` count is not final, because Clio retries those states.
5. The answer is a comparison table, one row per state. It arrives in the same
   conversation; show it as a table.

Comparing two or three named jurisdictions is ordinary research for the agent,
not a survey.

When the user asks which cases or statutes an answer rests on, call
`show_cited_authorities`. It returns the list as text, not a card, and one call
covers every turn of the conversation. Do not call it unless the user asks.

Every authority you relied on belongs in your reply, carrying its vLex link. When
the user asked for a list, `formatted` is that list already built. In a reasoned
answer, cite each authority where the reasoning uses it instead — a ten-row dump
pasted under a doctrinal answer reads worse than the answer alone.

## Exporting an answer

When Clio delivers a research memo, offer it as a file once: "Do you want this as
a Word document or PDF?" Offer the same when the user wants to share or file an
answer, or keep the whole exchange.

- One answer: `export_conversation` with the reply's `message_id` from
  `messages[]`. A memo exports in full with its authorities, as `docx` or `pdf`.
  Any other reply exports as `docx` only.
- The whole conversation: `export_conversation` without `message_id`, as `docx`.
- A document Clio drafted is not an answer. Use `export_document` (see
  **drafting**). If `export_conversation` returns a 400 that names a `file_key`,
  call `export_document` with it.

Handle the result as **drafting** describes for `export_document`: give the user
the `download_url` exactly as given and tell them that anyone with the link can
download the file until it expires (seven days for a Clio link; `guidance` says).
Report a failure as a failure. Never fetch the link or inline the file.
`export_conversation` also returns a `run_id`: if its export is still rendering,
check again with the same arguments plus that `run_id`, because a call without it
starts another render. If its link stops working, call it again without `run_id`
for a new one. `export_document` takes no `run_id`.

## Citations in a document the user supplies

Attach the document as **clio** describes under **Files in**, then ask the agent
to check its citations. Which call asks depends on what `attach_document` returned:

- a `conversation_id` → `continue_conversation` on that conversation. The document
  is already inside it; `start_research` would open a second conversation without it.
- a `file_id` → `start_research(file_ids=[...])`, or
  `continue_conversation(file_ids=[...])` when a run is already going.

Whether one citation the user names exists is a lookup, per the table above. Every
other check — a whole document's citations, or whether any citation supports its
proposition, quotes accurately or remains good law — is reasoning.

For a whole document, ask the agent to list every citation it finds, each marked
found or not found in vLex. The list is the agent's own reading of the document,
not an exhaustive scan: it can miss citations or report errors the document does
not contain. When you can read the document yourself, check each claimed error
against it before you report it. Tell the user the list may be incomplete, and
never present it as complete.
