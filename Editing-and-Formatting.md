# Editing and formatting

## Switch to the editor

Press ⌘E, or click Edit in the toolbar, to move from Preview into the editor. The same key takes you back. The editor is built on CodeMirror and has its own search: press ⌘F while editing.

## Live formatting

The editor formats Markdown as you type. Headings appear at their real size, bold and italic look bold and italic, links show their text, task boxes are clickable checkboxes, and tables and math render as they will in the preview. The Markdown markup (`#`, `**`, the link address, the table pipes) reappears on the line your cursor is on, so you can always see and change exactly what's in the file. The file itself stays plain Markdown.

Click a rendered table or equation to edit its source. Code blocks keep their contents as you typed them.

If you'd rather work in plain source with line numbers, switch off Live formatting in Settings under Editor.

## The slash menu

Type `/` at the start of an empty line to insert a block. The menu lists Paragraph, Heading 1 to 4, Bullet list, Numbered list, Task list, Quote, Code block, Table, Math block, Mermaid diagram, Callout, Divider, Image and Link. Keep typing to filter (`/h2`, `/todo` and `/table` all work), then press Enter. Markappoly replaces the slash with the Markdown and puts the cursor where you'll type next, or selects the placeholder you need to fill in.

## Split view

Press ⌘⇧E, or click Split in the toolbar, for the source and the preview side by side. The preview keeps up as you type, and the two panes scroll together. The split editor always shows plain source, since the formatted version is right next to it.

## The formatting bar

A bar above the editor has:

- Bold, italic and strikethrough buttons, which wrap the selected text
- a Heading menu that turns the current lines into headings
- an Insert menu with bulleted, numbered and task lists, quote, inline code, code block, link and table
- table tools (add a row, add a column, align the columns) when the cursor is inside a table

⌘B, ⌘I and ⌘K are shortcuts for bold, italic and link.

## Autocomplete for links and tags

Type `[[` and the editor lists the notes in your open folder; keep typing to filter, then press Enter to insert the link with its closing brackets. Type `#` and it suggests tags already used in the folder. Both need a folder open (⌘⇧O). There's more on wiki links in [Linked notes](Linked-Notes).

## Images and pasted text

Paste an image from the clipboard, or drag an image file onto the editor, and Markappoly saves it in an `assets/` folder next to your document and inserts the Markdown for it. Save the document first, so Markappoly knows where that folder belongs.

Paste rich text from a web page or a document and it's converted to Markdown. Switch off Paste HTML as Markdown in Settings to paste plain text instead.

## Writing aids

In Settings under Editor:

- Focus mode dims everything except the paragraph you're writing.
- Typewriter scrolling keeps the line you're on in the middle of the screen.
- Spellcheck underlines misspelled words.

## Saving

Press ⌘S to save. A document that has never been saved asks where to go, with a `.md` extension by default. The toolbar and status bar show the state: Saving…, Saved, Unsaved changes, Save failed, or Disk conflict.

Markappoly checks the file on disk before it writes. If the file changed elsewhere while you had unsaved edits, it asks before replacing that version. If a save fails, you can retry, save a copy somewhere else, or reload the version on disk.

Closing a tab or quitting with unsaved work offers Save, Don't Save or Cancel, and reloading (⌘R) asks before discarding your edits.

### Autosave

Switch on Autosave in Settings and Markappoly saves a moment after you stop typing, and when the window loses focus. It never overwrites a file that changed on disk while you had unsaved edits.

### File History

Before every save, and before a folder-wide replace, Markappoly keeps a snapshot of the file. Choose File History… from the File menu or the More menu to browse them, compare any snapshot with the current document, and restore one. Snapshots are kept in the app's data folder, with a limit on how many are kept for each file.

## Start a new document

Press ⌘T for a blank document in a new tab, ready to type into. With a folder open, ⌘N creates a new note there, optionally from a template (see [Linked notes](Linked-Notes#templates-and-daily-notes)).
