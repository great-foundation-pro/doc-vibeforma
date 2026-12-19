---
title: VibeForma and alternatives
description: An honest comparison of VibeForma with dictation and transcription tools — similarities, differences, strengths, weaknesses and a characteristic table.
---

This page places VibeForma next to the tools people most often compare it with. It is not a rating and not advertising: the goal is to show what each product does, where the products are similar, where they differ, and where VibeForma is weaker.

The snapshot date is **19 December 2026**. Facts come from the projects' repositories and official documentation listed at the end of the page. A cell marked **n/v** means no public confirmation was found in those sources by that date; it does not prove the feature is absent. Prices and plans change — check the vendor's page before deciding.

## What is compared

Eleven products in four groups:

**Open-source dictation**
- **Hex** (`anomalyco/hex`) — Rust-based cross-platform local dictation with OpenCode rewrites, modular transforms, and Labs features (meeting diarization, screen annotations).
- **Handy** — local hotkey dictation for Windows, macOS and Linux.
- **VoiceInk** — local dictation for macOS.

**Open-source transcription**
- **Buzz** — audio and video transcription with a desktop interface and CLI.
- **Vibe** — audio and video transcription for Windows, macOS and Linux.
- **Whispering** — recording and transcription with local or connected models.
- **whisper.cpp** — the recognition engine and command-line tool, not a dictation app.

**Commercial dictation**
- **Superwhisper** — dictation, file transcription and meetings on desktop and mobile.
- **Wispr Flow** — dictation across desktop and mobile.
- **Aqua Voice** — dictation with documented API, CLI and MCP surfaces.

**Commercial transcription and editing**
- **Descript** — transcription and editing of audio and video.

VibeForma sits between the first and the third group: it is an open-source, local, Windows-only dictation app with developer surfaces.

## At a glance

| Product | Type | Platforms | Recognition | Dictation | File transcription | CLI / API | UI languages | Price | Source |
|---|---|---|---|---|---|---|---|---|---|
| **VibeForma 0.6.9** | local dictation, meetings and file transcription | Windows 10/11 | local faster-whisper, GigaAM (v4 ru/en; Multilingual-v2, 21 languages), or VoiceStudio external ASR | Yes + screenshot/draw (`CF_DIB`) + meetings without a bot | Yes — files and folder batches | CLI + Meetings CLI + 8 MCP tools + 2 pinned HTTP API channels (`/whisper/v1`, `/gigaam/v1`) + job API + hook | English, Russian | Free | Open source, MIT |
| **Hex** (`anomalyco/hex`) | local dictation (Rust, ~87%+) | macOS, Windows, Linux | local Parakeet / Whisper + OpenCode rewrites | Yes + Labs screen annotations & meeting diarization | n/v | OpenCode integration | English (n/v) | Free | Open source |
| Handy | local dictation | Windows, macOS, Linux | local Whisper | Yes | n/v | CLI parameters | English (n/v) | Free | Open source |
| VoiceInk | local dictation | macOS | local Whisper | Yes | n/v | n/v | English (n/v) | Free source build | Open source |
| Buzz | local transcription | Windows, macOS, Linux | local Whisper | No | Yes | CLI | n/v | Free | Open source |
| Vibe | local transcription | Windows, macOS, Linux | local Whisper | No | Yes | n/v | n/v | Free | Open source |
| Whispering | local or connected transcription | Windows, macOS, Linux | local or provider models | Yes | Yes | n/v | English (n/v) | Free | Open source |
| whisper.cpp | recognition engine | Windows, macOS, Linux, other | local Whisper (ggml) | No | Yes, via CLI | CLI | none | Free | Open source |
| Superwhisper | commercial dictation | macOS, Windows, iOS, Android | local and cloud (n/v) | Yes | Yes | CLI and MCP | English (n/v) | Subscription | Closed |
| Wispr Flow | commercial dictation | macOS, Windows, iOS, Android | n/v | Yes | n/v | n/v | English (n/v) | Subscription | Closed |
| Aqua Voice | commercial dictation | Windows, macOS | n/v | Yes | n/v | API, CLI, MCP | English (n/v) | Subscription | Closed |
| Descript | transcription and editing | macOS, Windows | n/v | No | Yes | n/v | English (n/v) | Subscription | Closed |

