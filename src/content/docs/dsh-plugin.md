---
title: "DeepSeek Harness plugin: voice typing in the chat"
description: "Connect VibeForma to DeepSeek Harness: a microphone in the chat, agent tools for audio and video files, and a setup master that installs the app from scratch."
---

DeepSeek Harness (DSH) is a coding agent: it reads files, writes code, runs commands and keeps a plan. It cannot hear. The VibeForma plugin, `@formamindpro/dsh-vibeforma` version 1.1.0, gives it a microphone in the chat, tools for audio and video on disk, and a hand that reaches for the installer when VibeForma is missing. The plugin is open source under the MIT license and runs on Windows.

## What the plugin gives

**A microphone in the chat.** Between the model picker and Send there is a microphone button. Press it, speak, press Stop. The text lands in the draft you were about to type into; it does not send itself. One recording goes up to two minutes and 4 MB. Anything longer is a file, and files have their own tools.

**Tools for the agent.** Through MCP — the protocol an agent uses to receive tools — the plugin exposes three tools:

| Tool | What it does |
|---|---|
| `vibeforma_capabilities` | Reports what the local service can do: formats, models, limits and the active engine |
| `vibeforma_transcribe_file` | Queues one file and returns the text when the job finishes |
| `vibeforma_job_status` | Reports the state and progress of a queued job |

Two more tools work through the local API and write the result next to the source:

| Tool | What it does |
|---|---|
| `vibeforma_transcribe_folder` | Transcribes every audio and video file in a folder, subfolders too if you ask, and writes the result beside each source |
| `vibeforma_write_subtitles` | Transcribes one file and saves subtitles next to it or at an explicit path; the answer names the file and the number of cues |

The accepted types are `mp4`, `mkv`, `mov`, `webm`, `mp3`, `wav`, `m4a`, `m4b`, `ogg` and `flac`. One folder run takes up to a hundred files and names the rest. A finished result stays until you allow it to be replaced.

**One connection, not a second engine.** The connector is called VibeForma, whatever engines and models the app happens to have. There is no engine or model choice on it. Every recording goes to the active dictation engine and its default model, exactly as they are selected in VibeForma's own settings. The plugin reads that pair from the app and puts it in the connection's name — for example, "VibeForma — GigaAM (RU/EN): v4_rnnt". An engine that cannot work is named with its reason and is never quietly replaced by the other one.

**Audio stays on the machine.** The recording is recognized locally, on this computer. The plugin sends it nowhere except the address you named: if you set an explicit non-local address, the audio goes there, and that is a visible choice. The access key lives in the app's configuration, not in the plugin package, and it is masked in logs. The network is needed only by the setup master: GitHub and the release download. There is no telemetry and no background requests.

## Connect to an installed VibeForma

Before you start you need:

- Windows 10/11.
- DeepSeek Harness from 0.2.2-rc.5 up to, but not including, 0.3.0. The range is checked both at install and at start.
- VibeForma running, with **Allow the local API for forms** enabled under Settings → **AI and automation**.

Install the plugin from npm, inside DeepSeek Harness:

```powershell
dsh plugin --profile <profile> add @formamindpro/dsh-vibeforma
```

Or through the plugin's own page: **Plugins → Add plugin**, the package name. Or from the DeepSeek Harness market index, which publishes the plugin in English and Russian.

The plugin finds the app instead of guessing the address. It takes the first address that exists, in this order:

1. The `endpoint` field in the connection settings — `IP:port` or a URL.
2. The `VIBEFORMA_URL` environment variable.
3. The address the app published in `%LOCALAPPDATA%\VibeForma\location.json`, with the port actually taken.
4. The usual local address, `127.0.0.1:8787`, as a default.

`location.json` is the small pointer file where VibeForma writes its own address; it carries no secret. If the app refuses the access key, the plugin re-reads the pointer once and retries, because the app makes a new key when it restarts. If the key is still refused, the message names the real cause — the app's `config.json` is missing at the path from the pointer, has no `http_token`, or the key did not match — and says what to do. The app's HTML error page never ends up in a message.

## Install VibeForma from scratch with the plugin wizard

If VibeForma answers neither through `location.json` nor at `127.0.0.1:8787`, the connection says it is **unprepared**. A click on the microphone opens the plugin's page. The VibeForma card there shows a setup master: the steps, a Prepare button and Cancel.

Prepare runs four steps, in order:

| Step | What happens |
|---|---|
| `check` | The address, and Python 3.11+ |
| `model` | The latest release from GitHub with its file of checksums; the plugin compares the checksum, unpacks the archive into a temporary folder and shows the download counter |
| `verify` | VibeForma's own installer window opens; a person chooses the install folder, the models and the microphone, and the plugin passes none of those choices and waits without a timeout |
| `load` | The service answers, and the connection is ready |

When the installer closes, the plugin picks up the app's pointer file. If a fresh install left the local service off, the master stops only that freshly started copy, turns the local service on in the app's own settings — without touching its access key — restarts the app and waits up to sixty seconds.

Cancel behaves the way a person would want. Cancel in the plugin's prepare stops the installer process it started and removes the temporary folder. Cancel in the installer window leaves everything as it was and says that the install was cancelled.

A refusal names its cause: no Python 3.11+, no network or name lookup, an error answer from GitHub, a checksum that did not match, an installer that stopped at a step, a service that did not start. The installer keeps a log at `%LOCALAPPDATA%\VibeForma\logs\install.log`, and the plugin says where to find it.

An app that is already installed is picked up at once: it reaches ready with zero bytes downloaded. Python 3.11+ is needed only by the master, and only when the app is not installed yet.

If you prefer to install VibeForma yourself, the installer is one command (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

## Limits

- While VibeForma is dictating, a file job waits.
- A recording from the chat is capped at two minutes and 4 MB.
- A file tool takes up to 4096 MB and six hours, and a single request can wait up to 900 seconds.
- A browser microphone works only on the local machine or over a secure connection, needs the operating system's permission, and the recording breaks if the window loses focus.
- The plugin installs on Windows only and is MIT-licensed.
- Turning the plugin off takes the microphone and the file tools away and leaves the app and its data alone.

## Where to go next

- [AI agents and integrations](/agents/) — the contract for a developer: discovery, the named pipe CLI, the HTTP API and the job API.
- [The blog post about the plugin](/blog/2026-12-04-04-harness-finds-its-voice/) — how it came to be.
- [FormaMindPro/dsh-vibeforma](https://github.com/FormaMindPro/dsh-vibeforma) — the source on GitHub.
- [npm package](https://www.npmjs.com/package/@formamindpro/dsh-vibeforma) — versions and the install command.
