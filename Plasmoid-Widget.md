# Plasmoid Widget

The dictee **KDE Plasma 6 plasmoid** is a QML widget you add to a panel or desktop. It gives you one-click dictation start/stop, visual recording/transcription feedback with 5 animation styles, language selector, and direct toggles for LLM correction, short-text mode, and meeting (diarization) mode.

It shares live state with the [Tray-Icon](Tray-Icon) and the `dictee` shell command via a filesystem watcher on `/dev/shm/.dictee_state`, so any change made in the plasmoid is reflected instantly in all interfaces (cross-process sync).

## Table of Contents
- [Install from package](#install-from-package)
- [Manual install from tarball](#manual-install-from-tarball)
- [Add to panel or desktop](#add-to-panel-or-desktop)
- [Configuration page](#configuration-page)
- [5 animation styles](#5-animation-styles)
- [Language selector](#language-selector)
- [LLM / Short / Meeting toggles](#llm--short--meeting-toggles)
- [Cross-process sync with tray](#cross-process-sync)
- [Light/dark theme detection](#lightdark-theme-detection)
- [Known quirks](#known-quirks)

> **Stub** — full content coming in wave V4.

## Requirements

- KDE Plasma 6 (6.0 or later)
- `dictee-plasmoid` package installed (bundled with the main `.deb`/`.rpm`)
- `dictee` main binary in PATH

Screenshots coming: panel view, configuration page, 5 animation styles side-by-side.
