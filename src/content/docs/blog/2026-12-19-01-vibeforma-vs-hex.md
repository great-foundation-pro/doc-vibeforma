---
title: "VibeForma vs Hex: two local-first voice tools, honestly compared"
description: "An honest comparison of VibeForma (Python, Windows-first, Whisper + GigaAM) and Hex by Anomaly (Rust, cross-platform), and how they share the OpenCode V2 ecosystem."
date: 2026-12-19T09:00:00
authors: forma
excerpt: Hex and VibeForma solve the same core problem — keeping your voice off the cloud — from different angles. Here is where each tool fits, where it does not, and how OpenCode V2 connects them.
cover:
  image: ../../../assets/blog/16-vibeforma-vs-hex.jpg
  alt: A minimalist architectural diagram contrasting two local-first voice pipelines — Rust cross-platform and Python Windows-first — meeting at a shared OpenCode V2 loopback bridge.
tags:
  - comparison
  - Hex
  - OpenCode
  - dictation
---

If you want local-first voice dictation without a cloud subscription, two open-source names come up quickly: **Hex** (`anomalyco/hex`), built by the Anomaly team behind OpenCode, and **VibeForma**.

They are not rivals fighting over a single feature checklist. They are built from different stacks, for different primary workflows, and both care about the same boundary: your microphone audio stays on your computer.

Here is an honest side-by-side look at how they differ, where each one is stronger, and how VibeForma deliberately speaks Hex's OpenCode V2 contract.

## Architecture and platform

**Hex** is written primarily in Rust and targets macOS (Apple Silicon), Windows, and Linux. Its core workflow is deliberately lean: hold or toggle a shortcut, speak, release, and let the local model (such as Parakeet or Whisper) transcribe and paste straight into the active window. If you move between a MacBook and a Linux workstation, or you want a single native Rust binary with minimal runtime overhead, Hex is built for that.

**VibeForma** is written in Python and is deliberately Windows-first (Windows 10/11 x64, with ARM64 supported). It runs a local service with its own `.venv`, system tray, floating HUD panels, an 11-tab Settings dialog, and a local loopback API. It is heavier on disk than a standalone Rust binary, and it does not run on macOS or Linux. In exchange, it leans into Windows desktop details: Win32 `CF_DIB` clipboard image pasting, Per-Monitor DPI v2 annotation overlays, WASAPI loopback dual-stream capture, named-pipe CLI control, and `Shift+Insert` / `Ctrl+VK_V` layout-independent insertion.

## Speech engines and languages

**Hex** focuses on fast local dictation through models like Parakeet and Whisper, plus optional cleanup and replacement steps before pasting.

**VibeForma** ships two first-class speech engines inside one install:

- **faster-whisper** (default, CUDA float16 or CPU int8): `large-v3`, `large-v3-turbo`, `medium`, and `small`, with pinned recognition across 26 menu codes and roughly 99 model languages.
- **GigaAM** (CPU, shipped with the install): `v4_rnnt` and `v4_ctc` (464 MB) for Russian and English, and `multilingual_v2_rnnt` (1.57 GB) for 21 languages.

If Russian is a daily working language rather than an occasional test, pinned recognition language plus GigaAM v4 gives VibeForma a practical edge — especially on machines without an NVIDIA GPU.

## Beyond dictation: files, meetings, and agents

Where Hex stays focused on crisp dictation and OpenCode workflows, VibeForma grew into a local voice workbench for Windows:

- **File and folder transcription:** PyAV decoding (no external `ffmpeg`), batch folder mirroring, and TXT/JSON/SRT/VTT exports with word timestamps.
- **Bot-free Meetings:** dual-stream `You` / `Them` capture over microphone and WASAPI loopback, a portrait floating HUD (`348x560`), heuristic chapters, and retention policies.
- **Standalone CLI and MCP:** `meetings_cli` and 8 read-only/job MCP tools so AI agents can query local meeting archives or transcribe files without cloud uploads.
- **Multi-monitor screenshot annotation:** capture a region, draw boxes or arrows, and paste the image plus dictated text via `CF_DIB`.
- **Three local HTTP API entries:** `/v1` (active engine), `/whisper/v1`, and `/gigaam/v1` — OpenAI-compatible on `127.0.0.1` with token protection.

## Where they meet: OpenCode V2

Instead of inventing a proprietary post-processing protocol, VibeForma v0.6.0–0.6.9 adopted **Hex-compatible OpenCode V2 integration** (`app/opencode_client.py`).

If OpenCode V2 is already running locally, VibeForma discovers it over loopback via `service.json` / `service-*.json` (using Basic auth and checking `pid`/`version` — it never spawns the CLI itself). When enabled, finished dictations can pass through `/api/experimental/generate/text` with fail-open safety: if OpenCode times out, errors, or is closed, your raw transcript is still pasted untouched.

Four workflow options come directly from that shared pattern:

- **Short dictations fast (`opencode_min_words = 5`):** skip LLM cleanup for quick phrases so short commands stay snappy (`0` always rewrites).
- **Voice rewrite trigger (`opencode_voice_rewrite = True`):** say a trailing trigger such as `rewrite this ...` (or the Russian equivalent) to bypass the word threshold on demand.
- **Per-app modes (`opencode_mode`):** switch between `"cleanup"` and `"agent_prompt"` globally or per application profile.
- **Local style guide (`opencode_style_file`):** attach a bounded 16 KB `.md` or `.txt` file describing tone and formatting preferences.

You can also point VibeForma's Whisper slot at an external OpenAI-compatible ASR server such as VoiceStudio via `external_asr_url` without downloading duplicate Whisper weights.

## Which one should you pick?

Choose **Hex** if you work across macOS, Linux, and Windows, prefer a lightweight Rust binary, and mainly want fast hold-to-talk dictation with OpenCode rewriting.

Choose **VibeForma** if you live on Windows, want Russian-first accuracy with GigaAM v4 alongside Whisper, need local file/batch transcription, bot-free meeting capture, annotated screenshot dictation, or a local HTTP/MCP hub for your agents.

Both tools are open source, local-first, and honest about what stays on your machine. If you want to try VibeForma on Windows 10/11 (Python 3.10–3.14 in `PATH`):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

For the wider landscape across ten voice tools, see [Comparison](/comparison/). To explore VibeForma's speech engines and API routes, continue to [Models](/models/) and [Local API](/local-api/).
