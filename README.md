# OnCue

[English](README.md) ｜ [中文](README-zh.md)

A teleprompter for on-camera talks that runs entirely in your browser. The whole app is one file, `index.html`, with no install and no build step.

For full instructions, click **?** in the top-right corner of the page.

## Getting started

- Open `index.html` in Chrome or Edge.
- If the microphone permission prompt comes back every time, serve the folder instead: `python3 -m http.server 8000`, then visit <http://localhost:8000>.
- Open `index.html?test` to run the built-in self tests (results are in the browser console).

## Features

- **Scripts**: keep multiple scripts, saved in your browser. Text in `[square brackets]` is a cue: it's shown on the prompter but not read.
- **Two modes**: steady scroll at a set speed, or smart follow, which tracks your voice and keeps the current line on the reading line.
- **Speech recognition**: the browser's built-in Web Speech API (free), or OpenAI Realtime.
- **Timer**: set a target duration and get a countdown warning before time runs out. In smart follow, the timer also projects your finishing time from your pace.
- **Recording**: record from your camera and microphone, with a small self-view window beside the text. Exports MP4 or WebM.
- **Virtual background**: auto person cutout (MediaPipe) or green screen.
- **Subtitles**: recording in smart follow also exports SRT, VTT or TXT subtitles, with text taken from your script and timing from your voice.
- **AI assistant**: suggests gestures, emphasis, pauses and other cues for your script. Works with Claude or any OpenAI-compatible API.
- **Chinese and English interface**.

All data, including API keys, stays in your browser. The only external download is the MediaPipe model, and only when you turn on auto cutout.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play / pause |
| R | Reset |
| M | Switch mode |
| + / − | Font size |
| ↑ / ↓ | Scroll speed |
| ← / → | Previous / next sentence |
| F | Full screen |
| ? | User guide |
| Esc | Close settings / back to editor |

## Development

The top of `index.html` has a table of contents. Search for `==== <name>` to jump to a section.

- **Settings** are defined in `SETTINGS_SCHEMA`. The settings panel, defaults and saving are generated from it. Add the label to `I18N` as `set.<key>`.
- **User actions** go in `Actions` and must be listed in `PUBLIC_ACTIONS`. Buttons use `data-action="name"`.
- **Speech recognizers** implement `isSupported / start / stop` and are registered in `RECOGNIZERS`.
- **Storage changes**: increment `CONFIG.schemaVersion` and add a migration in `migratePersisted`.
- After changing anything, open `?test` and make sure all self tests pass.
