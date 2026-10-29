# Reviewing changes

Markappoly remembers the version of each file you last read. When the file changes somewhere else, for example an AI agent rewrites a plan or a teammate's edit arrives with `git pull`, it shows you what moved instead of silently swapping the text.

## What you see

- Changed and added passages are highlighted in the preview, and a marker shows where text was removed. Hover a change to see what it said before.
- The outline puts a dot beside each section with unreviewed changes.
- In Edit and Split view, the editor marks changed, added and removed lines.

This works whether the file changed while it was open or while Markappoly was closed: the next time you open it, the changes since your last read are highlighted.

## The review bar

A bar above the document sums up the changes, for example "4 changes in 3 sections". From it you can:

- step to the next or previous change (F7 and ⇧F7; in the editor these move the cursor)
- open a source diff of the old and new versions
- clear the highlights with Mark as reviewed, which makes the current version the one you've read

## Comments and feedback

Select any passage in the preview to comment on it. Comments are stored per file and stay attached to their passage when the file changes.

Copy feedback turns your comments into Markdown, with each section name and the quoted passage, ready to paste back to the author or to an agent.

## Turning it off

If you'd rather not track changes, switch off Highlight outside changes in Settings. Files still reload when they change on disk, without the highlights.
