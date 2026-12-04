---
title: "Local voice typing: Whisper and GigaAM at full strength"
description: Release 0.5.18 gives Whisper and GigaAM a model each, asks for both at install, and leaves one local service for voice typing on the active engine.
date: 2026-12-04T12:00:00
authors: forma
excerpt: "Two engines were easy to add and hard to live with. 0.5.18 gives each its own model, asks for both at install, and leaves one local service for voice typing."
cover:
  image: ../../../assets/blog/12-two-engines-full-strength-en.jpg
  alt: A dark cosmic background with a glowing green neural tree of light — two local dictation engines, Whisper and GigaAM, at full strength.
tags:
  - engines
  - GigaAM
  - Whisper
  - release
---

For a long time VibeForma offered local voice typing with two engines on paper and one in practice.

Whisper did everything: files, folders, models, history and the local service other programs ask for a transcript. GigaAM only took dictation from the microphone. If you wanted GigaAM, Whisper came along: its model on disk and an empty loader waiting in the background for work it would never get.

The problem sat under the app, not on top of it. Every road was built for one engine. A second engine could be added, but not lived with.

Release 0.5.18, on 1 December, fixed the foundation.

## The need: voice typing in one language or in many

A person who dictates in Russian wanted GigaAM alone. GigaAM is built for Russian and English. Keeping a whole second engine just for the plumbing made no sense: more disk, more downloads, one more thing that could break.

A person who works in many languages wanted Whisper, with GigaAM beside it, and no fight between them.

A person setting up the app wanted to pick the microphone in the same window, not hunt for it in Settings later.

And anyone writing a small program against the app wanted one address. One door, whichever engine works behind it.

## The cause: every road was built for Whisper

None of that was possible, because the app was built around Whisper.

Models were managed in one Whisper list. Files, folders and the command line went to Whisper only. The local service had a separate path for each engine. When the app re-read old recordings from history, it quietly built a Whisper loader even when no Whisper model was installed. GigaAM was a guest with a small room of its own, and every door in the house led to Whisper.

## What we did: one model and one list for each engine

**Gave each engine its own model, and its own list.** The installer and Settings → Model & language now show a Whisper list and a GigaAM list. Whisper offers four models, named large-v3, large-v3-turbo, medium and small. GigaAM offers three, named v4_rnnt, v4_ctc and multilingual_v2_rnnt. Each list has its own "Do not download". On any machine, the fast Whisper model and the Russian model are already ticked. The command line follows the same rule: at most one model per engine, and a second name is refused by name before anything is written. The older single-model option still means one Whisper model.

**Asked for the microphone in the same window.** A third row in the setup picks the default microphone: the system default or any device you name. The command line can do the same without a window. A GigaAM model downloads through the product's own store, with a progress window and a working Cancel button. The disk check adds up the chosen models before the first write, not after.

**Added a third GigaAM model for many languages.** That model is 1.57 GB and covers 21 languages, among them Russian, English, Kazakh, Uzbek, Armenian and Tatar. The language menu follows the chosen model. A pinned language outside its set falls back to Whisper, with the reason written next to it. A refusal from the engine names the model and its set.

**Made an install without Whisper legal.** The wizard now refuses only an empty choice of both engines. The app's settings record GigaAM as the engine, with no model, and the app starts on GigaAM: dictation, file mode and the local service work with no Whisper model and no Whisper files. If GigaAM fails, the message names what is really available. Re-reading old recordings from history uses the active engine, or refuses and names the reason, instead of building an empty Whisper loader.

**Taught Settings the same rule.** The Model & language tab lists one model per engine, marks the one on disk, shows the size of the others, and downloads a newly chosen one through the same store. The rule lives in one place in the program: at most one model per engine on disk, two in total. A third download is refused before a byte is fetched. The message names the model that holds the place and what to delete. Deleting frees the place. The model dictation is using stays protected until you switch engines. Models downloaded before this release beyond the pair are listed separately as other models on disk, and stay until you delete them by hand.

**Left one local service instead of two.** One service listens on the machine itself and has one set of addresses: to send a recording, to follow a job, to ask what it can do. A request no longer chooses an engine or a model. The service answers with the engine that is active now, and the answer names it. The old separate channels for Whisper and GigaAM are gone; they answer that they are retired and point to the new one. The service publishes one address, the active engine and the active model, so a small program can see who answers now. It also says which models are on disk. The choice is made in the app's settings, never in a request.

## What it means: local dictation without a guest engine

The engine is no longer primary and guest. If you dictate in Russian, GigaAM can be the only engine on the machine: the app installs, starts and works, and no empty Whisper loader waits in the background for a model it will never get. If you need a wide map of languages, Whisper stays the default, with about 99 languages, and GigaAM sits beside it. The cost is disk, not loyalty: one model per engine, two in total, and a named refusal when you try to make it three.

File mode changed hands in the same release. Files, folders and the command line now run on the active engine. On GigaAM a video gives up its sound track, and a file is cut into 30-second subtitle lines. The text, JSON, SRT and VTT outputs keep their time marks. Progress, pause before a dictation, cancel and the queue behave as before. Word timings, a starting hint for the model and the choice of a fragment inside a recording stayed Whisper's at this release, and a GigaAM job said so honestly instead of inventing them. Two days later, 0.5.20 gave GigaAM words of its own. That is the next post.

## Try it: install and choose your engines

One-command install (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Pick the engine and its models in Settings → Model & language. More: [models and engines](/models/), [installation](/installation/), [the local API](/local-api/). The whole release ledger is on the [changelog](/changelog/).

Next — ["Every word knows its time"](/blog/2026-12-04-02-every-word-knows-its-time/).
