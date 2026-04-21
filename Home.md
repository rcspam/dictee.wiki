🌐 Language: **English** | [Français](Home-fr)

# dictee — Wiki

**Linux voice dictation** with local speech recognition, optional translation, and full KDE Plasma 6 / GNOME integration. Supports 4 ASR backends (Parakeet-TDT, Canary, faster-whisper, Vosk) across 25+ languages.

This wiki is the technical companion to the [README](https://github.com/rcspam/dictee/blob/master/README.md). The README covers what dictee is, how to install it, and typical usage. The wiki dives deeper into configuration, backend internals, post-processing pipeline, troubleshooting, and contribution.

## 🚀 Three entry paths

**I want to install it** → [Installation](Installation) · [GPU-Setup](GPU-Setup)

**I want to understand how it works** → [ASR-Backends](ASR-Backends) · [Post-Processing-Overview](Post-Processing-Overview) · [Translation](Translation)

**I want to contribute or build from source** → [Developer-Guide](Developer-Guide) · [Building from source](Developer-Guide#building-from-source) · [Testing](Developer-Guide#testing)

## 📖 Full page index

### Getting started
- [Installation](Installation) — 1-liner, `.deb`/`.rpm`/AUR/tarball, aarch64/Jetson, non-packaged distros
- [GPU-Setup](GPU-Setup) — CUDA prerequisites per distro, cuDNN, GPU detection, CPU fallback

### Speech recognition (ASR)
- [ASR-Backends](ASR-Backends) — comparison table, when to choose each backend
- [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive) — main model, 25 languages, VRAM limits, 10–15 min caps

### Translation
- [Translation](Translation) — 5 backends compared (Canary built-in, LibreTranslate, Ollama, Google, Bing)
- [Ollama-Setup](Ollama-Setup) — install, recommended models (Gemma 3 4B), structured prompts

### User interfaces
- [Plasmoid-Widget](Plasmoid-Widget) — KDE Plasma 6 widget, 5 animation styles, advanced settings
- [Tray-Icon](Tray-Icon) — system tray menu, light/dark themes, GNOME/Ubuntu (AppIndicator)
- [Keyboard-Shortcuts](Keyboard-Shortcuts) — KDE/GNOME shortcut capture, tiling WMs (Sway/i3/Hyprland), double shortcut

### Post-processing pipeline
- [Post-Processing-Overview](Post-Processing-Overview) — full pipeline, step ordering, diagram
- [Rules-and-Dictionary](Rules-and-Dictionary) — regex rules, dictionary, ASR variants, 7 languages
- [LLM-Correction](LLM-Correction) — Ollama position (first/last/hybrid), prompts
- [Numbers-Dates-Continuation](Numbers-Dates-Continuation) — cardinal/ordinal/versions/decimals/times + continuation buffer

### Diarization & CLI
- [Diarization](Diarization) — Sortformer, up to 4 speakers, VRAM limits, batch chunked (v1.4)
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

> **Note:** This wiki is currently English-only. A French translation is planned after v1.3.0 final release. The [`README.fr.md`](https://github.com/rcspam/dictee/blob/master/README.fr.md) remains the canonical French documentation.
