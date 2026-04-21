# Tray Icon

The dictee **system tray icon** (`dictee-tray`) runs as a PyQt6 background service. It offers an alternative to the [Plasmoid-Widget](Plasmoid-Widget) for non-KDE desktops (GNOME, XFCE, Sway, etc.) and provides the same functionality: start/stop dictation, status indicator, language menu, and toggles.

On **KDE Plasma**, the tray icon integrates via the StatusNotifierItem (SNI) protocol. On **GNOME/Ubuntu**, it uses the AppIndicator3 fallback (auto-detected at startup). Both modes support automatic light/dark theme tracking.

## Table of Contents
- [When to use tray vs plasmoid](#tray-vs-plasmoid)
- [Install & launch](#install--launch)
- [Autostart as systemd user service](#autostart)
- [Menu structure](#menu-structure)
- [Status icons](#status-icons)
  - [Idle / Recording / Transcribing / Error](#icon-states)
- [Theme detection (light/dark)](#theme-detection)
- [GNOME / Ubuntu (AppIndicator)](#gnome--ubuntu)
- [Tiling WMs (Sway, i3, Hyprland)](#tiling-wms)
- [Known issues](#known-issues)

> **Stub** — full content coming in wave V4.

## Quick launch

```bash
dictee-tray &
```

Add to autostart: **System Settings → Startup and Shutdown → Autostart → Add → dictee-tray**.

For keyboard shortcuts to trigger dictation, see [Keyboard-Shortcuts](Keyboard-Shortcuts).
