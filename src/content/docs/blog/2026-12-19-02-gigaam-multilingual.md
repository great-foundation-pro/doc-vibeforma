---
title: "GigaAM v4 and Multilingual-v2: local CPU speech across 21 languages"
description: "How VibeForma ships GigaAM v4 (Russian/English) and Multilingual-v2 (21 languages) on CPU with zero cloud accounts, in-memory streaming previews, and v0.6.9 batch hardening."
date: 2026-12-19T10:00:00
authors: forma
excerpt: Not every Windows laptop has an NVIDIA GPU. GigaAM brings Russian-first speech recognition and 21-language coverage straight to the CPU — no cloud account, no extra Python setup.
cover:
  image: ../../../assets/blog/17-gigaam-multilingual.jpg
  alt: A warm dark studio render of glowing acoustic waveforms converging onto a clean CPU silicon tile representing local GigaAM v4 and Multilingual-v2 inference.
tags:
  - GigaAM
  - models
  - CPU
  - Russian
---

Whisper is an extraordinary general-purpose speech model, and it remains VibeForma's default engine. Still, two real-world constraints push people toward a second engine:

1. **No discrete GPU.** On a thin Windows ultrabook or office desktop running CPU-only `int8`, large Whisper checkpoints can feel noticeably heavier than you want for everyday dictation.
2. **Russian as a primary language.** Many multilingual models handle Russian well enough for casual notes, yet stumble on fast technical speech, inflections, or mixed Russian-English terms.

That is why VibeForma ships **[GigaAM](https://github.com/salute-developers/GigaAM)** as a first-class second engine — ready on the CPU, with zero cloud accounts and no manual PyTorch hunting.

## Three checkpoints, one disk rule

VibeForma offers two generations of GigaAM checkpoints inside **Settings → Model & language** and the tray's **Engine** submenu:

| Checkpoint | Size | Languages | Best for |
| --- | --- | --- | --- |
| `v4_rnnt` | 464 MB | Russian, English | Higher accuracy for daily dictation and files |
| `v4_ctc` | 464 MB | Russian, English | Fastest CPU decoding when latency matters most |
| `multilingual_v2_rnnt` | 1.57 GB | 21 languages | Teams and notes spanning Russian, English, and European/neighboring languages |

VibeForma enforces a simple storage budget: **one model per engine on disk, two in total** (one Whisper model + one GigaAM model). Switching to another GigaAM checkpoint replaces the previous one after verifying the download; a failed download rolls back cleanly. If your setup only uses GigaAM (no Whisper weights downloaded), `v0.6.9` ensures the installer preserves that choice during upgrades and `--doctor` stops printing false Whisper warnings.

## Streaming previews without temporary WAV files

During live dictation, GigaAM streams intermediate previews directly from memory buffers rather than writing temporary `.wav` files to disk on every partial tick. At the same time, it preserves word-level timestamps through a take, which feeds the same sentence-level subtitle and draft logic used by Whisper.

For **file transcription**, `app/gigaam_files.py` detects speech intervals with Silero VAD and decodes them in batches of up to eight windows — supporting `clip_timestamps` ranges and word-level timestamps across TXT, JSON, SRT, and VTT outputs.

## What v0.6.9 hardened under the hood

The v0.6.9 deep-audit pass landed several quiet but important fixes for GigaAM users:

- **`torch.inference_mode()`** around batch decoding, avoiding unnecessary autograd graph overhead on CPU.
- **Tail filtering (`<320` samples):** ultra-short trailing slivers at the end of a VAD window are dropped before decoding instead of tripping feature extraction.
- **Pinned HTTP routing:** `POST /gigaam/v1/audio/transcriptions` now executes on the pinned GigaAM engine explicitly, even when Whisper is selected as the default dictation engine in Settings.
- **Accurate job metadata:** `job_payload` preserves GigaAM's `word_timestamps` state so API callers and the CLI receive consistent structured outputs.
- **Safer model reloads:** unified staging and `devnull_streams()` inside `reload_model()` prevent noisy or broken stdio handles during headless swaps.

## When to use GigaAM vs Whisper

Stick with **Whisper** (`large-v3-turbo` or `large-v3`) when you have a CUDA GPU, need one of ~99 languages outside GigaAM's 21-language set, or rely on Whisper-specific prompting across niche domains.

Switch to **GigaAM v4** (`v4_rnnt` / `v4_ctc`) when you work on CPU, dictate mostly in Russian and English, and want a compact 464 MB checkpoint that responds quickly without touching a cloud API.

Choose **Multilingual-v2** (`1.57 GB`) when you want GigaAM's CPU footprint across 21 languages. And remember: VibeForma's recognition language menu tracks the active checkpoint — if your pinned language falls outside GigaAM's supported set, it rolls back to Whisper and tells you why instead of guessing silently.

## Honest limits

GigaAM in VibeForma runs on the CPU in the shipped install; if you have a strong NVIDIA GPU, Whisper `float16` can still outpace CPU inference on very long batch jobs. And unlike Whisper's ~99 languages, GigaAM v4 covers Russian and English specifically (21 languages on Multilingual-v2).

Install VibeForma on Windows 10/11 (Python 3.10–3.14 in `PATH`) in one command:

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

See [Models](/models/) for the full model matrix and local CT2 folder rules, or [Local API](/local-api/) to call `/gigaam/v1` directly from scripts and agents.
