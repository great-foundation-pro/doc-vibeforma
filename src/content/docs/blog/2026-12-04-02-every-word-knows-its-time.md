---
title: Every word knows its time
description: Release 0.5.20 gives GigaAM word-level timestamps, subtitles cut by sentences, streaming from memory, VAD in files, and a silence-and-repeat filter.
date: 2026-12-04T12:00:00
authors: forma
excerpt: A transcript without timing is a paragraph that has forgotten where it came from. 0.5.20 gives GigaAM words of its own — absolute times across the take and the file, and subtitles cut by sentences instead of windows.
cover:
  image: ../../../assets/blog/13-every-word-knows-its-time-en.jpg
  alt: A dark cosmic background with a glowing green neural tree of light — word-level timestamps and sentence-cut subtitles in local dictation.
tags:
  - GigaAM
  - timestamps
  - subtitles
  - release
---

A transcript without timing is a paragraph that has forgotten where it came from.

For a letter that is fine. For a film subtitle, an interview, a lecture, a meeting record it is not. The reader needs to know when a sentence was said. A subtitle needs to appear at the right second and leave before the next one.

GigaAM could not do that. It arrived in 0.5.13 knowing only windows: thirty seconds in, one text out, a timestamp at the edges and nothing inside. The queue cut the file at those edges and called each window a cue, one subtitle line. It was honest, and it was coarse.

Release 0.5.20, on 2 December, gave GigaAM a finer memory.

## The need

A person subtitling a video needed cues that follow the voice. Not one every thirty seconds, but one at the end of a sentence. That is the unit a person reads, and the unit a person speaks.

A person reading a long transcript needed times they could trust. A word at minute nine should say minute nine, wherever it sits in a window.

A person dictating live needed previews without a temporary WAV — a small audio file, written next to the work, for every window. And a person recording in a noisy room needed the silence trimmed and a repeated phrase folded into one, not three.

## The cause

GigaAM was built in windows, and the app believed in the window.

The model answered one thirty-second window at a time. Its timestamps lived at the window's edges. Everything else was assumed: that a sentence would not cross a boundary, that a word's time could be recovered later, that relative time was enough. It was not.

## What we did

**Gave GigaAM words with absolute times.** `word_timestamps=True` now runs in dictation and in file mode. A word's time is its own plus the start of its 30-second window, so times are absolute across the whole take and the whole file, not relative to a window that begins somewhere in the middle. SRT and VTT cues are cut by sentences built from GigaAM words, not by window edges.

**Streamed from memory, without temporary WAVs.** Live previews go through `GigaAMStreaming`, over deltas of a sliding 10-second snapshot. A gap, a language or model change, the final pass and `unload()` reset it. If streaming fails, one warning is written and the previous windowed decode stays as the fallback. Audio now lives as a tensor — an array held in memory — in a thread-local slot, so no `.wav` is written per window.

**Added VAD and batches to GigaAM file jobs.** VAD, a voice detector that finds where speech is and where silence is, supplies the speech intervals: from the vendored VAD when `vad.ckpt` is present, from Silero otherwise, with padding and a minimum length. Windows go to the model in batches of up to eight, and `clip_timestamps` is honoured. A job no longer lists `word_timestamps` or `clip_timestamps` as unavailable. `prompt` stays unavailable.

**Cut silence and repeats in dictation.** VAD trims silence before decode, and an empty slice never calls the model. A repeat filter collapses one n-gram — a short run of 1 to 8 words — repeated at least three times into one occurrence. It drops a window exactly equal to the previous one and writes the fact to the debug log. System audio inherits both layers.

## What it means

A cue is now a sentence, not a window. The subtitle no longer appears because thirty seconds elapsed. It appears because a sentence ended. That is the unit a person reads, and the unit a person speaks. For a long interview the difference is not cosmetic: it is the difference between subtitles that follow the voice and subtitles that follow the clock.

The absolute times matter for the same reason. A window boundary used to be a small cliff: everything before it had one origin, everything after it another. Now a word at minute nine carries minute nine, whether it sits at the start, the middle or the end of its window.

The prompt remains Whisper's. GigaAM still does not take an initial prompt, and a job that asks for one hears `prompt_unavailable` and runs without it. That is a border named, not a gap hidden.

The batch of eight windows and the 10-second snapshot are the shape of the work, not a speed promise. GigaAM did not become faster than Whisper. It stopped being blind between windows.

## Try it

One-command install (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

The file side is on [file transcription](/file-transcription/), the four outputs on [transcript formats](/formats/), and the job contract on [the local API](/local-api/). The whole release ledger is on the [changelog](/changelog/).

Next — ["The quiet releases that hold the house"](/blog/2026-12-04-03-quiet-releases/).
