---
title: Models and languages
description: The three recognition engines — Whisper, GigaAM, and TinyASR (Telegram) — their models, how to switch them without a restart, and how the fixed recognition language works.
---

VibeForma has three speech engines. **Whisper** is the primary engine and the default; **GigaAM** ships with the install and runs on the CPU — `v4_rnnt` and `v4_ctc` for Russian and English, and Multilingual-v2 for 21 languages; **TinyASR (Telegram)** (added in 0.7.5) is an ultra-fast, zero-PyTorch CPU engine (`dkaraush/tinyasr`, Apache-2.0, quantized INT4 Zipformer) shipped as a standalone `1.13 MB` Rust DLL. Whisper and GigaAM each keep one model on disk (two in total), the app keeps the chosen model loaded for the lifetime of the service, and you choose the engine, the model and the recognition language — it guesses none of them.

![The Model & language tab with the active model, recognition language and interface language.](../../assets/docs/app/settings-model-en.png)

*Settings → Model & language: one model per engine and the exact recognition language.*

<a id="engine"></a>

## Three engines

| Engine | Models / packs | Languages | Role |
|---|---|---|---|
| TinyASR (Telegram) | 6 packs (`en-ru-uk` default, `en-es-it-pt`, `fr-de`, `zh`, `ja`, `ko`) | Bilingual/regional packs (en, ru, uk, es, it, pt, fr, de, zh, ja, ko) | Ultra-fast, zero-PyTorch CPU engine (`1.13 MB` pure-Rust DLL, ~30–38 MiB gz per pack). |
| GigaAM | `v4_rnnt` (more accurate), `v4_ctc` (faster), `multilingual_v2_rnnt` | Russian and English on the v4 checkpoints; 21 languages on Multilingual-v2 | The second engine; works on the CPU. |
| Whisper | `large-v3-turbo` (default), `large-v3`, `medium`, `small` | about 99 | The primary engine and the default for dictation; files, history re-recognition and the local API also use it where it is installed. |

Choose the engine in **Settings → Model & language** (three clickable engine cards) or in the tray's **Engine** submenu. The switch applies without a restart. The recognition menu follows the chosen GigaAM checkpoint or TinyASR pack; a language outside GigaAM's set rolls dictation back to Whisper with a notice. Dictation, files and the local HTTP API run on the active engine and its model.

<a id="tinyasr"></a>

## TinyASR (Telegram) packs

Added in 0.7.5, **TinyASR** is based on `dkaraush/tinyasr` (Apache-2.0, quantized INT4 Zipformer). VibeForma ships a precompiled standalone `app/tinyasr/tinyasr.dll` (`1.13 MB`, pure Rust, zero Python dependencies) that runs on Python 3.10–3.14 without PyTorch or a GPU.

Downloadable packs live under `models/tinyasr/` (typically `~30–38 MiB` gzipped), alongside `silero_vad.onnx` (`~1.9 MiB` gz):

| Pack | Approximate size | Languages | Notes |
|---|---|---|---|
| `en-ru-uk` | 31.9 MiB gz | en, ru, uk | Default pack; handles RU+EN mixed dictation well. |
| `en-es-it-pt` | ~30–38 MiB gz | en, es, it, pt | Western European pack. |
| `fr-de` | ~30–38 MiB gz | fr, de | French and German pack. |
| `zh` | ~30–38 MiB gz | zh | Chinese pack. |
| `ja` | ~30–38 MiB gz | ja | Japanese pack. |
| `ko` | ~30–38 MiB gz | ko | Korean pack. |

Measured CPU performance with `en-ru-uk`:

- Model load: `~0.14–0.16 s`
- `test_ru.wav` (`12.48 s`): `118.8 ms` (`~105×` realtime)
- Live `45 s` RU+EN dictation: `0.10 s` stop-to-ready latency (RTF `0.04`)

Built-in capabilities include Silero VAD, punctuation, capitalization, automatic paragraph breaks for long dictations and file transcriptions (`>300` characters) via `tinypar.tpar` (`~700 KB`, fetched automatically alongside `silero_vad.onnx`, added in 0.7.6), word timestamps, streaming partials, hotwords context biasing (`set_context`), and file mode (`TinyASRFiles`) with a `~2–3 MiB` RAM sliding window. TinyASR has its own inline `?` help link in **Settings → Model & language** (`help_key="model_tinyasr"` → `models/#tinyasr`), is integrated into the doctor check, and exposes the pinned HTTP API endpoint `/tinyasr/v1` (supporting `json`, `text`, `srt`, `vtt`, and `verbose_json`).

<a id="gigaam"></a>

## GigaAM models

| Model | Approximate size | Languages | Role |
|---|---|---|---|
| `v4_rnnt` | 464 MB | ru, en | The more accurate of the two v4 checkpoints; the default. |
| `v4_ctc` | 464 MB | ru, en | The faster v4 checkpoint. |
| `multilingual_v2_rnnt` | 1.57 GB | ru, en, kk, ky, uz, be, fr, es, ba, ka, hy, ro, tk, az, tg, de, it, nl, pl, pt, tt | 21 languages for dictation and files. |

