---
title: Settings reference
description: Every VibeForma setting by section — key, default, values and effect.
---

This page lists the settings the 0.6.9 source and documentation name explicitly. A UI setting without a documented key still lives in `config.json`, but this page does not invent a key name for it.

Defaults are the values a fresh installation writes.

<a id="recording"></a>
<a id="record-source"></a>
<a id="record-folder"></a>
<a id="record-quality"></a>
<a id="record-pauses"></a>
<a id="record-sound"></a>

## Recording

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Input device | `input_device` | empty | a device-name fragment | The microphone VibeForma captures. The row lists the devices, the system default and a saved device that is gone under its own name, and since 0.5.14 it sits on the Recording tab right after the audio source. |
| Sound source | `audio_source` | `microphone` | `microphone`, `system` | `system` captures the default output through its WASAPI loopback, feeds live subtitles and writes the take to a WAV with TXT and SRT beside it. |
| Recognition quality | `quality_preset` | `normal` | `normal`, `accurate`, `fast` | The final dictation pass: `normal` — beam 5 with a 0.0 → 0.2 temperature fallback; `accurate` — beam 10 at temperature 0; `fast` — beam 1 at temperature 0. Read at the next final pass, so saving applies without a restart. An old config without the key and an unknown value read as `normal`. File transcription and live subtitles keep their own settings; no separate temperature key exists. |
| System recordings folder | `system_recordings_dir` | empty | a folder path | **Settings → Recording**: where a system-audio take writes its WAV, TXT and SRT. The field shows the effective path, **Change…** picks a folder and **Default** returns to `Documents\VibeForma\Recordings`; an empty key follows the Documents folder. A date subfolder is created per day. A folder that cannot be written is reported before the take starts. |
| Hold to talk | `hold_to_talk` | `false` | `true` / `false` | `true` — hold the hotkey while speaking; `false` — press to start and stop. |
| Continuous dictation | `continuous` | `true` | `true` / `false` | No phrase cap: a take is cut at a pause of 400 ms after 1 s of speech or every 30 s, and inserted once. `false` restores `max_record_s`. If recognition falls behind and 240 s accumulate, the buffered backlog is dropped with a log entry — a memory guard, not a phrase limit. |
| Silence before the phrase ends | `silence_ms` | `2000` | milliseconds | How long a pause ends the phrase. |
| Maximum phrase length | `max_record_s` | `120` | seconds | A hard stop for a long phrase, used when `continuous` is off. |
| Partial transcription interval | `partial_every_s` | `1.5` | seconds | How often partial text is streamed to the panel. |
| Start beep | `beep_on` | — | `true` / `false` | A sound when recording starts. |
| End beep | `beep_off` | — | `true` / `false` | A sound when recording stops. |
| Paste method | `paste_method` | `Shift+Insert` | `Shift+Insert`, `Ctrl+V` | How the text is inserted. |
| Restore clipboard | `restore_clipboard` | on | `true` / `false` | Return the previous clipboard about one second after insertion. |
| Exclude from clipboard history | `clipboard_exclude_history` | on | `true` / `false` | Mark dictated text as excluded from Windows clipboard history and cloud clipboard. |
| Notify with text | `notify_text` | `false` | `true` / `false` | Show the dictated phrase in a notification instead of only the character count. |

## Keyboard shortcuts

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Dictation hotkey | `hotkey` | `Ctrl+Alt+Space` | a key combination | Starts and stops dictation. |
| Screenshot annotation hotkey | `annotate_hotkey` | empty | a key combination | Optional global toggle for 2-step screenshot & drawing dictation; empty leaves it on the HUD pencil button and tray menu. |
| Other keys | — | fixed | — | `Esc`, `Ctrl+Enter`, `Shift+Insert`, `Ctrl+K`, `Ctrl+F`, `Ctrl+S`, `Delete`, `Ctrl+A` are fixed. |

## Model and language

