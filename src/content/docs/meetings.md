---
title: Meetings
description: Local dual-stream call recording without bots — portrait Meeting HUD, three notes writer modes, retention, exports, bilingual search, unified CLI, and five read-only MCP tools.
---

Meetings is VibeForma's opt-in, bot-free local call recorder for Windows. It captures your microphone (**You**) and your default playback device via **WASAPI loopback** (**Them**) on a single monotonic clock. Nothing joins the call, and no audio or transcript leaves this computer unless you explicitly opt into the `opencode` notes writer.

It works the same way for Zoom, Microsoft Teams, Google Meet, Telegram, or any browser tab. Enable it in **Settings → Meetings** (`meetings_enabled`, off by default).

![Portrait Meetings HUD showing dual You and Them level meters, meeting title input, Pause and Stop buttons, live transcript search, saved meeting picker, and quick export actions.](../../assets/docs/app/meeting-hud-en.png)

*Portrait Meetings HUD (`348×560`): switch directly from the dictation bar to record calls without a bot.*

## How dual-stream capture works

- **You** — your microphone stream.
- **Them** — your default Windows playback device via WASAPI loopback (mono Bluetooth HFP fallback is supported automatically).
- **100% local** — transcription runs on your local active engine and segments are stored chronologically on disk in `Documents\VibeForma\Meetings` by default (override with `meetings_dir`).
- **Atomic storage** — meeting JSON/JSONL records are written atomically to avoid corrupting saved transcripts on crash or sudden shutdown.

## Portrait Meeting HUD

Click the Meetings toggle icon in the Dictation HUD to switch into the borderless, rounded, topmost portrait **Meetings HUD** (`348×560`):

- **Dictation always wins the microphone** — switching back to Dictation (or starting a dictation take) automatically pauses the active meeting capture so your hotkey dictation is never blocked.
- **Dual live meters** — separate **You** (blue) and **Them** (green) level bars confirm both streams are active before the call starts.
- **Title and playback controls** — name the meeting live, and control it with **Pause** and **Stop**.
- **Slim-scrolled transcript & live search** — browse timestamped segments with a slim scrollbar and highlight matches inside the call without leaving the window.
- **Saved meeting picker & quick export** — reopen past meetings and jump straight to **MD**, **SRT**, **Notes**, or **Folder**.

## Notes and chapters writer (`meetings_writer`)

Three modes control how meeting summaries and timestamped chapters are generated (`meetings_writer` in `config.json` and **Settings → Meetings**):

| Mode | Behavior | Network |
|---|---|---|
| `local` *(default)* | Builds heuristic chapters and a summary locally (`app/meeting_notes.py`). | Offline |
| `opencode` | Sends the transcript to your configured local **OpenCode V2** service for LLM-structured notes and chapters. | Configured OpenCode service |
| `off` | Skips automatic notes and chapter generation; keeps the raw transcript only. | Offline |

The legacy `meetings_llm_enabled` flag is kept only as a compatibility mirror of `meetings_writer == "opencode"`.

## Retention and raw audio

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Enable Meetings | `meetings_enabled` | `false` | `true` / `false` | Enables the Meetings tab and HUD toggle. |
| Meetings folder | `meetings_dir` | empty | folder path | Local archive directory; empty uses `Documents\VibeForma\Meetings`. |
| Retention policy | `meetings_retention` | `7d` | `24h`, `7d`, `30d`, `forever` | Expired meetings move to `_trash/` inside the meetings folder rather than disappearing abruptly. |
| Keep raw audio | `meetings_save_audio` | `false` | `true` / `false` | Opt-in saving of raw `you.wav` and `them.wav` tracks alongside transcripts. |

## Exports

Before exporting, calculating duration, or building notes, dual-stream segments are sorted chronologically and cue text is sanitized. Three export formats are supported:

- **Markdown (`.md`)** — readable transcript with speakers and timestamps (available from the HUD **MD** button and CLI).
- **SubRip (`.srt`)** — standard timed subtitles (available from the HUD **SRT** button and CLI).
- **WebVTT (`.vtt`)** — web subtitle format (available via CLI `export --format vtt`).

## Bilingual search

Full-text search (`app/meeting_search.py`) runs directly across saved transcripts and notes with no external database or embeddings:

- **Exact phrases** in quotes (`"release freeze"`), case-insensitive.
- **Russian and English stemming**, including 3-letter roots (`MIN_STEM_LEN = 3`).
- **Fuzzy matching** for words of 5+ characters to tolerate minor ASR typos.
- **Strict ranking order:** exact phrase > exact token > stem > prefix > fuzzy (with an adjacency bonus for neighboring query terms).
- **Date bounds** via `--since` / `--from` and `--to` (`YYYY-MM-DD`).

## Unified CLI

Use `vibeforma.cmd meetings` from PowerShell or scripts to inspect saved meetings or control a live session:

```powershell
# Read-only archive commands
vibeforma.cmd meetings list
vibeforma.cmd meetings show <id>
vibeforma.cmd meetings chapters <id>
vibeforma.cmd meetings search "<query>"
vibeforma.cmd meetings export <id> --format md|srt|vtt

# Live recording control
vibeforma.cmd meetings start
vibeforma.cmd meetings pause
vibeforma.cmd meetings resume
vibeforma.cmd meetings stop
vibeforma.cmd meetings status
```

| Group | Subcommands |
|---|---|
| Archive (read-only) | `list`, `show`, `chapters`, `search`, `export` |
| Live control | `start`, `pause`, `resume`, `stop`, `status` |

The standalone offline module `app/meetings_cli.py` also exposes the five read-only commands (`list`, `show`, `chapters`, `search`, `export`) directly from disk without starting the desktop service. It accepts `--json`, `--since` / `--from` / `--to`, `--limit` (on `list`), and `--dir <path>`, and exits with `0` (success), `2` (usage error), or `3` (meeting not found).

## Five read-only MCP tools

VibeForma's bundled MCP server (`app/vibeforma/mcp_server.py`) exposes five offline-safe, read-only Meetings tools. They read directly from disk and bypass the HTTP listener, so AI agents can query past meetings even when the dictation service is closed:

| Tool | What it does |
|---|---|
| `vibeforma_meetings_list` | Lists saved meetings with optional date filters |
| `vibeforma_meeting_search` | Runs the ranked bilingual RU/EN search across transcripts and notes |
| `vibeforma_meeting_transcript` | Reads a meeting transcript with cursor pagination and speaker filter (`you`, `them`, `all`) |
| `vibeforma_meeting_notes` | Returns saved notes and summary for a meeting |
| `vibeforma_meeting_chapters` | Returns timestamped chapter markers for a meeting |

See [Local API](/local-api/) and [AI agents and integrations](/agents/) for MCP client setup.

## Honest limits

- **All playback audio is `Them`** — system notifications, music, or videos playing through the default output device are captured alongside the call.
- **No cloud diarization** — remote speakers share the single `Them` label rather than being split by individual voice.
- **Lexical search only** — search matches phrases, tokens, stems, prefixes, and minor typos, not unrelated semantic synonyms.

## Where to go next

- [Panel, tray and autostart](/interface/) — switching between Dictation and Meetings HUD.
- [Settings reference](/settings-reference/#meetings) — all `meetings_*` keys in `config.json`.
- [Command line](/cli/) — full CLI contract and exit codes.
- [Local API](/local-api/) — loopback HTTP API and MCP tools.
- [Privacy](/privacy/) — what stays on this computer.
