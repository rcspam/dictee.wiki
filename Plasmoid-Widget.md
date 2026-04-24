🌐 Language: **English** | [Français](fr-Plasmoid-Widget)

# Plasmoid Widget

The dictee **KDE Plasma 6 plasmoid** is a native widget you add to a panel or desktop. It gives you one-click dictation, real-time audio visualization with **5 animation styles**, quick selectors for audio source / ASR backend / translation engine / target language, three action buttons (dictation / translation / meeting) and three toggles (LLM / Context / Short).

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/plasmoid_1.3.png" alt="Plasmoid — panel and popup" width="720">
</p>

## Table of Contents
- [Requirements](#requirements)
- [Install](#install)
- [Add to panel or desktop](#add-to-panel-or-desktop)
- [Compact vs full representation](#compact-vs-full-representation)
- [5 animation styles](#5-animation-styles)
- [LLM / Context / Short toggles](#llm--context--short-toggles)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Requirements

- **KDE Plasma 6** (6.0 or later) — Plasma 5 is not supported; use the [Tray-Icon](Tray-Icon) instead
- Dictée app installed (see [Installation](Installation))

---

## Install

The plasmoid is bundled with the main dictee package — if you've already installed dictee, it's there. Each main package comes in **CUDA** (NVIDIA GPU) and **CPU** (no GPU) variants:

```bash
# Debian / Ubuntu — CUDA
sudo apt install ./dictee-cuda_1.3.0_amd64.deb
# Debian / Ubuntu — CPU
sudo apt install ./dictee-cpu_1.3.0_amd64.deb

# Fedora — CUDA
sudo dnf install ./dictee-cuda-1.3.0-1.x86_64.rpm
# Fedora — CPU
sudo dnf install ./dictee-cpu-1.3.0-1.x86_64.rpm

# Arch (CPU or CUDA depending on your setup)
makepkg -si
```

Plasmoid only, without the rest of dictee — two options:

```bash
# Fedora: standalone RPM
sudo dnf install ./dictee-plasmoid-1.3.0-1.noarch.rpm

# Any distro with KDE Plasma 6: the raw .plasmoid file
kpackagetool6 -t Plasma/Applet -i ./dictee.plasmoid
```

> There is no standalone `.deb` for the plasmoid — on Debian/Ubuntu, use the main package (cuda/cpu) or the raw `.plasmoid`.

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

### Compact representation (panel icon)

The panel icon is a live **audio visualizer** that reacts to the microphone in real time. Its shape follows the [animation style](#5-animation-styles) you pick in the widget settings (default: **Bars**, but you can switch to Wave, Pulse, Dots or Waveform). It's animated during recording and transcription, and static when idle.

Colors follow the active Plasma theme:

| State | Icon | Meaning |
|---|---|---|
| Idle | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-idle.svg" width="48"> | Daemon ready, waiting for dictation — theme text color (black on light, white on dark) |
| Recording | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-recording.svg" width="48"> | Recording in progress — theme highlight color |
| Transcribing | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-transcribing.svg" width="48"> | Daemon is processing audio — theme positive color, icon pulses softly |
| Offline | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-offline.svg" width="48"> | Daemon stopped or not installed — theme negative color, icon dims to 70 % |

Interactions:

- **Left click** → open / close the popup
- **Middle click** → start / stop dictation directly without opening the popup
- **Hover** → tooltip showing current backend and shortcut

### Full representation (popup)

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/plasmoid_icon.png" alt="Plasmoid popup" width="720">
</p>

The popup is organized top-to-bottom, with a microphone volume strip on the right side:

**Header** — "Dictée" title + <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/window-pin.svg" width="22" height="22" style="vertical-align: middle;"> pin button (keeps the popup open instead of closing on click-outside).

**Daemon status row** — a framed group with a colored dot and a status label, plus a small ▶ / ■ button to start or stop the daemon:

| Icon | Label | Meaning |
|---|---|---|
| <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-offline.svg" width="32"> | *Stopped* / *Not installed* / *Not configured* | Daemon offline |
| <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-idle.svg" width="32"> | *Active* | Daemon ready, no dictation in progress |
| <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-recording.svg" width="32"> | *Recording…* | Currently capturing audio |
| <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-transcribing.svg" width="32"> | *Transcribing…* | Processing captured audio |
| <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-switching.svg" width="32"> | *Switching…* | Switching ASR backend |
| <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/plasmoid-icon-diarize.svg" width="32"> | *Preparing…* / *Diarize ready* / *Diarizing…* | Meeting mode states |

Next to the status, a small **Dictée banner** logo and the **Audio source** combo (mic / monitor / app).

**Three main action buttons**:

- <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/audio-input-microphone.svg" width="22" height="22" style="vertical-align: middle;"> **Dictation** — start / stop a dictation
- <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/translate.svg" width="22" height="22" style="vertical-align: middle;"> **Translate** — start / stop a dictation with translation
- <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/wiki/group.svg" width="22" height="22" style="vertical-align: middle;"> **Meeting** — activates, then starts and stops (requires Sortformer model)

**Backend + toggles row**:

- **ASR** combo — Parakeet / Canary / Vosk / Whisper (greyed-out if not installed)
- Checkboxes: **LLM** / **Context** / **Short** (see [toggles section](#llm--context--short-toggles))
- **Translation** combo — Google / Bing / Ollama / LibreTranslate (disabled when ASR is Canary, which translates natively)
- **Target language** combo — the translation target language

**Footer row**:

- 📁 **Transcribe file** — opens the transcription window (see [Transcribe-Files](Transcribe-Files) for the full walkthrough)
- ⚙ **Configure Dictée** — launches `dictee-setup` (orange border when not yet configured)
- ↻ **Reset** (red) — stop all processes and restart the daemon
- 👁 **Preview** toggle — live microphone animation preview (so you can tune sensitivity without recording)

**Right column** (microphone strip): mic mute indicator at the top, vertical volume slider with a live level meter.

The popup closes automatically when you trigger dictation, or when you click outside (unless pinned).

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

Each style has its own parameter block (only the active style's block is shown in the [settings dialog](#configuration)):

- **Bars** — Sensitivity (2.0×), Number of bars (15), Bar spacing (2 px), Bar corner radius (1), Min height (20 %), Idle breathing animation, Animation speed (300 ms)
- **Wave** — Sensitivity, Width (80 px), Line thickness (3 px), Wave frequency (2.0), Amplitude (80 %), Wave speed (400 ms), Fill under wave
- **Pulse** — Sensitivity, Number of rings (3), Ring thickness (2 px), Pulse speed (800 ms)
- **Dots** — Sensitivity, Number of dots (9), Dot size (6 px), Dot spacing (3 px), Bounce amplitude (40 %), Bounce speed (400 ms)
- **Waveform** — Sensitivity, Number of bars (17), Bar spacing (2 px), Bar corner radius (2), Min height (10 %)

---

## LLM / Context / Short toggles

Three switches in the popup:

- 🤖 **LLM** — adds a post-processing pass using the LLM configured in `dictee-setup`
- 🎧 **Context** — tries to respect the context of the previous sentences, helps avoid homophones
- 🔒 **Short** — keeps lowercase for phrases shorter than 3 words (configurable) — handy when you dictate a correction, for example

---

## Configuration

Two entry points, doing different things:

- The **⚙ Configure Dictée** button inside the popup launches `dictee-setup` — that's where you configure the ASR backend, translation engine, LLM model and keyboard shortcut.
- **Right-click on the widget → Configure Dictée…** opens the widget's own settings dialog, where you tune the behaviour and look of the plasmoid itself.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/config_plasmoid.png" alt="Plasmoid settings dialog" width="720">
</p>

The widget settings dialog has a **General** page (below) plus the standard Plasma **Keyboard Shortcuts** and **About** pages.

### General section

| Option | Default | What it does |
|---|---|---|
| Polling interval (ms) | 1500 | How often the widget re-reads the daemon state file |
| Show last transcription | ✓ | Display the last transcribed text in the popup |
| Preview mode (test with mic) | ✗ | Animate the icon from live mic input without starting a dictation — handy for tuning sensitivity |
| Audio context buffer | ✗ | Same as the **Context** toggle in the popup (see [toggles](#llm--context--short-toggles)) |
| Microphone volume | — | Live slider mirroring the popup's volume strip |
| Noise floor | — | **Calibrate** button: samples ambient noise to set an automatic threshold |
| Noise gate | 5 % | Values below this threshold are zeroed in the animation |
| Envelope shape | Normal | Hanning window power — flat / normal / peaked |
| Envelope center | 566 Hz | Frequency where the envelope peaks (low / center / high) |

### Animation section

| Option | Default | What it does |
|---|---|---|
| Reset icon settings | — | **Reset to defaults** button — restores every animation parameter |
| Animation style | Bars | Dropdown: Bars (default), Wave, Pulse, Dots, Waveform |
| Rainbow colors | ✗ | Cycle hues across the animation instead of using the theme color |
| Start hue / End hue | 0° / 270° | Hue range when Rainbow colors is on |
| Preview | — | Live preview of the current style |

The parameters specific to each style (Bars, Wave, Pulse, Dots, Waveform) are listed in the [5 animation styles](#5-animation-styles) section above.

Changes apply live — the preview updates as you drag a slider, and the panel icon picks up the new look as soon as you click **Apply**.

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
