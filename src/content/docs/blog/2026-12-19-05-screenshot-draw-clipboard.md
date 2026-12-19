---
title: "Screenshot and drawing dictation via CF_DIB: zero leftover PNGs"
description: "Capture any region across multiple monitors, annotate with pen, box, arrow, or numbered points, and paste straight from the Windows CF_DIB clipboard right ahead of your dictated text."
date: 2026-12-19T13:00:00
authors: forma
excerpt: Half of debugging with an AI agent is pointing at the screen and saying "this button, right here." VibeForma turns that into one quick draw-and-speak gesture with zero temporary PNG clutter.
cover:
  image: ../../../assets/blog/20-screenshot-draw-clipboard.jpg
  alt: A cropped interface frame with crisp red vector arrows, a highlight box, and numbered markers floating above a translucent clipboard icon.
tags:
  - screenshots
  - clipboard
  - dictation
  - Windows
---

When you report a UI bug or hand a layout glitch to a coding agent, typing out coordinates is painful: *"the misaligned icon in the top-right header, third button from the left, next to the status badge."* It takes ten times longer than drawing one arrow and saying what is wrong.

VibeForma v0.6.2 introduced screenshot annotation dictation, **v0.6.4** rebuilt it into a fast two-step multi-monitor workflow with direct Windows **`CF_DIB` clipboard pasting**, and **v0.6.9** hardened monitor DPI measurement and toolbar layout.

## Step 1: pick a monitor or drag a region

Trigger it from the **vector pencil button** on the Dictation HUD, the tray item **Dictate with screenshot...**, or your optional global hotkey (`annotate_hotkey`).

Step 1 opens a per-monitor selector across every display in **native 1:1 resolution** (Per-Monitor DPI v2). Drag a rectangle to crop just the region you care about, or click once to capture the entire monitor. Because each monitor is queried directly via Win32 `EnumDisplayMonitors` and `GetMonitorInfoW`, mixed-DPI laptop + ultrawide setups stay sharp instead of drifting or clipping.

## Step 2: draw, speak, and paste

Step 2 opens a focused modal drawing editor on the cropped shot (running on the HUD's main Tk thread as a modal `Toplevel`, avoiding cross-thread `pyimage` crashes). You have four drawing tools with keyboard shortcuts:

- **Freehand pen (`1`)** — circle something quickly.
- **Highlight box (`2`)** — frame a component or error banner.
- **Vector arrow (`3`)** — point directly at the offending pixel.
- **Numbered points (`4`)** — drop `1`, `2`, `3` markers when you want to talk through multiple spots in one take.

Pick from four colors (`#ff3b30`, `#ffcc00`, `#34c759`, `#007aff`), undo with `Ctrl+Z`, or clear and redraw.

## Zero leftover PNGs with `CF_DIB`

Earlier screenshot tools dump a trail of `shot_2026_...png` files into a folder you eventually forget to clean up. VibeForma flips the default:

- **`annotate_output = "clipboard"`** (default): writes the annotated image directly into the Windows clipboard using the native **`CF_DIB`** bitmap format, then pastes it with layout-independent **`Ctrl+VK_V`** right ahead of your transcribed text. Zero PNG files left behind on disk.
- **`annotate_output = "file"`** (optional): saves annotated PNGs locally with automatic dual retention (`annotate_max_files = 50` and `annotate_max_age_days = 7`).

In practice, it works inside any chat box or editor that accepts pasted images — OpenCode, Cursor, Slack, Discord, GitHub issues, or a local agent UI.

## Vision descriptions are strictly opt-in

Starting in v0.6.4, **`annotate_use_opencode_vision` defaults to `False`**. Out of the box, clipboard mode pastes strictly your annotated image and your spoken text — no hidden API call, no extra latency, and no auto-generated caption cluttering your prompt.

If you *want* a multimodal model (such as `opencode-go/muse-ember-1.1` through a running OpenCode V2 loopback server) to append a brief description of the highlighted area, you can turn vision on explicitly. When enabled, VibeForma sends the image through OpenCode's session API (`POST /api/session` with `Model.Ref`, `POST /api/session/{id}/prompt`), polls completion, and guarantees cleanup with `DELETE /api/session/{id}`.

## Honest limits

Clipboard image pasting requires the target app to accept `CF_DIB` / pasted images; plain terminals or text-only inputs will ignore the bitmap and receive only the text (switch to `annotate_output = "file"` if you need a file path for CLI agents). On headless CI runners or installs without Pillow, annotation stays cleanly optional.

Install VibeForma on Windows 10/11 (Python 3.10–3.14 in `PATH`):

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 | iex
```

See [Dictation](/dictation/) for clipboard and insertion details, or [Settings reference](/settings-reference/) for `annotate_*` keys.
