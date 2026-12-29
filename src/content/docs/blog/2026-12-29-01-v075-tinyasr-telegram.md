---
title: "VibeForma v0.7.5: New Year release with TinyASR (Telegram) — 31.9 MiB and text in 0.10 s"
description: "Meet VibeForma 0.7.5: the ultra-fast local TinyASR engine from Telegram built in pure Rust (31.9 MiB, 105x realtime on CPU, 0.10 s to punctuated text), plus a one-click OpenCode post-processing toggle in the system tray."
date: 2026-12-29
authors: forma
excerpt: A New Year gift in VibeForma 0.7.5 — Telegram's TinyASR engine (Apache-2.0, pure Rust, 31.9 MiB, 0.15 s cold load, 0.10 s to punctuated text) built in as the 3rd local engine alongside GigaAM and Whisper, plus a one-click OpenCode post-processing toggle right in the system tray.
tags:
  - release
  - TinyASR
  - Telegram
  - engines
  - speed
  - Windows
---

![VibeForma v0.7.5 — TinyASR (Telegram)](/og/2026-12-29-v075-tinyasr-cover.png)

Just in time for the New Year, **VibeForma 0.7.5** ships with our favorite kind of upgrade: smaller, faster, and completely local. **TinyASR** — the new ultra-fast, lightweight open-source speech recognition engine from **Telegram** (`dkaraush/tinyasr`, Apache-2.0, quantized INT4 Zipformer) — is now built right into VibeForma as the **3rd local engine** alongside **GigaAM** and **Whisper**.

No cloud round-trips, no heavy GPU required, and practically zero wait after you let go of your hotkey.

## Why TinyASR is so exciting

Traditional local ASR models weigh anywhere from half a gigabyte to over three gigabytes and drag along hefty Python ML dependencies. TinyASR takes a radically different approach — pure **Rust**, compiled into a tiny standalone `tinyasr.dll`:

- **1.13 MB** standalone `tinyasr.dll` with **zero Python dependencies** — no PyTorch, no CUDA required, works seamlessly on Python 3.10–3.14.
- **31.9 MiB** for the full `en-ru-uk` language pack (compared to **464 MB–3.1 GB** for GigaAM and Whisper).
- **~0.15 s** cold load time.
- **105× realtime on CPU** when decoding `test_ru.wav`.
- **0.10 s to ready punctuated text (RTF 0.04)** in real 45-second live RU+EN dictation after stopping recording.

| Metric | TinyASR (`en-ru-uk`) | GigaAM / Whisper |
| --- | --- | --- |
| Model pack size | **31.9 MiB** | 464 MB – 3.1 GB |
| Runtime | `tinyasr.dll` (**1.13 MB**, Rust) | PyTorch / CUDA / external backends |
| Cold load | **~0.15 s** | seconds |
| CPU speed | **105× realtime** (`test_ru.wav`) | significantly slower on CPU |
| Post-stop latency (45 s RU+EN) | **0.10 s** (RTF 0.04) | depends on model & GPU |

## First-class integration from day one

TinyASR isn't bolted on — it's wired into VibeForma across the entire app:

- **Built-in Silero VAD**, automatic **punctuation, and capitalization**, so text lands ready to paste into chat, docs, or prompts.
- **Word timestamps**, **streaming previews**, and **hotwords context biasing** for domain terms, names, and project vocabulary.
- **File and video transcription** with a tiny **~2–3 MiB RAM** footprint.
- **3rd clickable engine card in Settings** — switch between **GigaAM**, **Whisper**, and **TinyASR** in a single click.
- **Tray model switching**, so you can change engines without opening the Settings window.
- **Pinned `/tinyasr/v1` local HTTP API** for scripts, automations, and external tools.

Whether you work on a thin-and-light laptop without a discrete GPU or just want dictation to feel truly instantaneous, TinyASR in 0.7.5 hits a sweet spot that didn't exist before.

## Second feature: one-click OpenCode toggle in the system tray

We also added a **one-click OpenCode post-processing toggle right in the system tray** (`tray.opencode`), letting you switch between **instant raw dictation (~0.10 s)** and **LLM cleanup** without ever opening Settings.

Sending a quick message in chat? Flip OpenCode off and get punctuated text in 0.10 seconds. Dictating a longer note or email? Turn LLM cleanup back on with a single click from the tray icon.

## Quick follow-up in v0.7.6: automatic paragraphs & inline help

Before the champagne even had time to go flat, we shipped **v0.7.6** right on top of 0.7.5 with three small touches that make TinyASR feel effortlessly finished:

- **Automatic paragraph breaks via `tinypar.tpar` (~700 KB).** Whenever you dictate a long note or transcribe a longer file (`>300` characters), TinyASR now breaks that wall of text into clean, readable paragraphs automatically — no extra setup, since `tinypar.tpar` is fetched right alongside `silero_vad.onnx`.
- **Direct inline `?` help link for TinyASR in Settings.** Tap the little `?` beside TinyASR (`help_key="model_tinyasr"`) and jump straight to the [TinyASR guide](/models/#tinyasr) (or `/ru/models/#tinyasr` in Russian).
- **One-click OpenCode tray toggle (`tray.opencode`).** Instant raw speed (~0.10 s) when you want it, full LLM polish when you don't — still just one click away in the system tray.

## Happy New Year!

Here's to faster workflows, lighter footprints, and voice tools that keep everything privately on your own machine in the year ahead.

## Install or update

On Windows 10/11, install or update in one command:

```powershell
powershell -c "irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex"
```

Full release notes live in the [Changelog](/changelog/) and on [GitHub Releases](https://github.com/FormaMindPro/vibeforma/releases/tag/v0.7.6).
