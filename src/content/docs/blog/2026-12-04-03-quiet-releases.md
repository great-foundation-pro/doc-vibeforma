---
title: The quiet releases that hold the house
description: "Releases 0.5.19 and 0.5.21–0.5.24: a pinned installer with SHA-256, a code-cleanliness gate, the brand icon in the taskbar, and installs that stop fighting."
date: 2026-12-04T12:00:00
authors: forma
excerpt: Most releases do not announce themselves. They are a checksum, a comment cleaned of its diary, an icon that stops being Python's. These are the releases that decide whether the loud ones can be trusted.
cover:
  image: ../../../assets/blog/14-quiet-releases-en.jpg
  alt: A dark cosmic background with a glowing green neural tree of light — quiet releases that keep local dictation trustworthy.
tags:
  - release
  - installation
  - trust
---

Most releases do not announce themselves.

They are a checksum, a comment cleaned of its diary, an icon that stops being Python's. If you read only feature lists, you would skip 0.5.19 and 0.5.21 through 0.5.24. That would be a mistake. These are the releases that decide whether the loud ones can be trusted.

## The need

You install an app once and trust it for years. You need the installer to install what it promises. You need the build to carry code, not the working notes of the people who wrote it. You need the window in the taskbar to be the app, not the language it was written in. And if two copies run on one machine, you need them to tell the truth about where the service lives.

## The cause

Each of these breaks had the same shape: a promise made in one place and kept in another.

A script from `main` installed an archive from a release. Comments from an internal tracker rode into the shipped build. A generic Python icon stood in for the app, and a floating recorder competed for the taskbar. A pointer was written by whoever came last, not by whoever was first.

The parts did not know about each other.

## What we did

### 0.5.19 — the installer comes from the release it installs

Before 0.5.19 the quick-start pulled `install.ps1` from the `main` branch and installed a released archive. The script and the thing it installed came from two different places, and a bad minute on `main` could reach a new machine before any release did.

Now `tools/build_release.py` copies `install.ps1` alongside `VibeForma-<version>.zip` and records its SHA-256 — a checksum, a fingerprint of the file — in `SHA256SUMS`. The release workflow, `.github/workflows/release.yml`, attaches `dist/install.ps1` to every GitHub Release. Quick-start and install commands in `README.md`, `README.ru.md` and `install.ps1` itself pull from `releases/latest/download/install.ps1`, not from `main`. The bootstrap and the build are the same release, and the checksum lets the pair be checked.

### 0.5.21 — the code ships without its diary

Source comments had collected internal task-tracker references and measurement dates across `app/`, `tools/`, `tests/` and the installer scripts. 0.5.21 removed them.

It also made the rule mechanical. `tools/check_code_cleanliness.py` (`--check` / `--fix`) is wired into `tools/build_release.py` as a gate before a release — a check a build cannot skip — and `tests/test_code_cleanliness.py` keeps it honest in the test suite. A shipped build should carry code, not the diary of the people who wrote it.

### 0.5.22 and 0.5.23 — the window learns whose it is

0.5.22 bound the process to the `FormaMindPro.VibeForma` `AppUserModelID`, the Windows identity that decides which icon and taskbar group the program gets, and applied the VibeForma icon, `app/assets/icon.ico` and `icon.png`, to the settings window, the HUD root (the floating dictation panel), the setup wizard, the diagnostics window and the dictionary learning window. Windows stopped showing the generic Python icon in the taskbar.

0.5.23 went one step further. The floating HUD root and the subtitle overlay are hidden from the taskbar (`WS_EX_TOOLWINDOW`, a window style that keeps a window out of it), and the brand icon came off the HUD root. The Settings window keeps both the brand icon and `show_in_taskbar` (`WS_EX_APPWINDOW`). The taskbar icon appears while Settings is open and disappears when it closes. A recorder that sits in the corner all day should not compete with your open windows for a place in the taskbar.

### 0.5.24 — two installs stop fighting over one address

`location.json` is how a client finds the service. Before 0.5.24 a second install could overwrite the canonical `%LOCALAPPDATA%\VibeForma\location.json` and leave the first one's clients pointing at the wrong door.

Now `publish_location()` checks whether the canonical file belongs to another live `install_dir`, with the `pid` alive and/or `/health` responding within 0.5 seconds, before it writes. If another instance is alive, the new one writes `location.<pid>.json` as a sidecar, a small neighbouring file, instead of hijacking the pointer. On a clean shutdown, `remove_location()` removes its own sidecar, and removes the canonical `location.json` only if it points to itself. Two installs can share one machine without pretending to be one install.

## What it means

None of this changes a sentence you dictate. That is the point. A checksum makes an install repeatable. A cleanliness gate keeps a build from shipping its own working notes. An icon and a taskbar rule make the app recognisable without making it loud. A sidecar keeps two running copies from lying to each other about where the service lives.

These are quiet releases. They hold the house so the loud ones have somewhere to live.

## Try it

One-command install (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

The install transaction and its parameters are on [installation](/installation/). The API that reads `location.json` is on [the local API](/local-api/). The full ledger, release by release, is on the [changelog](/changelog/).
