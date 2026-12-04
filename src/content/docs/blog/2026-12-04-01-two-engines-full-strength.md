---
title: Two engines, full strength
description: Release 0.5.18 gives Whisper and GigaAM a model each, asks for both at install, and leaves one local API on whichever engine is active.
date: 2026-12-04T12:00:00
authors: forma
excerpt: "Two engines are easy to add and hard to live with. 0.5.18 ends the guest status: one model per engine, both asked at install, and one local API that answers with whichever engine is active."
cover:
  image: ../../../assets/blog/12-two-engines-full-strength-en.jpg
  alt: A dark cosmic background with a glowing green neural tree of light — two local dictation engines, Whisper and GigaAM, at full strength.
tags:
  - engines
  - GigaAM
  - Whisper
  - release
---

For a long time VibeForma had two engines on paper and one in practice.

Whisper did everything: files, folders, the model manager, history and the local API — the service inside the app that other programs ask for a transcript. GigaAM only dictated from the microphone. If you wanted GigaAM, Whisper came along: its model on disk and an empty loader waiting in the background for work it would never get.

The problem sat under the app, not on top of it. Every road was built for one engine. A second engine could be added, but not lived with.

Release 0.5.18, on 1 December, fixed the foundation.

## The need

A person who dictates in Russian wanted GigaAM alone. GigaAM is built for Russian and English. Keeping a whole second engine just for the plumbing made no sense: more disk, more downloads, one more thing that could break.

A person who works in many languages wanted Whisper, with GigaAM beside it, and no fight between them.

A person setting up the app wanted to pick the microphone in the same window, not hunt for it in Settings later.

And anyone writing a small program against the app wanted one address. One door, whichever engine works behind it.

## The cause

None of that was possible, because the app was built around Whisper.

Models were managed in one Whisper list. Files, folders and the command line went to Whisper only. The local API had a separate path for each engine. History re-recognition quietly built a Whisper loader even when no Whisper model was installed. GigaAM was a guest with a small room of its own, and every door in the house led to Whisper.

## What we did

**Gave each engine its own model, and its own list.** The installer and Settings → Model & language now show a Whisper list and a GigaAM list. Whisper offers large-v3, large-v3-turbo, medium and small. GigaAM offers `v4_rnnt`, `v4_ctc` and `multilingual_v2_rnnt`. Each list has its own "Do not download". On any machine, large-v3-turbo and `v4_rnnt` are preselected. The command line follows the same rule: `--models` takes at most one id per engine and refuses a second one by name before writing anything; `--model` still means one Whisper model.

**Asked for the microphone in the same window.** A third row in the setup picks the default microphone — the system default or any input device — and writes `input_device` into `config.json`. `--input-device` does the same without a window. A GigaAM checkpoint, the set of files that make one model, downloads through the product's own store, with a progress window and a working Cancel. The disk preflight sums the chosen models before the first write, not after.

**Added a third GigaAM checkpoint for many languages.** `multilingual_v2_rnnt` is 1.57 GB and covers 21 languages: ru, en, kk, ky, uz, be, fr, es, ba, ka, hy, ro, tk, az, tg, de, it, nl, pl, pt, tt. The language menu follows the chosen checkpoint. A pinned language outside its set falls back to Whisper, with the reason written next to it. A refusal from the engine names the checkpoint and its set.

**Made an install without Whisper legal.** The wizard now refuses only an empty choice of both engines. `config.json` gets `engine: gigaam` with an empty model, and the app starts on GigaAM: dictation, file mode and the API work with no Whisper checkpoint and no weights. If GigaAM fails, the message names what is really available. History re-recognition uses the active engine, or refuses by name (`whisper_not_installed`) instead of building an empty Whisper loader.

**Taught Settings the same rule.** The Model & language tab lists one model per engine, marks the one on disk, shows the size of the others, and downloads a newly chosen one through the same store. The slot rule lives in one place, `app/model_store.py`: at most one model per engine on disk, two in total. A third download is refused before a byte is fetched, with `slot_taken` (`engine_has_model` or `two_on_disk`), naming the model that holds the slot and what to delete. Deleting frees the slot. The model dictation is using stays protected until the engine is switched. Models downloaded before this release beyond the pair are listed separately as other models on disk, and stay until deleted by hand.

**Left one local API instead of two.** There is one listener on `127.0.0.1` and one set of routes: `/v1/audio/transcriptions`, `/transcribe`, `/jobs` and `/capabilities`. A request no longer chooses an engine or a model: a `model` or `engine` field gets `400 model_not_selectable` or `400 engine_not_selectable`, with the active names in the answer. The per-model paths are gone. The old `/whisper/v1` and `/gigaam/v1` channels answer `410 api_retired` and point at `/v1`. `/capabilities` and `location.json` publish one `base_url`, `active_engine`, `active_model` and `engines[]`, so a client can see who answers now. `models[]` says what is on disk. The choice is the config default, never a field in a request.

## What it means

The engine is no longer primary and guest. If you dictate in Russian, GigaAM can be the only engine on the machine: the app installs, starts and works, and no empty Whisper loader waits in the background for a model it will never get. If you need a wide map of languages, Whisper stays the default, with about 99 languages, and GigaAM sits beside it. The cost is disk, not loyalty: one model per engine, two in total, and a named refusal when you try to make it three.

File mode changed hands in the same release. Files, folders and the command line now run on the active engine. On GigaAM a video container gives up its audio track, and a file is cut into 30-second cues. TXT, JSON, SRT and VTT keep their timestamps. Progress, pause before a dictation, cancel and the queue behave as before. Word timings, an initial prompt and clip ranges were still Whisper's at this release, and a GigaAM job said so in `warnings[]` instead of inventing them. Two days later, 0.5.20 gave GigaAM words of its own. That is the next post.

## Try it

One-command install (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Pick the engine and its models in Settings → Model & language. More: [models and engines](/models/), [installation](/installation/), [the local API](/local-api/). The whole release ledger is on the [changelog](/changelog/).

Next — ["Every word knows its time"](/blog/2026-12-04-02-every-word-knows-its-time/).
