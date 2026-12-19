---
title: What is VibeForma?
description: A local voice dictation app for Windows — how it works, what it includes, and what it deliberately does not do.
---

VibeForma is a local voice dictation app for Windows. Press a hotkey, speak, and the recognized text appears where the cursor is — in an editor, a browser, a chat window, or an IDE.

**From voice vibe to sharp form.**

![The VibeForma panel while recording: the level, the state and the streaming text.](../../assets/docs/app/hud-recording-en.png)

*The panel while VibeForma records a phrase.*
## The problem it solves

Speaking is faster than typing, but most dictation services send your voice to a cloud account. VibeForma recognizes speech on your machine. The network is needed once, to download the recognition model, and later for update checks. There are no accounts and no telemetry.

## How dictation works

1. Put the cursor where the text should go.
2. Press `Ctrl+Alt+Space` — the default hotkey. In hold-to-talk mode, hold it while you speak.
3. Speak. The panel streams the recognized text while VibeForma listens.
4. Stop: press the hotkey again, release it in hold mode, or simply pause. After 2 seconds of silence the phrase ends.
5. The finished text is inserted at the cursor.

Recognition uses two local engines, switched in the settings or in the tray. Whisper (faster-whisper) is the primary engine and the default — a local implementation of the Whisper model, about 99 languages — or you can connect an existing **VoiceStudio** OpenAI-compatible external ASR server to avoid duplicating 2+ GB of weights. GigaAM is the second engine: `v4_rnnt` and `v4_ctc` for Russian and English, and `multilingual_v2_rnnt` for 21 languages. It works on the CPU with no CUDA. The recognition language is fixed: what you choose is what the model recognizes, with no automatic guessing. Files, the local API and history re-recognition run on the active engine (or via the pinned `/whisper/v1` and `/gigaam/v1` HTTP API channels).

## What is included

- **Dictation** in toggle or hold-to-talk mode, with voice activity detection, continuous dictation cut on pauses (the 120-second phrase limit applies only when `continuous` is off) and `Esc` to cancel.
- **File transcription** of audio and video on the active engine, including folder batches, four output formats and a progress strip in the panel.
- **A monitoring panel** with the microphone level, VAD indicator, streaming text, a privacy mode and actions for the latest draft.
- **Nine settings sections**, applied to the running service without a restart.
- **Four Whisper models** — large-v3, large-v3-turbo (default), medium and small — switchable without restarting the app, with rollback if a download fails.
- **Three GigaAM checkpoints** — v4_rnnt (default), v4_ctc and multilingual_v2_rnnt — one per install, downloaded with a progress window and Cancel.
- **Two engines, one model each** — Whisper as the primary engine and the default, and GigaAM on the CPU for Russian and English or across 21 languages; both are chosen in the settings or in the tray.
- **A dictionary** for terms and replacements, and **snippets** for spoken triggers.
- **History** — off by default, the last 100 dictations when enabled — and **statistics** that store numbers, never text.
- **A panel, tray icon and autostart**, one running instance, and rotating logs.
- **Meetings without a bot (0.6.5–0.6.9)** — dual-stream WASAPI capture (`you` / `them`), portrait floating HUD (`348×560`), offline full-text search, retention policy, Markdown/SRT/VTT exports, a standalone read-only CLI (`meetings_cli.py`), and 5 read-only Meetings MCP tools.
- **Screenshot + draw dictation (0.6.2–0.6.9)** — two-step multi-monitor selector and drawing editor (pen, highlight box, arrow, numbered points, undo) pasting annotated images directly via Windows `CF_DIB` ahead of your text.
- **OpenCode Go & VoiceStudio (0.6.0–0.6.9)** — optional loopback OpenCode V2 (`opencode-go/muse-ember-1.1`) post-ASR cleanup and `agent_prompt` mode, per-app profiles, and external OpenAI-compatible VoiceStudio ASR (`external_asr_url`).
- **A command line and 8 MCP tools** (`--toggle`, `--cancel`, `--status`, `--transcribe`, `--transcribe-folder`, `--doctor`, `--selftest`, plus `meetings_cli.py`), an optional loopback HTTP API (`127.0.0.1`) with pinned `/whisper/v1` and `/gigaam/v1` channels, and a stdio MCP server exposing 8 tools (3 transcription/status + 5 read-only Meetings).
- **Verified updates** — in-app updates download the release `install.ps1`, verify its SHA-256 against `SHA256SUMS`, and enforce HTTPS-only redirects.
- **English and Russian** interface and documentation.

VibeForma is free and open source under the MIT license.

## What it does not do

VibeForma is a local dictation and file transcription tool, not a meeting or media platform:

- It runs on Windows only.
- It does not detect the language automatically; you choose it.
- It transcribes files one at a time, not several in parallel.
- It does not diarize overlapping speakers on one channel (meetings split `you` via microphone and `them` via WASAPI loopback), translate, or burn subtitles into video.
- It has no cloud, accounts, teams or billing.

The full list is on [Known issues and limitations](/known-issues/).

## Where to go next

- [Quickstart](/quickstart/) — install and dictate your first phrase.
- [VibeForma and alternatives](/comparison/) — how it compares with other dictation and transcription tools.
- [Dictation](/dictation/) — modes, insertion and the panel.
- [Privacy](/privacy/) — what stays on your machine and when the network is used.
- [VibeForma in FormaMind](/formamind/) — how the app works as the voice layer of a project tool.
