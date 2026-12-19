---
title: "Meetings search, standalone CLI, and 5 read-only MCP tools"
description: "Query local VibeForma meeting transcripts and notes from the terminal or AI agents — with RU/EN stemming (including 3-letter roots), zero service startup, and 5 offline-safe MCP tools."
date: 2026-12-19T12:00:00
authors: forma
excerpt: A folder of meeting transcripts only helps if you can find the one sentence from two weeks ago. VibeForma v0.6.7–0.6.9 adds bilingual search, a standalone CLI, and five read-only MCP tools.
cover:
  image: ../../../assets/blog/19-search-cli-mcp.jpg
  alt: A dark minimalist terminal and node graph connecting a local archive of meeting transcripts to an AI agent through five read-only MCP tool ports.
tags:
  - Meetings
  - CLI
  - MCP
  - search
---

Recording meetings locally is only half the job. Six weeks later, you remember someone mentioning a deployment deadline or an API contract — and you want your terminal or your coding agent to pull the exact snippet without launching a heavy desktop app or uploading transcripts to a vector database.

VibeForma v0.6.7 introduced three pieces built directly on the local meetings folder, and **v0.6.9** hardened their search stemming, sorting, and corrupt-file resilience:

1. Full-text bilingual search (`app/meeting_search.py`).
2. A standalone read-only CLI (`app/meetings_cli.py`).
3. Five offline-safe read-only **MCP tools** (`app/vibeforma/mcp_server.py`).

None of the three require the VibeForma background service to be running. They read straight from disk (default: `Documents\VibeForma\Meetings`, overridable with `--dir`).

## Bilingual search with real ranking

`app/meeting_search.py` searches both transcripts and saved notes with no external database or embedding model. It supports:

- **Quoted exact phrases** (`"release freeze"`), matched literally and case-insensitively.
- **Simple Russian and English suffix/prefix stemming**, including **3-letter roots** (`MIN_STEM_LEN = 3`) fixed in v0.6.9 so short high-signal words like `дом`, `код`, or `run` match their inflections instead of being skipped.
- **Fuzzy matching** via `difflib.SequenceMatcher` for tokens of 5+ characters (threshold `0.78`), catching minor ASR typos.
- **Date bounds** via `--since` / `--from` and `--to` (`YYYY-MM-DD`).

Results follow a strict ranking order: **exact phrase > exact token > stem > prefix > fuzzy**. Adjacent query terms get an extra bonus so real conversational hits float to the top.

## The standalone CLI (`meetings_cli`)

`meetings_cli` gives scripts, shells, and power users five read-only subcommands:

- `list` — list stored meetings (with `--since` / `--from` / `--to` and `--limit`).
- `show <meeting_id>` — print transcript and saved notes.
- `chapters <meeting_id>` — show heuristic or OpenCode chapters.
- `search "<query>"` — full-text search across transcripts and notes.
- `export <meeting_id> --format md|srt|vtt` — write clean Markdown, SRT, or VTT to stdout.

Every subcommand supports `--json` for structured piping and `--dir <path>` to inspect backups or another archive. Exit codes stay predictable for automation:

- `0` — success
- `2` — usage or argument error
- `3` — meeting not found

## Five read-only MCP tools for AI agents

Alongside the three transcription tools (`vibeforma_capabilities`, `vibeforma_transcribe_file`, `vibeforma_job_status`), VibeForma's MCP server now exposes **five offline-safe read-only Meetings tools** (eight tools total):

- `vibeforma_meetings_list` — browse stored meetings with optional date filters.
- `vibeforma_meeting_search` — run the exact same ranked RU/EN search across transcripts and notes.
- `vibeforma_meeting_transcript` — read a meeting transcript with cursor pagination and speaker filtering (`"you"` / `"them"`).
- `vibeforma_meeting_notes` — fetch saved notes and summary.
- `vibeforma_meeting_chapters` — fetch timestamped chapter markers.

Because these five tools are strictly read-only and bypass the HTTP listener, your coding agent (Claude Desktop, Cursor, OpenCode, DeepSeek Harness, or any MCP client) can look up last Tuesday's architecture call even when VibeForma's dictation service is closed.

```json
{
  "mcpServers": {
    "vibeforma": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\VibeForma\\mcp.cmd"
    }
  }
}
```

## Honest limits

This is deterministic lexical search, not semantic vector search: it will not match pure synonyms that share no root or letters. On the upside, it runs instantaneously on disk, never hallucinates a missing quote, requires zero index rebuilds, and works completely offline in both English and Russian.

Install VibeForma on Windows 10/11 (Python 3.10–3.14 in `PATH`):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Explore the command-line flags in [CLI](/cli/) and agent integration details in [AI agents and integrations](/agents/).
