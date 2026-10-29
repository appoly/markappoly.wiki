# Command line

Markappoly comes with a `markappoly` command for opening files from a terminal, similar to VS Code's `code`.

## Installing it

Choose Install Command Line Tool… from the Markappoly menu.

- macOS: Markappoly puts a link in `/usr/local/bin` to the script inside `Markappoly.app`. You'll be asked for your password unless that folder is already writable; if you decline, it goes in `~/.local/bin` instead. To link it yourself: `ln -s /Applications/Markappoly.app/Contents/Resources/cli/markappoly /usr/local/bin/markappoly`
- Linux: `~/.local/bin/markappoly`, pointing at the AppImage or the installed binary.
- Windows: `markappoly.cmd` in `%LOCALAPPDATA%\Markappoly\bin`, added to your user `PATH`. Open a new terminal afterwards.

## Using it

```bash
markappoly notes.md              # open a file
markappoly a.md b.md             # open several files as tabs
markappoly docs/                 # open a folder in the sidebar
markappoly guide.md#install      # open a file at a heading
claude -p "draft a plan" | markappoly   # show piped output, live as it streams
markappoly - < draft.md          # read stdin explicitly
markappoly --help
```

Paths are relative to the directory you run the command from. If Markappoly is already open, the files open as tabs in the existing window, and your prompt comes straight back.

## Piping output in

Pipe any command's output into `markappoly` and it opens as a document that updates as more output arrives, so you can watch an agent or a build write its output. The text is saved to a temporary file, and those files are cleared out after a week.

## Agent hooks

The same binary also serves the agent hooks described in [Working with agents](Working-with-Agents). You don't need the command line tool installed for those; Markappoly sets them up from Settings.
