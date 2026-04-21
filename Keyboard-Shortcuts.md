# Keyboard Shortcuts

dictee uses **global keyboard shortcuts** to toggle dictation without touching the mouse. The shortcut is bound by the [Setup Wizard](Installation) on first run and can be rebound later via the setup UI or directly in your desktop's shortcut settings.

Two shortcuts exist: one for **plain dictation** (transcribe in source language) and one for **dictation + translation** (transcribe then translate to your chosen target). Both support an optional **double-tap** mode (press twice quickly to start, once to stop) for accidental-press protection.

## Table of Contents
- [Default shortcuts](#default-shortcuts)
- [Capture from Setup Wizard](#capture-from-setup-wizard)
- [KDE Plasma](#kde-plasma)
  - [kglobalaccel integration](#kglobalaccel)
- [GNOME](#gnome)
  - [Custom shortcut via gsettings](#gsettings)
- [Tiling window managers](#tiling-wms)
  - [Sway (swaymsg bindsym)](#sway)
  - [i3 (bindsym)](#i3)
  - [Hyprland (binds = …)](#hyprland)
- [Double-tap mode](#double-tap-mode)
- [Custom keys via `/dev/input`](#dev-input-fallback)

> **Stub** — full content coming in wave V4.

## Default bindings

| Action | Default | Configurable |
|--------|---------|--------------|
| Toggle dictation | `Super+Space` | Yes |
| Toggle dictate + translate | `Super+Shift+Space` | Yes |
| Cancel current dictation | `Super+Escape` | Yes |

For tray and plasmoid integration with shortcuts, see [Tray-Icon](Tray-Icon) and [Plasmoid-Widget](Plasmoid-Widget).