The engine and its model are one block: the tab shows a Whisper list and a GigaAM list, marks the model each engine will use, and lists the others with their size. The settings header puts the active engine and model in a plate in the middle, with the device that engine really uses and the pinned language under the name (`CPU · Russian` on GigaAM, `CUDA float16 · Russian` on Whisper; the line asks torch for GigaAM and CTranslate2 for Whisper).

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Dictation engine | `engine` | `whisper` | `whisper`, `gigaam` | The engine that dictates. `whisper` is the primary engine and the default. `gigaam` is the second engine — Russian and English on the v4 checkpoints, 21 languages on Multilingual-v2 — with the same switch in the tray's **Engine** submenu; the current engine is marked and an unavailable one names its reason. Dictation, files and the local HTTP API run on the active engine; history re-recognition uses it on a GigaAM-only install and Whisper where it is installed. |
| GigaAM model | `gigaam_model` | `v4_rnnt` | `v4_rnnt`, `v4_ctc`, `multilingual_v2_rnnt` | `v4_rnnt` is more accurate, `v4_ctc` faster, and `multilingual_v2_rnnt` covers 21 languages; a failed switch rolls back to the previous name. The weights are 464 MB for a v4 checkpoint and 1.57 GB for Multilingual-v2, downloaded into `models\gigaam` with a progress window and Cancel; later loads are offline. One GigaAM model lives on disk. |
| Model | `model` | `large-v3-turbo` | `large-v3`, `large-v3-turbo`, `medium`, `small`, or a path to a CT2 folder | The active Whisper model. A folder is loaded with `local_files_only`; a broken folder is refused instead of downloading another model. When `external_asr_url` is set, the Whisper slot stays unlocked and labeled `Whisper — VoiceStudio (127.0.0.1:3900)` even if local `model` is empty. One Whisper model lives on disk, and the pair with GigaAM is at most two models in total. |
| Local model folders | `model_folders` | empty | up to 20 `{name, path}` records | CT2 folders listed in **Settings → Model & language**; paths are absolute. Validity is `model.bin` present, computed when the list is drawn. A folder is never a deletion target. |
| Keep the previous model | `model_keep_old` | — | `true` / `false` | Leaves the old model on disk after a switch. Only downloaded models inside `models\` can be removed; an absolute path, a `..` step, another drive or a link leading outside is refused. |
| Recognition language | `language` | chosen at first run | one of 26 codes under `whisper`, the checkpoint's set under `gigaam` | The exact language the model recognizes. No `auto`. Under `gigaam` the menu offers exactly the chosen checkpoint's languages (ru/en on v4, 21 on Multilingual-v2); a fixed language outside the set rolls back to `whisper` with a notice. |
| Personal terms | `hotwords` | empty | list of terms | Your terms and the dictionary terms share a 223-token hotword budget on every 30-second window. |
| Dictation context | `dictation_context` | `false` | `true` / `false` | Adds the previous phrase (tail of 160 characters) and the target window's selected text (up to 400 characters) to `hotwords` for the next take only. Off: nothing is read. |

## Dictionary and snippets

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Dictionary | stored with settings | empty | up to 500 term → replacement pairs | Recognition terms and post-recognition replacements. |
| Snippets | stored with settings | empty | up to 500 trigger → text pairs | Spoken triggers expanded after recognition. |
| Application profiles | `app_profiles` | empty | up to 50 profiles | A profile binds `{name, process, window, dictionary, snippets}` to an app; chosen by the window that receives the text, it overlays the global lists without duplicates. |
| Correction learning | `corrections.json` | empty | changed words only | Suggestions based on repeated corrections. |

## Text processing

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Cleanup | `text_cleanup` | `false` | `true` / `false` | Converts numbers and dates to digits for Russian and English (wetext), removes filler words and fixes capitalization. Punctuation stays with Whisper; protected fragments (`snake_case`, `camelCase`, paths, URLs, e-mail, backticks) stay byte for byte. No settings tab yet. |
| <a id="record-text-rules"></a>Text rules | `text_rules` | `false` | `true` / `false` | Deterministic offline rules applied after recognition (no model, no network): spoken backtrack corrections and spoken numbered lists. Independent of snippets. |

## History

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| History | `history` | `false` | `true` / `false` | Records the last 100 dictations. Turning it off deletes `history.jsonl` and saved sound. |
| History with sound | `history_audio` | `false` | `true` / `false` | With history on, keeps a 16-bit WAV per dictation in `history_audio/`; the folder is capped at 200 MiB, oldest first, and deleting a record deletes its WAV. A record with its WAV can be re-recognized by **Recognize more precisely** in the history window. No settings tab yet. |

## Statistics

Statistics have no settings. They count dictations, words, characters and seconds per day and store numbers in `stats.json`.

## Appearance

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Panel transparency | `hud_alpha` | — | alpha value | How transparent the panel is. |
| Automatic growth | `hud_autogrow` | — | `true` / `false` | The panel grows with the draft text. |
| Start in privacy mode | `hud_privacy` | `false` | `true` / `false` | Hides streaming and the last text from the start. |
| Show panel | `hud` | on | `true` / `false` | Whether the panel is shown. |

## Connection

The **Connection** tab groups the local HTTP API, MCP block, optional external ASR server, and optional OpenCode V2 post-ASR rewrite. See [Local API](/local-api/) for the `/v1`, `/whisper/v1` and `/gigaam/v1` endpoints.

<a id="external-asr"></a>

### External ASR (VoiceStudio)

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Server URL | `external_asr_url` | empty | `http://` or `https://` URL | Replaces local `faster-whisper` weights with an OpenAI-compatible HTTP ASR server (preset: `http://127.0.0.1:3900` for VoiceStudio). GigaAM stays local. Empty uses built-in Whisper. |
| Bearer token | `external_asr_token` | empty | secret string | Optional `Authorization: Bearer <token>` header; never logged or shown in errors. |
| Model alias | `external_asr_model` | empty | model id / alias | Sent as `model` in `POST /v1/audio/transcriptions`; empty sends `whisper-1` so VoiceStudio routes to its active engine. |
| File timeout | `external_asr_timeout_s` | `60` | 5–600 seconds | Request deadline for file transcription (`config.json`). |
| Dictation timeout | `external_asr_dictation_timeout_s` | `20` | 3–120 seconds | Request deadline for live dictation (`config.json`). |

