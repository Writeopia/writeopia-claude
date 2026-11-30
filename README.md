# Writeopia for Claude Code

A [Claude Code](https://claude.com/claude-code) plugin marketplace for
[Writeopia](https://github.com/Writeopia/Writeopia), the offline-first text editor.

The `writeopia` plugin lets Claude Code write in the Writeopia app open on your computer (the
desktop app or the Mac app), and you watch the text being typed into the editor:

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
- **`/writeopia:present [document]`**: Claude Code turns a document into a slide deck written as
  one web page and publishes it with a public link.

## Install

1. In Writeopia, open **Settings > AI > Claude Code** and turn on **Allow Claude Code to write**.
2. Run the command shown there. It looks like this:

   ```bash
   claude plugin install writeopia --marketplace Writeopia/writeopia-claude --config writeopia_token=<secret>
   ```

3. Start a new Claude Code session and try `/writeopia:plan add offline caching to search`.

See [plugins/writeopia/README.md](plugins/writeopia/README.md) for more.

## Develop

The tools are served by the apps (`application/features/claude_code` and
`iosAppNat/Packages/Features/Sources/ClaudeCodeFeature` in the Writeopia repository): keep the
skill in step with their tool names and descriptions. Check changes with:

```bash
claude plugin validate .
claude plugin validate plugins/writeopia
```

To try a local copy: `claude plugin install writeopia --marketplace /path/to/writeopia-claude --config writeopia_token=<secret>`.
