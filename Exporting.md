# Exporting

Click Export in the toolbar, or use File → Export, and pick a format. Markappoly exports the document you're looking at, and the result matches the preview.

- Text (.txt) saves the raw Markdown source.
- HTML (.html) saves a single, self-contained web page. Images are embedded in the file, diagrams are drawn as SVG, and math renders without an internet connection, so the file works anywhere on its own.
- JSON (.json) saves the document's syntax tree (its mdast representation) as formatted JSON, for processing the structure in another tool.
- Word (.docx) produces a Word document that keeps callouts, highlights, images, Mermaid diagrams and equations.
- PDF goes through your system's print dialog, where you choose Save as PDF (or print on paper). Markappoly waits for diagrams and fonts to finish loading before it opens the dialog.

For every format except PDF, Markappoly suggests a file name based on the document and lets you choose where it goes. If the document refers to images that can't be found, it lists them and asks before exporting.

## Copy as HTML

Choose Copy as HTML from the Edit menu, or run it from the command list (⌘K). It copies the rendered document to the clipboard as rich text, so you can paste it formatted into an email, a Google Doc, Slack, or anywhere else that accepts rich text.

## More formats with Pandoc

If [Pandoc](https://pandoc.org) is installed, the Export menu gains a Via Pandoc group with RTF, EPUB, LaTeX, and Pandoc's own Word and PDF output. Markappoly only shows these options when it finds Pandoc on your system.

Pandoc exports match the preview too:

- embedded notes are included and wiki links read as plain text
- `==highlights==` stay highlighted and callouts keep their titles
- Mermaid diagrams appear as images, and images next to your document are found
- the frontmatter title and author become the document's title and author

Pandoc's PDF output also needs a LaTeX engine. Without one, that option reports an error while the other formats still work.
