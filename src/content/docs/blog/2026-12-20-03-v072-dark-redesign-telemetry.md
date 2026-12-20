---
title: "VibeForma v0.7.2: dark-card redesign, dual engine switcher cards, and live telemetry"
description: "Inside VibeForma 0.7.2: unified dark-card UI theme, colorful particle-orbital brand mark, two independent engine switcher cards with an active badge, compact single-row CPU/RAM/GPU telemetry strip with sparklines, draggable annotation editor, and Russian localization fix."
date: 2026-12-20
authors: forma
excerpt: VibeForma 0.7.2 brings a calm dark-card redesign across every Settings tab, introduces the colorful orbital brand mark with dual clickable engine cards, adds a live 3-column CPU/RAM/GPU telemetry strip with sparklines, and makes the screenshot annotation editor freely draggable across monitors.
cover:
  image: ../../../assets/blog/28-v072-ui-telemetry.jpg
  alt: Floating translucent dark-glass UI cards with a multicolored particle-orbital emblem, two side-by-side switcher cards (one glowing blue with a green status pill), and a single-row 3-column telemetry bar with glowing cyan, amber, and violet sparklines.
tags:
  - release
  - redesign
  - UI
  - telemetry
  - Windows
---

In **VibeForma 0.7.0** we reorganized navigation and added new panels; in **0.7.1** we brought the dark-card style to the setup wizard and onboarding. **VibeForma 0.7.2** completes that visual language inside the main Settings window — tightening the header, uniting every tab under one shared dark-card theme, and adding a live single-row hardware telemetry strip.

## Unified dark-card Settings & official brand mark

All 12 Settings tabs, companion editors (**Commands**, **Snippets**, **Meetings**, **Statistics**), and `?` help buttons now share a single palette and component layer (`app/ui_theme.py`).

- **Colorful particle-orbital logo** (`app/assets/brand-mark.png`) sits in the header next to the compact `0.7.2` chip and the localized tagline (*"From voice vibe to sharp form."* / *"От голоса — к живой форме."*).
- **Zero wasted space:** all 12 tabs and the **Everything stays local** card fit inside the sidebar without scrolling, and the redundant full-width *"You are on the latest version"* banner collapses automatically when up to date.
- **Sharper `?` help buttons & localized Docs pill:** bordered `?` badges highlight on hover, and the header link switches between **Docs ↗** and **Справка ↗** with the interface language.

![VibeForma 0.7.2 Settings — Recording tab with the colorful orbital logo, dual engine cards, and grouped sidebar](../../../assets/blog/28-v072-settings-record.png)

## Dual engine switcher cards in the header

Instead of a single boxed toggle under a redundant label, the header now displays **two independent, clickable, hoverable engine cards** side by side:

- **GigaAM** (e.g., `GigaAM 4 · RNNT`, device & language);
- **Whisper / VoiceStudio** (showing the active model name and endpoint such as `127.0.0.1:3900`).

The engine currently in use lights up with an electric-blue border and a crisp green **`ACT`** / **`АКТ`** badge — making it clear at a glance which model is listening and letting you switch in one click.

## Live single-row CPU, RAM & GPU telemetry

The **System** tab gains a compact **single-row, 3-column hardware telemetry strip** (`app/sys_metrics.py`) separated by thin vertical hairlines:

- **CPU:** cached processor name, thread count, live percentage, and a cyan waveform sparkline (`GetSystemTimes`);
- **RAM:** VibeForma process memory alongside total system usage and an amber sparkline (`GlobalMemoryStatusEx`);
- **GPU & VRAM:** optional NVIDIA load and memory sub-bar with a violet sparkline (`nvidia-smi` via `shell=False` and `CREATE_NO_WINDOW`).

Polling runs on a background thread only while the **System** tab is visible, passing snapshots safely to the UI thread with smooth ~16 fps easing.

![VibeForma 0.7.2 System tab showing the compact 3-column live telemetry strip with CPU, RAM, GPU, and VRAM sparklines](../../../assets/blog/28-v072-system-telemetry.png)

## Deep KPI cards in Statistics

The **Statistics** tab upgrades to **4 deep KPI cards** (`Dictations`, `Words`, `Characters`, `Recording time`), a pill-style range switcher (`30d` / `90d` / `All`), and a crisp bordered action bar for resetting counters, opening `stats.json`, or exporting CSV.

![VibeForma 0.7.2 Statistics tab with four deep KPI cards and pill range switcher](../../../assets/blog/28-v072-stats-kpi.png)

## Draggable screenshot editor & fixes

- **Freely draggable annotation editor (`app/annotate.py`):** grab any empty area of the top toolbar or the bottom shortcut bar (`fleur` cursor) to move the frameless editor anywhere, including across multiple monitors.
- **Russian localization fix (`app/hud.py`, `app/vibeforma/service.py`):** passed `tr` into `run_interactive_overlay` so Russian UI shows Russian labels inside the annotation editor.
- **VoiceStudio default port fix (`install_env.py`):** updated `DEFAULT_VOICESTUDIO_URL` from `http://127.0.0.1:8000/v1` to `http://127.0.0.1:3900` to match `app/external_asr.py` and the documentation.

## Install or update

On Windows 10/11, install or update in one command:

```powershell
powershell -c "irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex"
```

Full release notes live in the [Changelog](/changelog/) and on [GitHub Releases](https://github.com/FormaMindPro/vibeforma/releases/tag/v0.7.2).