<a id="opencode"></a>

### Smart text cleanup via AI (OpenCode)

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Enable rewrite | `opencode_enabled` | `false` | `true` / `false` | Optional post-dictation cleanup via an already running loopback OpenCode V2 service (Hex-compatible). Never launches OpenCode; fails open to the original text on error, timeout or cancel. Shows as a collapsed setup card when off. |
| Model ID | `opencode_model` | empty | `provider/id` or bare `id` | Empty uses the server default from `GET /api/model/default`. Sent as `Model.Ref` (`{"providerID", "id"}`, e.g. `opencode-go/muse-ember-1.1`). Bare IDs resolve via `GET /api/model`, preferring `opencode-go`, then `openrouter`, then `opencode`. |
| Mode | `opencode_mode` | `cleanup` | `cleanup`, `agent_prompt` | Cleanup fixes filler words and punctuation; `agent_prompt` shapes dictation into a concise prompt for AI coding agents. Overridable per app profile. |
| Short-dictation bypass | `opencode_min_words` | `5` | integer (`0` = always) | Dictations shorter than this word count skip the OpenCode call to stay instant. `0` always rewrites. |
| Voice rewrite command | `opencode_voice_rewrite` | `true` | `true` / `false` | Splits a trailing spoken command (e.g. `rewrite this ...` or Russian `перепиши это ...`) as a one-shot rewrite instruction, bypassing `opencode_min_words`. |
| Style guide file | `opencode_style_file` | empty | `.md` / `.txt` path | Optional local writing-style guide appended to the prompt; capped at 16 KB (`MAX_STYLE_BYTES`) and fails open if missing or unreadable. |
| Timeout | `opencode_timeout_s` | `8` | 1–30 seconds | Total deadline for discovery and generation. |
| Send vocabulary | `opencode_send_vocabulary` | `true` | `true` / `false` | Includes dictionary targets and `hotwords` (up to 64 unique terms) as preferred spellings in the prompt. |
| Custom instruction | `opencode_prompt` | empty | text | Replaces the built-in cleanup instruction when non-empty. |
| State directory | `opencode_state_dir` | empty | folder path | Where `service.json` and `service-*.json` are read (`config.json`). Empty uses `$XDG_STATE_HOME/opencode` or `~/.local/state/opencode`. |

