---
title: "Post-dictation cleanup with OpenCode Go: four Hex-inspired upgrades"
description: "How VibeForma connects to a running OpenCode V2 service for optional post-ASR cleanup, four Hex-inspired workflow upgrades, per-app profiles, and fail-open safety."
date: 2026-12-19T14:00:00
authors: forma
excerpt: Speech recognition writes down what you said, filler words and false starts included. OpenCode Go post-dictation cleanup turns that draft into clean prose or a structured agent prompt — and steps aside whenever it is unavailable.
cover:
  image: ../../../assets/blog/21-opencode-go-cleanup.jpg
  alt: A dark minimalist desk setup showing raw voice transcription transforming into clean structured text via a local OpenCode Go pipeline.
tags:
  - OpenCode
  - post-processing
  - dictation
  - release
---

Speech recognition is good at turning sound into words. It is not supposed to guess whether you meant "actually wait, scratch that" as prose or as a change of mind.

For a long time, VibeForma stopped at punctuation, dictionary replacements, snippets, and optional number cleanup. That stays the default. Nothing leaves your machine unless you turn post-dictation rewriting on yourself.

Since version 0.6.0 — and refined through 0.6.4 and 0.6.9 — VibeForma adds an opt-in bridge to an already running OpenCode V2 service on loopback, compatible with Hex's discovery contract. It sends only the recognized text, never the audio, and never launches the OpenCode CLI on your behalf.

## How discovery works

VibeForma reads bounded `service.json` (or `service-*.json`) registration files from `$XDG_STATE_HOME/opencode` or `~/.local/state/opencode`, verifies `GET /api/info` over loopback `http://` with HTTP Basic auth, and checks the process ID and version. Registration passwords and `Authorization` headers are never logged.

Model selection sends a structured `Model.Ref` payload (`{"providerID": ..., "id": ...}`), including nested provider slashes such as `openrouter/meta/muse-ember-1.1`. When you enter a bare model ID, resolution via `GET /api/model` prefers `opencode-go` ahead of `openrouter` and `opencode` — so `opencode-go/muse-ember-1.1` works cleanly out of the box.

Rewriting calls `/api/experimental/generate/text` with fallback to `/api/experimental/generate` and `/api/generate` only on an untagged HTTP 404 within the same deadline, plus one retry on transient model errors.

## Four Hex-inspired upgrades in 0.6.4

In daily use, rewriting every single "yes" or "git status" adds latency without adding value. Version 0.6.4 added four controls inspired by Hex's workflow:

**1. Short dictations stay fast (`opencode_min_words = 5`).** Takes shorter than the threshold skip the LLM call completely and paste immediately. Set it to `0` if you want every dictation rewritten.

**2. Voice rewrite trigger (`opencode_voice_rewrite = True`).** End a short dictation with a phrase such as `rewrite this ...`, `rephrase this ...` (or equivalent Russian triggers), and VibeForma bypasses the minimum word count and applies the instruction directly.

**3. Two modes: `cleanup` and `agent_prompt`.** In `cleanup` mode (the default), the model keeps your original language and meaning, fixes punctuation and transcription slips, and removes filler words and false starts. In `agent_prompt` mode, it structures your dictation into only the sections you actually spoke: Goal, Constraints, Done criteria, and Open questions — without inventing requirements or answering the prompt.

**4. Local style guide (`opencode_style_file`).** Point VibeForma at a local `.md` or `.txt` file (capped at 16 KB) so the model follows your vocabulary, tone, or formatting conventions.

In Settings, the **Output transform** live preview shows the exact order of operations before text reaches your window: `dictionary -> rules -> snippets -> cleanup -> opencode`.

## Per-app profiles preserved in 0.6.9

One voice tool rarely serves one kind of writing. You might want raw `cleanup` in a chat window, `agent_prompt` in your IDE, and OpenCode disabled in a terminal.

In VibeForma 0.6.9, `_clean_app_profile()` preserves and validates all five `opencode_*` keys on per-application profiles so your overrides survive saves and updates. Context switching also serializes `engine.cfg` swaps under a per-service `RLock`, keeping concurrent requests isolated.

## Fail-open by design

A cleanup step should never swallow what you just said. If OpenCode is stopped, times out (default `8.0 s`, configurable from `1.0` to `30.0 s`), returns an error, or you press cancel, VibeForma fails open and pastes the original locally recognized text.

There is an honest boundary too: when OpenCode rewriting is enabled, the *recognized text* goes to whichever model is configured in your OpenCode service — often a hosted provider behind `opencode-go` or `openrouter`. Your audio still never leaves the machine, and the feature is off by default.

## Try it

Install or update VibeForma on Windows 10/11 (Python 3.10–3.14 on `PATH`):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Open **Settings → Connection** to configure OpenCode V2, or read more about how VibeForma handles your text in [Settings](/settings/), [Privacy](/privacy/), and [Comparison](/comparison/).
