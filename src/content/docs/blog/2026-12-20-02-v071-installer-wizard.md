---
title: "VibeForma v0.7.1: a redesigned setup wizard, VoiceStudio preset, and one-command Windows install"
description: "Inside VibeForma 0.7.1: dark card installer dialog with live download sizes, VoiceStudio preset without downloading Whisper, user PATH option, quiet [i/N] console progress, winget Python hint, and a streamlined 3-segment onboarding flow."
date: 2026-12-20
authors: forma
excerpt: After redesigning the Settings window and HUDs in 0.7.0, VibeForma 0.7.1 brings that same calm dark glass craft to the very first minute — a redesigned setup wizard, a VoiceStudio preset, one-click PATH integration, quiet console progress, and a one-line Windows install command.
cover:
  image: ../../../assets/blog/27-v071-installer-wizard.jpg
  alt: Three floating dark glass setup cards with a glowing three-segment cyan progress bar and orbital rings around a frosted microphone silhouette.
tags:
  - release
  - installer
  - onboarding
  - VoiceStudio
  - Windows
---

Good software should feel calm from the very first minute you install it. In **VibeForma 0.7.0**, we polished Settings, Voice commands, the Meetings HUD, and the annotation overlay. In **VibeForma 0.7.1**, we brought that exact same visual clarity and simplicity to the **installer wizard and first-run onboarding** on Windows.

## Install in one command (Windows)

Open Command Prompt or PowerShell on Windows and run:

```powershell
powershell -c "irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex"
```

If Python 3.10+ is missing on your PC, `install.ps1` no longer leaves you hunting for a download page — it prints a ready-to-copy command right alongside the `python.org` link:

```powershell
winget install Python.Python.3.12
```

No administrator rights are required: everything stays inside your user folder (default `%LOCALAPPDATA%\VibeForma`).

## What changed in the setup wizard

### Dark glass card layout and live download sizes

The model-selection window (`install_env.py`) now matches the rest of VibeForma: dark slate cards, the new orbital brand icon, styled **Install / Cancel** buttons, and an inline **`?`** help link pointing straight to [Installation](/installation/) on `vibeforma.pro`. Every engine dropdown shows a live download-size badge so you know how much disk space you are committing before clicking Install.

### Built-in VoiceStudio preset

If you already run **VoiceStudio** locally, you no longer need to download gigabytes of duplicate Whisper weights during setup. Tick **Use VoiceStudio (do not download Whisper)**, enter your endpoint URL (for example `http://127.0.0.1:3900`), and VibeForma writes `external_asr_url` into `config.json` automatically.

### Optional `vibeforma` command in `PATH`

A new **Add `vibeforma` command to PATH** checkbox appends the install folder to your user `HKCU\Environment\Path` (no admin prompt), making the unified `vibeforma` CLI immediately available in new terminals.

### Quiet `[i/N]` console output

Instead of scrolling walls of `pip` chatter across the terminal, stdout now prints concise step lines (`[1/N] … [OK]`), while the full diagnostic trace stays saved in `%LOCALAPPDATA%\VibeForma\logs\install.log` in case anything ever needs troubleshooting.

## A faster first-run onboarding

Previously, the first-run assistant asked you to pick the interface and recognition language all over again — even right after you had chosen them in the installer. In **0.7.1**, `app/onboarding.py` detects `installer_configured` and **jumps straight to the microphone check** (with a clear back button if you ever want to switch languages).

The onboarding window also picks up the refreshed visual language:

- **3-segment progress bar** showing exactly where you are;
- **orbital brand icon**, dark native titlebar, and rounded corners;
- **inline `?` help link** to the matching guide.

## What's next

Right now, the one-command installer targets **Windows 10/11**. Native Linux support (Docker testbed, Unix domain socket, X11/Wayland adapters, and PipeWire capture) is captured as a structured backlog plan so we can tackle it cleanly next — without rushing platform quirks.

Full details live in the [Changelog](/changelog/) and [Installation guide](/installation/). Grab the latest release on [GitHub Releases](https://github.com/FormaMindPro/vibeforma/releases/tag/v0.7.1).
