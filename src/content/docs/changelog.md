---
title: Changelog
description: User-facing changes in every VibeForma release — new features, fixes and the limits we name honestly.
---

This page summarizes the user-facing changes in VibeForma releases. Release notes are also published on the GitHub Releases page.

VibeForma recognizes speech with three engines: **Whisper** — the primary engine and the default — **GigaAM**, a second engine that works on the CPU (`v4_rnnt` and `v4_ctc` for Russian and English, and Multilingual-v2 for 21 languages), and **TinyASR (Telegram)**, an ultra-fast zero-PyTorch CPU engine (`dkaraush/tinyasr`, Apache-2.0, quantized INT4 Zipformer). GigaAM arrived in 0.5.13, and TinyASR arrived in 0.7.5.

## 0.7.6 — 29 December 2026

Polish update for TinyASR: automatic paragraph breaks on long dictations and file transcriptions via `tinypar.tpar`, a direct inline `?` help link in Settings, and a one-click OpenCode post-processing toggle in the system tray.

### Added
- **Automatic paragraph breaks for TinyASR (`tinypar.tpar`, ~700 KB).** Long TinyASR dictations and file transcriptions (`>300` characters) are now automatically split into readable paragraphs using `tinypar.tpar`, fetched automatically alongside `silero_vad.onnx`.
- **Inline `?` help link for TinyASR in Settings (`help_key="model_tinyasr"`).** Opens the TinyASR reference directly at [`models/#tinyasr`](/models/#tinyasr) (and `/ru/models/#tinyasr` in Russian UI).
- **One-click OpenCode tray toggle (`tray.opencode`).** Flip between instant raw dictation (`~0.10 s`) and LLM cleanup right from the system tray without opening Settings.

## 0.7.5 — 29 December 2026

Adds a third local ASR engine — **TinyASR (Telegram)** — powered by a precompiled pure-Rust DLL with zero Python dependencies, plus a one-click OpenCode post-processing toggle in the system tray.

### Added
- **TinyASR (Telegram) local ASR engine (`app/tinyasr/tinyasr.dll`, `dkaraush/tinyasr`, Apache-2.0).** Quantized INT4 Zipformer engine shipped as a standalone `1.13 MB` Rust library with zero Python dependencies, running on Python 3.10–3.14 without PyTorch or a GPU. On CPU, the default `en-ru-uk` pack loads in `~0.14–0.16 s`, decodes `test_ru.wav` (`12.48 s`) in `118.8 ms` (`~105×` realtime), and finishes a live `45 s` RU+EN dictation with `0.10 s` stop-to-ready latency (RTF `0.04`).
- **6 downloadable model packs under `models/tinyasr/`.** `en-ru-uk` (default, `31.9 MiB` gz), `en-es-it-pt`, `fr-de`, `zh`, `ja`, and `ko`, paired with `silero_vad.onnx` (`~1.9 MiB` gz).
- **Full engine integration.** Built-in Silero VAD, punctuation, capitalization, word timestamps, streaming partials, hotwords context biasing (`set_context`), file mode (`TinyASRFiles` with a `~2–3 MiB` RAM sliding window), a 3rd clickable engine card in Settings, a tray submenu, a doctor check, and the pinned HTTP API endpoint **`/tinyasr/v1`** (supporting `json`, `text`, `srt`, `vtt`, and `verbose_json`).
- **One-click OpenCode tray toggle (`tray.opencode`).** Flip LLM post-processing cleanup on or off directly from the system tray without opening Settings.

## 0.7.4 — 22 December 2026

Screenshot editor quality-of-life update: paste an annotated screenshot directly without starting the microphone, or keep the voice dictation flow, plus cleanup of pending captures on cancel or silence.

### Added
- **Two action buttons in the screenshot editor (`app/annotate.py`, `app/vibeforma/service.py`, `app/locales/`).** The toolbar now offers **✓ Copy** (`Enter`) to immediately paste the annotated screenshot without starting a recording (or save the PNG and insert its path/context in `file` mode; if focus moved away, it stays in the clipboard) and **🎤 With mic** (`Ctrl+Enter`) for the existing screenshot + voice dictation flow.

### Fixed
- **Pending screenshot cleanup (`app/vibeforma/service.py`).** Cancelling a recording with `Esc` or stopping with no speech now clears `_pending_annotate` so an earlier screenshot never leaks into the next dictation.

## 0.7.3 — 20 December 2026

Audit hardening release: visible download error handling with 60 s network timeout, resilient CLI/tray signal watcher, safe screenshot folder pruning, corrupt `config.json` backup and per-key type recovery, atomic multi-format file output validation, stricter global hotkey validation, quoted `--flag="a b"` hook parsing, a new direct prompt voice trigger, and refreshed `v0.7.3` README screenshots.

### Added
- **New direct prompt voice trigger (`app/opencode_client.py`, `app/locales/`).** Added `"format this as a prompt"` / `"оформи это как промпт"` as the 7th direct prompt phrase (EN/RU parity: 861/861 keys).
- **Corrupt config backup & per-key coercion (`app/config.py`).** An unreadable `config.json` is backed up to `config.json.corrupt` before defaults can overwrite it; wrongly typed numeric/boolean values fall back per key; failed saves remove their `.tmp` file.
- **History-off confirmation (`app/settings_window.py`).** Disabling history now asks for confirmation before clearing local entries.

### Fixed
- **Model download errors & timeouts (`app/model_store.py`, `app/gigaam/__init__.py`, `app/vibeforma/settings_ops.py`).** Added a 60 s socket timeout; network failures (`URLError`, `HTTPError`, timeouts, resets) now end in a visible error instead of hanging.
- **Signal watcher resilience (`app/vibeforma/app.py`).** A failing callback no longer stops the `--toggle` / `--cancel` / show-panel event watcher.
- **Screenshot folder pruning (`app/annotate.py`).** `prune_old_captures` removes only VibeForma's own `<prefix>-YYYYMMDD-HHMMSS-mmm.png` files and leaves unrelated PNGs untouched.
- **Global hotkey validation (`app/onboarding.py`, `app/settings_window.py`).** Bare printable keys and `Shift`+letter combos are refused; editing shortcuts (`Ctrl+A/C/V/X/Z/Y/S`) warn; the screenshot hotkey is validated and must differ from the dictation hotkey.
- **File jobs & hook parsing (`app/file_jobs.py`, `app/hook.py`).** All output destinations are checked before writing (no half sets); upload temp copies are deleted after the worker joins; idle poll relaxed to 0.25 s; `split_command` preserves Windows backslashes and strips quotes on `--flag="a b"` without splitting inside quotes.
- **Settings, meetings, HUD, tray, HTTP & MCP (`app/settings_window.py`, `app/meetings_ui.py`, `app/meeting_notes.py`, `app/hud.py`, `app/vibeforma/actions.py`, `app/vibeforma/http_api.py`, `app/vibeforma/mcp_server.py`, `app/stats.py`).** Settings checks/preview and meeting notes always resolve; meeting summary samples the whole transcript; HUD silence warning applies only to mic takes with rate-limited error logs; tray highlights one input device; truncated uploads return 400; MCP echoes supported protocol versions; `stats.json` writes use a unique `.tmp` name; private `user32` handles per module (`annotate`, `winfx`, `insert`); `Image.open` handles closed; dead `wget` helpers removed from `gigaam/utils.py`.

## 0.7.2 — 20 December 2026

Dark-card Settings redesign with the colorful particle-orbital brand mark, two independent hoverable engine switcher cards with a green `ACT` badge, a compact single-row 3-column animated telemetry strip (`CPU` | `RAM` | `GPU` + VRAM), hidden redundant "up to date" banner, freely draggable screenshot annotation editor, Russian annotation localization fix, and corrected default VoiceStudio URL in the installer.

### Added
- **Shared dark-card theme & official brand mark (`app/ui_theme.py`, `app/assets/brand-mark.png`).** Unified palette, cards, buttons, entries, navigation icons, and colorful particle-orbital logo with localized EN/RU tagline across Settings and companion views.
- **Dual engine switcher cards with active badge (`app/settings_window.py`).** Two independent hoverable header cards (`GigaAM` and `Whisper` / `VoiceStudio` showing model and `host:port`) replace the boxed toggle, highlighting the active engine with a green `ACT` / `AKT` badge and dropping the redundant caption above.
- **Live single-row system telemetry strip (`app/sys_metrics.py`, `app/settings_window.py`).** Compact 3-column `CPU` | `RAM` | `GPU` (+ VRAM) strip on the System tab with cached CPU brand name, thread count, 28-sample sparklines, smooth ~16 fps easing, and thread-safe polling (`GetSystemTimes`, `GlobalMemoryStatusEx`, optional `nvidia-smi` with `shell=False` and `CREATE_NO_WINDOW`).

### Changed
- **Redesigned Settings tabs & compact header (`app/settings_window.py`, `app/stats_ui.py`, `app/commands_ui.py`, `app/snippets_ui.py`, `app/meetings_ui.py`, `app/help_links.py`).** All 12 tabs and the local privacy card fit cleanly without scrolling; Statistics uses 4 deep KPI cards and a pill range switcher; `?` help buttons gain bordered hover styling; header Docs pill is localized (`Docs ↗` / `Справка ↗`); narrow checkbox labels wrap cleanly.
- **Hide redundant "up to date" banner (`app/update_control.py`).** Collapses the full-width status bar when already on the latest version while keeping internal status text intact.
- **Freely draggable screenshot annotation editor (`app/annotate.py`).** Drag the frameless editor across monitors using empty top toolbar space or the bottom shortcut bar (`fleur` cursor).

### Fixed
- **Russian localization in screenshot annotation (`app/hud.py`, `app/vibeforma/service.py`).** Passed `tr` into `run_interactive_overlay` so Russian UI displays Russian `annotate.*` labels.
- **Default VoiceStudio URL in installer (`install_env.py`).** Corrected `DEFAULT_VOICESTUDIO_URL` from `http://127.0.0.1:8000/v1` to `http://127.0.0.1:3900` to match `app/external_asr.py` and documentation.

## 0.7.1 — 20 December 2026

Redesigned installer wizard and first-run onboarding: dark card model picker with live download-size badges, VoiceStudio preset (`external_asr_url`), user-scope `vibeforma` PATH option, quiet `[i/N]` console progress, `winget` hint on missing Python, and a streamlined 3-segment onboarding flow.

### Added
- **Installer VoiceStudio preset & PATH option (`install_env.py`, `install_system.py`, `install_steps.py`).** Added a "Use VoiceStudio (do not download Whisper)" option with inline `external_asr_url` input, a user-scope "Add `vibeforma` command to PATH" checkbox (`HKCU\Environment\Path`), and `installer_configured` persistence across installs.
- **`winget` hint on missing Python (`install.ps1`).** Prints the ready-to-copy `winget install Python.Python.3.12` command alongside the `python.org` link when Python 3.10+ is not found.

### Changed
- **Redesigned model-selection dialog & quiet console progress (`install_env.py`, `install_steps.py`, `install.py`).** Dark card layout with the orbital icon, live download-size badges, inline `?` help link to `vibeforma.pro`, styled Install/Cancel buttons, and concise `[i/N]` step progress on stdout (full verbose traces stay in `install.log`).
- **Streamlined first-run onboarding (`app/onboarding.py`).** Starts directly at the microphone check when the installer already configured the setup (with a back-to-language button), adding a 3-segment stepper bar, orbital brand icon, dark titlebar, rounded corners, and `?` help link.

## 0.7.0 — 20 December 2026

Unified CLI, custom `stdin → stdout` text transforms, strict 1:1 EN/RU voice commands & direct prompt triggers, local JSONL phrase archive, inline `?` online-help links across Settings, grouped sidebar, redesigned annotation overlay with one-click window capture, polished translucent Meetings HUD, and new orbital app/tray icons.

### Added
- **Unified CLI (`app/vibeforma.cmd`, `app/vibeforma/app.py`).** Single console launcher with idempotent `--start`/`--stop`, `meetings list|show|chapters|search|export` proxy, and live `meetings start|pause|resume|stop|status` controls over the named pipe.
- **Custom text transforms (`app/hook.py`, `app/config.py`, `app/settings_window.py`).** Variant A `stdin → stdout` filter command (global and per `app_profiles`) with `shell=False`, 256 KiB output cap, 1–30 s timeout, safe fallback to original text, and `VF_PROCESS`/`VF_WINDOW`/`VF_LANG`/`VF_ENGINE` env vars.
- **1:1 EN/RU voice commands & new Voice commands tab (`app/commands_ui.py`, `app/opencode_client.py`, `app/textrules.py`).** Exact parity across 4 RU ↔ 4 EN generic rewrite triggers, 6 RU ↔ 6 EN direct prompt triggers, 5 RU ↔ 5 EN self-corrections, 4 RU ↔ 4 EN spoken list families, and 6 RU ↔ 6 EN format presets — plus an inline Add/Edit/Delete editor for custom `config.json → actions`.
- **Local JSONL phrase archive (`app/archive.py`, `app/settings_window.py`).** Opt-in archive with `monthly` (`archive/YYYY-MM.jsonl`) or `single` (`archive.jsonl`) layout, `30d`/`90d`/`365d`/`forever` retention, optional `raw_text`, open file/folder buttons, and atomic `MD`/`TXT`/`CSV` export.
- **Inline `?` online-help links (`app/help_links.py`).** 48 compact `?` buttons across all 12 Settings tabs and sections (and the Meetings HUD), switching live between Russian and English documentation on `vibeforma.pro`.
- **Statistics enhancements (`app/stats_ui.py`).** Period switcher (`30d` / `90d` / `All`), **Open `stats.json`**, and formula-safe **Export CSV**.
- **Dedicated Meetings documentation (`meetings.md` / `ru/meetings.md`).** Full EN/RU guide covering writer modes (`local`, `opencode`, `off`), retention, search, CLI, and MCP.

### Changed
- **Grouped Settings sidebar (`app/settings_window.py`).** All 12 tabs organized under 4 subtle uppercase groups (`Core`, `Text & commands`, `Data & meetings`, `System`) with full search and responsive behavior preserved.
- **Redesigned annotation overlay & one-click window capture (`app/annotate.py`).** Rounded pill toolbar matching the HUD palette, circular color swatches, live `2/4/7 px` stroke width selector, localized EN/RU labels, bottom shortcut bar, hover `#2E86DE` window highlighting with shadow-free `DWMWA_EXTENDED_FRAME_BOUNDS`, single-click snap, drag-for-region preserved, plus `annotate_output`/`annotate_max_files`/`annotate_max_age_days` in Settings.
- **Meetings HUD & app icons (`app/meeting_hud.py`, `app/assets/icon.png`, `app/assets/icon.ico`).** `Segoe UI` transcript font, slimmer `5 px` quiet scrollbar, brighter labels, bordered action pills, and new orbital monoline icon (including `24×24` for 150% DPI).

## 0.6.9 — 19 December 2026

A deep-audit hardening pass (69 fixes across security, updater, installer, GigaAM batch decoding, VoiceStudio external ASR, HTTP API routing, Meetings WASAPI capture, UI/HUD, Win32 64-bit ABI, CI, and docs).

### Security
- **Verified release bootstrap & HTTPS-only redirects (`app/updater.py`, `app/vibeforma/update_ops.py`).** In-app updates download the release's `install.ps1` asset, verify its SHA-256 against `SHA256SUMS`, and run the verified local file via environment variable instead of executing unverified code from `main`. `_HttpsOnlyRedirectHandler` blocks non-HTTPS redirects in both `download_file()` and `latest_release()`.
- **Named pipe, uninstaller & clipboard hardening (`app/vibeforma/pipe.py`, `app/uninstall.cmd`, `app/settings_window.py`, `app/dictlearn.py`).** Local pipe fails closed on SDDL errors, frees its security descriptor, and enables `PIPE_REJECT_REMOTE_CLIENTS`; `uninstall.cmd` passes paths via environment variables and skips `pause` on `--yes`/`-y`; copying sensitive API tokens excludes Windows Clipboard History; `dictlearn.py` no longer logs plaintext user words on write failure.

### Fixed
- **Pinned HTTP API routing & VoiceStudio lifecycle (`app/vibeforma/http_api.py`, `service.py`, `settings_ops.py`, `api_engines.py`, `doctor.py`).** `/gigaam/v1/audio/transcriptions` transcribes on the pinned engine; `external_asr_url` works at startup via `engine_catalog.create()`, invalidates the Whisper slot on reload/settings change, and handles `model=""` cleanly; `POST /transcribe` reads the body before `mkstemp`; `/v1/audio/transcriptions` acquires `call_slot` / `STATE_PROCESSING`; `Service.shutdown()` stops active meetings and closes the HTTP server; `http_token` rotation restarts the server; `job_payload` preserves GigaAM `word_timestamps`; `doctor` avoids false Whisper warnings for GigaAM-only / External-ASR setups.
- **Per-app OpenCode profiles & context isolation (`app/config.py`, `app/vibeforma/service.py`).** `_clean_app_profile()` preserves and validates all five `opencode_*` keys; `_context_engine()` serializes `engine.cfg` swaps under a per-service `RLock`.
- **Core audio, GigaAM, hotkeys & text (`app/asr_gigaam.py`, `asr.py`, `audio.py`, `hotkey.py`, `insert.py`, `textclean.py`, `dictlearn.py`, `external_asr.py`, `hallucination.py`).** Added `torch.inference_mode()` and `<320`-sample tail filtering in GigaAM batch decoding; cleared `Recorder._q` and closed the stream before `stop()` waits; fixed `HoldHotkey` on non-Latin layouts and `Ctrl+Alt+<letter>` via `vk`/`canonical`; cached Win32 `_USER32` signatures and used `VK_V` for `ctrl_v`; added `CREATE_NO_WINDOW` to `nvidia-smi`; warmed `wetext` inside `_NORMALIZER_LOCK`; hardened `dictlearn` locking and atomic temp names.
- **Meetings capture, data integrity & search (`app/meeting_capture.py`, `meetings.py`, `meeting_notes.py`, `meeting_search.py`, `meetings_cli.py`).** Eliminated cross-thread WASAPI COM `__exit__()` teardown using per-generation stop events and state locking; added mono `(2, 1)` loopback fallback for HFP headsets and an empty-frame spin guard; hardened JSON/JSONL parsing; sorted dual-stream segments before export/notes/duration; fixed 3-letter root stemming in `meeting_search.py`; sanitized SRT/VTT cue exports.
- **UI, HUDs, Win32 64-bit ABI & MCP (`app/annotate.py`, `hud.py`, `meeting_hud.py`, `meetings_ui.py`, `settings_window.py`, `tray.py`, `winfx.py`, `mcp_server.py`).** Added 64-bit `argtypes`/`restype` in `winfx.py`; measured the annotation toolbar after creating buttons and typed `GetMonitorInfoW`; guarded `service.pending_update["tag"]` in the tray; fixed `Ctrl+K` interception ahead of `Entry`/`Text` class bindings; capped minimum window size on high DPI; cached HUD/Meetings polling redraws; allowed explicit `word_timestamps: false` and rejected `NaN`/`inf` in MCP.
- **Installer, locks & CI (`install.py`, `install_env.py`, `app/requirements*.txt`, `.github/workflows/release.yml`).** Preserved GigaAM-only / External-ASR configs during upgrades (`choice_from_config` in `install_env.py`); checked `service.lock` before modifying `.venv`; reconciled shared lockfile pins (`filelock`, `packaging`, `pyyaml`); hardened `release.yml` gates (`windows-test`, `libportaudio2`, `check_version.py`, `ruff_gate.py`, `mypy`).

## 0.6.8 — 19 December 2026

### Improved
- **Background `wetext` prewarm (`app/textclean.py`, `app/vibeforma/service.py`).** Warms the configured `text_cleanup` normalizer in a single daemon thread once the service reaches `idle` (fail-open when `wetext` is absent, skipped when disabled). Measured first spoken number drops from `564 ms` to `6.8 ms` (~83× faster).
- **Cached Win32 `ctypes` bindings (`app/insert.py`).** Reuses module-cached `user32`/`kernel32` function signatures across clipboard and window queries.

## 0.6.7 — 19 December 2026

### Added
- **Meetings full-text search (`app/meeting_search.py`).** Search across saved meeting transcripts offline without launching the desktop app or loading a speech model.
- **Standalone read-only Meetings CLI (`app/meetings_cli.py`).** Inspect and export saved meetings directly from disk with `python app/meetings_cli.py list | show <id> | chapters <id> | search <query> | export <id> --format md|srt|vtt`, supporting `--json`, `--since`, `--from`, `--to`, and `--dir`, with exit codes `0`, `2`, and `3`.
- **Five read-only offline Meetings MCP tools (`app/vibeforma/mcp_server.py`).** Exposes `vibeforma_meetings_list`, `vibeforma_meeting_search`, `vibeforma_meeting_transcript` (cursor-paginated with speaker filter `you` / `them` / `all`), `vibeforma_meeting_notes`, and `vibeforma_meeting_chapters`.

### Fixed
- **CI fixes.** Resolved continuous integration issues so automated checks on `main` and `v0.6.7` pass cleanly.

## 0.6.6 — 19 December 2026

### Added
- **Live dual-stream Meetings capture (`app/meeting_capture.py`).** Records calls without a bot: microphone (`You`) and default output WASAPI loopback (`Them`) on a single monotonic clock using `config.find_input_device()` and `audio.capture_plans()`, energy-based utterance chunking, automatic loopback reconnect, and clean `pause()` / `resume()` so dictation always gets the microphone unobstructed.
- **Portrait floating Meetings HUD (`app/meeting_hud.py`).** Borderless rounded topmost panel (`348×560`) matching the Dictation HUD with pill buttons, dark slim scrollbar, auto-sized dual audio meters, titled input, live segment search with highlighting, saved meeting picker, and `MD`/`SRT`/`Notes`/`Folder` actions. Toggle directly from the new vector icon in `app/hud.py`; switching back to Dictation auto-pauses active recording.
- **Meetings Settings tab (`app/meetings_ui.py`).** Collapsed setup card when disabled, live start/stop, transcript viewer, Markdown/SRT/VTT exports, retention policy (`24h`/`7d`/`30d`/`forever` moving expired entries into `_trash/`), notes writer selector (`local`/`opencode`/`off`), and opt-in raw WAV recording (`meetings_save_audio`).
- **Settings UX polish (`app/settings_window.py`).** Global `Ctrl+K` quick-jump bar with clickable hits, collapsed setup cards for disabled OpenCode and Meetings sections, and an **Output transform preview** (`dictionary → rules → snippets → cleanup → opencode`).

### Fixed
- **VoiceStudio Whisper slot selection.** Configuring `external_asr_url` keeps the Whisper engine slot enabled even when local `model` is empty, labels it `Whisper — VoiceStudio (127.0.0.1:3900)`, shares the `"external"` slot key with the dictation engine loader, and adds a status banner plus **Open Connection…** shortcut inside **Model & language**.
- **Clipped Cyrillic button labels.** Switched **Copy AI setup** and adjacent buttons in **Connection** to content-based padding so localized Cyrillic labels do not clip against button edges.

## 0.6.5 — 19 December 2026

### Added
- **Meetings core (`app/meetings.py`, `app/meeting_notes.py`, opt-in).** Headless dual-stream meeting store (`"you"` / `"them"`) with dictation priority, Markdown/SRT/VTT exports, `_trash/` retention policy (`24h`/`7d`/`30d`/`forever`), opt-in raw audio (`meetings_save_audio: false`), local heuristic chapters/summary, and optional OpenCode V2 writer hook.

### Fixed
- **English-only docs release check.** Removed Cyrillic example phrases from `CHANGELOG.md` and `README.md` so the release check passes cleanly.

## 0.6.4 — 19 December 2026

### Added
- **Two-step multi-monitor screenshot & drawing workflow (`app/annotate.py`).** Step 1 opens a per-monitor selector across every display in native 1:1 resolution (Per-Monitor DPI v2); drag to crop a region or click to capture the whole monitor. Step 2 opens a focused drawing editor with freehand pen (`1`), highlight box (`2`), vector arrow (`3`), numbered points (`4`), 4 colors, `Ctrl+Z` undo, and clear.
- **Direct Windows `CF_DIB` clipboard image paste.** New default `annotate_output: "clipboard"` copies the annotated image via Win32 `CF_DIB` and pastes it with layout-independent `Ctrl+VK_V` directly ahead of the transcribed text, leaving zero leftover files on disk. File mode (`annotate_output: "file"`) keeps automatic dual pruning (`annotate_max_files: 50`, `annotate_max_age_days: 7`).
- **HUD vector pencil button (`app/hud.py`).** Crisp DPI-scaled `tk.Canvas` pencil icon next to the mic button with hover highlight, plus a wider header (`W = 416`) so the ready status and hotkey never clip.
- **Four OpenCode V2 workflow upgrades (`app/opencode_client.py`).**
  - Short-dictation fast path: `opencode_min_words: 5` (`0` = always rewrite).
  - Voice rewrite trigger: `opencode_voice_rewrite: true` splits trailing commands (`rewrite this ...` and localized equivalents), bypassing `opencode_min_words`.
  - Agent prompt mode: `opencode_mode` (`"cleanup"` | `"agent_prompt"`), overridable per app profile.
  - Style guide file: `opencode_style_file`, bounded to 16 KB local `.md`/`.txt`.

### Fixed
- **Cross-thread Tkinter `pyimage` crash.** Opening the annotation editor from the panel, tray, or hotkey now routes to the HUD's main Tk thread as a modal `Toplevel` with explicit `master=root` on `ImageTk.PhotoImage`.
- **Clean default annotation output.** `annotate_use_opencode_vision` now defaults to `false` so clipboard mode pastes strictly the screenshot and your text without extra latency or generated image descriptions.

## 0.6.3 — 19 December 2026

### Fixed
- **Headless CI collection in `tests/test_annotate.py`.** Skips gracefully with `pytest.importorskip("PIL.Image")` when Pillow is absent on the minimal release test runner.

## 0.6.2 — 19 December 2026

### Added
- **Pointer & screenshot annotation dictation (`app/annotate.py`).** Captures a screen region or numbered pointer markers onto a PNG (using Pillow), saves it locally with bounded retention, and builds a paste-ready prompt with window/process context and pixel coordinates. Wired into the tray menu (**Dictate with screenshot...**), optional global hotkey (`annotate_hotkey`), and **Connection** settings tab.
- **OpenCode V2 vision analysis.** `app/opencode_client.py` adds `analyze_image()` and `describe_annotated_dictation()` via the session API (`POST /api/session` with `Model.Ref`, `POST /api/session/{id}/prompt` with `files[0].uri`, polled completion, and guaranteed `DELETE /api/session/{id}`), so multimodal models such as `opencode-go/muse-ember-1.1` can briefly describe the highlighted region.

### Changed
- **96× faster audio resampling (`app/audio.py`).** Replaced the dense `float64` `np.sinc()` matrix per call with a cached pure-NumPy `float32` FIR kernel for exact integer ratios (`48→16 kHz`: `1.73 ms` → `0.018 ms` per 32 ms frame, ~96.4× faster; `2.93 s` → `56 ms` per 30 s batch) and a chunked polyphase table for general rates (`44.1→16 kHz`: `2.34 s` → `203 ms`).
- **OpenCode Go provider priority.** Bare model IDs resolved via `/api/model` now prefer `opencode-go` ahead of `openrouter` and `opencode`.

## 0.6.1 — 19 December 2026

### Fixed
- **OpenCode V2 `Model.Ref` payload.** `app/opencode_client.py` now sends `{"providerID": ..., "id": ...}` (including nested slashes such as `openrouter/meta/muse-ember-1.1`) and resolves bare model IDs via `GET /api/model`, matching OpenCode `2.6.4`.
- **Clearer smart-cleanup UI labels.** Renamed the OpenCode section in EN/RU locales to clarify that it sends only the recognized text to a model already configured in the running OpenCode service.
- **Linux CI permissions in `test_opencode_client.py`.** Test registration files set `0o600` on POSIX to satisfy the owner-only security check on Ubuntu runners.

## 0.6.0 — 19 December 2026

### Added
- **Pinned HTTP API channels (`/whisper/v1` and `/gigaam/v1`).** Alongside the shared `/v1` endpoint (which follows the active engine in Settings), the local listener publishes `/whisper/v1` and `/gigaam/v1` so external clients can target either engine explicitly without switching the global default.
- **OpenCode V2 post-ASR rewriting (`app/opencode_client.py`).** Discovers an already running loopback OpenCode V2 service via `service.json`/`service-*.json` (Basic auth, `pid`/`version` check, never launches the CLI), reads `/api/model` and `/api/model/default`, and rewrites finished dictation via `/api/experimental/generate/text` with route fallback and fail-open safety (`opencode_enabled`, `opencode_model`, `opencode_prompt`, `opencode_timeout_s`, `opencode_state_dir`, `opencode_send_vocabulary`).
- **External OpenAI-compatible ASR (`app/external_asr.py`, VoiceStudio preset).** Replaces the local Whisper engine slot when `external_asr_url` is set (for example `http://127.0.0.1:3900` for VoiceStudio), avoiding duplicate Whisper weights on disk and in VRAM. Probes `/engines` (with `/health` and `/v1/models` fallback) and uploads via `POST /v1/audio/transcriptions` (`whisper-1` alias by default).
- **Installer `--external-asr-url` option.** `install.py` skips downloading local Whisper weights and writes `external_asr_url` directly into `config.json`.
- **Connection tab UI.** Added **External ASR (VoiceStudio)** (masked Bearer token, preset button, live background probe, and health-gated confirmation dialog to remove local Whisper duplicates without touching GigaAM) and **OpenCode V2 rewrite** controls in Settings.

### Changed
- **Responsive settings window.** Wrapped the left navigation rail in a scrollable pane and added adaptive layout modes for short (`< 660 px`), narrow (`< 980 px`) and wide windows (capping form content at `860 px`), including the Connection tab.

## 0.5.25 — 4 December 2026

### Fixed
- **A long continuous take keeps its text.** A chunk cut at the 30 s cap was 480256 samples — 256 samples over the model's window — causing the feature extractor to reject the short remainder and abort the chunk. The cap is now 937 frames (479744 samples), and any remainder at or below `n_fft` (320 samples) is dropped on its own while earlier windows keep their text.

## 0.5.24 — 3 December 2026

### Fixed
- **Two installs no longer overwrite one `location.json`.** Before writing the canonical `%LOCALAPPDATA%\VibeForma\location.json`, the service checks whether it belongs to another live install — a live `pid` or `/health` answering within 0.5 s. A live instance makes the new one write a `location.<pid>.json` sidecar instead; on a clean shutdown it removes its own sidecar, and the canonical file only when it points to itself.

## 0.5.23 — 2 December 2026

### Fixed
- **The taskbar icon belongs to Settings.** The floating HUD and the subtitle overlay are hidden from the taskbar, so the VibeForma icon appears only while the Settings window is open and disappears when it closes.

## 0.5.22 — 2 December 2026

### Fixed
- **The VibeForma icon replaces the generic Python one.** The process carries the `FormaMindPro.VibeForma` `AppUserModelID`, and the brand icon is applied to the settings window, the HUD, the onboarding wizard, diagnostics and the dictionary learning dialog.

## 0.5.21 — 2 December 2026

### Changed
- **Clean code, checked before every release.** Internal task-tracker references and measurement dates are gone from source comments and docstrings across the app, tools, tests and installer scripts; `tools/check_code_cleanliness.py` runs as a pre-release gate and has its own tests.

## 0.5.20 — 2 December 2026

### Added
- **Word-level timestamps on GigaAM.** GigaAM produces word timings in dictation and in files, with absolute times across the take; SRT and VTT cues are cut by sentences built from its words instead of 30-second window edges.
- **GigaAM file jobs trim and batch.** Speech intervals come from the bundled VAD or Silero, windows go to the model in batches of up to eight, `clip_timestamps` is honoured, and a job no longer lists `word_timestamps` or `clip_timestamps` as unavailable; `prompt` stays unavailable.
- **Streaming without temporary WAVs.** Live GigaAM previews read from a sliding 10-second snapshot held in memory, and dictation trims silence before decode and collapses repeated n-grams into one occurrence.

## 0.5.19 — 2 December 2026

### Changed
- **The installer is published with the release it installs.** `install.ps1` ships beside the archive, its SHA-256 is recorded in `SHA256SUMS`, and the quick-start and install commands pull `releases/latest/download/install.ps1` instead of the `main` branch.

## 0.5.18 — 1 December 2026

### Added
- **One model per engine, two lists to choose them.** The installer and Settings → Model & language now show a Whisper list and a GigaAM list, each with "Do not download", and the installer also asks for the default microphone. One store keeps at most one model per engine on disk and two in total: a third download is refused by name, with the model that takes the slot and what to delete.
- **GigaAM Multilingual-v2 — 21 languages.** The third checkpoint (`multilingual_v2_rnnt`, 1.57 GB) understands ru, en, kk, ky, uz, be, fr, es, ba, ka, hy, ro, tk, az, tg, de, it, nl, pl, pt and tt, while `v4_rnnt` and `v4_ctc` stay Russian and English. The language menu follows the chosen checkpoint.
- **Files on GigaAM.** File and folder transcription runs on the active engine, including an install without Whisper; a GigaAM job is cut into 30-second cues, writes TXT, JSON, SRT and VTT, and says honestly that it has no word timestamps.
- **An install without Whisper.** The wizard accepts a GigaAM-only setup, the service starts on GigaAM, dictation, files and the API work, and every notice names the real state instead of promising Whisper.

### Changed
- **One local API on the active model.** `/v1/audio/transcriptions`, `/transcribe`, `/jobs` and `/capabilities` answer with the config's engine and its model; a `model` or `engine` in a request is refused by name, and the retired `/whisper/v1` and `/gigaam/v1` point to `/v1`.
- **Settings: two dropdowns, one model each.** The Model & language tab lists one model per engine, marks the one on disk, and frees the slot when a model is deleted; the model dictation is using cannot be deleted before the engine is switched, and models downloaded before this release beyond the pair stay listed separately until deleted by hand.

### Fixed
- **A GigaAM failure no longer promises Whisper where there is none.** On a GigaAM-only install the tray and the settings notice name the state that is really there.
- **History re-recognition on a GigaAM-only install** no longer builds a temporary Whisper loader with an empty model; it uses the active engine, or refuses with `whisper_not_installed` when Whisper is asked for.
- **A GigaAM download that is cancelled or fails leaves nothing behind**, and a checkpoint counts as ready only when all its files are there.

## 0.5.17 — 29 November 2026

### Fixed
- **Short dictations no longer sit at "Recognizing…" for a minute.** GigaAM runs on the CPU in the shipped install, and torch started 24 worker threads on a 32-core machine. Whenever other work shared the CPU those threads spent more time synchronizing than computing: a 12.5 s take that decoded in 1.5 s on an idle machine took 11–17 s with eight cores busy and burned 61–98 CPU-seconds. Four threads answer the same take in about 2 s under that load for 6 CPU-s. The live preview no longer queues ahead of the final pass either: when the model is busy with a pass that matters, the preview is dropped and the next tick tries again.

## 0.5.16 — 29 November 2026

### Added
- **The active model sits in a pill in the middle of the settings header.** The engine and its model now have their own framed plate, centred in the header and set in a larger bold face, with a second line under the name that says which device the engine really uses and which language is pinned — `CPU · Russian` on GigaAM, `CUDA float16 · Russian` on Whisper. The device line asks the runtime that actually computes: torch for GigaAM, CTranslate2 for Whisper. A CPU-only torch build no longer hides a GPU Whisper, and a config that asks for CUDA on a machine without it reads `CPU`, never the wish. A float16/bfloat16 compute type is never claimed on the CPU, where CTranslate2 cannot run it.

### Fixed
- **The update check shows that it is working.** While a check runs the button reads "Checking for updates…", and while a release downloads and installs it reads "Downloading…". A spinning arc and the elapsed time stand in the status row — "Downloading and installing 0.5.16… 01:13" — so the header never looks frozen; the clock comes from the same stamp the panel reads.
- **The panel's update chip is readable at any transparency.** A disabled Tk label falls back to the system grey, which all but vanished on the accent once a low `hud_alpha` made it pale. While an install runs the chip now reads white on the panel ground; the offered **Update** button keeps the accent.

## 0.5.15 — 29 November 2026

### Added
- **The settings header names the active model.** Right after the title and the version, the header reads `GigaAM 4 · RNNT` or `GigaAM 4 · CTC` when dictation runs on GigaAM, `Whisper · Large 3 Turbo`, `Whisper · Large 3`, `Whisper · Medium` or `Whisper · Small` on Whisper, and a local model folder by its own name. The name comes from the live config, so it follows a switch made in the window or in the tray and never claims a model the loader has not switched to yet; the CUDA · language fact stays on the right.
- **The installer names GigaAM.** The setup wizard now says under the Whisper model list that the GigaAM engine is installed with the app, that its weights are downloaded on the first enable and that it is switched on in Settings › Model & language; the console fallback prints the same line. The wizard still asks only for a Whisper model, because the weights are not part of the install.

### Fixed
- **The model update button shows its progress.** While a Whisper revision downloads, both **Update** and **Not now** are disabled and the Update button reads "Updating…"; the status line says the model update is downloading instead of calling the service busy, and a click during the download starts nothing. After a success the offer disappears; after a failure the button returns and the status names the reason, with the previous model kept.

## 0.5.14 — 29 November 2026

### Added
- **The engine and its model are one block in the settings window.** The **Model and language** tab builds a Whisper block and a GigaAM block once and grids only the block of the selected engine, so a switch regrids the tab instead of rebuilding the window, and an open tab follows the switch. Each model row carries the state of its weights under the name — on disk for the ones the machine already has, will be downloaded for the others. The header prints the acceleration label built from the device and `compute_type` (`CPU float16` on a machine without CUDA) instead of the bare device name. The service publishes the outcome of a model switch, so a failed one returns the row to the saved model and names the reason — a download failure with its own notice, a failed load with another — and the saved model stays the one that was working.
- **The microphone row moved to the Recording tab.** The device list, the system default and a device that is gone kept as it was saved now sit on the recording tab right after the audio source; the System tab no longer builds the row. Saving and Reset are unchanged.
- **The panel shows an update while it installs.** While the state is `updating`, the **Update** button is disabled with an arrow cursor and the text "Updating… mm:ss" counted from a monotonic mark taken when the install starts and cleared before the state returns to idle; the text is rewritten only when the second changes, and a second click does nothing until the install ends. The state line uses a clocked `states.updating_time` where a translation exists and the plain `states.updating` (as the tray) where it does not. The bootstrap receives the configured model through `VIBEFORMA_UPDATE_MODEL`, so an update over the archive asks no model question, and a model outside the catalog is passed nowhere, because `install.py` refuses a foreign name with exit 1.

### Fixed
- **A missing model downloads without a console.** A service started under `pythonw` has no `sys.stdout`/`sys.stderr`, and the Hugging Face and tqdm progress bars wrote to them and broke the download. The new `app/vibeforma/streams.py` sets `HF_HUB_DISABLE_PROGRESS_BARS` on import, disables the hub's bars when the package is there, and points a missing stream at devnull for the length of the download, restoring the stream and closing what it opened afterwards. The Whisper snapshot goes into a `.download-*` folder inside `models/` and lands as `models/<name>` through `os.replace` only after the folder check passes; a failure removes the temp folder, never creates the model folder, and `ModelDownloadError` names the model. A local folder that is unusable (no `model.bin`, partial weights) is logged and downloaded again instead of being loaded. The GigaAM weights take the same road: the first `download_root` is a temp folder beside `models\gigaam`, and a failed load drops the temp folder and the partial `<model>.ckpt`.
- **An install interrupted last time is named at the next start.** After the tray is attached, the marker `.vibeforma-install.json` is read: a marker with `complete: false` and the same version (a leading `v` accepted) writes one warning to `service.log` and one tray notification, and that is the only notice of it; a completed marker or another version gives none.
- **An install from the sources no longer carries the live service into the target.** The copy step took the whole `app/` folder, so a target installed from a running source checkout received the source's own `config.json`, `history.jsonl`, `stats.json`, `corrections.json`, `logs/`, `models/` and `history_audio/`. It now takes the product files only — the top-level modules, the product command and requirements files, and the product folders — and leaves the source's runtime where it is; `config.json` belongs to the target and is written by the config step, `test_ru.wav` by its own copy step.
- **A failed reinstall over a kept-data folder no longer loses models and logs.** A reinstall over the folder left by `uninstall --keep-data` failed at a step and took `models/`, `logs/` and `config.json` with it, although that command promises they stay. The rollback now takes a snapshot of the folder before the first write and removes only what this pass added, so models, logs, `config.json`, `history.jsonl`, `stats.json`, `corrections.json` and `history_audio/` stay where they were. A folder created from scratch is still removed whole, and a model or a log the failed pass itself wrote into a standing `models/` or `logs/` goes with the pass.

## 0.5.13 — 29 November 2026

### Added
- **GigaAM is a second dictation engine, for Russian and English.** Besides Whisper, dictation can now run on GigaAM v4, a Russian and English speech model that works on the CPU without CUDA. It carries two models — `v4_rnnt`, more accurate, and `v4_ctc`, faster — and its 464 MB weights are downloaded on the first load into `models\gigaam`; later loads are offline. GigaAM understands Russian and English only, so while it is the engine the recognition language menu keeps `ru` and `en` and names the reason on the other codes; a fixed language outside them rolls back to Whisper with a notice. Files, the local HTTP API, history re-recognition and the model manager keep using Whisper, so both models stay in memory (about 0.5 GB more). Its segments carry no confidence or silence probability, so its doubtful words are never flagged for review. On the reference CPU a 12.5 s phrase took 0.92 s (RTF 0.074) with every word correct and a 10 s live tail 0.77 s.
- **GigaAM ships with the install, and torch comes with it.** The package itself lives inside the application and needs no separate download; its wheels — torch and torchaudio from the CPU index with their dependencies — are installed by their own installer step, `[step] GigaAM (pip)`, which takes about 1.6 GB of disk and repeats on an update and on a rollback. torch 2.15 has no wheel for Python 3.10, so below 3.11 on the install's `.venv` the step is skipped with its own line in `install.log` and everything else installs as before; a failed step never fails the install — the reason is written and dictation stays on Whisper.
- **The engine and its model are chosen in settings.** The **Model and language** tab shows **Dictation engine** — Whisper or GigaAM (RU/EN) — with the current one marked, the reason on the unavailable one, and **GigaAM model** for `v4_rnnt` / `v4_ctc`; the tray carries an **Engine** submenu. The Whisper model rows and the model-update rows stay usable and say they cover files, the local HTTP API and history re-recognition.
- **Every take leaves a timeline line.** A dictation that reaches the final pass writes one `Take timeline:` line into `service.log`: the recording and tail seconds, the chunk count and its queue wait, the model-lock wait, decode and post-processing time, the stop-to-ready total with its RTF, and the process CPU time. A take longer than 15 s also writes `Take stall:` — the chunk queue, the model lock, the power source and the GPU memory — and dumps thread stacks. Neither carries the dictated text, the hotwords or window titles.

### Fixed
- **Injected keys no longer start or stop a hold-to-talk take.** The hold hotkey filters injected keys the way toggle mode already did, so the app's own `Shift+Insert`, `Ctrl+V`, `Ctrl+Insert` and `Ctrl+Z` and any external key injector no longer open or close a take; a physical key works as before.
- **Re-recognition waits for an update, and the cancel message tells the truth.** Re-recognizing during an update is refused before any temporary model is created, and cancelling a system-audio take says its WAV stays on disk instead of claiming nothing was saved.
- **A broken update interval cannot kill the check, and a failed restart is named.** A non-numeric `update_interval_h` falls back to the 2-hour default and the background thread lives on, and an install that did not restart gets its own state and text — "installed but not restarted, start it yourself" — instead of "not installed".
- **The local API checks `Host` and `Origin`.** A request with a foreign `Host` is refused with 403 before authorization, the transcription endpoint without a `word_timestamps` flag follows `file_word_timestamps`, `verbose_json` in any case returns the full schema, and the MCP tool reads `word_timestamps` the way the API does.
- **Snippets and the export tell the truth.** A dictionary term without a replacement is no longer drawn as a conflict, the import status shows the pairs actually added and names the duplicates the file lost, and a failed export shows its own message and writes through a temporary file, so the old file is never truncated.
- **Autostart no longer blocks the panel, and a path with an apostrophe works.** The autostart call runs in a background thread, the path is quoted for PowerShell, and a refusal is never reported as "created" or "saved".
- **The panel shows the speech indicator it promised.** The dot beside the level bar lights from the live speech probability and goes dark below 0.5; the README row now matches the implementation. The indicator carries no dictated text.
- **The docstrings name the real network contacts.** The package docstring lists the release check on `api.github.com` and the model revision check on Hugging Face instead of claiming the network is used only for the first model download.
- **A history entry is deleted by its timestamp, and a failed write or erase is named.** Deleting used the row's position, so a shift while the list rotated could remove the wrong dictation; a record reaches the cache only after the disk did, and the window says "partially deleted", "delete failed" or "clear failed" instead of a false "deleted".
- **A cancelled file job stays cancelled, and its temp copy leaves.** A job cancelled during a pause could be moved back to running and still write its result; a cancelled job now stays cancelled, its temporary source is removed on a cancel, on shutdown and on an early exit, its model line names `engine_model` first in the JSON metadata and on `/jobs`, and a trusted source with an empty, UNC, device or non-local path is refused.
- **A WAV with an unusable sample rate is refused before anything is allocated.** The rate is checked against 8000–384000 Hz before the frames are read, the resampler refuses a source or destination outside it, the estimated output is capped at an hour of 16 kHz audio, and `/transcribe` answers 400 "unusable WAV" with the reason, removes its temp file and returns to idle.
- **The uninstaller removes only its own files and refuses a live service.** The Settings > Apps entry is found again, the uninstaller removes itself only after a clean pass, a cancel answers code 2 so the batch stays for a retry, nothing is removed while the service runs, and a protected folder stops the run before any shortcut is touched.
- **A reinstall over a kept-data folder works, and a packaged doctor keeps its report in `%TEMP%`.** The residue left by `uninstall --keep-data` — the marker and `run.cmd` in place, every `.py` gone, the data kept — is accepted as a fresh install while a foreign file still refuses the folder, and a packaged build's `--doctor` writes to `%TEMP%\vibeforma-doctor.txt` instead of next to a possibly read-only executable.
- **The setup wizard records a one-letter hotkey and tests the microphone off the UI thread.** A `Ctrl+Shift+V`-style combination can be recorded, the microphone test no longer freezes the wizard, its level bar uses the panel's gain, and the device list starts with the named "System default" entry.
- **Reset restores every key the window shows, and a dictionary pair waits for Save.** Reset writes the defaults of `text_rules` and `http_api`, **Add** and **Use selected** work on the draft instead of the live config, and a saved input device that is missing from the current list is kept under its own name.
- **After a save the AI block shows the minted key and the real port.** The notes are rebuilt on every save, the copy buttons read the config at the click, `location.json` carries the config and the pipe state on all three paths, and a failed model switch returns to idle with the previous model loaded.
- **The READMEs describe the behaviour the code has.** The window-change path says the text waits in the panel draft, Privacy names the 24 h Hugging Face revision check and the configurable intervals, the repository layout says `main.py` is an entry shim over `vibeforma/`, and the media-format lists are built from one source.

## 0.5.12 — 28 November 2026

### Fixed
- **File uploads stream, and every error path answers.** The local API no longer reads a whole multipart body into memory: it reaches a temp file in 64 KB reads with the declared limit checked first, the job's copy lives inside the same error boundary as the rest of the request, a cancelled job's copy is removed with the cancel, `DELETE /jobs/` without an id answers 404, a JSON body that is not an object answers 400, a non-ASCII token answers 401, and the rate gate and idle state are claimed in one step before the body is read.
- **One take, one stop, and the mic test always ends.** The recorder slot is claimed atomically before the device opens, a second stop during an ongoing stop is a no-op, and every exit from a mic test — cancel, error, system take — clears its flag, so the next phrase is not eaten.
- **A chunk rejected at stop still reaches the words.** When a slow final-pass receiver rejected a piece after `stop()` had drained the buffer, the speech was lost from both the text and the history. `stop()` now waits out an in-flight handoff (4 s, joins included) before finalizing, and a receiver that outlives the wait is reported as a lost chunk, never as kept.
- **Insertion cannot land in a foreign window.** The selection read is skipped while the modifiers are still held, the foreground window is compared again right before the keystroke, a clipboard holding files or images is never restored with an empty text write, and a paste under a held combo reports `RESULT_COPIED`.
- **A failed model check no longer says "up to date".** An offline pass leaves the previous state and offer alone and writes no check time; "Not now" clicked during a pass is not overwritten; a rollback that cannot remove an open folder keeps the weights and reports the error.
- **A hand-edited config cannot crash the app.** Config saves are serialized and use a unique temp name, a locale that is not an object of strings falls back to English, take limits written as strings are coerced, an unusable hotkey rolls back to the default with a log line, a hook command with an unbalanced quote returns False with a status line, the pipe returns exactly one line per read, and a live idle service keeps its status file fresh.
- **The dictionary and the text rules keep what was confirmed.** The corrections store evicts its oldest pair instead of dropping the new one, a confirmed pair replaces the old entry, a profile term without a replacement inherits the global one, dictionary matches are NFC-normalized and attributed by the matcher, snippets over the limits are refused instead of cut, a dot inside a two-letter abbreviation ("i.e.", "e.g.") no longer starts a sentence, and the last list item keeps its mark.
- **Updates, the installer, the tray and the MCP tool keep their promise.** The install timeout kills the whole process tree and the install marker decides the outcome; an update keeps a configured CT2 folder or a cached Hugging Face model without downloading the catalog default; the three tray items now carry a `Menu`, so pystray draws the submenus; the MCP transcribe tool writes no sidecar, so a second run over the same source cannot fail.

## 0.5.11 — 28 November 2026

### Fixed
- **A cancelled take leaves nothing in the next one.** After a long continuous take was cancelled, the background recognizer kept appending its finished pieces to the shared state, so the next take could insert words from the cancelled phrase. The pieces now belong to their take: only the worker of the running take updates the panel's live text, and the ready signal goes back to the recorder that produced the piece.
- **The local API token never leaves the host.** With `HTTP_PROXY` set, or a proxy named in the environment, the loopback request could go out through it with the token in the header. The request now always goes straight to `127.0.0.1`; a regression test sets a dead proxy and still gets a 200 from the local stand.
- **Privacy mode hides the draft.** With the eye on, the panel still showed the recognized draft: only the live text was replaced by the privacy hint. The draft is now drawn through the privacy check both when it appears and when the eye is toggled, and the text comes back when the mode is off.
- **Settings, onboarding and doctor open with the panel off.** With `hud: false` the tray items wrote flags only the HUD could read, so the windows never opened and the panel could not be brought back. The first such request now raises the panel on demand, once, from any thread.
- **The log holds no dictated text from the repetition flag.** The reason for a repetition flag included the first 60 characters of the phrase, so a repeated phrase left dictated text in the log even though the README promises otherwise. The reason now carries only the compression ratio and the length of the text.

## 0.5.10 — 28 November 2026

### Fixed
- **The recording cues are heard on every take.** The cue used to play before the capture stream opened; on many devices that opening cut the 160 ms tone to a 40 ms click, so the start and stop beeps seemed to fire at random — about one take in five to ten. The start cue now plays after the microphone stream is open and the device has settled, both cues run on a dedicated player thread so the hotkey never waits on the output device, and a playback that fails is written to the log, with the old beep kept as the fallback. The checkboxes and their defaults are unchanged.

## 0.5.9 — 28 November 2026

### Fixed
- **The recording cues are audible.** The start and stop checkboxes on the Recording tab were on by default but silent on laptops: the cue used `winsound.Beep`, which drives the PC speaker rather than the sound card. The cues are now short two-note WAVs played through the default output device — rising for the start, falling for the stop — so they are heard in speakers and headphones; when playback is unavailable the old beep remains as a fallback. The checkboxes and their default are unchanged.
- **Invented subtitle credits are cut.** The stop list now knows the "thanks for the subtitles <name>" family and close credits in Russian and English — "captions by", "subtitles provided by", the feminine forms and the translation variants. The tail guard cuts such a line together with the name and everything after it when the VAD, the word duration and the tempo do not support speech; a phrase really said aloud keeps its place.

## 0.5.8 — 28 November 2026

### Fixed
- **A long take keeps the words before an invented ending.** The 0.5.7 guard read the take's last 20 words but used the phrase's position in that window as if it were the position in the whole take. On a take longer than 20 words the cut started a window too early and real words before the invented line disappeared with it. The position is now carried from the window back into the take; a 25-word regression take keeps every word before the phrase. Short takes and the rule that keeps a spoken phrase are unchanged.

## 0.5.7 — 28 November 2026

### Fixed
- **An invented ending hidden inside real speech is cut too.** The 0.5.6 guard read only the last segment and kept a stop phrase whenever its word timestamps overlapped detected speech, so a short take where the model continues itself could still carry the invented line into the text. The guard now reads the take's words as one stream across segments and cuts from the phrase's first word through the end: a phrase split between segments, a phrase before a final punctuation-only segment, and a take without word timestamps in silence are cut. A phrase stays only when the VAD hears speech under the tail, its own words each last a plausible time, and the take is not faster than a person can speak; a text-only segment in real speech is left alone. The log names the phrase and its time span, never the dictated text.

## 0.5.6 — 28 November 2026

### Fixed
- **An invented ending is cut from the take.** Whisper sometimes appends a boilerplate line it never heard — most visibly a "to be continued" line — after the last word, and the stop list alone kept it whenever the phrase sat in a segment with real speech. The final dictation pass now checks the trailing stop phrase against the take's own audio through the VAD: when the phrase's words overlap less than 0.15 s of detected speech, the phrase and everything after its first word are cut from the segment — text, word list and subtitle cues together. A phrase the person really said keeps its place; a take without word timestamps or with a failing VAD is left untouched. Partial previews and file transcription are unchanged.

## 0.5.5 — 27 November 2026

### Added
- **Whisper model updates by consent**: a background check every 24 hours compares downloaded models with Hugging Face; a newer revision is offered on the Model & language tab with Update / Not now, one tray notification and a manual check button. The update runs only on your click while the service is idle; the previous revision is kept on disk as `previous-<model>-<revision>` for a no-download rollback, and any failure restores the previous folder and the working model. Offline, dictation is unaffected.

## 0.5.4 — 27 November 2026

### Fixed
- **"Open" works before the first recording**: the "Open" button next to the recordings folder
  creates the folder with the same rule a take uses before handing it to Explorer, so it works
  on a clean setup right away; the "Could not open the recordings folder" message now appears
  only when the folder genuinely cannot be created (a blocked path, an access denial).

## 0.5.3 — 27 November 2026

### Added
- **The system-audio recordings folder is a setting.** The Recording tab shows the folder
  system-audio takes are written to, with the active path, and offers "Change…" (folder picker),
  "Open" and "Default" (`Documents\VibeForma\Recordings`). An unusable folder is rejected with a
  localized message before a take starts; the WAV, TXT and SRT of a take land in the chosen folder.

### Fixed
- **A busy clipboard no longer eats the phrase.** The copy of the recognized text retries
  for a short moment when another program holds the clipboard and, if it still fails, ends
  the insert with an explicit error status; the text stays in the history for a manual
  re-insert.
- **Holding `Esc` cancels once.** Autorepeat presses no longer spawn dozens of parallel
  cancel threads; the watcher keeps a single cancel in flight.
- **Recording stops safely and the sound monitor comes back.** Stopping no longer races the
  audio writer; the live system-audio monitor revives after a device failure and partial
  failures are reported honestly.
- **Hand-written hotkey aliases start the service.** `control+alt+space` or `win+escape` in
  `config.json` are normalized through one shared keymap.
- **The installer survives Cyrillic and special-character paths**, reads child output as
  UTF-8, expands `~/VibeForma` to the home folder, guards locale placeholders and gives
  CUDA driver mismatches their own hints.
- **A failed update rolls back to the old installation**: the previous marker is snapshotted
  into the backup, the backup survives a failed restore, and the venv is rebuilt from the
  restored requirements.
- **Uninstall finds shortcuts at odd paths**: `-like` wildcard metacharacters are escaped.
- **A failed model switch keeps the previous model**: the replacement loads before the running state is replaced, and a failed load leaves the previous model dictating.
- **The hotkey survives heavy load**: handler work moved off the low-level hook thread into a worker with a queue — Windows no longer silently removes a slow hook mid-use.
- **A broken config.json no longer stops the service**: a non-dictionary config (`null`, a list) reads as the defaults instead of crashing the start with a TypeError.
- **The installer log moved out of the target folder**: written to `%LOCALAPPDATA%\VibeForma\logs` with the handle closed before cleanups, so a failed install does not block retries or uninstalling.

### Changed
- CI measures coverage on a Python matrix (3.10–3.14) with a threshold; root modules are
  covered by strict mypy; the installer stays a thin entry under 400 lines.

## 0.5.2 — 26 November 2026

### Fixed
- **Insertion no longer races the hotkey.** VibeForma waits for `Ctrl+Alt+Space` to be
  released before pasting, re-checks the target window, and leaves the text on the
  clipboard as the manual fallback when the wait times out; the previous clipboard is
  restored after a successful paste again.

## 0.5.1 — 26 November 2026

### Added

- **A system-audio take is recorded to files.** With the sound source set to **System audio**, the take is written as a 16-bit, 16 kHz mono WAV into the recordings folder — `Documents\VibeForma\Recordings` by default, a date subfolder, the file named by the take's start time — and on stop TXT and SRT are queued beside it. The path appears on the panel's status line for the whole take, and a notification repeats it. Nothing is inserted, and dictation history and statistics stay untouched. A folder that cannot be written is reported before the take starts. Live subtitles and the 30-second capture buffer are unchanged.
- **A take clock on the panel.** A monospaced clock sits in a fixed-width column left of the level bar and appears only during a take. A microphone take with a limit (`continuous: false`) counts down to `max_record_s` with a minus sign and turns amber under 30 seconds and red under 10; continuous dictation and a system-audio take count elapsed time in neutral color. Hovering says which time it shows, and the digits never shift the line below.
- **Recognition quality presets.** **Settings → Recording** gains **Recognition quality** right under the sound source: **Normal (recommended)** — beam 5 with the 0.0 → 0.2 temperature fallback; **Accurate** — beam 10 at temperature 0, slower; **Fast** — beam 1 at temperature 0, quicker but weaker on a complex phrase. The choice is stored as `quality_preset` and read when the final dictation pass starts, so a saved change applies to the next phrase without a restart. It is the only quality control of that pass: there is no separate temperature setting. File transcription and live subtitles keep their own settings.
- **Local model folders.** **Settings → Model & language** lists CT2 model folders with their name, path and a validity mark, and marks the current one. **Add folder** refuses a folder without `model.bin`; **Use** switches through the existing progress dialog, and a failed switch keeps the model that was in use; **Remove from the list** deletes only the record and never a file; **Return to the built-in** selects a catalog model again. The list lives in `config.json` as `model_folders` (absolute paths, up to 20), survives a restart, and a manual path in `model` keeps working.
- **A saved model folder survives a switch.** With `model_keep_old: false` only downloaded models inside `models\` are deleted. A folder you added is never a deletion target: an absolute path, a `..` step, another drive or a link leading outside is refused.
- **"Recognize more precisely" for one history entry.** The history window offers the button for exactly one selected entry whose WAV is still on disk; without the sound it stays disabled with the reason. The pass decodes the WAV again in the background with beam 10 at temperature 0 while the table stays usable, and replaces the entry's text and confidence. A failed, empty or unreadable pass leaves the entry as it was.
- **A complete uninstall.** `uninstall.cmd --remove-data` removes what the installer and the application created — the `vibeforma\` package, `mcp.cmd`, the requirements files, history and its sound, statistics, `status.json`, `location.json`, corrections, the top-level `.py` files and `.venv` — and leaves the folder ready for a fresh install. `--keep-data` keeps models, configuration, logs, history, statistics and corrections; files that belong to you stay and are named on screen.

## 0.5.0 — 25 November 2026

### Added

- **Live subtitles for system audio.** With the sound source set to **System audio**, the panel shows the last one or two phrases while a film, a video or a call plays. Nothing is inserted into the active window, and the same hotkey stops the take. A partial covers the last 10 seconds and refreshes at most every 4 seconds; the capture buffer is capped at 30 seconds, so a take can run for hours without growing. On music an invented phrase can still reach the plate: a live partial carries no engine readings, so only a short stop list and a repetition loop are filtered.
- **"Recognize more precisely" for a doubtful draft.** When the final pass ran at a temperature above zero or the phrase looks uncertain, the panel offers **Recognize more precisely**: the same recording is decoded again with beam 10 at temperature 0 and replaces the draft. **Restore previous** returns the exact earlier text and highlighting. A confident phrase does not get the button. A long doubtful take offers it when history audio is on, because the whole recording is needed.
- **Text cleanup, off by default.** With `text_cleanup` on, numbers and dates are written as digits for Russian and English (through wetext), filler words — "эээ", "ну", "как бы", "um", "you know" — are removed where it is safe, and a capital letter starts the text and every sentence. Punctuation still comes from Whisper. Protected fragments — `snake_case`, `camelCase`, dotted paths, URLs, e-mail addresses, Windows paths and text in backticks — stay byte for byte. There is no settings tab yet; the key lives in `config.json`.
- **Continuous dictation without the 120-second cap.** `continuous` is on by default. A long take is cut at a pause of 400 ms after at least one second of speech, or at 30 seconds with the last 300 ms carried into the next chunk. Chunks are recognized by the final pass, joined without repeated words at the seams and inserted once. With `continuous: false`, `max_record_s` stops a phrase as before.
- **Dictionary terms reach every window.** Terms now go through the engine's `hotwords` parameter on every 30-second window, not only into the first prompt. The target form is used, and up to 223 tokens are selected by correction frequency instead of an alphabetical cut. The same path serves dictation, live partials and file transcription.
- **Application profiles.** `app_profiles` binds a dictionary and snippets to a process name and/or a window-title fragment. The profile is chosen by the window that will receive the text, overlays the global dictionary and snippets without duplicates, and is edited in **Settings → Dictionary** (up to 50 profiles).
- **Voice actions.** The list `actions` runs a command through `hook_command`, switches the model, or starts an external agent when a whole phrase matches. Matching comes after the dictionary and snippets; a triggered action is not inserted as text; a failed command still inserts the phrase and writes the exit code to the log.
- **History with sound, and retranscription of the last record.** `history_audio` keeps a 16-bit WAV of each dictation in `history_audio/` next to `history.jsonl`. The folder is capped at 200 MiB, the oldest file goes first, and deleting a record deletes its WAV. **Tray → Retranscribe last** asks for a prompt, can use another model and puts the new text in the panel draft.
- **Punctuation presets for all 26 menu languages.** Every language in the recognition menu now has its own prompt preset with punctuation and capitalization guidance, written in that language.
- **A language hint.** When the pinned language scores below 50% and another language scores at least 50%, the panel shows "looks like X (..%), Y selected (..%)" for 20 seconds. The pinned language does not change.
- **A model from a folder.** `model` accepts a path to a converted CT2 folder. VibeForma loads it with `local_files_only`, checks `model.bin`, `config.json`, `tokenizer.json` and the vocabulary, and refuses a broken folder with a named error instead of downloading a different model.
- **The batched path is guarded like the sequential one.** A batched segment over the thresholds is re-decoded sequentially on its own slice of the block; a warning names the segment, and the replacement passes the same post-filter. A 600-second block seam carries the last 200 characters of the previous block, so a name given in the first block survives the second one; the prompt does not grow.
- **Context for the next phrase, off by default.** With `dictation_context` on, the tail of the previous phrase (160 characters) and the text selected in the target window (up to 400 characters) go into `hotwords`, so names are spelled the same way.
- **A hallucination guard.** A stop list of typical invented phrases in Russian and English, a `no_speech_prob` threshold of 0.6, a compression-ratio check of 1.35 on non-speech and a 2-second silence threshold drop invented text on silence and music before it reaches the panel or the transcript. A loop the engine reads as speech is kept with a warning.
- **Confidence is kept.** Every segment carries `avg_logprob`, `compression_ratio`, `no_speech_prob` and `temperature`; every word carries `probability`. JSON and `verbose_json` publish them. A doubtful phrase stays in the panel draft with its doubtful words underlined instead of being pasted blindly; **Insert** still pastes it.
- **The agent contract carries the engine.** `/jobs`, `/v1/audio/transcriptions`, the CLI and the MCP tools accept `prompt`, `word_timestamps` and `clip_timestamps` and report the values applied. `verbose_json` follows the OpenAI schema with segment readings and a top-level `words[]` with `probability`.
- **Subtitle cues follow sentences.** SRT and VTT are cut by word timings: a sentence end or a pause of 0.6 seconds closes a cue, and a seam between engine windows no longer splits a sentence. Without word timings the previous behavior stands.

### Fixed

- **Word timings no longer fail a file.** An `IndexError` from `find_alignment` in faster-whisper 1.2.1 is caught per block; the block is retried without word timestamps, the warning is logged, and segments already emitted are not repeated.

### Limits

- **Silero punctuation is not included.** The model is licensed CC BY-NC-SA 4.0 (non-commercial); the decision is recorded in ADR 0001. Punctuation stays with Whisper, numbers with wetext.
- **A live subtitle can invent text on music.** A live partial has no `no_speech_prob` or compression ratio, so only a short stop list and a repetition loop are filtered.
- **The system-audio mode does not write a file yet.** A system take feeds live subtitles and is not saved as a transcript; file output for it is planned for a later release.
- **Text cleanup has no settings tab yet**, and it does not convert a small single numeral outside a recognized phrase: "пять рублей" stays words.
- **Continuous dictation has a memory guard.** If recognition falls behind and the buffer reaches 240 seconds, the buffered backlog is dropped with a warning in the log. It is not the old phrase cap: `max_record_s` stays out of the way while continuous dictation is on.

## 0.4.5 — 24 November 2026

### Added

- **An AI agent can use the local transcriber over MCP.** `app\mcp.cmd` starts a stdio MCP server that finds the running service through `location.json`, reads the token from `config.json` and offers three tools: `vibeforma_capabilities`, `vibeforma_transcribe_file` and `vibeforma_job_status`. Transcription queues the file through `/jobs` and returns the text when the job finishes. No listener is added and the requests are pinned to `http://127.0.0.1` with redirects refused.
- **Settings show the connection facts.** The new section **AI and automation** displays the loopback endpoint, the MCP launcher and two copy buttons: the key and a ready connection block for a local AI client. The key itself stays in `config.json`.

## 0.4.4 — 24 November 2026

### Added

- **The release archive is verified before anything is unpacked.** The app downloads `SHA256SUMS` together with the release zip, checks the hash and hands the verified local files to the bootstrap through `VIBEFORMA_UPDATE_ZIP` and `VIBEFORMA_UPDATE_SUMS`, never through the command line. `install.ps1` verifies the archive on its own download path too, and a missing sums file, a missing line or a mismatch stops the install before unpacking.
- **Updates wait for file work.** An update is deferred while a recording is in flight or a file job is unfinished — a single file or a folder batch; in `auto` mode it retries by itself once the work completes. The deferred text and the notification name the recording or transcription.
- **Release notes come from the changelog.** The release workflow writes the current version's section into `RELEASE_NOTES.md` and attaches it as the GitHub release body, so a release is never published empty.

### Changed

- **A source checkout says so.** Running from a git checkout (a `pyproject.toml` beside `app/`, no install marker) shows a clear `source_checkout` state instead of installing a release zip over the sources; an installed copy updates as before.
- The updates documentation page describes the job-aware deferral and the checksum check before unpacking.

### Fixed

- **A failed relaunch no longer tears the service down.** The service shuts down only after the new process really started; when the spawn fails it keeps running and reports a failed install, and the interpreter is looked up in the installed copy and then in the parent dev clone.

## 0.4.3 — 23 November 2026

### Added

- **The update check is always in sight.** The settings window header carries the running version and a **Check for updates** button next to it on every page. A click checks GitHub and answers right in the window: the latest version, an available release with **Download** and **Later**, a network failure, or a request to wait while a recording finishes. **Download** runs the same installation command as before and restarts the app; **Later** dismisses the offer until the next check. The duplicate check button at the bottom of the System page is gone; the update toggles stay.

## 0.4.2 — 23 November 2026

### Fixed

- **Rare 10–20 s waits before the final text are gone.** A live partial now reads only the last 10 seconds of the take and decodes greedily at one temperature, so it no longer holds the engine lock for the whole growing buffer. The final dictation pass keeps beam 5 and a two-step temperature fallback (0.0 and 0.2) instead of six steps. Each partial's duration is logged: above 2 s as `Slow partial`, otherwise at debug level. File mode keeps its full temperature fallback and its behavior is unchanged.

## 0.4.1 — 23 November 2026

### Added

- **System audio capture.** With `"audio_source": "system"` in `config.json`, the hotkey records what the computer plays instead of the microphone, and the same hotkey stops the take. The default output is captured through its WASAPI loopback — Bluetooth, USB and HDMI outputs included, not only the on-board jack — so a YouTube video or a film can be transcribed. Silence auto-stop and live partial text are off in this mode; `max_record_s` still applies. If the loopback is unavailable, a clear notification appears instead of an empty result. The **Sound source** switch (Microphone / System audio) is on the Settings window's Record tab.
- **An audio device refresh.** When Windows re-creates an audio endpoint while the service runs, the cached device table is re-read once and the same capture plans are retried, so a 48 kHz WASAPI take comes back without restarting the application. The log line now names the host API (`api=Windows WASAPI`) next to the device and rate.

### Changed

- **The speech band is kept whole.** The resampler from a device rate to 16 kHz now uses 127 taps with a Kaiser beta of 10 instead of 25/8: flat to 6 kHz, aliases from 9 kHz suppressed (previously a 9 kHz tone folded to 7 kHz at -13.7 dB).
- **The VAD keeps the beginning of a phrase.** `speech_pad_ms` grows from 30 to 400 and `min_silence_duration_ms` from 250 to 1000, so the first word and the closing punctuation survive in both dictation and file mode.

## 0.4.0 — 22 November 2026

### Added

- **Folder batches.** **Tray → Transcribe folder…** or `--transcribe-folder <dir>` queues every supported file in a folder, top level by default and `--recursive` for subfolders. Outputs land beside each source or mirror the tree under `--out`; an existing output is skipped unless `--force`; one bad file is recorded and the rest continue; cancel stops the current file and the queue. The CLI prints a JSON summary and exits `4` when the folder has nothing to transcribe.
- **A live progress strip** in the panel for a single file and a batch: a moving bar, the current file name, its percent, the batch counter `N/M — P%`, distinct queued/running/paused/done/error states and the error of one file while the batch goes on. A finished result hides after 8 seconds.
- **Batched inference for long files.** Files at or above 60 seconds run through `faster_whisper.BatchedInferencePipeline` on the same loaded model, in 600-second blocks, with the same language, VAD, prompt and anti-hallucination settings. The keys `file_batched` (default `true`) and `file_batch_size` (default `8`, kept within 1–16) control it. On the project's test machine a 660-second MP4 ran 5.2× faster than the sequential path; if the batched path fails, the job falls back without duplicates.
- **Focus-change safeguard.** A hotkey dictation that finishes in another window keeps the text in the panel draft with its insert, correct, copy, dictionary and cancel actions when `confirm_focus_change` is on, and goes to the clipboard when it is off.

## How to read version numbers

VibeForma uses `major.minor.patch`:

- **patch** — fixes and small behavior changes;
- **minor** — new features;
- **major** — a breaking change, not planned yet.

Release notes name the user-facing changes; internal refactors may appear only in the commit history.

## Where to go next

- [Roadmap](/roadmap/) — what comes next, without dates.
- [Updates](/updates/) — how a release reaches your machine.
- [Known issues and limitations](/known-issues/) — the current boundary.
- [Development](/development/) — the repository and the build.
