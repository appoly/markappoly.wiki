# Troubleshooting

## macOS says the app is damaged or can't be opened

Official releases are signed and notarized by Apple, so they open without this warning. If you see it, you most likely have a build from somewhere other than the releases page, or an old unsigned version. Download the current build from the [latest release](https://github.com/appoly/markappoly/releases/latest).

## A diagram or formula isn't rendering

For a Mermaid diagram, check that the code fence is tagged `mermaid` and that the diagram syntax is valid. For math, make sure inline expressions sit between single dollar signs and blocks between double dollar signs. A stray or missing dollar sign is the usual cause. Note that prices such as `$5 and $10` on one line are read as math; write `\$5` to keep a literal dollar sign.

## My edits won't save to the original file

If a document has never been saved, ⌘S asks where to put it. After that, saving writes back to the same file. If the status bar says Disk conflict, the file changed elsewhere while you were editing; Markappoly asks before replacing it, and Save a copy keeps your version somewhere else.

## Parts of the document are highlighted

That's change review: the file changed since you last read it, and Markappoly is showing what moved. Choose Mark as reviewed in the review bar to clear the highlights, or switch off Highlight outside changes in Settings. See [Reviewing changes](Reviewing-Changes).

## The editor hides my Markdown symbols

Live formatting hides markup on lines your cursor isn't on. Move the cursor onto a line to see its source, or switch off Live formatting in Settings under Editor for plain source with line numbers.

## An agent's files don't open in Markappoly

- Check that the agent is switched on in Settings under Agents, and that no error is shown under it.
- Codex needs you to approve the hook once: run `/hooks` in Codex.
- Only Markdown files open. `.txt` and other types are ignored on purpose.
- If you moved Markappoly since switching the agent on, switch it off and on again so the hook points at the new location.

See [Working with agents](Working-with-Agents).

## My CSV or JSON files aren't in the sidebar

The folder tree lists Markdown files only for now. Open data files with ⌘O (choose the Data filter), from a link, or with the [command line](Command-Line).

## Double-clicking a file doesn't open it in Markappoly

Set Markappoly as the default app for Markdown files. On macOS, right-click a `.md` file, choose Get Info, set "Open with" to Markappoly, and click Change All. On Windows, right-click the file, choose Open with, then Choose another app, and pick Markappoly with the Always option.

## Something else

If you hit a bug or have a request, open an issue at [appoly/markappoly/issues](https://github.com/appoly/markappoly/issues).
