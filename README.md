<p align="center"><img src="shots/icon.png" width="96" height="96" alt=""></p>

<h1 align="center">Switchboard</h1>

<p align="center">Every Claude Code session on one screen.<br>
A Mac app for watching and steering the sessions you already run.</p>

<p align="center">
<a href="https://github.com/dotdotdashh/switchboard-releases/releases/latest"><b>Download for Mac</b></a>
 · <a href="https://sevenex.dev/switchboard/">sevenex.dev/switchboard</a>
</p>

![The activity log of one session beside the list of sessions](shots/1-activity.jpg)

## Why

Claude Code is good at working. It is less good at telling you what ten sessions are
doing at once. Switchboard is built on four ideas:

- **Nothing is allowed because the app was down, slow or confused.** If Switchboard cannot
  answer, Claude Code's own prompt stays in place.
- **It stays on your Mac.** No account, no telemetry. Everything is kept in one database
  on your disk, and the app listens to this computer only.
- **It is light.** One Rust process and the system's web view. No Electron.
- **It adds to Claude Code, it does not replace it.** Sessions are the real `claude`
  command. Quit Switchboard and they carry on.

## What it can do

| | |
| --- | --- |
| **Overview** | Every session that is working, waiting on you or finished, with plan usage above. |
| **Activity** | One session's prompts, tool calls, output and diffs as they happen, grouped by turn. |
| **Map** | A session and its subagents as a tree: who started whom, and what each is doing. |
| **Chat** | Talk to a session in the app. Requests for permission show as cards in the conversation. |
| **Approval rules** | Always allow or always block, by tool and by project. Each decision is logged. |
| **Crews** | Draw a team as an organisation chart, give each seat a role and settings, start one seat or all of them. |
| **Shell, files, git** | A terminal for each session, the files it changed, commit and push, and its pull requests. |
| **Plan usage** | Five-hour and seven-day meters with pace, and what the same work would have cost on the API. |
| **Tools for agents** | Sessions can ask Switchboard what their neighbours are editing before they touch a file. |
| **Around the edges** | A menu bar icon that counts what is waiting, a hotkey to bring the window up, notifications, a command palette (Cmd-K). |

![Overview of the sessions working now](shots/2-overview.jpg)

![A session and its subagents as a tree](shots/3-map.jpg)

![A crew drawn as an organisation chart](shots/4-crew.jpg)

The screenshots show invented data.

## How it works

```
Claude Code ── hooks ──▶ sb-hook ──▶ Switchboard core ──▶ window
     │                                   ▲   (127.0.0.1, token)
     └── transcripts on disk ── scanner ─┘
```

- **Hooks.** Claude Code calls a small program, `sb-hook`, at each step. It passes the
  event to the app and returns at once. If the app is not running, it does nothing.
- **Transcripts.** A scanner reads Claude Code's own transcript files, so whatever
  happened while the app was closed is filled in when it opens.
- **Status line.** Your status line is wrapped, not replaced, to read plan usage.
- **Core.** A local server and a SQLite database. It accepts connections from this
  computer only, and only with a token kept in your config folder.
- **Agent tools.** An MCP server with eight tools. Their descriptions are loaded only
  when a session asks, so a session that never calls one pays nothing for them.

### What leaves your Mac

- **Plan usage.** The app asks Anthropic for your usage with the Claude Code login
  already on your Mac, every 15 minutes.
- **Updates.** The app checks this repository for a newer version. Downloads are
  checked against a signature before they are installed.
- **Git.** `git push` and opening a pull request, only when you press the button.

Nothing else. No analytics, no crash reports, no account.

## Install

Needs a Mac with Apple silicon, and [Claude Code](https://claude.com/claude-code) and
`git` installed. `tmux` and `gh` are optional (crews and pull requests use them).

1. Download `Switchboard_<version>_darwin-aarch64.app.tar.gz` from the
   [latest release](https://github.com/dotdotdashh/switchboard-releases/releases/latest)
   and open it. Move `Switchboard.app` to Applications.
2. Open it. The app is not yet notarised by Apple, so macOS will refuse the first time:
   go to System Settings → Privacy & Security and choose **Open Anyway**.
3. In Settings, press **Install hooks**.

**What Install hooks changes.** It adds entries to `~/.claude/settings.json` that call
`sb-hook`, wraps your status line, and registers the agent tools with
`claude mcp add-json`. A backup of the settings file is written first.
**Uninstall hooks** removes only Switchboard's entries and puts your status line back
as it was.

The app updates itself from this repository.

## Status

Early. Version 0.1. macOS on Apple silicon only for now. The source is not public yet;
this repository holds the releases.

---

Made by [SevenEx, LLC](https://sevenex.dev). Not affiliated with or endorsed by Anthropic.
Claude is a trademark of Anthropic, PBC.
