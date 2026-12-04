---
title: "Local dictation you can trust: four quiet releases"
description: "Releases 0.5.19 and 0.5.21 to 0.5.24: a pinned installer with a checksum, a clean-code check, the brand icon in the taskbar and installs that stop fighting."
date: 2026-12-04T12:00:00
authors: forma
excerpt: "Most releases do not announce themselves. A checksum, a clean build, an icon, an honest install: these are the releases that keep local dictation trustworthy."
cover:
  image: ../../../assets/blog/14-quiet-releases-en.jpg
  alt: A dark cosmic background with a glowing green neural tree of light — quiet releases that keep local dictation trustworthy.
tags:
  - release
  - installation
  - trust
---

Most releases do not announce themselves.

They are a checksum, a comment cleaned of its diary, an icon that stops being Python's. If you read only feature lists, you would skip 0.5.19 and 0.5.21 through 0.5.24. That would be a mistake. These quiet releases are what make local dictation trustworthy.

## The need: an install you can trust

You install an app once and trust it for years. You need the installer to install what it promises. You need the build to carry code, not the working notes of the people who wrote it. You need the window in the taskbar to be the app, not the language it was written in. And if two copies run on one machine, you need them to tell the truth about where the service lives.

## The cause: a promise made in one place

Each of these breaks had the same shape: a promise made in one place and kept in another.

A script from the working branch installed an archive from a release. Comments from an internal task list rode into the shipped build. A generic Python icon stood in for the app, and a floating recorder competed for the taskbar. The pointer to the local service was written by whoever came last, not by whoever came first.

The parts did not know about each other.

## What we did: four quiet releases

### 0.5.19 — the installer comes from the release it installs

Before 0.5.19 the quick-start downloaded the install script from the working branch and installed a released archive. The script and the thing it installed came from two different places, and a bad minute in the working branch could reach a new machine before any release did.

Now the build puts the install script next to the release archive and records its checksum — a fingerprint that proves the file is the one that was published. The release itself carries the script, and the quick-start and install commands take it from the latest release, not from the working branch. The quick-start script and the build are the same release, and the checksum lets the pair be checked.

### 0.5.21 — the code ships without its diary

Source comments had collected references to internal task lists and dates of measurements across the app, the tools, the tests and the installer scripts. 0.5.21 removed them.

It also made the rule mechanical. A check now runs inside the build and stops a release if such notes appear; a build cannot skip it. A test in the suite keeps the check honest. A shipped build should carry code, not the diary of the people who wrote it.

### 0.5.22 and 0.5.23 — the window learns whose it is

0.5.22 gave the program its own name inside Windows — the name that decides which icon and which taskbar group the program gets. The VibeForma icon went onto the settings window, the floating dictation panel, the first-run wizard, the diagnostics window and the dictionary learning window. Windows stopped showing the generic Python icon in the taskbar.

0.5.23 went one step further. The floating dictation panel and the subtitle strip are hidden from the taskbar; a window style keeps them out of it. The brand icon came off the floating panel. The Settings window keeps both the brand icon and its place in the taskbar. The taskbar icon appears while Settings is open and disappears when it closes. A recorder that sits in the corner all day should not compete with your open windows for a place in the taskbar.

### 0.5.24 — two installs stop fighting over one address

The app writes a small pointer file so that other programs can find its local service. Before 0.5.24 a second install could replace the main pointer and leave the first install's clients knocking at the wrong door.

Now the new install checks, before writing, whether the existing pointer belongs to another live copy: is that copy still running, and does it answer within half a second. If another copy is alive, the new one writes its own small neighbouring pointer instead of taking over the main one. On a clean shutdown it removes its own neighbour, and removes the main pointer only if it points at itself. Two installs can share one machine without pretending to be one install.

## What it means: local dictation you can trust

None of this changes a sentence you dictate. That is the point. A checksum makes an install repeatable. A cleanliness check keeps a build from shipping its own working notes. An icon and a taskbar rule make the app recognisable without making it loud. A neighbouring pointer keeps two running copies from lying to each other about where the service lives.

These are quiet releases. They hold the house so the loud ones have somewhere to live.

## Try it

One-command install (Windows 10/11, Python 3.10+ in PATH):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

How the install works and what it can be told to do is on [installation](/installation/). The local API that reads the app's pointer is on [the local API](/local-api/). The full ledger, release by release, is on the [changelog](/changelog/).
