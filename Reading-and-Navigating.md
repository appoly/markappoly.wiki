# Reading and navigating

Markappoly opens in preview by default, so a file arrives already formatted: headings, tables, task lists, code with syntax colors, links, images, and quotes.

## Themes

The theme menu in the top bar switches between System, Light, and Dark. System follows whatever your operating system is set to and changes along with it. Your choice is remembered between sessions.

## Zoom

Use the minus, percentage, and plus controls in the top bar, or press ⌘- , ⌘+ , and ⌘0 to zoom out, in, and back to actual size. The percentage button resets to 100%. The zoom level sticks until you change it again.

## Outline

The sidebar lists the document's headings as an outline. Click any heading to jump straight to it. Hide or show the sidebar with the ☰ button or ⌘\ when you want more room to read.

## Find in the document

Press ⌘F to search the open file. Matches are highlighted as you type so you can step through them.

## Searching a whole folder

Once you have opened a folder (⌘⇧O), a search box appears at the top of the sidebar. Type into it and Markappoly searches every Markdown file in that folder, listing each match with its file name, line number, and a snippet of the line. Click a result to open that file and jump to the line. This turns a folder of notes into something you can quickly look things up in.

## GitHub-style alerts

Blockquotes that start with an alert marker render as coloured callouts, the same way they do on GitHub:

    > [!NOTE]
    > Useful information that deserves attention.

    > [!TIP]
    > A helpful suggestion.

The supported types are `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, and `[!CAUTION]`, each with its own colour and label. Obsidian's extra names (`[!info]`, `[!question]`, `[!danger]`, `[!bug]`, and the rest) work too, coloured like their closest match.

Two extras borrowed from Obsidian:

- Put a title after the marker (`> [!TIP] Read this first`) and it replaces the standard label.
- Add `-` after the marker (`> [!NOTE]-`) and the callout collapses to its title; a click opens it. Use `+` for one that starts open but can still be folded.

## Highlights and comments

Wrap text in `==double equals==` and it renders highlighted. Anything between `%%` markers is a comment: visible in the source, never in the preview.

## Frontmatter and properties

A document that starts with a YAML block (`---` on the first line, `---` at the end of the block) gets a header above the preview showing its title, description, date, and tags. Click **Edit** on that header to change the values in place: text fields for strings, a checkbox for true and false, comma-separated input for lists. You can add and remove keys from the same panel. Every change is written straight back into the YAML, and the document marks itself edited so you can save. For a document without frontmatter, run "Add properties" from the quick switcher's command list to create the block.

## Word count and reading time

The status bar along the bottom shows the word count and an estimated reading time, counted at about 200 words a minute.

## Live reload

If you edit a file in another program while it's open in Markappoly, the preview updates on its own within a second or two. This only happens when you have no unsaved edits of your own, so it never overwrites your work. You can also force a re-read with ⌘R.

## Ticking task checkboxes

Task list items render as real checkboxes. Tick one in the preview and Markappoly writes the change back into the source, flipping `[ ]` to `[x]`. That marks the document as edited, ready for you to save.

## Present mode

Press ⌘⇧P (or the ▶ button in the top bar) to turn the document into a slideshow. Markappoly splits it into slides on each thematic break, the `---` lines you write between sections. Use the arrow keys, Page Up and Page Down, or click the left and right halves of the screen to move between slides. The counter at the bottom shows where you are. Press Escape to leave.
