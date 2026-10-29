# Working with agents

Markappoly can open the Markdown files your coding agent writes as it writes them. It supports Claude Code, Codex and Cursor.

## Turning it on

Open Settings (⌘,) and find the Agents section. Each agent has a switch; agents that aren't installed on your computer are greyed out. Switch one on and Markappoly adds a hook to that agent's user config:

| Agent | Config file |
| ----- | ----------- |
| Claude Code | `~/.claude/settings.json` (a `PostToolUse` hook for Write and Edit) |
| Codex | `~/.codex/hooks.json` |
| Cursor | `~/.cursor/hooks.json` (an `afterFileEdit` hook) |

Codex asks you to approve each new hook once. After switching Codex on, run `/hooks` in Codex and approve the Markappoly entry.

## What happens

When the agent writes or edits a Markdown file, the file opens in Markappoly as a tab, or its existing tab is selected, and the changes are highlighted as described in [Reviewing changes](Reviewing-Changes). If Markappoly is already running, the file opens in the background, so your terminal or editor keeps focus while the agent carries on. If Markappoly isn't running, the hook starts it.

The hook ignores every other file type, including `.txt`, so logs and `requirements.txt` don't pop open. It always exits immediately and never fails or slows down the agent.

When you've read the result, use Copy feedback from the review bar to paste your comments back into the agent's chat.

## Your config files

Markappoly only adds or removes its own entry and keeps everything else in the file as it was. Before changing a file for the first time, it saves a copy next to it, such as `settings.json.markappoly.bak`. If a config file can't be read as valid JSON, Markappoly leaves it alone and shows the error under the switch.

Switching an agent off removes only Markappoly's entry. Switching it on again refreshes the entry, which also fixes a hook left pointing at an old copy of the app after you've moved it.

## On macOS

The hook points at the app's own executable. If you run Markappoly straight from the downloaded disk image or from your Downloads folder, macOS runs it from a temporary location, so Markappoly asks you to move it to Applications before switching an agent on.