The weights are downloaded with a progress window and a working Cancel, into `models\gigaam`, and then load offline. One model per engine lives on disk and two in total: the window and the settings offer one GigaAM checkpoint at a time, and a download that would make a third model is refused with the model that occupies the slot and what to delete. With GigaAM as the dictation engine, files and the local API use it too; history re-recognition uses the active engine, or Whisper where it is installed. A GigaAM file runs in 30-second windows; word timings and clip ranges are honoured, and SRT/VTT cues are cut by sentences, while the initial prompt stays Whisper's. TXT, JSON, SRT and VTT are written from those windows.

## Whisper: the four models

| Model | Approximate size | Role |
|---|---|---|
| `large-v3` | 3.1 GB | The highest quality of the four; the slowest. |
| `large-v3-turbo` | 1.6 GB | The default. Much faster than large-v3, with slightly weaker punctuation. |
| `medium` | 1.5 GB | A middle option for weaker machines. |
| `small` | 0.5 GB | The smallest; the installer's CPU hint recommends it. |

The README benchmark — a 12.5-second phrase, CUDA float16, best of three — is 1.53 s for `large-v3` and 0.64 s for `large-v3-turbo`, about 2.4 times faster. Those are the only published timings; do not expect the same numbers on other hardware.

## External ASR (VoiceStudio)

If you already run a local OpenAI-compatible HTTP ASR server — such as **VoiceStudio** on `http://127.0.0.1:3900` — you can point VibeForma's Whisper slot at it instead of keeping local `faster-whisper` weights on disk and in VRAM. GigaAM stays local.

Configure it in **Settings → Connection** → **External ASR (VoiceStudio)**:

