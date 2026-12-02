---
description: Turn a Writeopia document into a web slide deck and publish it with a public link. Use when the person asks for a presentation, slides or a deck of a Writeopia document.
argument-hint: [document title, or what the presentation should focus on]
---

Make a presentation of a Writeopia document: $ARGUMENTS

## 1. Find the document

- With no document named, use the one open in Writeopia: call `get_current_place`. If no
  document is open, ask which one and stop there.
- With a title, find it: `list_folders`, then `list_documents` in the folder that should hold it.
  Ask when two documents fit. Then read it: ask the person to open it, or call
  `get_current_place` once it is open (it returns the content as Markdown).

## 1b. Choose the folder

The published presentation shows as a card in the documents menu of a folder, next to the
documents there.

- By default it goes to the folder of the document: leave `folder_id` out.
- When the person names a folder ("put it in Talks"), call `list_folders` and use the one with
  that name (any capitalization). When none exists, make it with `create_folder` (inside the
  folder of the document, unless the person says where) and use the `folder_id` it returns.
- When the person asks to keep presentations apart, reuse a folder named "Presentations" when
  there is one, else make it next to the document.
- When updating a presentation published before, leave `folder_id` out to keep it where it is.

Call `list_presentations` with the `document_id`. When the document already has a presentation,
update the newest one (pass its `presentation_id`) so the link people have keeps working, unless
the person asked for a new one.

## 2. Plan the slides

Work from the document only: don't invent figures, quotes or claims it doesn't make.

- A title slide (the document title, a one-line subtitle), then one slide per idea.
- Each slide: a short heading and at most 5 bullets of a few words each, or one sentence, one
  picture, one quote or one small table. Split a section that needs more.
- Pictures: only the https images the document already has (`![alt](https://...)`). No
  invented images or stock photos.
- End with a summary or next-steps slide.
- Usually 6 to 15 slides. Follow what the person asked for (focus, length, audience, tone).

## 3. Write the page

Write one self-contained HTML file in a temporary folder (for example
`$TMPDIR/writeopia-presentation/<short-name>.html`), never inside the person's project. Start
from [deck-skeleton.html](deck-skeleton.html), next to this file: it already scales a 1280x720
stage to any window, moves with the arrow keys, space, clicks and swipes, shows the slide number,
links each slide (`#3`), goes full screen with `f` and prints one slide per page. Keep that
behaviour; change the content, the colours and the type to suit the document.

### Keep the texts editable

The person edits the texts of the slides in Writeopia (Edit on the presentation card) without
the AI. That only works when the page keeps every visible text in its content block, as the
skeleton does. Follow these rules exactly, or the presentation can't be edited:

- **One JSON block holds every text**: `<script type="application/json" id="writeopia-content">`
  with `{"slides":[{"id":"s1","fields":[{"key":"title","text":"…"}]}]}`. One entry per slide,
  in the order they are shown, ids `s1`, `s2`, `s3`… Keys are short names made of letters,
  digits, `-` or `_` (`title`, `subtitle`, `point1`, `quote`, `caption`, `cell2_3`), unique
  within the slide. At most 40 slides, 20 texts per slide, 2,000 characters per text.
- **Elements stay empty and are marked**: each element that shows a text is written empty with
  `data-wr="<slide id>.<key>"` (`<h2 data-wr="s3.title"></h2>`). Every key of the block has an
  element and every `data-wr` has a key (Writeopia reads them anywhere in the page, comments
  included, so don't write `data-wr="…"` in a comment). Never also write the text in the
  markup, an `alt`, an `aria-label` or a script: it wouldn't change when the person edits it.
- **Plain text only**: the texts are drawn with `textContent`, so no HTML, Markdown or entities
  inside them (write `&`, not `&amp;`). A bullet, a table cell or a quote is its own text; a
  bold word or a link inside a sentence is not possible: style the whole element instead.
  Images (`src`) and link addresses (`href`) are not texts: they stay in the markup.
- **Keep the binding script** of the skeleton right after the block, before any other script,
  unchanged. Scripts that build elements from code read the texts from `window.writeopiaText`
  (`writeopiaText['s4.point1']`).
- **Keep `window.writeopiaDeck = { count, current(), go(i) }`**: Writeopia uses it to picture
  each slide when the person adds or removes slides later.
- The JSON must be valid: escape `"` and `\` in the texts, and write every `<` in a text as
  `\u003c` so no text can close the script element.
- The `<title>` of the page is the only text that may be written outside the block.

### The rest of the page

- All CSS and JavaScript inside the page. Fonts from Google Fonts or system fonts; other files
  only from https CDNs. At most 3 MB.
- Text with enough contrast, at least 28 px for body text on the 1280x720 stage.
- No analytics, trackers, forms, or anything that sends data anywhere (no `fetch`,
  `XMLHttpRequest`, `WebSocket`). Scripts only from cdn.jsdelivr.net, unpkg.com or
  cdnjs.cloudflare.com.

Open the file in the browser so the person sees it (`open <file>` on macOS, `xdg-open` on
Linux) and fix what looks wrong before publishing. Check that every slide shows its texts (an
empty heading means a `data-wr` without its key in the block, or a broken JSON block).

## 4. Publish

Call `publish_presentation` with the `title`, the whole page as `html`, the `document_id`, the
`folder_id` from step 1b when there is one, and the `presentation_id` from step 1 when updating. The page becomes public: anyone with the link
can open it.

- If the tool says the workspace is offline or the account isn't premium, say so and point the
  person to the local file instead.
- If a tool answers that the person pressed Stop, stop at once and don't call the Writeopia tools
  again.
- If the Writeopia tools aren't available, say so and show how to connect: Writeopia > Settings >
  AI > Claude Code, turn on "Allow Claude Code to write".

## 5. Answer

Reply with the link, the number of slides, the folder it is in, and whether it is a new
presentation or a new version of one already shared. The person finds it in Writeopia as a card
in that folder, where they can open it, edit its texts (Edit in the card's "…" menu), add or
remove slides, move it or unpublish it. Don't paste the HTML in the chat.
