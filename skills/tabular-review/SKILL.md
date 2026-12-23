---
name: tabular-review
description: Answer the same questions across many documents at once — a vLex collection, a matter's files, or several files uploaded together — as a Clio review table with the documents as rows and the questions as columns. Covers asking for the table in the shape that builds one, choosing columns or a review template, getting the cells back over a connection that cannot render the table, waiting out rows that are still being answered, and adding, dropping or rephrasing columns and rows afterwards. Use it whenever the answer would be per-document findings, even when the user never says "table". Requires a corpus of more than one document; a single document reviewed, summarised or questioned is not this skill, even when the user just uploaded it. Don't use for coding, app testing or formatting without legal analysis.
---

# Tabular review (Clio Tables)

Rows are documents, columns are questions, and every cell is answered against its
own document. It is a questionnaire run over a corpus, not one long answer about it.

There is no table tool on this server. Clio builds and edits tables itself; what
selects that is how the `question` reads. So everything
below is about what you *say*, not what you call — and the mechanics of the turn
itself belong to **clio**.

## When this is the shape

Whenever the answer would be per-file extraction across several uploaded files or a
connected collection's files. The signal is parallel per-document analysis: if you
would otherwise read each document and produce a separate result for each, this
handles it better. The user need not say "table", "tabular" or "Clio Tables".

Not this when:

- one document reviewed, summarised or questioned, even when the user just uploaded it;
- a holistic answer that needs no per-document output — "do any of these have an
  arbitration clause?" is one question, not a column;
- the corpus is small enough that reading the documents inline answers it directly.

## Connect the corpus first

Rows come from **the corpus connected to the conversation**, so connect it on the
call that starts the work:

- a matter → the `matter_id` of a `find_matters` candidate of kind `matter`,
  passed as `collection_id` on `start_research`; a collection →
  `collection_id`, discovered with `list_collections`. Never a composed id.
- A `find_matters` candidate of kind `matter_code` is a client-matter billing
  code, not a matter. It files the conversation but connects no documents.
  Never pass it as `collection_id`. With only a code, ask the user for the
  matter or a collection.
- uploads → send the user's files as **Files in** in the **clio** skill describes,
  with one confirmation that lists every file. Then pass `file_ids`, each
  confirmed `available` or `completed` with `get_file_status` first.
  If `attach_document` returns only a `conversation_id` (the legacy path), there
  are no `file_ids`: attach each file with the same `conversation_id`, then
  continue that conversation.

With neither, Clio has no corpus to draw rows from and answers as ordinary
research over whatever is at hand. The table caps at 1000 rows on most accounts.

## Ask for it in the shape it works

Put two things in `question`: the corpus, and the questions to ask of every
document. "For each contract in the Acme collection, tell me the governing law, the
termination notice period, and whether liability is capped" is the shape. A vague
"review these" produces prose, not a table.

- **Narrowing is a search, not a filter.** Clio adds rows by searching the
  connected collection, so "only the 2024 ones", "only NDAs" becomes that query —
  say it and the corpus narrows. This works on any connected collection.
- **Column types.** A column can be text, number, boolean, or verbatim — verbatim
  quotes the document's own words. Say which when it matters; otherwise Clio
  picks.
- **Templates.** There are column templates for common review types. When the user
  names a familiar one ("an NDA review", "a due-diligence pass"), ask for it by name
  instead of composing twelve columns. Which templates exist depends on the account,
  so ask what is available rather than promising a specific one.
- Infer a small, coherent set of columns when the user is vague. Dozens of columns
  is a request for exhaustive coverage, not a default.

## The table is invisible here — this is what people get wrong

