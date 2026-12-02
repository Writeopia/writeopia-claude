# Writeopia plugin for Claude Code

Lets Claude Code write in the Writeopia app open on your computer (the desktop app or the Mac
app): you watch the text being typed into the editor.

- **Tools**: `get_current_place` (what the app shows, the open document's content, and what you
  changed since Claude's last call), `list_folders`, `list_documents` (the documents of a folder,
  with their ids), `create_folder`, `create_document`, `append_to_document`, `set_header_image`
  (the Writeopia cloud AI draws it), `list_tags`, `add_tags`, `finish_writing` (ends AI mode),
  `publish_presentation` and `list_presentations`. They only add: nothing that is already in a
  document is changed or deleted.
- **Links between documents**: a line holding only `[Title](writeopia://document/<document_id>)`
  becomes a link that opens that document in Writeopia, for example to write an index of a folder.
- **`/writeopia:plan <task>`**: Claude Code studies the task and writes the plan into a "Plans"
  folder, section by section.
- **`/writeopia:present [document]`**: Claude Code turns a document (the open one by default) into
  a slide deck written as one web page, shows it to you, and publishes it: you get a public link
  that anyone can open in a browser. Publishing it again keeps the link. Needs an online
  (premium) workspace; the published decks show as cards in the documents menu, where you can
  open them, copy their link, edit their texts and slides, or unpublish them.

## Install

1. In Writeopia, open **Settings > AI > Claude Code** and turn on **Allow Claude Code to write**.
2. Install the plugin:

   ```bash
   claude plugin install writeopia --marketplace Writeopia/writeopia-claude
   ```

   Inside Claude Code, `/plugin install writeopia --marketplace Writeopia/writeopia-claude` does the same.
3. Start a new Claude Code session and try `/writeopia:plan add offline caching to search`.

## Who can reach Writeopia

Only programs on this computer, and only while **Allow Claude Code to write** is on: the app
listens on 127.0.0.1 and refuses requests from web pages. There is no secret to copy.

## While Claude Code writes

Writeopia switches to AI mode: a banner shows that Claude Code is writing, the editor takes no
input and the writing suggestions pause. **Stop** on the banner ends it: the text stays as far as
it was typed, and Claude Code is told not to write again.
