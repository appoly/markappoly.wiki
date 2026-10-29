# Data files

Markappoly opens CSV, TSV, JSON and JSONL files as structured views you can read and edit. Open them with ⌘O (choose the Data filter in the dialog), by dragging them onto the window, from a link in a document, or from the [command line](Command-Line).

Whatever you edit, saving rewrites only the values you changed. Line endings, quoting, spacing and every other byte you didn't touch stay exactly as they were, so a small edit makes a small diff.

## CSV and TSV

The file opens as a table, with the first row as the header and row numbers down the side. Numeric columns are right-aligned.

- Click a cell to edit it. Enter saves the cell, Esc cancels, and Tab and ⇧Tab move to the next or previous cell. Shift+Enter or Option+Enter adds a line break inside the cell.
- Use + Row and + Column in the bar above the table to add a row or a column.
- Hover a row number to show its delete button.

Large files show 2,000 rows at a time, with a Show more button at the bottom.

## JSON

A JSON file shows as labelled fields:

- strings and numbers can be edited in place
- true and false values are switches
- objects and lists fold open and closed under their name
- a list of records with the same fields becomes a small table

Long lists show 100 items at a time. If the file isn't valid JSON, Markappoly shows the error with a Go to line link above the raw text.

## JSONL

A JSONL (or NDJSON) file has one record per line. When the records share their keys they're shown as a table, otherwise as one card per record. Blank lines are kept, and a line that isn't valid JSON is flagged with its error.

## Undo and the source

After an edit, an Undo button appears in the bar above the view. To see or change the raw text, press ⌘E to switch to the editor, and ⌘E again to go back to the structured view.

Edits mark the file as changed like any document. Save with ⌘S, or let autosave do it.

## The sidebar

Data files don't appear in the sidebar's folder tree yet, which lists Markdown files only. Open them with ⌘O, from a link, or from the command line.
