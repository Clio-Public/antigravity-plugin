# Resolve a Clio interruption

Read this when `TurnResult.state` is `needs_user`. Use the returned conversation ID, interruption kind, and fields; do not infer that all interruptions require the Clio web UI.

None of these has a card. Approvals, clarifications, file requests and task selections are all resolved in chat, which means **you** put the request to the user and carry back their answer.

## Tool approval

There is no card for this. Show what is actually being approved — the `tool_name`, Clio's `tool_summary`, and the `arguments_preview` — then ask, and wait. Your asking is the only record that the user was offered the choice, so never approve on the assumption that an earlier instruction covered it.

Submit their answer with `respond_to_interruption`, using the returned IDs and `decision="approve"` or `"reject"`. Use `scope="this_call"` unless the user explicitly authorizes the whole conversation and `allowed_scopes` includes `"conversation"`. If they reject, pass their reason as `message`.

Do not pre-grant the entire approval-key list to avoid interruptions — pre-grant only what the user asked for.

## Clarification

Put the returned `questions` to the user, preserving their options, and relay their actual answers with `continue_conversation`. Clarifications have no `interruption_id`; do not route them through `respond_to_interruption`.

## Files required

For `files_required`, Clio needs documents before it can go on. Tell the user what `description` asks for and that the files they give you will be sent to Clio, then wait for the files. The files the user gives in reply count as their request to send them. Send each one with `attach_document` (see **Files in** in the main skill), then call `continue_conversation` with their `file_ids` and the user's message. If `attach_document` returns only a `conversation_id` (the legacy path), attach each file with the current conversation's `conversation_id` instead, then call `continue_conversation` with the user's message and no `file_ids`. This kind has no `interruption_id`; do not route it through `respond_to_interruption`.

## Task selection

For `task_submission`, there is no card either: list the work Clio proposed, ask which of it the user wants, and submit their answer with `submit_tasks`, selecting by `index` and passing the interruption's `message_id`. Do not invent proposals or choose for them.

A 50-state survey is the exception: its proposal comes from `start_state_survey`, and you answer it with `run_state_survey`, passing the survey's `conversation_id` and the chosen indices as `selected`. `submit_tasks` refuses a survey.

Never relay a task selection with `continue_conversation`: that posts a new question, starts unrelated work, and abandons the proposal — the tasks the user chose are then never run.

Some standard workflows return an empty task message without the choices. If that happens, explain that the MCP has not exposed the options and direct the user to the existing conversation in Clio. Use its returned title or ID; link only when a conversation URL is actually returned or verified. This is a missing-payload limitation, not a rule that all task selections or approvals require the web UI.
