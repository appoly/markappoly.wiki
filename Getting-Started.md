# Getting started

## Install

Download the installer for your platform from the [latest release](https://github.com/appoly/markappoly/releases/latest).

On macOS, open the `.dmg` and drag Markappoly into your Applications folder. The build is signed and notarized by Apple, so it opens straight away with no security prompts.

On Windows, run the `.msi` and follow the installer.

On Linux, use the `.AppImage` (mark it executable, then run it) or install the `.deb` with your package manager.

## Open a file

There are several ways to get a document on screen:

- Press ⌘O (Ctrl+O on Windows and Linux) and pick a file.
- Drag a file from your file manager onto the window.
- Double-click a Markdown file in Finder or Explorer once Markappoly is its default app.
- Press ⌘⇧O to open a whole folder. Its Markdown files appear in the sidebar tree, so you can click between them.
- Run `markappoly notes.md` in a terminal once you've installed the [command line tool](Command-Line).

Markappoly reads Markdown (`.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`) and `.txt` files. It also opens CSV, TSV, JSON and JSONL files as [data files](Data-Files); in the Open dialog, pick the Data filter to see them. Links to source code open in a read-only code view.

When there's nothing open, the window offers Open File, Open Folder and New document buttons, along with your recent files.

## Pick up where you left off

When you relaunch, Markappoly restores your tabs, the open folder, and whether each document was in Preview, Edit or Split view. Each tab keeps its cursor, undo history and scroll position while you work.

The File menu's Open Recent submenu lists the files you've opened lately. Choose Clear Recently Opened at the bottom to empty it.

## Quick Look on macOS

Markappoly installs a Quick Look extension (macOS 13 or later). Select a `.md` file in Finder and press Space to see it formatted without opening the app.

## Stay up to date

Markappoly checks for a newer version each time it launches. When one is available it asks first, and only downloads and restarts if you say yes.
