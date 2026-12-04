---
title: DeepSeek Harness finds its voice
description: "VibeForma 1.1.0 for DeepSeek Harness: a microphone in the chat, agent tools for audio and video on disk, and a setup master for missing installs."
date: 2026-12-04T13:00:00
authors: forma
excerpt: The harness could read, write and run. It could not hear. Now it has a microphone in the chat, tools for the files on your disk, and a hand that reaches for the installer when the app is not there yet.
cover:
  image: ../../../assets/blog/15-harness-finds-its-voice-en.jpg
  alt: A dark cosmic background with a glowing green neural tree of light — DeepSeek Harness getting a local voice through the VibeForma plugin.
tags:
  - DeepSeek Harness
  - plugin
  - dictation
  - release
---

You work inside DeepSeek Harness. It reads files, writes code, runs commands, keeps a plan. It cannot hear. Every word you want in the chat, you type by hand.

The audio is already on your disk. An `interview.mp4` sits in a folder. To the agent, it is just bytes.

We wanted the harness to listen. A cloud speech service was never an option: VibeForma recognizes speech on your own machine, and that stays the point of the product. But the harness had no ear. And it had no way to reach the recognition running on the same computer.

So we built the plugin. `@formamindpro/dsh-vibeforma` 1.1.0 was published on 2 December. It gives the harness a microphone in the chat, tools for the audio and video on your disk, and a hand that reaches for the installer when VibeForma is not there yet.

## What is new

**A microphone in the chat.** Between the model picker and Send there is now a microphone button. Press it, speak, press Stop. The text lands in the draft — the same draft you were about to type into. It does not send itself. You read it, fix it, or throw it away. One recording goes up to two minutes and 4 MB. Anything longer is a file, and files have their own tools.

**The agent can work with your files.** The plugin registers three tools over MCP — the protocol by which an agent receives its tools. With them the model can ask what the service can do (`mcp__vibeforma__vibeforma_capabilities`), hand it a file (`mcp__vibeforma__vibeforma_transcribe_file`) and follow the job (`mcp__vibeforma__vibeforma_job_status`).

Two host tools go further and leave the result next to the source. `vibeforma_transcribe_folder` walks a folder — subfolders too, if you ask — and transcribes every `mp4`, `mkv`, `mov`, `webm`, `mp3`, `wav`, `m4a`, `m4b`, `ogg` and `flac` in it. It writes `interview.txt` beside `interview.mp4`, or `.srt`, `.vtt`, `.json` if that is what you asked for. An existing result stays until you pass `overwrite`. One run takes up to a hundred files and names the rest. `vibeforma_write_subtitles` does one file and answers with the path and the number of cues.

**The plugin can install the app it talks to.** This part still feels a little strange to us. It also works. If VibeForma answers neither through `location.json` — the pointer file where the app writes its address — nor at `127.0.0.1:8787`, the connection says it is not prepared. A click on the microphone opens the plugin's page. There the VibeForma card shows a master: the steps, a Prepare button, Cancel.

Prepare runs four steps, in order.

**check.** The address, and Python 3.11+.

**model.** The latest release `VibeForma-<version>.zip` from GitHub, with `SHA256SUMS`. The plugin compares the SHA-256 — a checksum, proof that the downloaded file is the one that was published — and unpacks the archive into a temporary folder. The download counter lives here.

**verify.** The plugin steps back and opens VibeForma's own installer window. A person chooses the install folder, the models and the microphone there, and watches the progress. The plugin passes no `--target`, no `--models` and no `--input-device`, and waits for that window without a timeout. When the installer closes, the plugin picks up `location.json`. If a fresh install left the local API off, the master stops only that freshly published process, turns `http_api` on in the app's own `config.json` — the key is not touched — restarts the app and waits up to sixty seconds.

**load.** `/capabilities` answers, and the connection is ready.

An app that is already installed is picked up at once. It reaches ready with zero bytes downloaded.