Discovery accepts loopback `http://` registrations only, verifies `GET /api/info` with HTTP Basic auth (user `opencode`) and checks `pid` (and `version` when present); passwords and `Authorization` headers are never logged. Generation calls `POST /api/experimental/generate/text`, falls back to `/api/experimental/generate` and `/api/generate` only on an untagged HTTP 404 within the same deadline, and retries once on transient `Model not found` / `Model unavailable` errors. The **Check OpenCode** button verifies the running service and prints its version and default model ID.

<a id="preview"></a>

### Output transform preview

The preview box inside **Settings -> Connection** runs the active post-recognition pipeline (including the current draft OpenCode settings) on a sample phrase and displays the resulting text and applied stages without pasting it into another window.

<a id="annotate"></a>

### Dictation with pointer & screenshot

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Hotkey | `annotate_hotkey` | empty | key combination | Optional global toggle to launch the 2-step screenshot & drawing capture; empty uses the HUD pencil button and tray menu. |
| Output mode | `annotate_output` | `clipboard` | `clipboard`, `file` | `clipboard` copies the annotated image via Win32 `CF_DIB` and pastes it via `Ctrl+VK_V` ahead of your text with zero leftover files. `file` saves PNGs locally. |
| Shots folder | `annotate_dir` | empty | folder path | Where PNG captures are written in `file` mode; empty uses the local `shots/` folder. |
| Vision summary | `annotate_use_opencode_vision` | `false` | `true` / `false` | Off by default so clipboard mode pastes strictly the image and your text. When `true`, sends the image via OpenCode V2 session API (`opencode-go/muse-ember-1.1`) for a brief visual description. |
| Max saved files | `annotate_max_files` | `50` | integer | Automatic count cap for PNG captures in `file` mode (`config.json`). |
| Max file age | `annotate_max_age_days` | `7` | days | Automatic age pruning for PNG captures in `file` mode (`config.json`). |

Since `v0.7.4`, the screenshot editor toolbar provides two actions: **✓ Copy** (`Enter`) pastes the image directly without starting the microphone (in `file` mode it saves the PNG and pastes the path/context; if focus moved away, the result stays in the clipboard), and **🎤 With mic** (`Ctrl+Enter`) starts voice dictation and pastes image + text together. Pressing `Esc` or finishing with no speech clears the pending screenshot so it never leaks into the next take.

<a id="meetings"></a>

## Meetings

The **Meetings** tab configures opt-in dual-stream call recording without a bot (microphone = **You**, WASAPI loopback = **Them**). Regular dictation always takes priority.

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Enable Meetings | `meetings_enabled` | `false` | `true` / `false` | Turns on the Meetings tab and HUD toggle. Shows as a collapsed setup card when off. |
| Meetings folder | `meetings_dir` | empty | folder path | Local folder for saved transcripts and exports; empty uses `Documents\VibeForma\Meetings`. |
| Retention policy | `meetings_retention` | `7d` | `24h`, `7d`, `30d`, `forever` | Expired meetings move to `_trash/` inside the meetings folder rather than disappearing abruptly. |
| Keep raw audio | `meetings_save_audio` | `false` | `true` / `false` | Opt-in saving of raw `you.wav` and `them.wav` tracks alongside transcripts. |
| Notes writer | `meetings_writer` | `local` | `local`, `opencode`, `off` | `local` builds heuristic chapters and summary offline; `opencode` uses your configured OpenCode V2 service; `off` skips note generation. |
| Legacy LLM flag | `meetings_llm_enabled` | `false` | `true` / `false` | Legacy mirror kept in sync with `meetings_writer == "opencode"`. |

