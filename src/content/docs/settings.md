---
title: Settings
description: The eleven sections of the VibeForma settings window, how changes are applied, and what Reset keeps.
---

The settings window has a sidebar with eleven sections. Each section has a heading and a one-line description; switches are used for on/off options, and the Save/Cancel footer stays pinned to the bottom.

Open it from the tray menu or from the panel. Changes apply to the running service without a restart.

![The Recording tab of the settings window.](../../assets/docs/app/settings-record-en.png)

*Settings → Recording: pauses, streaming, the phrase limit and sound.*
## The eleven sections

### 1. Recording

The input device, the dictation mode and the timing of a phrase:

- microphone device — the device list, the system default and a saved device that is gone kept under its own name, right after the audio source; since 0.5.14 the row lives here, not on the System tab;
- sound source — microphone or system audio; a system take feeds live subtitles, is recorded to a WAV and gets TXT and SRT beside it;
- system recordings folder — the field shows the effective path and the **Change…**, **Open** and **Default** buttons act on it; WAV, TXT and SRT go to this folder in a date subfolder, and **Default** returns to `Documents\VibeForma\Recordings` (`system_recordings_dir`, empty means the default);
- recognition quality — **Normal (recommended)**, **Accurate** or **Fast**; the preset sets the search width and fallback of the final dictation pass, and there is no separate temperature setting;
- hold-to-talk or toggle;
- silence before a phrase ends — `silence_ms`, default 2000;
- maximum phrase length — `max_record_s`, default 120 seconds; it applies when continuous dictation is off;
- partial transcription interval — `partial_every_s`, default 1.5 seconds;
- start and end beeps;
- paste method — `Shift+Insert` or `Ctrl+V`;
- clipboard restoration;
- exclusion from Windows clipboard history;
- whether notifications show the text.

### 2. Keyboard shortcuts

The editable dictation hotkey and the fixed list of every other key the app listens to. The full table is on [Keyboard shortcuts](/hotkeys/).

Changing the hotkey is protected: an invalid combination is not saved, the new listener starts before the old one stops, and a failure keeps the previous combination with a visible notification.

### 3. Model and language

The engine and its model are one block: the tab shows a Whisper list and a GigaAM list, marks the model each engine will use, and lists the others with their size. The settings header carries the active engine and its model in a plate in the middle of the window, and under the name it says which device that engine really uses and which language is pinned — `CPU · Russian` on GigaAM, `CUDA float16 · Russian` on Whisper. The device line asks the runtime that computes: torch for GigaAM, CTranslate2 for Whisper, so a CPU-only torch build never hides a GPU Whisper.

- the dictation engine — **Whisper** (the default and the primary engine) or **GigaAM** (`engine`); the current one is marked, an unavailable one names the reason, and the switch runs in the background. For Russian dictation GigaAM is the second engine to try: it is made for Russian and English, and Multilingual-v2 adds 21 languages; dictation, files and the local API all run on the active engine;
- the GigaAM model — `v4_rnnt` (more accurate), `v4_ctc` (faster) or `multilingual_v2_rnnt` (21 languages) (`gigaam_model`); a failed switch rolls back to the previous name and names the reason — a download failure with its own notice — and the model that was working stays in place;
- the recognition model: `large-v3`, `large-v3-turbo`, `medium`, `small` — or a path to a converted CT2 folder; when `external_asr_url` is configured, the Whisper slot stays unlocked and labeled `Whisper — VoiceStudio (127.0.0.1:3900)` even with an empty local `model`, accompanied by a status banner and an **Open Connection…** jump button;
- local model folders — a list of CT2 folders with their name, path and validity, **Add folder**, **Use**, **Remove from the list** (the record only, never the files) and **Return to the built-in**; the list is `model_folders`, up to 20, and the current folder is marked;
- the recognition language: one of 26 codes on Whisper, fixed, no automatic detection; a hint names a likely other language when the pinned one looks wrong; under GigaAM the menu offers exactly the chosen checkpoint's set, and a fixed language outside it rolls back to Whisper with a notice;
- personal terms (`hotwords`) that go into every 30-second recognition window;
- whether the previous model is kept on disk after a switch — a folder you added is never deleted by a switch.

One model per engine stays on disk and two in total: choosing another one downloads it when the slot is free, and a third is refused with `slot_taken`, the model that occupies the slot and what to delete. Deleting frees the slot; the model dictation is using cannot be deleted before the engine is switched, and models downloaded before this release beyond the pair are listed separately as other models on disk.

Changing the model opens a progress dialog with four phases: **download → load → remove → done**. If a dictation is running, the answer is "busy". A failed download or switch rolls back or keeps the model that was in use. A model path is loaded from the folder with `local_files_only`; a folder without `model.bin`, `config.json`, `tokenizer.json` or the vocabulary is refused with a named error instead of downloading another model. A folder added to the local list is refused at once when `model.bin` is missing. Details: [Models and languages](/models/). With GigaAM as the dictation engine the Whisper list, the local model folders and the model-update rows stay usable: the local folders and model updates cover Whisper files and history re-recognition.

### 4. Dictionary

Term → replacement pairs, up to 500, with import, export and a preview. Learning from corrections is offered here after the same correction repeats. The same tab has application profiles: a dictionary and snippets bound to a process name and/or a window-title fragment. Details: [Dictionary](/dictionary/).

