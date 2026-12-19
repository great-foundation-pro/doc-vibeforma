---
title: "83× faster first number and 96× faster resampling — without rewriting in Rust"
description: "Concrete Python performance wins in VibeForma 0.6.2–0.6.9: background wetext prewarm (564 ms → 6.8 ms), cached FIR/polyphase resampling, Win32 ctypes caching, and torch.inference_mode()."
date: 2026-12-19T17:00:00
authors: forma
excerpt: Before rewriting an entire Python desktop app in Rust, measure where the milliseconds actually live. Four small, targeted fixes cut our first-number latency by 83× and audio resampling by 96×.
cover:
  image: ../../../assets/blog/24-python-speed-83x.jpg
  alt: A sleek dark performance chart visualizing steep latency drops from 564 ms to 6.8 ms and 1.73 ms to 0.018 ms.
tags:
  - performance
  - Python
  - audio
  - engineering
---

Whenever a Python desktop app feels sluggish, the internet offers one reflex answer: rewrite it in Rust.

Sometimes that really is the right answer. More often, the pause you feel comes from two or three functions doing expensive work on the hot path that can be fixed in an afternoon.

Between VibeForma 0.6.2 and 0.6.9, we measured the real bottlenecks in dictation and stayed in Python. Here is what moved the needle.

## 1. 83× faster first spoken number (`app/textclean.py`)

When optional text cleanup was enabled, the first dictation containing a spoken number triggered `wetext` normalizer initialization right on the user's critical path. You finished speaking, waited over half a second, and only then saw text appear.

In 0.6.8, VibeForma starts a single daemon thread to warm the configured `text_cleanup` normalizer once the service reaches `idle`. It is fail-open if `wetext` is not installed and skipped completely when `text_cleanup` is disabled. In 0.6.9, the warmup also runs inside `_NORMALIZER_LOCK` so it cannot race with a live dictation call.

Measured result: the first spoken number dropped from **`564.1 ms` to `6.8 ms`** (~83× faster).

## 2. 96× faster audio resampling (`app/audio.py`)

Audio callbacks run continuously, often every 32 ms. Previously, our resampler built a dense `float64` `np.sinc()` matrix on every single call.

In 0.6.2, we replaced that with a cached `float32` FIR kernel for exact integer ratios (like `48 kHz → 16 kHz`) and a chunked polyphase table for general ratios (like `44.1 kHz → 16 kHz`).

Measured results:

- `48 → 16 kHz` per 32 ms frame: **`1.73 ms` → `0.018 ms`** (~96× faster)
- `48 → 16 kHz` per 30 s batch: **`2.93 s` → `56 ms`**
- `44.1 → 16 kHz` per 30 s batch: **`2.34 s` → `203 ms`**

That keeps CPU usage flat during both live dictation and system-audio recording without compiling a single line of C or Rust.

## 3. Cached Win32 `ctypes` bindings (`app/insert.py`)

Every paste and active-window check queried `user32` and `kernel32` through `ctypes`. In 0.6.8 and 0.6.9, we cached the module-level `_USER32` / `kernel32` function signatures once instead of redefining them repeatedly, and switched paste to layout-independent `VK_V` for `ctrl_v`.

## 4. `torch.inference_mode()` in GigaAM batch decoding (`app/asr_gigaam.py`)

PyTorch tracks autograd metadata unless you tell it not to. In 0.6.9, GigaAM batch decoding runs inside `torch.inference_mode()` and filters out `< 320`-sample tails before feature extraction — avoiding both unnecessary tensor overhead and short-window errors on long takes.

## Why we still keep Rust in our pocket

Python is not free everywhere. If we ever need lower-level, zero-GIL handling for Win32 global hotkeys or raw OS event hooks, a small targeted Rust helper makes sense. Rewriting the whole UI, installer, updater, and ML orchestration layer in Rust would trade a week of profiling for months of bugs — without making Whisper or GigaAM inference any faster, since the heavy math already runs in C++ (CTranslate2) and PyTorch.

Measure first. Cache what repeats. Warm what blocks the first take.

## Try it

Install or update VibeForma on Windows 10/11:

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

See the full release timeline in the [Changelog](/changelog/) or read how VibeForma uses both speech engines in [Models](/models/).