- **Server URL** (`external_asr_url`) — base URL of the HTTP service; leave empty to use built-in Whisper.
- **Bearer token (optional)** (`external_asr_token`) — sent as `Authorization: Bearer <token>` and never written to logs or error messages.
- **Model alias (empty = whisper-1)** (`external_asr_model`) — defaults to `whisper-1` so VoiceStudio routes requests to its active engine instead of returning `400 model_not_active`.
- **Use VoiceStudio (127.0.0.1:3900)** — fills the default VoiceStudio loopback preset.
- **Check connection** — probes `GET /engines` (VoiceStudio, reporting its active engine and model) and falls back to `GET /health` and `GET /v1/models` for generic OpenAI-compatible servers.
- **Remove local Whisper duplicate…** — probes the external server first and refuses to delete anything if it is unreachable. When connected, it lists local Whisper folders inside `models\` with their total size in MB and asks for confirmation before deleting. GigaAM and `config.json` are never touched.

Transcription uses `POST /v1/audio/transcriptions` (`multipart/form-data`) over HTTP only; no VoiceStudio code or weights are bundled. You can also set the URL during installation with `--external-asr-url` (see [Installation](/installation/)). To switch back to local Whisper, clear **Server URL**.

When `external_asr_url` is set, the Whisper engine slot stays unlocked and labeled `Whisper — VoiceStudio (127.0.0.1:3900)` even if local `model` is empty, sharing the `"external"` slot key with the dictation loader. **Settings → Model & language** shows a status banner with an **Open Connection…** button that jumps straight to the External ASR settings.

## How to choose

- **For dictation in most languages, choose Whisper.** It is the primary engine and the default; `large-v3-turbo` is the model to start with.
- **For Russian dictation, GigaAM is the second engine to try.** It is made for Russian and English, works on the CPU, and Multilingual-v2 adds Kazakh, Kyrgyz, Uzbek, Belarusian, French, Spanish, German and more.
- **For ultra-fast CPU dictation without PyTorch or a GPU, choose TinyASR (Telegram).** It loads in ~0.15 s, uses tiny `~30–38 MiB` packs (including `en-ru-uk` for RU+EN+UK), runs `~105×` realtime on CPU, and needs zero Python ML wheels. Compared to GigaAM (`464 MB`–`1.57 GB`, PyTorch CPU) and Whisper (`0.5`–`3.1 GB`, CUDA recommended), TinyASR is the lightest and fastest option on CPU.
- **Start with `large-v3-turbo`.** It is the default for a reason: near-large quality at a fraction of the time.
- **Choose `large-v3`** when accuracy matters more than latency and the machine can carry 3.1 GB.
- **Choose `medium` or `small`** when memory, disk or CPU is limited, or when you dictate short phrases and want the lowest latency.
- **On a CPU-only machine**, `small` is the sane starting point; the installer's hint recommends it, while the tick stays on `large-v3-turbo`.

Quality also depends on the microphone, the room and the language. A larger model does not fix a bad input signal.

<a id="manager"></a>
<a id="others"></a>

## Switching a model

The model can be changed in **Settings → Model & language** or from the tray. No restart is required.

The tab shows a Whisper list and a GigaAM list. The model on disk is marked and is the one that engine will use; the others show their size, and choosing another one downloads it when the slot is free. At most one model per engine stays on disk and two in total, so a third download is refused with `slot_taken`, the model that occupies the slot and what to delete — in the window, the installer and the first service start alike. Deleting a model frees its slot; the model dictation is using cannot be deleted before the engine is switched. Models downloaded before this release beyond the pair are listed separately as other models on disk and stay until deleted by hand.

The switch runs through four phases:

1. **download** — fetch the model if it is not on disk;
2. **load** — load it into the service;
3. **remove** — remove the old model if you chose not to keep it;
4. **done**.

If the download or load fails, the previous model is restored. If a dictation is running, the switch answers "busy" instead of interrupting it.

`model_keep_old` controls whether the previous model stays on disk. Keeping it makes switching back fast at the cost of disk space. When the option is off, only a downloaded model inside `models\` can be removed: an absolute path, a `..` step, another drive or a link leading outside is refused, so a folder you added is never a deletion target.

<a id="updates"></a>

## Model updates

Since 0.5.5 a background check every 24 hours (`model_update_interval_h`, `model_update_check` turns it off) compares your downloaded catalog models with Hugging Face. When a newer revision exists, **Settings → Model & language** offers it with **Update** and **Not now** buttons and one tray notification; a manual **Check model updates** button runs the check on demand. A declined revision is not offered again, even after a restart.

The update runs only on your click, one model at a time, and only while the service is idle with no file queue — otherwise a clear "wait for the current cycle" refusal. The new revision is downloaded into a temporary folder, validated by the same gate any model passes, and swapped in. The previous revision is **kept on disk** as `previous-<model>-<revision>` beside the model folder: delete it to reclaim the space, or swap the folder names to go back without re-downloading. Any download, validation or load failure restores the previous folder and the working model. With no network, dictation is unaffected — the check just stays silent.

`model_folders` folders are never checked or updated. A model living only in the shared Hugging Face cache is copied into `models\` first, and the cache itself is never removed.

<a id="local"></a>

## Local model folders

**Settings → Model & language** keeps a list of CT2 model folders you can switch between without typing a path. Each row shows the folder's name, its path and a validity mark; the current model is marked. The buttons work like this:

| Button | What it does |
|---|---|
| **Add folder** | Opens a directory picker and refuses a folder without `model.bin` with a named error; a duplicate is not added. |
| **Use** | Switches to the folder through the same progress dialog, so a failed switch keeps the model that was in use. |
| **Remove from the list** | Deletes the record only and never a file. The current model's record stays with an explanation. |
| **Return to the built-in** | Selects a catalog model again. |

Validity is `model.bin` present, computed every time the list is drawn, so a folder that lost the file turns invalid instead of keeping a stale mark. It is a presence check, not a deep inspection: damaged weights surface when the model loads, and the model that was in use is kept.

The list lives in `config.json` as `model_folders` — `{name, path}` records, absolute paths, no duplicates, up to 20 — survives a restart, and an old config without the key reads as an empty list. A manual path in `model` keeps working beside it.

### Where a model comes from

VibeForma looks for a model in this order:

1. `models\<name>` inside the service folder;
2. the shared Hugging Face cache;
3. a fresh download.

That order makes a reinstall work offline when the model is already present. A folder saved in the local list is used from its own path as it is and is not looked up in that order.

## CUDA and CPU

| Profile | Precision | When |
|---|---|---|
| NVIDIA CUDA | float16 | An NVIDIA GPU and a working CUDA setup are found |
| CPU | int8 | No usable CUDA, or `-Cpu` was passed |

CUDA wheels are installed only for the CUDA profile. If `config.json` says `cuda` but the machine has no usable CUDA, VibeForma corrects the configuration instead of failing every dictation.

<a id="language"></a>

## Languages

Two different numbers, often confused:

- **The model** supports about 99 languages on Whisper; a GigaAM checkpoint supports its own set — two languages on `v4_rnnt` and `v4_ctc`, 21 on Multilingual-v2.
- **The recognition menu** offers 26 language codes under Whisper, the list VibeForma exposes; under GigaAM it offers exactly the chosen checkpoint's set.

The recognition language is exact. The model recognizes the chosen language and nothing else. This is deliberate — automatic detection on short phrases and mixed vocabulary is unreliable, and a wrong guess ruins the phrase.

Language names are shown as endonyms — English, Русский, Українська, Deutsch — each language in its own script. The code is stored in `config.json`.

Switch the language in **Settings → Model & language** or from the tray. It applies without a restart.

### Prompt presets

For every one of the 26 menu languages, VibeForma adds a language-specific prompt hint for punctuation and capitalization. Personal terms from `hotwords` always go into the initial prompt, regardless of language.

### One language at a time

VibeForma recognizes one chosen language per phrase. It does not translate, and it does not switch languages mid-phrase. For mixed speech, choose the dominant language and add the foreign terms to the dictionary or `hotwords`.

## Where to go next

- [Dictation](/dictation/) — how a phrase is captured and inserted.
- [Dictionary](/dictionary/) — terms and replacements.
- [System requirements](/requirements/) — disk and GPU facts.
- [Settings reference](/settings-reference/) — model and language keys.
