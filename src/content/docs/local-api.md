---
title: Local API
description: The optional loopback HTTP API — enabling it on the Connection tab, the token, one listener with four entries (/v1, /whisper/v1, /gigaam/v1, /tinyasr/v1), /health, /capabilities, file transcription, the job API, limits and status codes.
---

VibeForma can expose a small HTTP API for local tools. It is **off by default**. When enabled, it listens only on `127.0.0.1` and requires a token.

This is the technical bridge for editors, scripts and agents — the surface FormaMind can use without a cloud account. An MCP-capable client can skip the raw HTTP: the bundled MCP server (`mcp.cmd`) wraps this API — see [AI agents and integrations](/agents/).

One listener publishes four entries: `/v1` answers with the dictation engine from settings, `/whisper/v1` always with Whisper, `/gigaam/v1` always with GigaAM and `/tinyasr/v1` always with TinyASR (Telegram, added in 0.7.5); the model or pack is a setting on all four.

<a id="forms"></a>

## Enable the API

1. Open **Settings → Connection** (the block moved there from System).
2. Turn on the local API.
3. VibeForma creates and saves the API token automatically on the first enable.
4. The listener starts on the live service without a restart.

![The API block: the token, the port, the switch and the copy buttons. The screenshot was taken before the block moved to the Connection tab.](../../assets/docs/app/settings-system-en.png)

If the token is missing, the server does not start. The failure is fail-closed: no token, no listener.

<a id="ai"></a>

## Address and port

| Item | Value |
|---|---|
| Bind address | `127.0.0.1` only |
| Default port | `8787` |
| Busy port | A free loopback port is taken automatically |
| Discovery | `location.json` publishes the actual port |
| Reachable from another machine | No |

Tools should read `location.json` instead of assuming 8787:

```json
{
  "schema": 2,
  "app": "vibeforma",
  "version": "0.5.18",
  "config": "C:\\Users\\you\\AppData\\Local\\VibeForma\\config.json",
  "api": "on",
  "port": 8787,
  "base_url": "http://127.0.0.1:8787/v1",
  "active_engine": "whisper",
  "active_model": "large-v3-turbo",
  "engines": [
    {"id": "whisper", "label": "Whisper", "default_model": "large-v3-turbo", "path": "/whisper/v1", "base_url": "http://127.0.0.1:8787/whisper/v1"},
    {"id": "gigaam", "label": "GigaAM (RU/EN)", "default_model": "v4_rnnt", "path": "/gigaam/v1", "base_url": "http://127.0.0.1:8787/gigaam/v1"},
    {"id": "tinyasr", "label": "TinyASR (Telegram)", "default_model": "en-ru-uk", "path": "/tinyasr/v1", "base_url": "http://127.0.0.1:8787/tinyasr/v1"}
  ],
  "file_mode": true,
  "pipe": "\\\\.\\pipe\\VibeForma-you",
  "formats": ["txt", "json", "srt", "vtt"],
  "max_file_mb": 4096,
  "max_file_s": 21600,
  "max_sync_s": 900
}
```

The file contains no secret. The token stays in `config.json`. The full schema is on [AI agents and integrations](/agents/). The `engines[]` entries are shortened here: each one carries the full engine reference and its `models[]` state list.

## Authentication

Every request must carry the token:

```
X-VibeForma-Token: <token>
```

The file endpoint also accepts the OpenAI-style header:

```
Authorization: Bearer <token>
```

The comparison is constant-time (`hmac.compare_digest`). A missing or wrong token returns `401`.

Read the token from `config.json` in your client; never hard-code it into a shared script or commit it.

## Endpoints

### `GET /health`

Reports the service state:

| Field | Meaning |
|---|---|
| `ok` | Whether the service is healthy |
| `app` | Application name |
| `api` | API state (`1` while listening) |
| `port` | Actual listening port |
| `version` | Product version |
| `model` | Loaded model |
| `language` | Recognition language |
| `state` | idle, recording, processing, paused, updating, error |
| `file_mode` | `true` when the file queue is ready, `loading` while the model loads |
| `model_loading` | The inverse of readiness |
| `dictation_priority` | Always `true`: live dictation wins |
| `jobs_running`, `jobs_queued` | The file queue |

### `GET /capabilities`

Repeats the discovery facts for a harness that found no `location.json`: `file_mode`, `word_timestamps`, `formats`, `models`, `languages`, `max_file_mb`, `max_file_s`, `max_sync_s`, `pipe`, `launcher`, `python`, `entry`, the declared `prompt` and `clip_timestamps`, and the queue counters — plus the common `base_url` with `active_engine`, `active_model` and `engines[]`. Each engine entry carries `id`, `label`, `model`, `models`, `default_model`, `path` (`/whisper/v1`, `/gigaam/v1` or `/tinyasr/v1`), `base_url` (the port and that path), `languages`, `formats` and `word_timestamps`; `models[]` states what is on disk, it is not a choice. The engine and the model are a default setting, never a request field. It answers `503` while no engine has loaded.