Legend: **n/v** — not verified from public sources at the snapshot date. "Local" means recognition runs on the user's machine; "cloud" means audio is processed by the vendor's service.

## What each product does

### Hex

An open-source, Rust-based (~87%+) cross-platform dictation app (`anomalyco/hex`) for macOS, Windows and Linux. It uses local Parakeet or Whisper recognition, adds OpenCode rewrites, modular text transforms with per-app rules, 7-day history with paste-last, and Labs features including diarization for meetings and screen annotations. It is the closest architectural peer in the open-source OpenCode ecosystem: Hex excels at cross-platform native Rust packaging, Parakeet support, and speaker diarization in Labs, while VibeForma 0.6.9 focuses deeply on Windows, Russian-first GigaAM v4/Multilingual-v2, VoiceStudio external ASR reuse, dual-stream bot-free meetings with offline search/CLI/MCP, direct `CF_DIB` screenshot-and-draw paste, two pinned loopback HTTP API channels, and a `SHA256SUMS`-verified updater.

### Handy

A free, open-source dictation app with a hotkey, local Whisper models and a small settings window. Its README documents installation, CLI parameters, a transcription hook and troubleshooting by symptom. It is the closest open-source analogue of VibeForma's core loop, but it is cross-platform rather than Windows-first and does not document a local HTTP API or a full Russian interface.

### VoiceInk

An open-source macOS dictation app. Its documentation focuses on building from source and contributing; user-facing how-to material is thin. Useful as a lesson in what to avoid: a README is not a user manual. It does not cover Windows, which is VibeForma's only platform.

### Buzz

A desktop app and CLI for transcribing audio and video files with Whisper. Transcription is its center, and it can process a batch of files; VibeForma also transcribes files and folders, but keeps dictation first and processes one file at a time. Buzz is not built around dictating into the window you are working in.

### Vibe

A cross-platform transcription app with a simple interface, local models, roadmap and privacy policy as first-class pages. Like Buzz, it transcribes files rather than inserting speech into the active application.

### Whispering

A recording and transcription app that can use local models or connect to external providers. It covers both dictation and file transcription, which makes it broader than VibeForma; the trade-off is configuration and a larger surface to learn.

### whisper.cpp

The engine, not the product. It exposes Whisper through a command-line tool and bindings, supports many hardware backends and formats, and has no dictation UI. VibeForma uses faster-whisper, a different local implementation, so whisper.cpp is a reference point for engine capabilities rather than a direct substitute.

### Superwhisper

The commercial product closest to VibeForma in shape: hotkey dictation, modes, vocabulary, history, file transcription, meetings, CLI and MCP, with a choice of models. It covers far more scenarios and platforms, at the cost of a subscription and a closed codebase. VibeForma deliberately stays smaller: Windows, local recognition, no account.

### Wispr Flow

A commercial dictation service for desktop and mobile. Its help center is organized by platform and task, and its documentation is localized into many languages. Its recognition architecture is not confirmed on this page (**n/v**).

### Aqua Voice

A commercial dictation product that documents API, CLI and MCP as first-class surfaces. This is the pattern VibeForma follows for its own developer surfaces: they are pages in the documentation, not a paragraph in a README. Aqua Voice is subscription-based.

### Descript

A commercial editor for audio and video with transcription at its center. It is the wrong tool for "dictate a sentence into an IDE" and the right tool for editing a recorded interview. It illustrates task-first documentation: help is organized by what the user is trying to do.

## Where the products are similar

- **Local Whisper family.** VibeForma, Handy, VoiceInk, Buzz, Vibe, Whispering and whisper.cpp all build on Whisper or its derivatives. The model family, not the brand, defines the language coverage and much of the accuracy.
- **Hotkey → speech → text.** Dictation products converge on the same loop: a global hotkey, a recording indicator, recognition, insertion at the cursor.
- **Model choice.** Most products let the user trade speed for quality by choosing a model size.
- **Dictionary and replacements.** Custom vocabulary is a standard answer to names, jargon and product terms.
- **History and privacy controls.** The better products make history opt-in and explain what is stored.
- **OpenCode ecosystem & post-ASR rewriting.** VibeForma 0.6.9 and Hex both connect to a local OpenCode service for optional text cleanup and prompt rewriting while keeping speech recognition local on the machine.
- **Offline-first positioning.** Open-source products emphasize that audio does not leave the machine; commercial products increasingly offer a local mode.

