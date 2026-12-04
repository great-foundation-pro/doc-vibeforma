---
title: "GigaAM speech to text: word timing and sentence subtitles"
description: Release 0.5.20 gives GigaAM word-level timing and speech to text subtitles cut by sentences, streaming from memory, voice detection and a silence filter.
date: 2026-12-04T12:00:00
authors: forma
excerpt: "A subtitle needs to land on the right second. 0.5.20 gives GigaAM the time of every word and cuts speech to text subtitles by sentence, not by thirty-second window."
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

GigaAM's speech to text could not do that. It arrived in 0.5.13 knowing only windows: thirty seconds in, one text out, a time mark at the edges and nothing inside. The queue cut the file at those edges and called each window a subtitle line. It was honest, and it was coarse.

Release 0.5.20, on 2 December, gave GigaAM a finer memory.

## The need: subtitles that follow the voice

A person subtitling a video needed subtitle lines that follow the voice. Not one every thirty seconds, but one at the end of a sentence. That is the unit a person reads, and the unit a person speaks.

A person reading a long transcript needed times they could trust. A word at minute nine should say minute nine, wherever it sits in a window.

A person dictating live needed previews without a temporary sound file written for every window. And a person recording in a noisy room needed the silence trimmed and a repeated phrase folded into one, not three.

## The cause: the app believed in the window

GigaAM was built in windows, and the app believed in the window.

The model answered one thirty-second window at a time. Its time marks lived at the window's edges. Everything else was assumed: that a sentence would not cross a boundary, that a word's time could be recovered later, that relative time was enough. It was not.

## What we did: words with absolute times

**Gave GigaAM words with absolute times.** Word-by-word timing now runs in dictation and in file mode. A word's time is its own plus the start of its thirty-second window, so the times are absolute across the whole recording and the whole file, not counted from a window that begins somewhere in the middle. Subtitles are cut by sentences built from GigaAM's words, not by window edges.

**Streamed from memory, without temporary sound files.** Live previews come from a moving ten-second snapshot held in memory. A pause, a change of language or model, the final pass and unloading the model reset it. If streaming fails, the app writes one warning and keeps the previous window-by-window recognition as a fallback. The audio now lives in memory, so no separate sound file is written for every window.

**Added voice detection and batches to GigaAM file jobs.** A voice detector, called VAD, finds where speech is and where silence is. It supplies the speech intervals, with padding and a minimum length. Windows go to the model in batches of up to eight. A job no longer reports word times and the choice of a fragment as unavailable. The starting hint for the model stays unavailable.

**Cut silence and repeats in dictation.** The voice detector trims silence before recognition, and an empty piece never reaches the model. A repeat filter folds one short phrase, one to eight words long, repeated at least three times, into one. It drops a window that is exactly equal to the previous one and writes that fact to the log. System audio gets both layers.

## What it means: a sentence, not a window

A subtitle line is now a sentence, not a window. The subtitle does not appear because thirty seconds elapsed. It appears because a sentence ended. That is the unit a person reads, and the unit a person speaks. For a long interview the difference is not cosmetic: it is the difference between subtitles that follow the voice and subtitles that follow the clock.

The absolute times matter for the same reason. A window boundary used to be a small cliff: everything before it had one origin, everything after it another. Now a word at minute nine carries minute nine, whether it sits at the start, the middle or the end of its window.

The starting hint stays Whisper's. GigaAM still does not take one, and a job that asks for one is told it is unavailable and runs without it. That is a border named, not a gap hidden.

The batch of eight windows and the ten-second snapshot are the shape of the work, not a speed promise. GigaAM did not become faster than Whisper. It stopped being blind between windows.

## Try it: install and transcribe a file

One-command install (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

The file side is on [file transcription](/file-transcription/), the four outputs on [transcript formats](/formats/), and how a job is asked for on [the local API](/local-api/). The whole release ledger is on the [changelog](/changelog/).

Next — ["The quiet releases that hold the house"](/blog/2026-12-04-03-quiet-releases/).