Cancel behaves the way a person would want. Cancel in the plugin's prepare kills the PowerShell process tree (`taskkill /T`) and removes the temporary folder. Cancel in the installer window leaves everything as it was and shows `cancelled`. A refusal names its cause: no Python 3.11+, no network or DNS, an HTTP status from GitHub, a SHA-256 that did not match, an installer stopped at a step, a service that did not start. The installer log is at `%LOCALAPPDATA%\VibeForma\logs\install.log`.

## What it means in VibeForma

**One connection, not two.** The plugin opens one connection, called VibeForma, whatever engines and models the app happens to have. There is no engine field and no model field on it. Every record goes to the active dictation engine and its default model, exactly as they are chosen in VibeForma's own settings. Whisper and GigaAM both answer through the same `/jobs` — the job API the app exposes. The plugin reads the active pair from `GET /capabilities` — the app's list of what it can run — and prints it in the connection's name: `VibeForma — Whisper: large-v3-turbo`, `VibeForma — GigaAM (RU/EN): v4_rnnt`. The connection's languages are `auto` plus the active engine's set, and `auto` means the language from the app's settings. An engine that cannot work is named by its reason — `engine_not_installed`, `weights_missing`, `load_failed`, `engine_not_ready` — and is never quietly replaced by the other one.

**Audio stays on the machine.** The record is recognized locally, on this computer, and the plugin sends it nowhere except the address you named. If you set an explicit non-local endpoint, the audio goes there. That is your choice, and it is a visible one. The API key lives in the app's configuration, not in the package: not in its files, not in its config, not in its logs, not in this README or that one. It is masked when logged. The network is needed only by the setup master's preparation — `api.github.com` and the release download. No telemetry, no background requests.

**The address is found, not guessed.** The plugin takes the first thing that exists: the `endpoint` field, then the `VIBEFORMA_URL` environment variable, then the address the app published in `%LOCALAPPDATA%\VibeForma\location.json`, with the port actually taken. `8787` is only the default. On a `401` it re-reads `location.json` once and retries, because the app generates a new key when it restarts. If the key is still refused, the message names the real cause — the app's `config.json` missing at the path from `location.json`, no `http_token` in it, the key not matching — and says what to do. The app's HTML error page never ends up in a message.

**The limits are honest.** While VibeForma is dictating, a file job waits. A recording from the chat is capped at two minutes and 4 MB. A file tool takes up to 4096 MB and six hours, with a synchronous ceiling of 900 seconds. A browser microphone works only on `localhost` or HTTPS, needs the operating system's permission, and the recording breaks if the window loses focus. The plugin installs on Windows only, is MIT-licensed, and requires DeepSeek Harness `>=0.2.2-rc.5 <0.3.0`. The engine range is checked both at install and at start. Disabling the bundle takes the microphone and the file tools away and leaves the app and its data alone.

## Try it

From npm, inside DSH:

```powershell
dsh plugin --profile <profile> add @formamindpro/dsh-vibeforma
```

Or through the plugin's own page: **Plugins → Add plugin**, the package name. Or from the DSH market index, which publishes the plugin in English and Russian.

Before you start: Windows 10/11, DeepSeek Harness in the supported range, and VibeForma running with “Allow the local API for forms” enabled under Settings → AI and automation. Python 3.11+ is needed only by the setup master, and only if the app is not installed yet.

VibeForma itself, in one command (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

## Where to go next

The connection contract — `location.json` discovery, the named-pipe CLI, the OpenAI-compatible endpoint, the job API — is on [AI agents and integrations](/agents/). The plugin's source is [FormaMindPro/dsh-vibeforma](https://github.com/FormaMindPro/dsh-vibeforma) on GitHub.

This closes the day. Four posts, and each one is a part of the same house: [two engines at full strength](/blog/2026-12-04-01-two-engines-full-strength/), [every word knowing its time](/blog/2026-12-04-02-every-word-knows-its-time/), [the quiet releases that hold it](/blog/2026-12-04-03-quiet-releases/) — and now a voice that reaches the harness without leaving the machine.