## Where VibeForma differs

- **Windows-first, not cross-platform.** VibeForma invests in Windows behavior: insertion into the window that was active at the hotkey, clipboard restoration, exclusion from Windows clipboard history and cloud clipboard, DPI-aware windows and a tray icon. Competitors spread the same effort across three platforms.
- **Exact language pinning.** The model recognizes exactly the chosen language; the Whisper menu offers 26 language codes, while the model itself supports about 99 languages, and the GigaAM menu follows the chosen checkpoint. This favors predictable Russian and mixed-vocabulary dictation over guessing.
- **A second engine with a multilingual checkpoint — plus external ASR.** Dictation can run on GigaAM instead of Whisper: it works on the CPU with no CUDA, offers `v4_rnnt` (more accurate) and `v4_ctc` (faster) for Russian and English, and `multilingual_v2_rnnt` for 21 languages. The weights are 464 MB for a v4 checkpoint and 1.57 GB for Multilingual-v2, downloaded through the product's store when chosen. Already running VoiceStudio? Set `external_asr_url` to reuse it for the Whisper slot without duplicating 2+ GB of weights.
- **Meetings without a bot.** Since 0.6.5–0.6.9, VibeForma records calls locally with dual-stream WASAPI capture (`you` / `them`), a portrait floating HUD (`348×560`), offline full-text search (`app/meeting_search.py`), a standalone read-only CLI (`app/meetings_cli.py`), and 5 read-only Meetings MCP tools (8 MCP tools total).
- **Screenshot + draw dictation.** A two-step multi-monitor selector and drawing editor (pen, highlight box, vector arrow, numbered points, undo) copies the annotated image via Windows `CF_DIB` and pastes it directly ahead of your dictated text (`annotate_output: "clipboard"`).
- **Two pinned HTTP API channels and a hook, not only a CLI.** The optional loopback HTTP API (`127.0.0.1`, token-protected) publishes `/whisper/v1` and `/gigaam/v1` alongside the shared `/v1` endpoint, accepts short WAV recordings and long-file jobs, and exposes discovery via `location.json`. `hook_command` sends recognized text to stdin without a shell.
- **FormaMind as the intended host.** VibeForma is the voice layer of FormaMind, a project-management tool. The file and agent surfaces are shipped; native FormaMind integration is the remaining step.
- **A full English/Russian pair.** The application and the documentation exist in both languages with the same page structure. Most open-source analogues document in English only; most commercial ones localize the help center, not the product.
- **No account, no cloud, no telemetry, hardened updater.** Updates download the release `install.ps1` verified against `SHA256SUMS` over HTTPS-only redirects. The 0.6.9 release also completed a 69-fix deep security and reliability audit.
- **Small and honest.** 0.6.9 includes bot-free local meetings, but does not pretend to offer speaker diarization, team workspaces or cloud sync. Limits are documented on a separate page.

## Where VibeForma is stronger

- **Dictation into the window you were working in**, with the text kept in a panel draft when the target window changed, instead of silent insertion into the wrong place.
- **Clipboard care**: the previous clipboard is restored after one second if nothing new was copied; dictated text is excluded from Windows clipboard history and cloud synchronization.
- **Russian as a first-class language**: a pinned language, endonyms in the menu, a Russian interface and Russian documentation.
- **Meetings without a bot, searchable offline**: dual-stream WASAPI capture (`you` / `them`), portrait floating HUD, Markdown/SRT/VTT exports, offline search, standalone CLI, and 5 read-only Meetings MCP tools (8 MCP tools total).
- **Visual dictation without disk clutter**: multi-monitor screenshot + drawing editor that pastes directly via `CF_DIB` ahead of your dictated text.
- **OpenCode Go & VoiceStudio reuse**: optional loopback OpenCode V2 (`opencode-go/muse-ember-1.1`) cleanup and `agent_prompt` mode, plus VoiceStudio external ASR so you don't duplicate 2+ GB of Whisper weights.
- **Two pinned loopback API channels**: `/whisper/v1` and `/gigaam/v1` let external clients target an engine explicitly without changing your global default.
- **Transparent, hardened behavior**: `SHA256SUMS`-verified `install.ps1` updates, HTTPS-only redirects, fail-closed named pipe SDDL, no silent updates, no hidden telemetry, logs without dictated text.

## Where VibeForma is weaker

