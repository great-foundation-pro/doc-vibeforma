---
title: "DeepSeek Harness voice typing: speech to text in the chat"
description: "VibeForma 1.1.0 for DeepSeek Harness: a microphone in the chat, agent tools for audio and video on disk, and a setup master for missing installs."
date: 2026-12-04T13:00:00
authors: forma
excerpt: The harness could read, write and run. It could not hear. Now it has a microphone in the chat, tools for the files on your disk, and a hand that reaches for the installer.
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

The audio is already on your disk. A recording of an interview sits in a folder. To the agent, it is just a pile of numbers.

We wanted the harness to listen. A cloud speech service was never an option: VibeForma does local speech to text on your own machine, and that stays the point of the product. But the harness had no ear. And it had no way to reach the recognition running on the same computer.

So we built the plugin. Our plugin for DeepSeek Harness, `@formamindpro/dsh-vibeforma`, version 1.1.0, was published on 2 December. It gives the harness a microphone in the chat, tools for the audio and video on your disk, and a hand that reaches for the installer when VibeForma is not there yet.

## What is new: voice typing inside the chat

**A microphone in the chat.** Between the model picker and Send there is now a microphone button. Press it, speak, press Stop. The text lands in the draft you were about to type into. It does not send itself. You read it, fix it, or throw it away. One recording goes up to two minutes and 4 MB. Anything longer is a file, and files have their own tools.

**The agent can work with your files.** The plugin gives the agent three tools, through MCP — the way an agent receives its tools. With them the model can ask what the service can do, hand it a file, and follow the job.

Two tools of the harness itself go further and leave the result next to the source. One walks a folder — subfolders too, if you ask — and transcribes every video and audio file it meets: mp4, mkv, mov, webm, mp3, wav, m4a, m4b, ogg and flac. It writes the text next to the recording — as plain text, subtitles or structured text, if that is what you asked for. An existing result stays until you allow it to be replaced. One run takes up to a hundred files and names the rest. The other tool does a single file and answers with where the result is and how many subtitle lines it holds.

**The plugin can install the app it talks to.** This part still feels a little strange to us. It also works. If VibeForma answers neither through its pointer file — the small file where the app writes its address — nor at the usual local address, the connection says it is not ready. A click on the microphone opens the plugin's page. There the VibeForma card shows a master: the steps, a Prepare button, Cancel.

Prepare runs four steps, in order.

**check.** The address, and Python 3.11+.

**model.** The latest release from GitHub, with its file of checksums. The plugin compares the checksum — proof that the downloaded file is the one that was published — and unpacks the archive into a temporary folder. The download counter lives here.

**verify.** The plugin steps back and opens VibeForma's own installer window. A person chooses the install folder, the models and the microphone there, and watches the progress. The plugin passes none of those choices and waits for that window without a timeout. When the installer closes, the plugin picks up the app's pointer file. If a fresh install left the local service off, the master stops only that freshly started copy, turns the local service on in the app's own settings — without touching its access key — restarts the app and waits up to sixty seconds.

**load.** The service answers, and the connection is ready.

An app that is already installed is picked up at once. It reaches ready with zero bytes downloaded.

Cancel behaves the way a person would want. Cancel in the plugin's prepare stops the installer process it started and removes the temporary folder. Cancel in the installer window leaves everything as it was and says the install was cancelled. A refusal names its cause: no Python 3.11+, no network or name lookup, a bad answer from GitHub, a checksum that did not match, an installer stopped at a step, a service that did not start. The installer keeps a log, and the plugin says where to find it.

## What it means in VibeForma: one local connection

**One connection, not two.** The plugin opens one connection, called VibeForma, whatever engines and models the app happens to have. There is no engine or model choice on it. Every record goes to the active dictation engine and its default model, exactly as they are chosen in VibeForma's own settings. Whisper and GigaAM both answer through the same job service. The plugin reads the active pair from the app and puts it in the connection's name — the engine and the model, for example "VibeForma — Whisper: large-v3-turbo" or "VibeForma — GigaAM: v4_rnnt". The connection's languages are "auto" plus the active engine's set, and "auto" means the language from the app's settings. An engine that cannot work is named with its reason and is never quietly replaced by the other one.

**Audio stays on the machine.** The recording is recognized locally, on this computer, and the plugin sends it nowhere except the address you named. If you set an explicit non-local address, the audio goes there. That is your choice, and it is a visible one. The access key lives in the app's configuration, not in the plugin package: not in its files, not in its settings, not in its logs, not in this README or that one. It is masked in logs. The network is needed only by the setup master: GitHub and the release download. No telemetry, no background requests.

**The address is found, not guessed.** The plugin takes the first thing that exists: an address you set yourself, then a value the system keeps in its environment, then the address the app published in its pointer file, with the port actually taken. The usual port is only a default. If the app refuses the key, the plugin re-reads the pointer once and retries, because the app makes a new key when it restarts. If the key is still refused, the message names the real cause — the app's settings file missing at the path from the pointer, no access key in it, the key not matching — and says what to do. The app's HTML error page never ends up in a message.

**The limits are honest.** While VibeForma is dictating, a file job waits. A recording from the chat is capped at two minutes and 4 MB. A file tool takes up to 4096 MB and six hours, and a single request can wait up to 900 seconds. A browser microphone works only on the local machine or over a secure connection, needs the operating system's permission, and the recording breaks if the window loses focus. The plugin installs on Windows only, is MIT-licensed, and requires DeepSeek Harness from 0.2.2-rc.5 up to, but not including, 0.3.0. The supported range is checked both at install and at start. Turning the plugin off takes the microphone and the file tools away and leaves the app and its data alone.

## Try it: install the plugin

From npm, inside DeepSeek Harness:

```powershell
dsh plugin --profile <profile> add @formamindpro/dsh-vibeforma
```

Or through the plugin's own page: **Plugins → Add plugin**, the package name. Or from the DeepSeek Harness market index, which publishes the plugin in English and Russian.

Before you start: Windows 10/11, DeepSeek Harness in the supported range, and VibeForma running with “Allow the local API for forms” enabled under Settings → AI and automation. Python 3.11+ is needed only by the setup master, and only if the app is not installed yet.

VibeForma itself, in one command (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

## Where to go next

The full description — how a program finds the app, the command line, the address that other tools already speak, the job service — is on [AI agents and integrations](/agents/). The plugin's source is [FormaMindPro/dsh-vibeforma](https://github.com/FormaMindPro/dsh-vibeforma) on GitHub.

This closes the day. Four posts, and each one is a part of the same house: [two engines at full strength](/blog/2026-12-04-01-two-engines-full-strength/), [every word knowing its time](/blog/2026-12-04-02-every-word-knows-its-time/), [the quiet releases that hold it](/blog/2026-12-04-03-quiet-releases/) — and now a voice that reaches the harness without leaving the machine.
