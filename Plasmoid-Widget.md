🌐 Language: **English** | [Français](fr-Plasmoid-Widget)

# Plasmoid Widget

The dictee **KDE Plasma 6 plasmoid** is a native widget you add to a panel or desktop. It gives you one-click dictation, real-time audio visualization with **5 animation styles**, quick selectors for audio source / ASR backend / translation engine / target language, three action buttons (dictation / translation / meeting) and three toggles (LLM / Context / Short).

Any change you make in the plasmoid is mirrored instantly in the [Tray-Icon](Tray-Icon) and in the `dictee` shell command — pick whichever interface you prefer, they stay in sync.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/plasmoid_1.3.png" alt="Plasmoid — panel and popup" width="720">
</p>

## Table of Contents
- [Requirements](#requirements)
- [Install](#install)
- [Add to panel or desktop](#add-to-panel-or-desktop)
- [Compact vs full representation](#compact-vs-full-representation)
- [5 animation styles](#5-animation-styles)
- [Selectors: audio / ASR / translation / language](#selectors)
- [LLM / Context / Short toggles](#llm--context--short-toggles)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Requirements

- **KDE Plasma 6** (6.0 or later) — Plasma 5 is not supported; use the [Tray-Icon](Tray-Icon) instead
- `dictee` main binary installed (see [Installation](Installation))

---

## Install

The plasmoid is bundled with the main dictee package — if you've already installed dictee, it's there:

```bash
# Debian / Ubuntu
sudo apt install ./dictee-cuda_1.3.0_amd64.deb

# Fedora
sudo dnf install ./dictee-cuda-1.3.0-1.x86_64.rpm

# Arch
makepkg -si
```

Plasmoid only, without the rest of dictee (Fedora RPM, or the raw `.plasmoid` file usable on any distro with Plasma 6):

```bash
# Fedora
sudo dnf install ./dictee-plasmoid-1.3.0-1.noarch.rpm

# Any distro with KDE Plasma 6
kpackagetool6 -t Plasma/Applet -i ./dictee.plasmoid
```

To uninstall the standalone plasmoid:

```bash
kpackagetool6 -t Plasma/Applet -r com.github.rcspam.dictee
```

---

## Add to panel or desktop

1. Right-click on a **panel** or empty **desktop area**
2. **Add Widgets…**
3. Search for **"Dictée"**
4. Drag onto the panel or click

The widget appears in a **compact** form on panels (circular icon with status color) and a **full** popup when clicked.

---

## Compact vs full representation

### Compact representation

- **Circular icon** (microphone) with color coding:
  - Gray: idle (daemon ready, no dictation)
  - Green: recording
  - Blue: transcribing
  - Orange: setup needed (first run)
  - Red: daemon offline
- **Tooltip** on hover shows current backend and shortcut
- **Click** → opens the full popup

### Full representation (popup)

Three main **action buttons** (each with a state-dependent label and a red pulsing dot when active):

- 🎙 **Dictation** → **Stop** while recording
- 🌐 **Translate** → **Stop** while recording
- 👥 **Meeting** → **Start meeting** when ready → **Stop meeting** while recording (requires Sortformer model for speaker diarization)

Three **toggles** (see [section below](#llm--context--short-toggles) for details):

- 🤖 **LLM** — enable/disable Ollama post-processing (grammar + spell correction)
- 🎧 **Context** — accumulate audio from previous dictations to improve recognition of short or technical words
- 🔒 **Short** — keepcaps for acronyms

Additional controls in the popup:

- Large animated status indicator with the selected [animation style](#5-animation-styles)
- **Audio source** combo — pick the mic, monitor or app to record from
- **ASR backend** combo — Parakeet / Canary / Vosk / Whisper (greyed-out if not installed)
- **Translation engine** combo — Google / Bing / Ollama / LibreTranslate (disabled when ASR is Canary, which translates natively)
- **Target language** combo — only used by the 🌐 Translate button
- 📁 **Transcribe file** — open an audio file for transcription
- ⚙ **Configure Dictée** — launches `dictee-setup` (orange border if not yet configured)
- ↻ **Reset** (red) — stop all processes and restart the daemon
- 👁 **Preview** toggle — live microphone animation preview
- Microphone **volume slider** and mute indicator on the right side

The popup closes automatically when you trigger dictation, or when you click outside it.

---

## 5 animation styles

During recording, the widget shows a real-time audio visualization. Five styles shipped:

| Style | Preview | Description | Default |
|-------|---------|-------------|---------|
| **Bars** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-bars.svg" width="80"> | Vertical bars reacting to audio amplitude | ⭐ default |
| **Wave** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-wave.svg" width="80"> | Sine-like wave that pulses with volume | |
| **Pulse** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-pulse.svg" width="80"> | Single circle that grows/shrinks on volume peaks | |
| **Dots** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-dots.svg" width="80"> | Row of dots with individual brightness | |
| **Waveform** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-waveform.svg" width="80"> | Scrolling amplitude waveform (oscilloscope-style) | |

Each style has its own settings (sensitivity, colors, size, speed) — tweak them via right-click → **Configure Dictée…**.

---

<a id="selectors"></a>
## Selectors: audio / ASR / translation / language

The popup exposes four combo boxes, all changing settings on the fly (no restart):

- **Audio source** — picks the recording device. The list comes from PipeWire/PulseAudio and includes physical mics, monitor sources (to capture system audio) and individual apps.
- **ASR backend** — Parakeet, Canary, Vosk or Whisper. Only installed backends are enabled; the others appear greyed-out. Each backend has its own language coverage (25 languages for Parakeet, 4 for Canary, 99 for Whisper, 20+ for Vosk).
- **Translation engine** — Google, Bing, Ollama or LibreTranslate. Disabled when the ASR backend is Canary (Canary translates natively, so no external engine is needed). Red border if LibreTranslate or Ollama isn't running.
- **Target language** — the language the 🌐 Translate button translates *into*. The list is refreshed to match the active translation engine.

The source language used by the ASR backend follows the combo in `dictee-setup`, not this popup.

---

## LLM / Context / Short toggles

Three switches in the popup:

- 🤖 **LLM** — bypass Ollama post-processing when off (grammar + spell correction)
- 🎧 **Context** — accumulate audio from previous dictations to improve recognition of short or technical words
- 🔒 **Short** — keepcaps for acronyms (applies to both normal and translation pipelines)

Toggle them anywhere (plasmoid, tray, `dictee` CLI) and the change propagates instantly to the other interfaces.

Diarization (Meeting) is **not** a toggle — it's triggered via the Meeting action button for a single recording.

---

## Configuration

Two entry points, doing different things:

- The **⚙ Configure Dictée** button inside the popup launches `dictee-setup` — that's where you configure the ASR backend, translation engine, LLM model and keyboard shortcut.
- **Right-click on the widget → Configure Dictée…** opens the widget's own settings page, where you pick the animation style and tune its look (colors, size, sensitivity, speed).

Changes apply live in both cases — no widget restart needed.

---

## Animated demo

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/demo-plasmoid-v2.gif" alt="Plasmoid in action" width="720">
</p>

## Troubleshooting

- **Widget not in the "Add Widgets…" list** — re-log into Plasma (or run `kquitapp6 plasmashell && kstart plasmashell`) and search for "Dictée" again.
- **Animation stutters on Intel iGPU** — switch to the **Dots** or **Pulse** style, which are lighter than Bars or Waveform.
- **Popup shows "Setup needed" (orange)** — click the **⚙ Configure Dictée** button to launch `dictee-setup` and finish the first-run wizard.
- **Daemon shows offline (red)** — click the **↻ Reset** button in the popup to restart the dictation services.

More help: [Troubleshooting](Troubleshooting#plasmoid-hidden).

---

## Next steps

- [Tray-Icon](Tray-Icon) — alternative UI for non-KDE desktops
- [Keyboard-Shortcuts](Keyboard-Shortcuts) — bind dictation keys
