🌐 Language: **English** | [Français](fr-Plasmoid-Widget)

# Plasmoid Widget

```mermaid
flowchart LR
    U["👤 User click"] --> P["Plasmoid (QML)"]
    P -- "writes" --> S["/dev/shm/.dictee_state_UID"]
    S -- "inotify watch" --> T["Tray icon (PyQt6)"]
    S -- "inotify watch" --> C["dictee (shell)"]
    T -- "reflects state" --> U
    P -- "reflects state" --> U
    C -- "triggers" --> D["transcribe-daemon (Rust)"]
```

The dictee **KDE Plasma 6 plasmoid** is a native QML widget you add to a panel or desktop. It gives you one-click dictation start/stop, visual recording/transcription feedback with **5 animation styles**, a language selector, and direct toggles for LLM correction, short-text mode, and meeting (diarization) mode.

It shares live state with the [Tray-Icon](Tray-Icon) and the `dictee` shell command via a filesystem watcher on `/dev/shm/.dictee_state`, so any change made in the plasmoid is reflected instantly in all interfaces (cross-process sync introduced in v1.3).

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/plasmoid_1.3.png" alt="Plasmoid — panel and popup" width="720">
</p>

## Table of Contents
- [Requirements](#requirements)
- [Install from package](#install-from-package)
- [Manual install from tarball](#manual-install-from-tarball)
- [Add to panel or desktop](#add-to-panel-or-desktop)
- [Compact vs full representation](#compact-vs-full-representation)
- [5 animation styles](#5-animation-styles)
- [Language selector](#language-selector)
- [LLM / Short / Meeting toggles](#llm--short--meeting-toggles)
- [Cross-process sync with tray](#cross-process-sync)
- [Light/dark theme detection](#lightdark-theme-detection)
- [Configuration page](#configuration-page)
- [Known quirks](#known-quirks)

---

## Requirements

- **KDE Plasma 6** (6.0 or later)
- `dictee-plasmoid` package installed (bundled with the main `.deb`/`.rpm`, also standalone)
- `dictee` main binary available in `PATH`
- QML runtime and `plasma-framework6` (installed automatically by the `.deb`)

Plasma 5 is **not supported** in v1.3. Users still on Plasma 5 can use the [Tray-Icon](Tray-Icon) instead (PyQt6, works everywhere).

---

## Install from package

The plasmoid is bundled with the main dictee package:

```bash
# Debian / Ubuntu
sudo apt install ./dictee-cuda_1.3.0_amd64.deb   # plasmoid included

# Fedora
sudo dnf install ./dictee-cuda-1.3.0-1.x86_64.rpm

# Arch
makepkg -si
```

A **standalone package** is also published (for users who only want the plasmoid):

```bash
sudo apt install ./dictee-plasmoid_1.3.0_all.deb
```

---

## Manual install from tarball

If you built from source or want to install without touching system paths:

```bash
# Install to the user's Plasma directory
kpackagetool6 -t Plasma/Applet -i /usr/share/dictee/dictee.plasmoid

# or, if you have the tarball only
tar xzf dictee-plasmoid_1.3.0.tar.gz
kpackagetool6 -t Plasma/Applet -i ./dictee-plasmoid_1.3.0
```

Uninstall:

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

Shows:

- Large animated status indicator with the selected [animation style](#5-animation-styles)
- **Current language** combo box (source language for the ASR backend)
- **Action buttons**:
  - 🎙 Dictate (main action)
  - 🌐 Dictate + Translate
  - ⏹ Cancel (during recording)
- **Toggles**:
  - 🤖 LLM correction on/off
  - 🔒 Short-text keepcaps on/off
  - 👥 Meeting mode (diarization) on/off
- **Settings gear** → opens the Configuration page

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

All five styles support:

- **Hanning envelope** (shape + center frequency) — smoother animation, less flickery
- **Per-style sensitivity curve** — tune responsiveness to quiet vs loud speech
- **Color gradients** — blend between two Plasma theme colors
- **Fine-tuning** — bar count, spacing, radius, animation speed

Configuration is per-style (each has its own section in the Configuration page).

---

## Language selector

A compact combo box in the popup lets you switch the **source language** on the fly:

- Changes take effect on the next dictation (no restart needed)
- 25 languages for Parakeet, 4 for Canary, 99 for Whisper, 20+ for Vosk
- Dynamic list — fetched from `dictee-translate-langs <backend>` (matches setup wizard exactly)
- Width forced to 6 gridUnits so 5-char codes (`pt-BR`, `zh-CN`) are not elided

The selector respects the **ASR backend's language support** — if you switch to Canary, the list shrinks to EN/DE/ES/FR.

---

## LLM / Short / Meeting toggles

Three switches exposed directly in the popup (new in v1.3):

- 🤖 **LLM correction** — bypasses Ollama post-processing when off
- 🔒 **Short-text keepcaps** — preserves user-defined capitalization for acronyms
- 👥 **Meeting mode** — switches ASR to diarization-aware daemon

These toggles **persist cross-process**: changing the LLM toggle in the plasmoid flips it in the tray and in `dictee.conf` simultaneously (via `/dev/shm/.dictee_state` watcher). See [Cross-process sync](#cross-process-sync) below.

---

## Cross-process sync

State is stored in three files under `/dev/shm` (tmpfs) with a `QFileSystemWatcher` on each:

```
/dev/shm/.dictee_state              # status: idle | recording | transcribing | offline
/dev/shm/.dictee_state.lock         # flock-based write coordination
/dev/shm/.dictee_toggles             # LLM/Short/Meeting state (key=value)
```

Multi-user safe: a UID suffix is appended to file names (`/dev/shm/.dictee_state_1000` for user 1000), introduced in v1.3-beta1 to prevent multi-user systems from clobbering each other's state.

All three interfaces ([plasmoid](Plasmoid-Widget), [tray](Tray-Icon), `dictee` shell script) subscribe and react to these files. Latency from one interface to another: **< 50 ms** on a modern kernel with inotify.

---

## Light/dark theme detection

The widget colors follow the active Plasma theme automatically. Detection logic (in `main.qml`):

1. Read `Kirigami.Theme.backgroundColor`
2. Compute perceived brightness
3. If brightness > 127 → light theme, else dark
4. Adjust banner/text colors accordingly

A second path covers the case where `Kirigami.Theme` returns default-empty colors (fresh Plasma 6 session on Fedora): fall back to Qt palette, which always reflects the actual displayed colors.

The fix for "dark banner on fresh Fedora KDE light session" landed in v1.3-rc1 (commit `72ec24f`).

---

## Configuration page

Accessed via the widget's **Settings** gear icon or via Plasma's widget configuration (right-click → **Configure Dictée…**).

Three tabs:

1. **General** — backend selection, ASR/translation, language, keyboard shortcut
2. **Animation** — per-style settings (5 styles × ~10 parameters each)
3. **Advanced** — debug logging, daemon restart button, reset to defaults

Changes apply live (no widget restart). The "Apply" button writes to both `~/.config/dictee.conf` and the plasmoid's QML config in sync.

---

## Animated demo

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/demo-plasmoid-v2.gif" alt="Plasmoid in action" width="720">
</p>

## Known quirks

### Popup doesn't close on deactivate

Fixed in v1.3-rc1 (commit `130ab95`). Earlier versions could leave the popup "orphaned" after a ColumnLayout → RowLayout refactor misplaced `onVisibleChanged`. Workaround for older versions: click the compact icon again to toggle.

### Dropdown width elides 5-char codes

Fixed in v1.3-rc1. Language combo popup width forced to 6 gridUnits via `Component.onCompleted: popup.width = ...`. On older versions, codes like `pt-BR` / `zh-CN` were elided to `pt…` / `zh…`.

### Animation lags on low-end iGPU

The QML renderer can stutter on integrated Intel graphics at 60 Hz. Mitigation: switch to the **Dots** or **Pulse** style (less GPU-intensive than Bars or Waveform), or lower the animation FPS in the config.

---

## Next steps

- [Tray-Icon](Tray-Icon) — alternative UI for non-KDE desktops
- [Keyboard-Shortcuts](Keyboard-Shortcuts) — bind dictation keys
- [Troubleshooting](Troubleshooting#plasmoid-hidden) — plasmoid not visible
- [Developer-Guide](Developer-Guide) — plasmoid source architecture