In Clio's own UI the table renders live, and Clio is told not to repeat it in
chat so the user does not see it twice. Over this connection there is no renderer,
so a build turn's `answer` is a one-line confirmation with the results nowhere in the
`TurnResult`: the projection keeps prose only, and cells are not documents so they
are not in `files` either. The build shows up in `activity` ("Created document review
table", "Added columns…").

So a build is not finished when the turn returns. **Call `read_review_table` right
after it, and after every time you add files — without being asked** — and tell the
user the row count against what they expected. That a table was built says nothing
about which documents became rows: a corpus search that matched two documents of
nineteen confirms exactly like one that matched all nineteen, and the user finds out
only if you looked. That first read is for the rows; the cells arrive later.

## The cells fill after the turn ends

The review runs on a background queue that is not one of the conversation's tasks,
so the turn can complete — and `get_conversation_metadata` can read `finished` —
while cells are still empty. Treat an empty cell, or a row tagged with a status other
than complete, as **pending** rather than as an answer: wait, then ask again.

Two settled outcomes are legitimate and worth naming to the user rather than papering
over: a document the table could not read (scanned, corrupt, unsupported), which
comes back as a failed cell, and a question a document simply does not address.
Neither is a "no". Cell wording is localized to the conversation's language, so read
the shape of the cell, not an English string.

## Reading it back

`read_review_table(conversation_id)` returns the grid as it stands — the columns, the
rows keyed by column, `row_count`, and `formatted`, the same grid as a markdown
table with its cells excerpted so it stays scannable.

**Do not answer off a table that is still filling.** `empty_cells` counts the cells
with no answer yet across every row. While it is falling, the review is still
running: wait and read again, with backoff from about 5 to 30 seconds, and after
five reads ask the user whether to keep waiting. The table has no per-row
status, so stop only when two reads at least 30 seconds apart agree — whatever is blank then is a
question those documents do not answer, which is a finding and not a gap — or when
the user asks to see it as it stands. Say which of the two you are showing.

**Paste `formatted` as it comes, and keep its shape.** One row per document, one
column per question: reading *across* the documents is the whole point, so a table
per document is the same loss as a paragraph — it answers about each contract and
compares none of them. When the user asks about one document or one clause, quote
that cell in full from `rows`. It is read-only and costs no turn, so it is
also how you check a build before telling the user anything about it. It returns
`truncated` when there are more rows than it returned. You can read at most 200
rows, and there is no offset. For a longer table, ask Clio in prose about the
rest, or send the user to the table in Clio. Say which rows you read, because the
first rows of a long table are not the review.

Ask Clio in prose instead when the user wants the table *interpreted* — a summary,
a memo, an answer across rows. That is a turn, and it is worth one; reading the cells
is not.

A cell answers for its own document only. Do not generalize one row to the corpus,
and never report a count or a conclusion the table did not report.

## Changing it afterwards

Every change is `continue_conversation` on the **same** `conversation_id` — a fresh
`start_research` cannot see the table. Say what should change in the user's terms:
add columns, rephrase a question, rename a header, change a type, drop columns, drop
rows, restore rows dropped earlier, add files uploaded since.

- Rephrasing a question and replacing the column set are different requests. For a
  wholesale replacement say so, or the old columns stay alongside the new ones.
- A file has to be on the conversation before it can be a row. Once
  `get_file_status` says it is `available` or `completed`, attach it and ask for it in the same call:
  `continue_conversation(file_ids=[...], message="Add this file to the table.")`. A
  message is always required. On the legacy path, where `attach_document` returns
  only a `conversation_id`, attach the file (after the user confirms, as **Files in**
  in the **clio** skill says) with this conversation's
  `conversation_id`, then call `continue_conversation` with the message and no
  `file_ids`.
- Stay with the table for the rest of the conversation. Reverting to per-document
  reading mid-thread abandons the rows already answered.
- Do not invent or repeat internal identifiers — template ids, column keys, row ids —
  in anything the user reads.

## Tying it to research

The strong version pairs the two: research the legal standard first, then use what
it established as the columns each document is tested against. Keep both in one
conversation so the research and the table share context, and when reporting, keep
Clio's legal conclusions separate from the per-document findings.