<a id="system"></a>
<a id="paste"></a>
<a id="startup"></a>
<a id="updates"></a>

## System

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Autostart | stored in `config.json` | chosen at install | on / off | Starts the service with Windows. |
| Update checks | stored in `config.json` | on | on / off | Background checks of GitHub Releases. |
| Check interval | `update_interval_h` | `2` | hours | How often a check runs while idle. |
| Automatic install | `auto_update` | off | `auto` or off | `auto` installs a found release without asking. |
| Local API | stored in `config.json` | off | on / off | Starts the loopback HTTP listener. |
| API port | port setting | `8787` | a port number | The preferred port; a busy port falls back to a free loopback port. |
| API token | stored in `config.json` | generated on first enable | secret string | Required by every API request. |
| Log window titles | `log_window_titles` | `false` | `true` / `false` | Adds target window titles to the log. Off by default; only the handle and character count are logged. |
| Onboarding completed | `onboarding_done` | `false` | `true` / `false` | Whether the three-step assistant has been completed. |

## File transcription

These keys live in `config.json`; the settings window has no separate tab for them.

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Allowed roots | `file_roots` | empty | list of folders | Empty allows every local fixed or removable disk; a list restricts file jobs to those roots. |
| Maximum file size | `file_max_mb` | `4096` | megabytes | A larger file is refused. |
| Maximum duration | `file_max_s` | `21600` | seconds | A longer file is refused. |
| Synchronous API limit | `file_max_sync_s` | `900` | seconds | Longer files must use `/jobs` instead of `/v1/audio/transcriptions`. |
| Job retention | `job_keep_s` | `86400` | seconds | How long a finished job stays in memory. |
| Word timestamps | `file_word_timestamps` | `false` | `true` / `false` | Adds word-level timings to JSON output. |
| Include subfolders | `file_folder_recursive` | `false` | `true` / `false` | The tray folder dialog walks subfolders. |
| Batched long files | `file_batched` | `true` | `true` / `false` | Files at or above 60 seconds use the batched inference path. |
| Batch size | `file_batch_size` | `8` | 1–16 | Blocks per batched pass. |

<a id="hook"></a>

## Automation

| Setting | Key | Default | Values | Effect |
|---|---|---|---|---|
| Hook command | `hook_command` | empty | a command line | Receives recognized text on stdin, without a shell. |
| Hook timeout | `hook_timeout_s` | `5` | 1–30 seconds | How long the hook may run. A timeout is logged as a status. |
| <a id="transform"></a>Transform command | `transform_command` | empty | a command line | Optional command that reads recognized text on stdin and writes replacement text to stdout, without a shell. |
| Transform timeout | `transform_timeout_s` | `5` | 1–30 seconds | How long the transform command may run before falling back to the original text. |
| Voice actions | `actions` | empty | up to 200 entries | `{trigger, kind}` with `kind` `command`, `model` or `agent`; `model` needs `model`, `agent` needs `command`. A whole phrase, matched after the dictionary and snippets, runs the action instead of being inserted; a failed command still inserts the phrase and logs the exit code. |

## Where settings live

`config.json` in the install directory, next to the executable entry (`run.cmd`, `main.py`) and the `.venv` folder. See [Files and locations](/files-and-paths/).

Settings are saved with `Ctrl+S` in the settings window. Most apply to the running service immediately; a model change runs through a progress dialog.

## Where to go next

- [Settings](/settings/) — the sections in context.
- [Files and locations](/files-and-paths/) — paths and formats.
- [Command line](/cli/) — flags that act on the running service.
- [File transcription](/file-transcription/) — the file keys in context.
- [Local API](/local-api/) — the API settings.