### `POST /transcribe`

Transcribes one short WAV recording.

| Requirement | Value |
|---|---|
| Method and path | `POST /transcribe` |
| Header | `X-VibeForma-Token` |
| Content type | `audio/wav` |
| Body | WAV bytes |
| Maximum size | 10 MB |
| Rate | At most one request per second |
| Service state | Only while the service is free; a dictation has priority |

On success the response carries the recognized text as JSON, from the active engine and its model. A temporary WAV named `_http_in_*.wav` is created in the logs folder and deleted on any outcome. `?engine=` and `?model=` are refused by name. This route stays on the common `/v1` entry only; `/whisper/v1`, `/gigaam/v1` and `/tinyasr/v1` serve the file endpoint and the job API, not `/transcribe`.

### `POST /v1/audio/transcriptions`

The OpenAI-compatible file endpoint. It takes multipart form data:

| Field | Meaning |
|---|---|
| `file` | Audio or video file; required |
| `model` | Refused with `400 model_not_selectable`: the request never chooses a model |
| `engine` | Refused with `400 engine_not_selectable`: the request never chooses an engine |
| `language` | Recognition language, for example `ru` |
| `response_format` | `json`, `text`, `srt`, `vtt` or `verbose_json` |
| `prompt` | Initial prompt, up to 1024 characters |
| `temperature` | Sampling temperature |
| `word_timestamps` | Word timings; `timestamp_granularities[]=word` is accepted as the OpenAI spelling |
| `clip_timestamps` | Ranges to transcribe, for example `12.5,30` |

The endpoint always answers with the engine its address names and that engine's checkpoint, and never starts a download. On `/v1` that is the config's engine; the same route under `/whisper/v1`, `/gigaam/v1` or `/tinyasr/v1` pins the engine while the checkpoint still comes from settings, and a model in the path (`/whisper/<model>/v1`, `/gigaam/<model>/v1`, `/tinyasr/<pack>/v1`) answers `400 model_not_selectable`. A pinned engine that is missing or not ready answers a named `409 engine_unavailable` or `503 engine_loading` with `engine` (and `reason`), never the other engine in its place; a loading pinned engine does not hold dictation, and `/v1` keeps serving while it loads. Whisper and **TinyASR** (`/tinyasr/v1`) accept all five formats (`json`, `text`, `srt`, `vtt`, `verbose_json`); GigaAM accepts `json` and `text`, ignores `prompt` and `temperature`, and refuses `srt`, `vtt`, `verbose_json`, `word_timestamps` and `clip_timestamps` with `400 engine_option_unsupported`. An unavailable active engine on `/v1` gets `409 engine_unavailable` with `engine` and `reason`, never a silent switch to Whisper.

The synchronous answer stops at `file_max_sync_s` (900 seconds by default). A longer file returns `413` with `"job_endpoint": "/jobs"`. The response is the transcript itself; the endpoint does not write files. `verbose_json` carries the engine readings: `avg_logprob`, `no_speech_prob`, `compression_ratio` and `temperature` on each segment, and a top-level `words[]` with `probability`.

### The job API

For long files, uploads or paths on disk:

| Method and path | What it does |
|---|---|
| `POST /jobs` | Queues a file; multipart `file` or JSON `{ "path": "...", "language": "ru", "formats": ["srt"] }`; also accepts `prompt`, `word_timestamps` and `clip_timestamps`; a `model` or `engine` field is refused like the file endpoint; answers `202` with `job_id`, `state` and a `Location` header |
| `GET /jobs/<id>` | `state`, `progress`, `source`, `language`, `engine`, `model`, `duration_s`, `segments`, `outputs`, `warnings`, `error` and the applied `prompt`, `word_timestamps`, `clip_timestamps` |
| `GET /jobs/<id>/result?format=txt` | The finished transcript as `txt`, `json`, `srt` or `vtt` |
| `DELETE /jobs/<id>` | Cancels the job |

A job runs on the engine of the entry it was posted to: `/jobs` on `/v1` follows the active engine, `/whisper/v1/jobs` queues on Whisper, `/gigaam/v1/jobs` on GigaAM and `/tinyasr/v1/jobs` on TinyASR whatever the setting says, and never on a request field. A job pauses while a dictation runs and resumes when the service is idle. `GET /jobs/<id>/result` answers `409` until the job is done. A bad clip range or a prompt longer than 1024 characters returns `400`. On GigaAM the queue cuts a file into 30-second windows, honours word timestamps and clip ranges, and cuts SRT/VTT cues by sentences; a job that asked for a prompt reports `prompt_unavailable` in `warnings[]` and runs without it. On TinyASR, file mode (`TinyASRFiles`) processes audio with a `~2–3 MiB` RAM sliding window and built-in Silero VAD.

