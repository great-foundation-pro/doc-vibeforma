---
title: Panel, tray and autostart
description: The monitoring panel, its actions and privacy mode, the tray menu, autostart, the single-instance lock and status.json.
---

VibeForma has a small monitoring panel, a tray icon and an optional autostart entry. The panel is a convenience, not a requirement: dictation works with the panel hidden.

![The idle VibeForma panel with the microphone level and the ready status.](../../assets/docs/app/hud-idle-en.png)

*The panel at rest: microphone level, state and the text area.*

![The Appearance tab with panel opacity, autogrow and privacy options.](../../assets/docs/app/settings-look-en.png)

*Settings → Appearance: transparency, growth and privacy.*

![The Voice commands tab in the grouped Settings sidebar with All, Local, OpenCode and Custom filters, format presets, and the custom voice actions editor.](../../assets/docs/app/settings-commands-en.png)

*Settings → Voice commands: grouped sidebar, 1:1 EN/RU triggers and custom actions editor.*
## The monitoring panel

The panel shows:

- the microphone level and a take clock left of it;
- a VAD indicator — whether voice activity is detected;
- the recognized text, streamed while you speak;
- the current state — idle, recording, processing, paused, error;
- the latest draft and a row of actions when a draft exists;
- doubtful words underlined in a draft, and a language hint when the pinned language looks wrong;
- the last one or two phrases as a subtitle plate during a system-audio take.

| Behavior | Detail |
|---|---|
| Transparency | `hud_alpha` |
| Automatic growth | `hud_autogrow`; the height is computed from the base on every change, so the panel does not creep up off the screen |
| Draft height | At least 6 lines when a draft appears |
| DPI | Geometry scales with the display DPI factor, so 150% scaling stays readable |
| Shape | A frameless panel clipped to a rounded region; the region is rebuilt after every resize |
| Thread | Tk runs in its own thread |
| Close | `✕` hides the panel; the tray icon stays |

## Panel actions

The microphone button starts a recording without the hotkey. Beside it sits a crisp DPI-scaled vector pencil button (`tk.Canvas`, wider `W = 416` header so status text and hotkey never clip) to start 2-step screenshot & drawing dictation, plus a vector Meetings toggle button when Meetings mode is enabled. The recognized text stays in the panel, and these actions appear below it:

![Portrait Meetings HUD showing dual You and Them level meters, title input, pause/stop pills, live transcript search, and export actions.](../../assets/docs/app/meeting-hud-en.png)

*Portrait Meetings HUD (`348×560`): switch directly from the dictation bar to record calls without a bot.*

![Screenshot and drawing editor with pen, highlight box, vector arrow, numbered points, colors, 2/4/7 px stroke widths, undo, and Done button.](../../assets/docs/app/annotate-editor-en.png)

*Two-step screenshot & drawing editor: one-click window capture (or drag for a region), rounded pill toolbar with 2/4/7 px stroke widths, **✓ Copy** (`Enter`) to paste the image directly without recording (or keep it in the clipboard if focus moved), and **🎤 With mic** (`Ctrl+Enter`) to add a voice note and paste via Windows `CF_DIB` clipboard.*

| Action | What it does |
|---|---|
| **Edit** | Opens the draft for correction. |
| **Copy** | Puts the draft in the clipboard. |
| **Insert into the selected window** | Inserts into the window you choose after the draft appears; a maximized window stays maximized. |
| **Cancel** | Discards the draft. |
| **Recognize more precisely** | On a doubtful draft: decodes the same recording again with beam 10 at temperature 0 and replaces the draft. |
| **Restore previous** | Returns the exact text and highlighting from before the wide pass. |

Doubtful words are underlined in the draft. The two extra buttons appear only when they apply: a confident phrase gets neither, and **Restore previous** appears after a successful wide pass.

If no window is selected, the text goes to the clipboard. `Ctrl+Enter` inserts the panel draft.

With history enabled, the `‹` and `›` arrows in the panel header browse saved dictations. The same action row works on the shown record. When the panel has focus, the dictation hotkey starts a new draft and clears the history view.

## Live subtitles

With the sound source set to **System audio**, the panel shows a plate with the last one or two phrases instead of a draft. The text is not inserted anywhere; the same hotkey stops the take. A plate is capped at 400 characters and refreshes at most every 4 seconds, so the panel stays readable during a long film. On music an invented phrase may still appear: a live partial has no `no_speech_prob` or compression ratio, so only a short stop list and a repetition loop are filtered.

The same take is also recorded: the panel's status line names the WAV for the whole take, a notification repeats the path, and TXT and SRT join the WAV on stop. Read [Files and locations](/files-and-paths/) for the folder and [Dictation](/dictation/) for the mode and its limits.

