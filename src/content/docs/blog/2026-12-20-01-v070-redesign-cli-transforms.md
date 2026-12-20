---
title: "VibeForma v0.7.0: redesigned Settings, 1:1 voice commands, CLI, and stdin → stdout transforms"
description: "Inside VibeForma 0.7.0: grouped 12-tab Settings with 48 ? help links, new Voice commands tab with full EN/RU parity, custom stdin → stdout text transforms, unified vibeforma.cmd CLI, local JSONL phrase archive, one-click window capture, polished Meetings HUD, and a new orbital icon."
date: 2026-12-20
authors: forma
excerpt: After locking down security and Win32 stability in 0.6.9, we turned to everyday polish and extensibility. VibeForma 0.7.0 brings a cleaner grouped Settings window with 48 inline help links, a dedicated Voice commands tab, Hex-style stdin → stdout transforms in any language, a unified CLI, a compact JSONL archive, one-click window capture, and a 202-file hygiene pass.
cover:
  image: ../../../assets/blog/26-v070-redesign-cli-transforms.jpg
  alt: A sleek dark glass workspace with glowing orbital icon rings, command pipeline lines, and clean translucent controls representing VibeForma 0.7.0.
tags:
  - release
  - redesign
  - cli
  - voice-commands
  - Windows
---

VibeForma 0.6.9 was about hardening what we had built: 69 fixes across security, the updater, 64-bit Win32, WASAPI capture, and CI. With that floor solid, **VibeForma 0.7.0** focuses on how the app feels every hour — clearer settings, symmetrical voice commands, scriptable text pipelines, smarter local storage, and sharper overlays.

## Why we built all of this across the last two days

We spend a lot of time watching great tools across the developer ecosystem — and every time we spotted a smart idea, we asked: *why not bring that workflow home to VibeForma?* VibeForma exists to help you create, write, and move faster across your own projects without giving up privacy or disk space.

Over the `v0.6.0–v0.7.0` arc, that turned into one cohesive local ecosystem on Windows:

- **GigaAM by Sber / GigaChat team at full strength** — local `v4_rnnt`, `v4_ctc`, and `Multilingual-v2` (21 languages) running offline on your machine.
- **VoiceStudio integration** — connect an existing local Whisper/ASR server instead of duplicating gigabytes of model weights.
- **OpenCode integration** — smart post-processing, one-shot rewrites, and structured agent prompts.
- **DeepSeek Harness plugin (`dsh-plugin`)** — tight voice workflow integration for DeepSeek sessions.
- **Two pinned API channels (`/whisper/v1` and `/gigaam/v1`)** plus **8 MCP tools** so agents and external apps can reach the exact engine they expect.

Here is everything we shipped and redesigned in 0.7.0.

## Grouped Settings and 48 `?` online-help links

As VibeForma grew to 12 distinct settings tabs, the flat sidebar started to feel crowded. In 0.7.0, the navigation is grouped into 4 quiet uppercase blocks while keeping every single tab, search (`Ctrl+K`), and responsive breakpoint intact:

- **Core**
- **Text & commands**
- **Data & meetings**
- **System**

Alongside the layout pass, `app/help_links.py` adds **48 compact `?` buttons** across all 12 Settings tabs, sections, and the Meetings HUD. Each button opens the exact matching section on `vibeforma.pro` and switches dynamically between the English and Russian documentation based on your UI language — so help is one click away without cramming paragraphs into desktop forms.

## 1:1 EN/RU voice commands and the new Voice commands tab

Previously, spoken triggers were scattered between config JSON, code, and docs, and phrasing drifted slightly between languages. In 0.7.0, English and Russian achieve strict 1:1 parity across every category, and all of them now live in a dedicated **Voice commands** tab (`app/commands_ui.py`):

- **4 rewrite triggers:** `rewrite this`, `rephrase this`, `make this`, `format this`
- **6 direct prompt triggers:** `turn this into a prompt`, `convert this into a prompt`, `make this a prompt`, `in prompt format`, `format as a prompt`, `as a prompt`
- **5 offline self-corrections** (roll back what you just said with zero LLM call): `no, more precisely`, `I mean, no`, `well, actually`, `sorry, I meant`, `or rather`
- **4 spoken list families:** `one, ... two, ... three`, `first, ... second, ... third`, `firstly ... secondly ... thirdly`, `item one ... item two ... item three`
- **6 ready-to-use format presets** (for example: `Format this as a prompt for an agent`, `Turn this into a prompt`, `In prompt format`, `Rewrite this shorter`, `Format this as a bullet list`, `Rephrase this politely`)

On top of the built-in triggers, the new tab includes a full **Add / Edit / Delete** editor for custom whole-phrase `config.json → actions` (`command`, `model`, and `agent` kinds), so you no longer have to hand-edit JSON to wire up deterministic voice shortcuts.

![The new Voice commands tab in VibeForma 0.7.0 showing rewrite triggers, direct prompt triggers, offline rules, and the custom actions editor.](../../../assets/docs/app/settings-commands-en.png)

*Settings → Voice commands: built-in triggers, offline self-corrections, spoken lists, and the inline custom actions editor.*

## Custom `stdin → stdout` transforms and unified `vibeforma.cmd` CLI

