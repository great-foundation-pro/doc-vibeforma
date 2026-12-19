---
title: "Meetings without a bot: dual-stream WASAPI capture on Windows"
description: "Record Zoom, Teams, Meet, or local calls without inviting a cloud bot. Dual-stream You/Them WASAPI loopback capture, a 348x560 portrait HUD, dictation auto-pause, and crash-proof JSON."
date: 2026-12-19T11:00:00
authors: forma
excerpt: Nobody enjoys asking a call to admit a third-party recording bot. VibeForma captures your mic and system output locally as You and Them — no bot, no cloud upload, no broken dictation.
cover:
  image: ../../../assets/blog/18-meetings-without-bot.jpg
  alt: A sleek dark portrait floating panel showing dual You and Them audio meters beside a clean transcript timeline with zero cloud icons.
tags:
  - Meetings
  - WASAPI
  - HUD
  - privacy
---

Most meeting recorders ask you to invite a bot into the call. Every participant sees it sitting in the lobby, your audio leaves the machine for a third-party server, and half the time an internal policy blocks external bots altogether.

Starting with v0.6.5–0.6.6 and hardened in **v0.6.9**, VibeForma takes a quieter route: **local dual-stream Meetings capture** directly on Windows. It listens to your microphone (`You`) and your default playback device via **WASAPI loopback** (`Them`) on a single monotonic clock. No bot joins the call. It works identically whether the meeting is in Zoom, Microsoft Teams, Google Meet, Telegram, or a browser tab.

## A portrait HUD that stays out of the way

From the Dictation HUD, click the new vector icon to switch into the **Meetings HUD** (`app/meeting_hud.py`) — a borderless, rounded, topmost portrait panel (`348x560`) styled to match the rest of VibeForma:

- **Auto-sized dual audio meters** for `You` and `Them`, so you can confirm at a glance that both streams are alive before the call gets going.
- **Titled input field** to name the meeting while you record.
- **Live segment search with highlighting** so you can jump back to what someone said three minutes ago without leaving the call.
- **Saved meeting picker** and one-click `MD`, `SRT`, `Notes`, and `Folder` actions.

The eleventh Settings tab, **Meetings** (`app/meetings_ui.py`), holds the full setup card when disabled, live start/stop controls, transcript viewer, retention policy (`24h`, `7d`, `30d`, or `forever` using a soft `_trash/` folder), notes writer selector (`local`, `opencode`, or `off`), and opt-in raw WAV saving (`meetings_save_audio = False` by default).

## Dictation always wins the microphone

A subtle failure mode in voice apps is fighting over the microphone. If you are recording a meeting and suddenly hit `Ctrl+Alt+Space` to dictate a quick message in chat, who gets the mic?

In VibeForma, **dictation has priority**. When you switch back to the Dictation HUD or start a dictation take, `meeting_capture.py` cleanly calls `pause()` on the meeting stream and `resume()` afterward. Your dictation is never blocked by a forgotten meeting recording.

## Clean exports and local notes

When a meeting ends, VibeForma sorts dual-stream segments chronologically before exporting, computing duration, or generating notes. You get:

- **Markdown (`md`)**, **SubRip (`srt`)**, and **WebVTT (`vtt`)** exports with sanitized cue text.
- **Local heuristic chapters and summary** (`app/meeting_notes.py`) out of the box — zero network calls required.
- **Optional OpenCode V2 writer** if you already run OpenCode locally and want LLM-structured summaries.

## What v0.6.9 fixed for real-world hardware

Live audio capture on Windows exposes messy edge cases. The v0.6.9 hardening pass specifically addressed the ones people actually hit on calls:

- **Bluetooth HFP mono fallback:** headsets in Hands-Free Profile mode often expose a single mono channel rather than stereo. `meeting_capture.py` now handles the `(2, 1)` loopback fallback cleanly instead of dropping the `Them` stream, paired with an empty-frame spin guard so a silent or disconnected device does not burn CPU.
- **Cross-thread WASAPI COM teardown:** closing a WASAPI COM stream from a different thread can hang or crash the process. Stop handling now uses per-generation stop events and state locking so each capture thread exits its own COM context safely.
- **Crash-proof JSON/JSONL storage:** corrupt lines or partial writes no longer blow up the Meetings tab or CLI. Records are written atomically via UUID-named temp files, and `stop()` drains safely even when the queue is full.
- **Clean shutdown:** `Service.shutdown()` explicitly stops any active meeting capture before tearing down the HTTP server.

## Honest limits

Because capture uses your default playback device, *all* desktop audio playing through that output is captured as `Them` — mute notification chimes or music players if you want a spotless transcript. And because there is no cloud diarization server, remote participants share a single `Them` label rather than being split by individual voices. For one-on-one calls and local privacy, that trade-off is simple and predictable.

Note that **Meetings is opt-in**: enable it in **Settings → Meetings**. On Windows 10/11 (Python 3.10–3.14 in `PATH`), install VibeForma with:

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Next up: how to search across months of local meetings from your terminal or an AI agent in [Search, CLI, and Meetings MCP](/blog/2026-12-19-04-meetings-search-cli-mcp/), and more on the local API in [Local API](/local-api/).
