🌐 Language: **English** | [Français](fr-Tray-Icon)

# Tray Icon

The **dictee tray icon** (`dictee-tray`) is a small icon that sits in your system tray and lets you start / stop a dictation in one click. It works anywhere you have a system tray — GNOME, KDE Plasma, XFCE, Cinnamon, MATE, Sway + Waybar, Hyprland + Waybar, LXQt — and is the go-to UI when the [Plasmoid-Widget](Plasmoid-Widget) is not an option (non-KDE, or KDE Plasma 5).

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/tray_1.3.png" alt="Tray icon with menu open" width="960">
</p>

## Table of Contents
- [When to use tray vs plasmoid](#when-to-use-tray-vs-plasmoid)
- [Install](#install)
- [Launch it](#launch-it)
- [How to use it](#how-to-use-it)
  - [Clicks](#clicks)
  - [Right-click menu](#right-click-menu)
- [Status icons](#status-icons)
- [Troubleshooting](#troubleshooting)

---

## When to use tray vs plasmoid

| Desktop | Recommended | Why |
|---|---|---|
| KDE Plasma 6 | [Plasmoid-Widget](Plasmoid-Widget) | Native widget with animated popup |
| KDE Plasma 5 | Tray | No Plasma 5 widget shipped |
| GNOME (Ubuntu) | Tray | AppIndicator works out of the box |
| GNOME (other) | Tray + [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/) | GNOME removed native tray in 3.26 |
| XFCE / Cinnamon / MATE / LXQt | Tray | Native tray support |
| Sway / Hyprland / i3 | Tray via Waybar (SNI module) | Otherwise use keyboard shortcuts only |

You don't need both — pick one. Running tray + plasmoid on the same KDE session just duplicates the status indicator.

---

## Install

The tray is bundled with the main dictee package — if Dictée is installed, the tray is already there. No standalone package.

See [Installation](Installation) for the package commands (CUDA / CPU × deb / rpm).

---

## Launch it

Easiest way: open `dictee-setup` → **Visual feedback** tab → turn on **Show notification area icon** → **Apply**. The tray starts immediately and comes back automatically at every login.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-tray-toggle.png" alt="Show notification area icon toggle in dictee-setup" width="960">
</p>

To disable the tray, do the reverse in the same tab (or click **Quit icon** in the tray menu for a one-off close — it'll come back at the next login).

### Command line (optional)

If you prefer to manage the service yourself:

```bash
# Start now + autostart on login
systemctl --user enable --now dictee-tray

# Stop + remove autostart
systemctl --user disable --now dictee-tray

# One-off launch, no autostart
dictee-tray &
```

The tray waits for the graphical session to be ready before showing up, so there's no race with your panel or shell.

---

## How to use it

### Clicks

| Click | Action |
|---|---|
| Left click | Start or stop a dictation (or use the menu) |
| **Ctrl + left click** | Start a dictation with translation |
| Middle click or **ESC** | Cancel the current recording / transcription |
| Right click | Open the menu (see below) |

### Right-click menu

The menu is structured top-to-bottom:

**Actions**

- **Start dictation**
- **Start translation**
- **Cancel** — aborts whatever is running

**Daemon status** — a row with a colored dot + short status text (see [status icons](#status-icons))

**Backends**

- **ASR backend** ▸ Parakeet · Canary · Vosk · Whisper (only installed backends are enabled)
- **Translation** ▸ Google · Bing · LibreTranslate · Ollama (disabled when ASR = Canary, which translates natively)

**Actions on files & meetings**

- **Transcribe a file…** — opens the transcription window (see [Transcribe-Files](Transcribe-Files))
- **Meeting** — tick it to enable diarization on the next recording
- **Keep meeting active** — stays on for multiple back-to-back recordings (only available while Meeting is ticked)

**Toggles** (same three switches as in the plasmoid popup)

- **LLM post-processing** — adds a post-processing pass using the LLM configured in `dictee-setup`
- **Audio context** — tries to respect the context of the previous sentences, helps avoid homophones
- **Short text fix** — keeps lowercase for phrases shorter than 3 words (handy for corrections)

**Footer**

- **Configure Dictée** — launches `dictee-setup`
- **Toggle voice commands cheatsheet** — opens / closes the [floating cheatsheet](Voice-Commands#floating-cheatsheet) (always-on-top window listing every voice command in your source language)
- **! Reset** — stops all processes and restarts the daemon
- **Quit icon** — closes the tray (dictation still works via shortcuts)

---

## Status icons

The icon changes shape and color to reflect what the daemon is doing:

| State | Icon | Meaning |
|---|---|---|
| Ready | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-active.svg" width="36"> | Daemon ready, waiting for a dictation |
| Recording | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-recording.svg" width="36"> | Capturing audio |
| Transcribing | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-transcribing.svg" width="36"> | Processing the recording |
| Meeting | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-diarize.svg" width="36"> | Meeting mode active (diarization) |
| Inactive | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-inactive.svg" width="36"> | Daemon stopped |
| Offline | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-offline.svg" width="36"> | Daemon unavailable |

Ready and Inactive each ship a light and a dark variant; the tray picks the right one based on your desktop theme.

---

## Troubleshooting

- **No icon on GNOME** — install the [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/) and log out/in.
- **No icon on Sway / Hyprland / i3** — add a tray module to Waybar (or any SNI-capable bar); otherwise rely on [Keyboard-Shortcuts](Keyboard-Shortcuts).
- **Icon doesn't appear at all** — check that `xdg-desktop-portal` is installed (and the backend matching your desktop: `-kde`, `-gnome`, `-wlr`).
- **Icon stays red ("Offline")** — click **! Reset** in the menu. If that doesn't help, see [Troubleshooting](Troubleshooting#daemon-offline).

---

## Next steps

- [Plasmoid-Widget](Plasmoid-Widget) — KDE-native alternative with animations and a richer popup
- [Keyboard-Shortcuts](Keyboard-Shortcuts) — works with or without the tray
