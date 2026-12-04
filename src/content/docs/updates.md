---
title: Updates
description: How VibeForma checks for updates, offers a release, installs it with SHA256SUMS and rolls back on failure.
---

VibeForma checks GitHub Releases in the background and offers a new version. It does not install anything silently unless you explicitly ask it to.

Both speech engines travel with an update: **Whisper**, the primary engine and the default, and **GigaAM** with its three checkpoints — `v4_rnnt` and `v4_ctc` for Russian and English, `multilingual_v2_rnnt` for 21 languages. The update keeps the engine and the model from your `config.json`; an installation older than 0.5.13 also gets the GigaAM wheels during the update.

## When checks happen

| Moment | Detail |
|---|---|
| After start | About 90 seconds after the service starts |
| Recurring | Every `update_interval_h`, 2 hours by default |
| Condition | Only while the service is idle |
| Manual | **Check for updates** in the settings window header |

Since 0.4.3 the running version and a **Check for updates** button sit in the settings window header, on every page. The duplicate check button at the bottom of the System page is gone; the update toggles stay there.

Checks can be turned off in the settings. With checks off, the app never contacts GitHub on its own.

## What happens when a release is found

A new release is **offered**, not installed:

- a blue **Update** button appears on the panel;
- the tray shows the release;
- a notification includes a summary of the release notes;
- **Later** dismisses the offer.

The update is installed only when you accept it, or unconditionally only if `auto_update` is set to `auto` — an explicit choice, not the default.

The update is deferred while a recording is in flight or a file job is unfinished — a single file or a folder batch. The notification names the recording or transcription, and in `auto` mode the update retries by itself once the work completes.

The tray also has a **What's new in …** item that opens the release page.

## How an update is installed

1. VibeForma downloads the release archive and the `SHA256SUMS` file from GitHub.
2. It verifies the archive against `SHA256SUMS` before unpacking: a missing sums file, a missing line or a hash mismatch stops the installation.
3. It keeps a backup of the current installation.
4. It installs the new version with the same installer used for a first install.
5. It restarts the service as a detached `pythonw` process.

Your model, dictionary, history and `config.json` are preserved.

While the state is `updating`, the hotkey and recording are blocked, so an update cannot collide with a dictation.

The panel shows the install while it runs: the **Update** button is disabled with an arrow cursor and counts "Updating… mm:ss" from a monotonic mark taken when the install starts, the text is rewritten only when the second changes, and a second click does nothing until the install ends. The state line uses a clocked `states.updating_time` where a translation exists and the plain `states.updating` (as the tray) where it does not.

The update is handed the model from your settings through `VIBEFORMA_UPDATE_MODEL`, so an install over the archive asks no model question; the installer keeps the model from `config.json`. A model outside the catalog is passed nowhere, because `install.py` refuses a foreign name with exit 1.

## An interrupted install is named at the next start

An install that did not finish leaves the marker `.vibeforma-install.json` with `complete: false`. After the tray is attached, the next start reads the marker; when it is incomplete and its version is the running one (a leading `v` is accepted), one warning goes to `service.log` and one tray notification appears. That is the only notice: a completed marker, or a marker of another version, gives none.

## Updating to 0.5.18

An update to 0.5.18 replaces the application and runs the same installer, so the engine, the models, the dictionary, history and `config.json` are preserved.

- The installer and **Settings → Model & language** now show a Whisper list and a GigaAM list, each with **Do not download**, instead of one Whisper list. The installer also has a microphone row that writes `input_device` into `config.json`; `--models` takes at most one id per engine and `--input-device` carries the microphone without a window.
- One model per engine is the rule: at most one Whisper model and one GigaAM checkpoint on disk, two in total. A third download is refused with `slot_taken` before a byte is fetched; deleting a model frees the slot.
- GigaAM gains `multilingual_v2_rnnt` — 1.57 GB, 21 languages — next to the 464 MB v4 checkpoints. The language menu follows the chosen checkpoint; the weights download through the product's store with a progress window and a working **Cancel**, and a cancelled or failed download leaves nothing behind.
- File transcription, the CLI and the local HTTP API run on the active engine. On GigaAM a file runs in 30-second windows; since 0.5.20 word timings and clip ranges are honoured and SRT/VTT cues are cut by sentences, while the prompt stays Whisper's and is listed as unavailable rather than invented.
- One local HTTP API answers on the active model: `model` and `engine` in a request are refused with `400 model_not_selectable` / `400 engine_not_selectable`, and the old `/whisper/v1` and `/gigaam/v1` channels answer `410 api_retired` pointing at `/v1`. `/capabilities` and `location.json` publish `base_url`, `active_engine`, `active_model` and `engines[]`.
- A GigaAM-only install is legal: leaving Whisper out starts the service on GigaAM, and a GigaAM failure names what is really available instead of promising Whisper.
- An installation that predates 0.5.13 still gets its `[step] GigaAM (pip)` wheels during the update: the installer continues from the step that needs work.
- Models downloaded before this release beyond the pair are listed separately as other models on disk and stay until deleted by hand.

## Signatures

There is no code-signing certificate and no signed manifest. The release is a plain zip published on GitHub with a `SHA256SUMS` file. VibeForma verifies the checksum, which detects a corrupted download but does not prove who built the archive.

Windows SmartScreen may warn when running the installer or the app. This is expected for an unsigned build.

## Rollback

If the update fails, the previous installation is restored from the backup. If the service does not come back, the backup is the recovery path; `%LOCALAPPDATA%\VibeForma\logs\install.log` names the failed step.

## Manual update

Download the latest release and run the installer again. The installer detects the existing installation, keeps the data and continues from the step that needs work.

```powershell
irm https://github.com/FormaMindPro/vibeforma/releases/latest/download/install.ps1 -OutFile install.ps1
.\install.ps1
```

## Versioning

The current version is 0.5.18. It is shown in the settings window header next to the **Check for updates** button and in `status.json`. Release notes are on the GitHub Releases page.

The documentation describes version 0.5.18. Pages are updated with the product.

## If an update does not finish

1. Check `install.log` in `%LOCALAPPDATA%\VibeForma\logs`.
2. Check free disk space: the new version needs room for the archive and the backup.
3. Check the network and the GitHub status.
4. Restart the app. A repeated install continues from the failed step.
5. If the service does not start, restore from the backup created by the updater.
6. If the folder is left mixed — some files of the old version, some of the new — do a full reset: quit the app, delete the install folder and install again into the same place. The installer treats a missing folder as a fresh install. Steps are on [Installation](/installation/).

More in [Troubleshooting](/troubleshooting/) and [Diagnostics and logs](/diagnostics/).

## Where to go next

- [Installation](/installation/) — the installer and its transaction.
- [Known issues and limitations](/known-issues/) — unsigned builds and other limits.
- [Changelog](/changelog/) — release history.
- [Security](/security/) — checksums, the local API and reporting a vulnerability.