Sometimes built-in dictionary rules and optional OpenCode rewriting are not quite what your workflow needs. Maybe you want to run a personal regex stripper, format SQL keywords, or apply a domain-specific linter right before text is pasted.

In 0.7.0, VibeForma adds **Hex-style `stdin → stdout` text transforms** (`app/hook.py`, `app/config.py`, `app/settings_window.py`) — global or scoped per `app_profiles` — with **zero new dependencies**:

- Write your filter in **any language** you like: Python, Node.js, PowerShell, or a standalone `.exe`.
- Runs safely with `shell=False`, a **1–30 s timeout**, and a **256 KiB output cap**.
- Receives live context via environment variables: `VF_PROCESS`, `VF_WINDOW`, `VF_LANG`, and `VF_ENGINE`.
- If the script crashes, times out, or returns nothing, VibeForma safely falls back to the original recognized text so you never lose a dictation.

On the automation side, `app/vibeforma.cmd` (backed by `app/vibeforma/app.py`) unifies everything under one console launcher:

- Idempotent **`--start`** and **`--stop`** lifecycle commands
- Full offline meetings inspection: **`meetings list | show | chapters | search | export`**
- Live capture control over the local named pipe: **`meetings start | pause | resume | stop | status`**

See the [Command line](/cli/) and [Dictation](/dictation/) guides for exact flags and scripting examples.

## Local JSONL phrase archive and Statistics upgrades

Users who keep long-term logs of dictations asked for an archive that can grow past the 100-entry History ring without turning into a folder full of thousands of tiny `.txt` files. In 0.7.0, `app/archive.py` adds an **opt-in local JSONL phrase archive** (off by default).

Why JSONL instead of one file per dictation?

- **Tiny disk footprint:** a full year of everyday dictation takes roughly **5–10 MB**.
- **Clean filesystem behavior:** appending one line to a single file avoids thousands of tiny inodes, slows down backups far less, and stays trivial to grep, stream, or process with scripts.
- **Flexible layout and retention:** choose **`monthly`** (`archive/YYYY-MM.jsonl`) or **`single`** (`archive.jsonl`), with **`30d` / `90d` / `365d` / `forever`** retention.
- **Re-processing ready:** optionally store `raw_text` alongside the final shaped output, open the archive file or folder in one click, and export atomically to **`MD`**, **`TXT`**, or **`CSV`**.

In parallel, the **Statistics** tab (`app/stats_ui.py`) gains a **`30d` / `90d` / `All`** period switcher, a direct **Open `stats.json`** button, and formula-safe **Export CSV** for spreadsheet analysis.

## Redesigned annotation overlay, Meetings HUD, and new orbital icon

The visual layer got a thorough pass so every window feels like part of the same instrument:

- **Annotation overlay with one-click window capture (`app/annotate.py`).** The toolbar now uses rounded pills matching the main HUD palette, circular color swatches, a live **`2 / 4 / 7 px`** stroke width selector, localized EN/RU labels, and a subtle bottom shortcut bar. Moving the cursor over any window highlights its exact shadow-free **`DWMWA_EXTENDED_FRAME_BOUNDS`** frame in `#2E86DE` — single-click to snap the whole window, or drag to crop a custom region. Output and retention settings (`annotate_output`, `annotate_max_files`, `annotate_max_age_days`) are now exposed directly in Settings.
- **Polished Meetings HUD (`app/meeting_hud.py`).** Crisp **`Segoe UI`** transcript typography, a slimmer **`5 px`** quiet scrollbar, brighter labels, bordered action pills, and an inline **`?`** help button wired straight to the new dedicated [Meetings](/meetings/) guide.
- **New orbital monoline icon (`app/assets/icon.png`, `app/assets/icon.ico`).** Redrawn cleanly across sizes, including a dedicated **`24×24`** asset so the tray icon stays razor-sharp at 150% DPI scaling on Windows.

![The redesigned VibeForma 0.7.0 screenshot annotation editor with rounded pill toolbar, circular color swatches, stroke width picker, and bottom shortcut bar.](../../../assets/docs/app/annotate-editor-en.png)

*Annotation editor: rounded pill tools, circular swatches, `2/4/7 px` stroke widths, and one-click window capture.*

![The polished translucent Meetings HUD in VibeForma 0.7.0 with Segoe UI transcript typography, 5 px quiet scrollbar, bordered action pills, and inline help button.](../../../assets/docs/app/meeting-hud-en.png)

*Meetings HUD: `Segoe UI` transcript font, slim `5 px` scrollbar, bordered action pills, and direct `?` help.*

## Code-hygiene audit and verification

Before tagging 0.7.0, we ran a repository-wide code-hygiene audit alongside our full test and docs build pipelines:

- **`202` files audited** with **`0` leaks** and **`0` leftover clutter**
- **`334` passing tests**
- **`261` built documentation pages** (EN and RU)

One honest note stays unchanged: VibeForma's installer is still **unsigned**, because we do not have a code-signing certificate yet. Windows SmartScreen may still show a warning on first run; we keep that documented plainly on the [Security](/security/) page.

## Update now

Run the one-line installer on Windows 10/11 (Python 3.10–3.14 on `PATH`), or click **Check for updates** in Settings:

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

Explore every change in the [Changelog](/changelog/), browse the new [Meetings](/meetings/) guide, or check [History](/history/) and [Statistics](/statistics/) for the local data options.