## Status codes

| Code | When |
|---|---|
| `200` | The request succeeded |
| `202` | A job was accepted |
| `400` | A bad field, an unknown format, a missing path or an uninstalled model |
| `401` | The token is missing or wrong |
| `403` | The path is outside the allowed file roots |
| `404` | Unknown path or job |
| `409` | The service is busy, a dictation is running, the job is not done, or the engine of the entry is unavailable (`engine_unavailable`) |
| `410` | A model in a pinned path's engine slot, answered as `model_not_selectable` with `400`; the code is kept for older clients |
| `411` | `Content-Length` is missing |
| `413` | The body or the file is too large; for the file endpoint, use `/jobs` |
| `415` | `Content-Type` is not supported |
| `429` | More than one request per second on `/transcribe` |
| `500` | The recognition or writing step failed |
| `503` | The model, or the engine the entry pins, is still loading (`engine_loading`) |

A rejected request is read up to 1 MB and then answered, so the client receives the status code instead of a connection reset.

## Examples

### PowerShell

```powershell
$config = Get-Content "$env:LOCALAPPDATA\VibeForma\config.json" | ConvertFrom-Json
$token = $config.http_token

Invoke-RestMethod -Uri "http://127.0.0.1:8787/health" `
  -Headers @{ "X-VibeForma-Token" = $token }

Invoke-RestMethod -Uri "http://127.0.0.1:8787/v1/audio/transcriptions" `
  -Method Post `
  -Headers @{ "X-VibeForma-Token" = $token } `
  -Form @{ file = Get-Item "D:\audio\note.m4a"; response_format = "json" }
```

### curl

```bash
curl -s http://127.0.0.1:8787/health \
  -H "X-VibeForma-Token: $VIBEFORMA_TOKEN"

curl -s -X POST http://127.0.0.1:8787/v1/audio/transcriptions \
  -H "X-VibeForma-Token: $VIBEFORMA_TOKEN" \
  -F "file=@note.m4a" \
  -F "response_format=srt"
```

## Meetings MCP tools (read-only, offline)

Since 0.6.7, the bundled MCP server (`app/vibeforma/mcp_server.py`) exposes five read-only offline tools for querying saved meetings directly without calling the HTTP listener:

| Tool | What it does |
|---|---|
| `vibeforma_meetings_list` | Lists saved meetings |
| `vibeforma_meeting_search` | Runs full-text search across saved meeting transcripts (`app/meeting_search.py`) |
| `vibeforma_meeting_transcript` | Reads a meeting transcript with cursor pagination and speaker filter (`you`, `them`, `all`) |
| `vibeforma_meeting_notes` | Returns the saved notes for a meeting |
| `vibeforma_meeting_chapters` | Returns the chapters for a meeting |

For shell and script access to the same read-only meetings store, see `app/meetings_cli.py` on [Command line](/cli/).

## What the API does not do

- It does not accept audio from another machine.
- It does not expose settings, history or the dictionary.
- It does not use TLS, because the traffic never leaves the loopback interface.
- It does not process files in parallel: the queue runs one file at a time, and dictation has priority.
- It does not let a request choose an engine or a model: the address pins the engine, the model is a setting, and a request that names either is refused by name.

## Security notes

- The listener is loopback-only; a remote client cannot reach it.
- The token is required on every request and compared in constant time.
- The rate limit and the busy answer prevent the API from competing with live dictation.
- Temporary audio is deleted on every outcome.
- The token is in `config.json`; redact it before sharing logs or the file.

More on [Security](/security/).

## If a request fails

| Symptom | Check |
|---|---|
| Connection refused | The API is off, or the service is not running |
| `401` | The token in the request does not match `config.json` |
| `403` | The path is on a network share or outside `file_roots` |
| `404` | The path or job id is wrong |
| `409` | The service is recording or processing, the engine of the entry is unavailable, or the job is not done; retry when idle |
| `410` | Kept for older clients only: a model in the engine slot of a pinned path answers `400 model_not_selectable` |
| `413` | The file is over `file_max_sync_s`; post it to `/jobs` |
| `429` | Wait at least one second between `/transcribe` requests |
| `503` | The model, or the engine the entry pins, is still loading; retry after it is ready |

## Where to go next

- [File transcription](/file-transcription/) — the queue, batches and limits.
- [AI agents and integrations](/agents/) — discovery and a minimal client.
- [Command line](/cli/) — the named-pipe route without a port.
- [Transcript formats](/formats/) — `response_format` and result formats.
