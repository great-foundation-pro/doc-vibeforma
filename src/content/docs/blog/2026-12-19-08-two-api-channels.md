---
title: "Two pinned local HTTP API channels: /whisper/v1 and /gigaam/v1"
description: "Run one local VibeForma listener with three OpenAI-compatible entries, location.json discovery, token rotation, and call_slot concurrency safety in v0.6.9."
date: 2026-12-19T16:00:00
authors: forma
excerpt: Sometimes you want your editor on GigaAM for fast Russian speech while a batch script uses Whisper for 99 languages. Two pinned API channels let external tools target each engine directly without flipping your global default.
cover:
  image: ../../../assets/blog/23-two-api-channels.jpg
  alt: A clean routing diagram showing one local HTTP server splitting traffic into /v1, /whisper/v1, and /gigaam/v1 channels.
tags:
  - local API
  - Whisper
  - GigaAM
  - automation
---

For a long time, VibeForma's local HTTP API had one door: `/v1`. Whatever engine was active in Settings handled every incoming request. That worked well for simple scripts, until you wanted one tool to use GigaAM while another used Whisper — without manually toggling the tray menu in between.

Since version 0.6.0, one local listener on `127.0.0.1` publishes three entries:

- **`/v1`** — follows the active engine in Settings (the default).
- **`/whisper/v1`** — pinned to the Whisper slot (local `faster-whisper`, or VoiceStudio when `external_asr_url` is set).
- **`/gigaam/v1`** — pinned to the local GigaAM engine.

Every entry exposes `/health`, an OpenAI-compatible `/audio/transcriptions` endpoint, and a `/jobs` queue.

## Why pinned channels help

Think about two everyday setups:

1. **Daily dictation + multilingual files.** You keep GigaAM active for snappy Russian/English dictation on CPU, while a script posts German or Japanese recordings to `/whisper/v1/audio/transcriptions`.
2. **Forms and AI agents.** A browser form or agent plugin can read `/v1` to follow your choice in Settings, while a dedicated pipeline pins `/gigaam/v1` so a user switching engines for one call does not change the pipeline's contract.

No extra process, no second port, and no cloud account required.

## Discovery with `location.json`

Tools should not have to guess a port. VibeForma writes its live address, port, and named-pipe path into `%LOCALAPPDATA%\VibeForma\location.json`.

Since 0.5.24, `publish_location()` arbitrates ownership before overwriting the canonical pointer: if another VibeForma instance is already alive (checked by PID and a 0.5 s `/health` probe), the second instance writes a `location.<pid>.json` sidecar instead of hijacking the first. On clean shutdown, `remove_location()` deletes only its own files.

## What 0.6.9 fixed for API reliability

A local API used by editors and agents has to behave cleanly under real concurrency and restarts. Version 0.6.9 closed several concrete gaps:

- **True pinned routing on `/gigaam/v1`.** Requests to `/gigaam/v1/audio/transcriptions` now transcribe on the pinned GigaAM engine instead of falling back to the active engine.
- **`call_slot` concurrency safety.** Synchronous `/v1/audio/transcriptions` requests now acquire `call_slot` and enter `STATE_PROCESSING`, so file transcription and dictation do not collide on the same audio engine.
- **Safer uploads.** `POST /transcribe` reads the request body before creating a temporary file via `mkstemp`, avoiding stray temp files on aborted requests.
- **Token rotation restarts the server.** Changing `http_token` in Settings now restarts the HTTP listener so the old bearer token stops working immediately.
- **Clean shutdown.** `Service.shutdown()` stops active Meetings capture and closes the HTTP server cleanly instead of leaving a port bound.
- **Accurate GigaAM metadata.** `job_payload` now preserves GigaAM's `word_timestamps` state accurately.

## Security defaults

The local HTTP API is **off by default**. When you enable it, it binds to `127.0.0.1` only and requires a bearer token. Copying the token in Settings excludes it from Windows Clipboard History so it does not linger in synced clipboard caches.

## Honest limits

Engine capabilities still apply on pinned channels. GigaAM's synchronous `/audio/transcriptions` accepts `json` and `text` responses and refuses `word_timestamps` and `clip_timestamps` (use the asynchronous `/jobs` queue when you need GigaAM word timestamps). GigaAM v4 checkpoints cover Russian and English; Multilingual-v2 covers 21 languages, not Whisper's ~99.

## Try it

Install or update VibeForma on Windows 10/11:

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Enable the local API under **Settings → Connection** and read the full contract on [Local API](/local-api/), [AI agents](/agents/), and [CLI](/cli/).
