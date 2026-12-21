---
name: drafting
description: Have Clio write legal documents — memos, letters, clauses, agreements, motions — and then read, revise, or deliver them as Word or PDF. Covers what to put in the request so the draft is usable, retrieving the actual document rather than the prose summary of it, paging through long text, versions, and export links. Don't use for a research question that needs no document (clio-research), or for the same questions across many documents (tabular-review).
---

# Drafting with Clio

Drafting runs on the same agent as research: `start_research`, or
`continue_conversation` to revise. The tool's name does not restrict it — the
agent drafts and analyses documents as well as answering questions. Put the
actual requested work in `question`.

## Asking for a draft that is usable

A draft is only as good as the framing, so carry into `question`:

- **Who is represented**, and what they are trying to achieve.
- **The facts as the user gave them** — verbatim where they matter. Do not
  summarise away dates, amounts, party names or defined terms.
- **The governing law**: country code as `jurisdiction`, any state or province
  as `sub_jurisdiction` (`texas`, `ontario`), and the place and any forum in
  the question itself.
- **The form and length** if they said, and any authority they want cited.
- **What is missing.** Say which facts you are assuming rather than inventing
  them, and ask only for what actually blocks the draft.

Ask for supporting authorities and links where the draft asserts law, and for
contrary authority when it is material to the position.

## Getting the document, not a description of it

A completed turn's `answer` may summarise the draft; the draft itself is in
`files`. Do not relay the summary as the deliverable.

- `list_output_documents` names what exists, when `files` is not enough. An empty
  list means no draft yet — say so rather than inventing a filename.
- `get_output_document` reads one. Omit `version` for the latest. `available_versions`
  lists earlier drafts.
- Content is paged: `start` is a character offset, `max_chars` defaults to 50,000
  and caps at 200,000. When `truncated` is true, advance `start` by the length of
  the returned `content`. **Pin the returned `version` while paging** so a later
  edit does not mix two drafts into one read.
- Do not claim a complete review after reading only part of a document.
- `show_documents` displays what was produced, as a card, where the host renders
  cards. A card is not a substitute for your reply: when the host does not render
  cards, give the content or the export link in the reply. When the user asks
  which authorities the draft rests on, `show_cited_authorities` lists them as
  text.

The `citations` a document read returns are the authorities used **across the
conversation**, not the ones in that document or that passage. Do not attach the
conversation's authority list to individual sentences.

## Revising

Revisions are `continue_conversation` on the same `conversation_id`, describing
the change. There is no targeted-edit tool here: a request as narrow as "change
the third paragraph" still runs a full turn, so state exactly what should change
and what must stay.

## Delivering

`export_document` with the conversation id, file key and `format="docx"` or
`"pdf"`. Use the reviewed `version` when exporting a specific draft. For a
research answer or the whole conversation instead of a drafted document, use
`export_conversation` (see **clio-research**).

- `status="completed"` with `download_url`: give the user the link exactly as
  given. **Anyone holding it can download without Clio credentials until it
  expires** (seven days for a Clio link; `guidance` says) — keep it to the
  authorised audience and say so if that matters. If it no longer works, call
  `export_document` again for a new link.
- Request only a format the document lists in `export_formats`; a drafted Word
  file exports as docx only.
- `status="failed"` or an error: report the failure. Do not claim a file is ready.
  Clio retries a failed render in the background, so offer to try the export
  again in a few minutes.
- No URL yet: the render may still be running. Relay `guidance` and the real
  status, call `export_document` again (each call starts a new render), and do not
  loop rapidly or label an interrupted export complete.

Do not fetch the signed URL yourself or inline the document's bytes; large
payloads get truncated by the host. There is no need to rebuild a DOCX or PDF
locally because the answer arrived as prose — and never substitute a locally
reconstructed file for Clio's export without saying that is what you did.

## What a draft is

Label it a draft for review, never as executed, filed or served. Describe the
document's text as Clio's writing, separately from the conversation's `answer`
and from the user's own facts. For a review rather than a draft, connect each
finding to the clause or page it came from, explain its effect for the represented
party, and keep issues distinct from proposed wording.