- **Windows only (Python runtime).** There is no macOS, Linux, iOS or Android version; Hex (Rust) and Handy cover all three desktop platforms natively.
- **No Parakeet engine or meeting speaker diarization.** Hex supports Parakeet locally and experiments with meeting diarization in Labs; VibeForma splits meetings strictly by audio channel (`you` via microphone, `them` via WASAPI loopback).
- **One file at a time.** VibeForma transcribes files and folders, but its queue is sequential. Buzz, Vibe, Whispering, Superwhisper and Descript are transcription-first tools and can be a better fit for high-volume batch work.
- **Two interface languages.** Commercial help centers cover many more.
- **No cloud teams, billing or mobile apps.** Superwhisper, Wispr Flow and Descript cover scenarios VibeForma does not.
- **No cloud ASR models built in.** Everything runs on the local machine (or your own VoiceStudio server), so a very weak CPU or GPU means slower recognition; cloud products offload that cost.
- **No mobile.** Dictation happens only at a Windows desk.
- **The second engine has its own limits.** GigaAM v4 takes Russian and English, Multilingual-v2 takes 21 languages — still fewer than Whisper's 99. Its file mode runs in 30-second windows, with word timings and sentence-cut SRT/VTT cues; the initial prompt stays Whisper's.
- **Smaller ecosystem and shorter track record.** The project is at 0.6.9; commercial products have years of releases and larger support teams.
- **Unsigned installer.** Windows SmartScreen may warn; there is no code-signing certificate yet (releases verify integrity via `SHA256SUMS`).

## What VibeForma does its own way

- **The voice layer of a project tool.** FormaMind manages projects; VibeForma turns speech into text for code, documents, video and podcasts. The integration page explains what works today and what is still in development.
- **A local API designed for agents.** Loopback only, token-protected, rate-limited, with a published `location.json` that carries the actual port — no secret in the file.
- **History and statistics as separate, opt-in records.** History keeps text; statistics keep only counters. Turning history off deletes its file.
- **One page per feature in the documentation.** Dictionary, snippets, history and statistics are separate pages so each can grow without turning one page into a dump.
- **A comparison page like this one.** Most projects describe themselves; few publish a table of where they are worse.

## How to choose

- **You work on Windows and want local dictation, bot-free meetings and screenshot-annotation paste** → VibeForma 0.6.9. Start with [Quickstart](/quickstart/).
- **You need macOS or Linux, native Rust packaging, Parakeet, or meeting diarization** → **Hex** (`anomalyco/hex`), Handy, VoiceInk (macOS) or Whispering.
- **Working together via OpenCode V2** → Both Hex and VibeForma connect to a local OpenCode V2 service; you can use Hex on macOS/Linux and VibeForma on Windows (with shared OpenCode Go workflows such as `muse-ember-1.1`, plus VibeForma's pinned `/whisper/v1` and `/gigaam/v1` HTTP API channels and 8 MCP tools).
- **You need to transcribe recorded files** → VibeForma for local files and folder batches; Buzz or Whispering for transcription-first batch work.
- **You want cloud-synced meetings, summaries and mobile apps** → Superwhisper, Wispr Flow or Descript.
- **You are building an editor or agent integration** → VibeForma's [local API](/local-api/) and [command line](/cli/), or Aqua Voice if you need a commercial API and CLI service.
- **You need an engine, not an app** → whisper.cpp or faster-whisper directly.

## Sources and date

Snapshot: 19 December 2026. Sources read for this page:

- [Hex](https://github.com/anomalyco/hex)
- [Handy](https://github.com/cjpais/Handy)
- [VoiceInk](https://github.com/Beingpax/VoiceInk)
- [Buzz](https://github.com/chidiwilliams/buzz)
- [Vibe](https://github.com/thewh1teagle/vibe)
- [Whispering](https://github.com/EpicenterHQ/epicenter)
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp)
- [Superwhisper documentation](https://superwhisper.com/docs/)
- [Wispr Flow documentation](https://docs.wisprflow.ai/)
- [Aqua Voice documentation](https://aquavoice.com/docs/quickstart)
- [Descript help center](https://help.descript.com/)

Product facts for VibeForma come from the 0.6.9 source and `CHANGELOG.md`, and from the project's own documentation. Where a public source did not confirm a capability, the table says **n/v** instead of guessing.
