# Reading and navigating

Markappoly opens files in Preview, so a document arrives already formatted: headings, tables, task lists, footnotes, code with syntax colours, links, images and quotes. Long files show their first screen straight away and fill in the rest as you read.

## The toolbar

Along the top are the sidebar toggle, Open, Save, the Preview / Edit / Split switch, Export, and a More menu (⋯). The More menu holds the occasional actions: bookmark, Graph, Present, Save as, File History, Reload from disk, zoom, Settings, and Compare two files.

## Themes and reading settings

Settings (⌘,) opens with the reading options:

- Theme: System, Light or Dark. System follows your operating system. ⌘⇧L flips between light and dark at any time.
- Width, font and line spacing for the text.
- Under Advanced styling, your own CSS, applied on top of the built-in styles.

Settings also has an option to block remote images, so a document can't load pictures from the internet.

## Zoom

Zoom in, Zoom out and Actual size are in the More menu, or press ⌘+, ⌘- and ⌘0. The zoom level is remembered.

## Outline and heading rail

The sidebar shows the document's headings as an outline and highlights the section you're reading. Click a heading to jump to it. Hide or show the sidebar with its toolbar button or ⌘\.

With the sidebar closed, a slim heading rail sits at the edge of the preview and tracks your place. Hover or click it to open the outline and jump to a section. It also works from the keyboard with Tab and Enter, and Escape closes it.

## Find in the document

Press ⌘F to search the open file. Matches are highlighted as you type, and you can step through them.

## Searching a whole folder

Once you've opened a folder (⌘⇧O), a search box sits at the top of the sidebar. Type into it and Markappoly lists the files whose names match, then every matching line across the folder with its file name and line number. Click a result to open that file at that line.

Click Replace… under the search box to replace every occurrence across the folder. Replacing is case sensitive, and Markappoly keeps a [File History](Editing-and-Formatting#file-history) snapshot of each file it changes.

## Following links

- Relative links to other Markdown files open them as tabs. `guide.md#install` lands on the heading.
- Links to source files, such as `main.rs#L42`, open in a highlighted, line-numbered code view at that line.
- PDFs, images and office documents open in their default app. A link never runs a program.
- ⌘[ and ⌘] go back and forward between documents and sections, as do your mouse's side buttons.

## GitHub-style alerts

Blockquotes that start with an alert marker render as coloured callouts, the same way they do on GitHub:

    > [!NOTE]
    > Useful information that deserves attention.

    > [!TIP]
    > A helpful suggestion.

The supported types are `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` and `[!CAUTION]`, each with its own colour and label. Obsidian's extra names (`[!info]`, `[!question]`, `[!danger]`, `[!bug]` and the rest) work too, coloured like their closest match.

Two extras borrowed from Obsidian:

- Put a title after the marker (`> [!TIP] Read this first`) and it replaces the standard label.
- Add `-` after the marker (`> [!NOTE]-`) and the callout collapses to its title; a click opens it. Use `+` for one that starts open but can still be folded.

## Highlights and comments

Wrap text in `==double equals==` and it renders highlighted. Anything between `%%` markers is a comment: visible in the source, never in the preview.

## Frontmatter and properties

A document that starts with a YAML block (`---` on the first line, `---` at the end of the block) gets a header above the preview showing its title, description, date and tags. Click Edit on that header to change the values in place: text fields for strings, a checkbox for true and false, and comma-separated input for lists. You can add and remove keys from the same panel. Every change is written straight back into the YAML. For a document without frontmatter, run "Add properties" from the command list (⌘K) to create the block.

## Word count and reading time

The status bar shows the word count and an estimated reading time, counted at about 200 words a minute.

## Live reload

If a file changes in another program while it's open, Markappoly picks up the new version within a second or two and highlights what changed (see [Reviewing changes](Reviewing-Changes)). It never replaces edits you haven't saved. Press ⌘R to re-read the file yourself.

## Ticking task checkboxes

Task list items render as real checkboxes. Tick one in the preview and Markappoly writes the change back into the source, flipping `[ ]` to `[x]`, ready for you to save.

## Present mode

Press ⌘⇧P, or choose Present from the More menu, to turn the document into a slideshow. Markappoly splits it into slides on each `---` line between sections. Use the arrow keys, Page Up and Page Down, or Space to move between slides, or click the left and right halves of the screen. The counter at the bottom shows where you are. Press Escape to leave.
