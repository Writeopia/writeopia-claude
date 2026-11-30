---
description: Plan a task and write the plan into the Writeopia app open on this computer, section by section, so the person can watch it being written.
argument-hint: <what to plan>
disable-model-invocation: true
---

Make a plan for: $ARGUMENTS

If nothing was given after the command, ask what to plan and stop there.

## 1. Understand the task

Read the code, docs and anything else relevant to the task. This is planning only: change no
file, run nothing that changes state.

## 2. Find where the plan goes

Call the Writeopia `list_folders` tool.

- If the request names a folder, use the one with that name.
- Otherwise use a folder named "Plans" when there is one (any capitalization), wherever it is.
- Otherwise make one with `create_folder` named "Plans", at the top level (`parent_folder_id`: `root`).

When the folder already exists, call `list_documents` with its `folder_id` to see the plans
already there. Link the ones related to this task in the Context section.

## 3. Write the plan into Writeopia

Write it in parts, so the person watches it being written: first `create_document` in that folder
(`folder_id`), titled after the task in a few words, with the Goal section only. Then one
`append_to_document` call per section, with the `document_id` that `create_document` returned, in
this order:

- `## Goal`: what done looks like, in two or three sentences.
- `## Context`: what you found, with file paths and names in `code`. Link a related plan
  with a line holding only `[its title](writeopia://document/<document_id>)`, using the ids
  from `list_documents`.
- `## Approach`: the design, and why it beats the alternatives you considered (name them).
- `## Steps`: a checklist (`- [ ] step`), each step small enough to do and check on its own,
  in the order to do them.
- `## Risks`: what could go wrong, and which step guards against it.
- `## Open questions`: decisions only the person can make, as checkboxes. Leave the section out
  when there are none.

Use the Markdown the tools describe: headings, bullets, checkboxes, `> text` for a key warning,
fenced code for short snippets. No tables or numbered lists: the tools don't support them.

Once the plan is written, tag it with `add_tags`: call `list_tags` first and reuse the tags that
fit (for example the project or area the task belongs to); add "plan" too.

## 4. Finish

- When the last section is written, call `finish_writing`: Writeopia leaves AI mode and the person
  can edit again. Call it too when you stop early for any reason other than the person pressing Stop.
- If a tool answers that the person pressed Stop, stop at once: don't call the Writeopia tools
  again, and tell the person the plan stopped where it was.
- If the Writeopia tools aren't available or the app can't be reached, say so and show how to
  connect: open Writeopia > Settings > AI > Claude Code and turn on "Allow Claude Code to write".
- At the end, reply with the title of the document, the folder it is in and a two-line summary of
  the plan. Don't repeat the plan in the chat.