## The take clock

Left of the level bar the panel shows a clock. It is hidden at rest and appears with a take:

| Take | What the clock shows |
|---|---|
| Microphone with a limit (`continuous: false`) | The time left to `max_record_s`, with a minus sign — `−01:55` |
| Continuous dictation (`continuous: true`, the default) | Elapsed take time, neutral |
| System audio | Elapsed take time, neutral |

The clock counts down with a minus only where a limit exists, rounds up so the last second reads `00:01`, and turns amber under 30 seconds and red under 10. The digits are monospaced in a fixed-width column, so the line below does not shift. Hovering explains what the number counts: "time left until the take limit (MM:SS)" or "take time". The limit is fixed when the take starts, so a settings change mid-take applies to the next one, and a take that ends earlier on silence ends before the countdown reaches zero — the clock names the limit, not the only ending.

## Privacy mode

The eye button hides the streaming text and the last text. The microphone level stays visible, so you can still see that the app hears you. The status line disappears after 30 seconds.

`hud_privacy: true` starts the panel in privacy mode.

## The recognition overlay

While a phrase is being recognized, the panel dims and a percentage runs across it. The percentage is an animated estimate, not a measurement:

- about 90% in the first half-second;
- a ceiling of 96% until the text is ready;
- 100% only when the text is actually ready.

A thin line runs from ice to cyan, and the overlay fades when the text appears.

## The update button

When a new release is found, a blue **Update** button appears on the panel. It uses the same update path as the tray and the settings.

## Meetings HUD

When **Meetings** is enabled (`meetings_enabled: true`), the vector icon in the Dictation HUD toggles a portrait floating **Meetings HUD** (`348×560`, borderless rounded topmost panel matching the Dictation HUD):

- `Segoe UI` transcript font, a slimmer `5 px` dark scrollbar, brighter labels, bordered pill buttons, an inline `?` help button, and auto-sized dual audio meters (**You** mic + **Them** WASAPI loopback);
- meeting title input and saved meeting picker;
- live transcript search with inline highlighting;
- quick actions: **MD**, **SRT**, **Notes**, and **Folder**;
- **Pause** / **Resume** cleanly releases the microphone so regular dictation can run unobstructed, and switching back to Dictation automatically pauses an active meeting recording.

Regular dictation always keeps priority over meeting capture.

Saved meetings can also be searched and exported offline via the standalone read-only CLI (`app/meetings_cli.py`, see [Command line](/cli/)) and queried through five read-only offline Meetings MCP tools (`app/vibeforma/mcp_server.py`, see [Local API](/local-api/)).

## The file progress strip

A file or a folder batch adds a strip at the bottom of the panel. It shows the state, the current file name, its percent, a progress bar and — for a batch — the counter `N/M — P%` with the number of failed files. The strip stays for the whole queue, shows the error of one file while the batch continues, and hides a finished result after 8 seconds.

The strip never takes the dictation overlay's place: dictation has priority and pauses a running file between segments. Details are on [File transcription](/file-transcription/).

## The tray menu

The tray icon is colored by service state. Its menu carries these items; conditional ones appear only when they apply:

1. Settings
2. Show panel
3. **Dictate with screenshot...**
4. **Transcribe file…**
5. **Transcribe folder…**
6. Cancel batch — while a batch runs
7. Open result folder — after a finished file job
8. Setup assistant
9. Diagnostics
10. Release notes — when an update is found
11. Update to `<version>` — when an update is found
12. Update later — when an update is found
13. Pause / resume
14. Input device
15. Model
16. Recognition language
17. History
18. Retranscribe last — asks for a prompt and puts the new text in the panel draft
19. Undo last insertion
20. Logs folder
21. Exit

The tray is the way back when the panel is hidden. A second launch does not start a second copy: it asks the running instance to show the panel.

## Autostart

Autostart is created by the installer and can be toggled in **Settings → System**. It starts the service with Windows so the hotkey is available without opening anything.

## One instance

A single-instance lock (`service.lock`) prevents two services from running at once. Two services would fight over the microphone, the hotkey and the local API port.

## status.json

The service writes `status.json` on every state change. It is a convenience for scripts, not a source of truth. It contains the state, version, pid and timestamp. A status response older than 60 seconds is not trusted.

## Where to go next

- [Keyboard shortcuts](/hotkeys/) — the keys the panel and settings use.
- [Dictation](/dictation/) — the full dictation loop.
- [File transcription](/file-transcription/) — the tray actions and the progress strip.
- [Updates](/updates/) — how the update button behaves.
- [Files and locations](/files-and-paths/) — `status.json`, `service.lock` and logs.
