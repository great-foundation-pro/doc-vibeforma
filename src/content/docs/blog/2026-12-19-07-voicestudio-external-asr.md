---
title: "VoiceStudio as an external ASR: drop 2.24 GB of duplicate Whisper weights"
description: "Reuse an already running VoiceStudio server for the Whisper slot while keeping local GigaAM intact, saving disk and VRAM with reliable hot-save switching in VibeForma 0.6.9."
date: 2026-12-19T15:00:00
authors: forma
excerpt: If VoiceStudio is already holding a Whisper model on your GPU, VibeForma does not need a second copy on disk. Point external_asr_url at 127.0.0.1:3900 and switch cleanly between GigaAM and remote Whisper.
cover:
  image: ../../../assets/blog/22-voicestudio-external-asr.jpg
  alt: Two local audio services sharing a single speech recognition model over loopback HTTP without duplicating model weights on disk.
tags:
  - VoiceStudio
  - Whisper
  - GigaAM
  - release
---

Modern local AI setups tend to collect duplicates. One app downloads a Whisper model, another downloads the same checkpoint into its own cache, and soon your SSD and GPU VRAM are paying rent twice for the exact same weights.

Starting in version 0.6.0 — and hardened across 0.6.6 and 0.6.9 — VibeForma lets you point its Whisper engine slot at an external OpenAI-compatible ASR server such as VoiceStudio (`http://127.0.0.1:3900`). It talks strictly over HTTP and never embeds or bundles AGPL VoiceStudio code or weights.

## What you save

A typical local Whisper installation takes around 2.24 GB of disk space for the model weights alone, plus GPU memory whenever it loads. If you already run VoiceStudio for transcription or voice workflows, setting `external_asr_url` tells VibeForma to reuse that server for the Whisper slot instead of downloading and loading a second local copy.

During fresh installs, the installer supports `--external-asr-url` so it skips downloading local Whisper weights and writes the setting straight into `config.json`. During upgrades, 0.6.9 preserves GigaAM-only and External-ASR configurations instead of unexpectedly pulling Whisper back down.

## How the client talks to VoiceStudio

The client in `app/external_asr.py` uses two straightforward paths:

- **Discovery and health probe.** It calls `GET /engines` (VoiceStudio's endpoint) to display the active remote engine and model. For generic OpenAI-compatible ASR servers, it falls back to `GET /health` and `GET /v1/models`.
- **Transcription upload.** It sends `POST /v1/audio/transcriptions` as `multipart/form-data` with `model=whisper-1` by default, so VoiceStudio routes the audio to whichever engine is currently active rather than returning `400 model_not_active`.

API tokens are masked in the UI and never appear in `repr()`, logs, or error messages.

## Switching cleanly between GigaAM and VoiceStudio

External ASR replaces only the Whisper slot — your local GigaAM engine stays untouched on CPU if you use it for Russian and English dictation.

In **Settings → Connection**, you get a dedicated **External ASR (VoiceStudio)** section with a one-click preset button, masked Bearer token input, live background probe, and a health-gated confirmation dialog to remove duplicate local Whisper weights without touching GigaAM.

Once `external_asr_url` is set, **Model & language** keeps the Whisper engine slot enabled even when the local `model` string is empty. It labels the slot `Whisper — VoiceStudio (<host>)`, shows a status banner with a shortcut back to Connection, and shares the `"external"` slot key with `ensure_dictation_engine()`.

## Startup and hot-save reliability in 0.6.9

Real-world switching between local GigaAM and external Whisper exposed a few subtle lifecycle bugs that 0.6.9 closed:

- **Startup routing.** `external_asr_url` is now honored directly at startup via `engine_catalog.create()`, so VibeForma does not try to load a missing local Whisper folder before switching.
- **Hot-save invalidation.** Changing the external URL or token invalidates the cached Whisper slot immediately instead of leaving stale connection state behind.
- **Empty `model=""` handling.** An empty local `model` field is handled cleanly when external ASR is active, and `doctor` no longer reports false Whisper warnings for GigaAM-only or External-ASR setups.
- **Aligned timeouts and locking.** `external_asr.py` now aligns timeout handling, finite-number checks, and internal locking across concurrent calls.

## Honest limits

VoiceStudio must be running and reachable at the configured URL when you select the Whisper slot. Dictation calls default to a `20.0 s` timeout (`60.0 s` for general calls, `6.0 s` for probes). If you point `external_asr_url` at a remote address instead of loopback `127.0.0.1`, your audio goes to that address — that choice is explicit and visible in Settings.

## Try it

Install or update VibeForma on Windows 10/11:

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Open **Settings → Connection**, click the VoiceStudio preset, and test the connection. For details on supported local engines and disk footprints, see [Models](/models/) and [Local API](/local-api/).