### 5. Snippets

Spoken trigger → prepared text, up to 500 pairs, with import, export, preview and validation. Details: [Snippets](/snippets/).

### 6. History

The opt-in record of the last 100 dictations: the table, search, filters, selection, deletion and the switches below the table. Sound is a separate key, `history_audio`, and has no switch here yet. Details: [History](/history/).

### 7. Statistics

Counters of dictations, words, characters and seconds per day, totals and the last 30 days, with a reset that asks for confirmation. Only numbers are stored. Details: [Statistics](/statistics/).

### 8. Appearance

The panel's transparency (`hud_alpha`), automatic growth (`hud_autogrow`), whether privacy mode starts enabled (`hud_privacy`), and showing or hiding the panel. Details: [Panel, tray and autostart](/interface/).

### 9. Connection

The local HTTP API switch and port, the common `/v1` and pinned `/whisper/v1` and `/gigaam/v1` addresses, the MCP launcher and copy buttons (using content-based padding so Cyrillic labels do not clip), **External ASR (VoiceStudio)** (`external_asr_url`, token, model alias, connection check and safe local Whisper duplicate removal), **Smart text cleanup via AI (OpenCode)** (shown as a collapsed setup card when disabled, with `opencode_enabled`, `opencode_model`, `opencode_mode`, `opencode_min_words`, `opencode_voice_rewrite`, `opencode_style_file`, timeout, vocabulary toggle, custom prompt and connection check), **Dictation with pointer & screenshot** (`annotate_hotkey`, `annotate_use_opencode_vision`, `annotate_dir`), and the **Output transform preview** (`dictionary → rules → snippets → cleanup → opencode`) to test a sample phrase without recording audio. Details: [Local API](/local-api/), [Models and languages](/models/) and [Settings reference](/settings-reference/).

### 10. Meetings

Opt-in dual-stream call recording without a bot (shown as a collapsed setup card when disabled). Captures your microphone (**You**) and system audio via WASAPI loopback (**Them**), displays live start/stop controls and a transcript viewer, exports Markdown/SRT/VTT, configures retention (`24h`/`7d`/`30d`/`forever` moving expired meetings to `_trash/`), selects the notes writer (`local`/`opencode`/`off`), and offers opt-in raw WAV recording (`meetings_save_audio`). Regular dictation always takes priority.

### 11. System

Autostart, update checks and their interval, the manual **Check now** action, the logs folder, diagnostics, and the application version. The microphone row sits on the Recording tab, and the local API block moved to Connection.

## Options that live in config.json only

Some options in this release have no control in the window yet. They are read from `config.json` when the service starts:

| Key | Default | What it does |
|---|---|---|
| `continuous` | `true` | Splits a long take at pauses or every 30 seconds instead of stopping at `max_record_s` |
| `dictation_context` | `false` | Adds the previous phrase and the selected text to the next dictation's `hotwords` |
| `text_cleanup` | `false` | Converts numbers and dates, removes filler words and fixes capitalization |
| `history_audio` | `false` | Keeps a WAV of each dictation and enables **Retranscribe last** and per-entry re-recognition |
| `actions` | empty | Spoken phrases that run a command, switch the model or start an agent |
| `annotate_output` | `"clipboard"` | `"clipboard"` pastes the annotated image via Win32 `CF_DIB` with zero leftover files; `"file"` saves PNGs with dual pruning (`annotate_max_files: 50`, `annotate_max_age_days: 7`) |
| `opencode_state_dir` | empty | Custom folder for OpenCode `service.json` discovery |

## Window behavior

| Behavior | Detail |
|---|---|
| Quick jump | `Ctrl+K` opens the global quick-jump bar with clickable hits across all tabs and settings |
| Search | `Ctrl+F` focuses the search field |
| Save | `Ctrl+S` saves without closing the window; confirmation appears in place |
| Close | `Esc` closes the window |
| Reset | Restores default settings; the model, dictionary and history are kept |
| Geometry | The window is sized once from the tallest tab, limited to the screen and centered |
| Scrolling | Each tab scrolls with a dark scrollbar when needed |
| Tables | History and statistics fill the panel without scrolling the page |
| DPI | Window and panel sizes scale with the display DPI factor, so 150% scaling stays readable |
| Corners | Rounded corners and a dark title bar through DWM |

## What applies live

These changes reach the running service immediately:

- silence duration;
- streaming interval;
- maximum recording length — `max_record_s`, used when continuous dictation is off;
- recognition quality preset — it is read at the next final dictation pass;
- panel transparency and autogrow;
- beeps;
- hotkey;
- input device;
- autostart;
- paste method.

Changes that need to load or remove a model (switching models) run through the progress dialog and are not instant.

## Reset

**Reset** returns the settings to their defaults. It does not delete:

- the selected model;
- the dictionary;
- the history.

Statistics reset is a separate action on the Statistics tab and asks for confirmation.

## Where to go next

- [Settings reference](/settings-reference/) — every setting, its key and its default.
- [Models and languages](/models/) — choosing a model.
- [Dictation](/dictation/) — the effect of the recording options.
- [Files and locations](/files-and-paths/) — where settings are stored.
