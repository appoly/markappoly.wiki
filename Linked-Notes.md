# Linked notes

Open a folder (⌘⇧O) and Markappoly indexes every Markdown file in it: which notes link where, and which tags appear. That index powers everything on this page. Notes from Obsidian work as they are.

## Wiki links

Write `[[Note name]]` and it becomes a link to the note with that file name, wherever it sits in the folder. Matching ignores case and the file extension. A few variations:

- `[[Note name|shown text]]` displays your own text instead of the name.
- `[[Note name#Heading]]` links to a heading in another note.
- `[[#Heading]]` jumps to a heading in the current document.
- Two files with the same name? Qualify with the folder: `[[projects/Note name]]`.

Links to notes that don't exist yet render dimmed, with a dashed underline. In the editor, typing `[[` suggests notes from the folder.

## Backlinks

The sidebar's Backlinks section lists every note that links to the one you're reading, along with the line each link sits on. Click an entry to open that note at that line. Ordinary relative links like `[x](./x.md)` count as well as wiki links.

## Embedding notes

`![[Note name]]` pulls another note's content into the preview, in a framed block with the note's name at the top. Click the name to open the note itself. `![[Note name#Heading]]` embeds only that section, and `![[image.png]]` embeds an image. Nesting stops after a few levels, so two notes that embed each other won't loop forever.

## Hover previews

Rest the pointer on an internal link and a small rendered preview of the target appears. Move onto the card to scroll it, or click its title to open the note in a tab.

## Tags

`#like-this` in the text, or `tags:` in frontmatter, render as clickable chips. Click one and the sidebar searches the folder for it. Plain numbers like `#123` are left alone, so issue references survive. In the editor, typing `#` suggests tags already used in the folder.

## Quick switcher and commands

⌘P opens the quick switcher. Type a few letters of a file name, pick a match with the arrow keys, and press Enter. Bookmarked files float to the top. Prefixes change what it searches:

- `>` lists commands, which covers most of what's in the menus. ⌘K opens the switcher in this mode when you're not in the editor.
- `#` lists the folder's tags.
- `@` lists the headings in the current document.

## Graph

⌘⇧G, or Graph… in the More menu, draws the current note in the middle, with every note it links to and every note that links back arranged around it. Click a node to open that note; the graph re-centres on it. Switch to Vault for a map of every note in the folder. The graph needs a folder open and a saved file from that folder in front.

## Bookmarks

Press ⌘D, or choose Bookmark this file from the More menu, to bookmark the current file. Bookmarked files get their own section at the top of the sidebar and rank higher in the quick switcher. Press ⌘D again, or click the star beside the bookmark, to remove it.

## Templates and daily notes

Keep skeleton notes in a `Templates` folder inside your notes folder. Press ⌘N to create a new note, starting from an empty note or from one of those templates. In a template, `{{title}}`, `{{date}}` and `{{time}}` are filled in when the note is created.

⌘⇧D opens today's daily note, creating it the first time. Name a template `Daily` and new daily notes start from it.

Settings has a Notes and templates section where you can choose a different templates folder and the folder daily notes go in.
