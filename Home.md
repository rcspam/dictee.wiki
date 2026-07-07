🌐 Language: **English** | [Français](fr-Home)

# dictee — Wiki

**Linux voice dictation** with local speech recognition, optional translation, and full KDE Plasma 6 / GNOME integration. Supports 4 ASR backends (Parakeet-TDT, Canary, faster-whisper, Vosk) across 25+ languages.

This wiki is the technical companion to the [README](https://github.com/rcspam/dictee/blob/master/README.md). The README covers what dictee is, how to install it, and typical usage. The wiki dives deeper into configuration, backend internals, post-processing pipeline, troubleshooting, and contribution.

## 🚀 Three entry paths

**I want to install it** → [Installation](Installation) · [Setup-Wizard](Setup-Wizard) · [GPU-Setup](GPU-Setup)

**I want to understand how it works** → [How-It-Works](How-It-Works) (overview for non-developers) · [ASR-Backends](ASR-Backends) · [Post-Processing-Overview](Post-Processing-Overview) · [Translation](Translation) · [Configuration](Configuration)

**I want to contribute or build from source** → [Developer-Guide](Developer-Guide) · [Building from source](Developer-Guide#building-from-source) · [Testing](Developer-Guide#testing)

## 📖 Full page index

### Getting started
- [Installation](Installation) — 1-liner, `.deb`/`.rpm`/AUR/tarball, aarch64/Jetson, non-packaged distros
- [Setup-Wizard](Setup-Wizard) — first-run 8-step guided flow with end-to-end GIF walkthrough
- [Configuration](Configuration) — tab-by-tab reference of the dictee-setup UI (all backends, PP, UI options)
- [Plasmoid-Widget](Plasmoid-Widget) — KDE Plasma 6 widget, 5 animation styles, advanced settings
- [Tray-Icon](Tray-Icon) — system tray menu, light/dark themes, GNOME/Ubuntu (AppIndicator)
- [Keyboard-Shortcuts](Keyboard-Shortcuts) — KDE/GNOME shortcut capture, tiling WMs (Sway/i3/Hyprland), double shortcut
- [Voice-Commands](Voice-Commands) — every voice command per language + the floating cheatsheet (Ctrl+Alt+F9)
- [GPU-Setup](GPU-Setup) — CUDA prerequisites per distro, cuDNN, GPU detection, CPU fallback

### Speech recognition (ASR)
- [ASR-Backends](ASR-Backends) — comparison table, when to choose each backend
- [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive) — main model, 25 languages, ~5:20 min cap when called from the command line (worked around in `dictee-transcribe` since v1.3.4)
- [Canary-1B-Deep-Dive](Canary-1B-Deep-Dive) — encoder-decoder with built-in translation, 7 languages, best accuracy

### Translation
- [Translation](Translation) — 5 backends compared (Canary built-in, LibreTranslate, Ollama, Google, Bing)
- [Ollama-Setup](Ollama-Setup) — install, recommended models (Gemma 3 4B), structured prompts

### Post-processing pipeline
- [Post-Processing-Overview](Post-Processing-Overview) — full pipeline, step ordering, diagram
- [Rules-and-Dictionary](Rules-and-Dictionary) — regex rules, dictionary, ASR variants, 7 languages
- [LLM-Correction](LLM-Correction) — Ollama position (first/last/hybrid), prompts
- [Numbers-Dates-Continuation](Numbers-Dates-Continuation) — cardinal/ordinal/versions/decimals/times + continuation buffer

### Diarization & CLI
- [Diarization](Diarization) — no speaker-count limit on files since v1.4 (live meetings: up to 4), universal chunked pipeline (no VRAM cap on long files since v1.3.4)
- [CLI-Reference](CLI-Reference) — every command: `dictee`, `dictee-switch-backend`, Rust binaries

### Reference
- [Troubleshooting](Troubleshooting) — common errors, GPU OOM, logs, daemon socket
- [FAQ](FAQ) — why Rust? why not Whisper streaming? multi-user support?
- [Developer-Guide](Developer-Guide) — build, architecture, tests, contribution workflow
- [Changelog](Changelog) — version history (mirrors GitHub release notes)

## 🔗 External links

- **Repository**: https://github.com/rcspam/dictee
- **Latest release**: https://github.com/rcspam/dictee/releases/latest
- **Issues**: https://github.com/rcspam/dictee/issues
- **Discussions**: https://github.com/rcspam/dictee/discussions

---

> **Languages:** this wiki is available in **English** and **Français** — every page has a language switcher at the top. [`README.fr.md`](https://github.com/rcspam/dictee/blob/master/README.fr.md) is the canonical French documentation for the project overview.
