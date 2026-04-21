🌐 Language: **English** | [Français](Changelog-fr)

# Changelog

This page mirrors the [GitHub release notes](https://github.com/rcspam/dictee/releases) with additional context and cross-links into the wiki for features introduced in each version.

For the raw release artifacts (`.deb`, `.rpm`, `.plasmoid`, tarballs), always use the [Releases page](https://github.com/rcspam/dictee/releases). For upcoming versions, see the [Roadmap v1.4+](#roadmap-v14) section at the bottom.

## Table of Contents
- [v1.3.0 (current)](#v130-current)
  - [v1.3.0-rc1 (2026-04-20)](#v130-rc1)
  - [v1.3.0-beta5 (2026-04-19)](#v130-beta5)
  - [v1.3.0-beta1 → beta4](#v130-betas)
- [v1.2.0](#v120)
- [v1.1.0](#v110)
- [v1.0.0](#v100)
- [Roadmap v1.3 final](#roadmap-v13-final)
- [Roadmap v1.4+](#roadmap-v14)

---

## v1.3.0 (current)

Major release focused on **UX polish**, **multi-user safety**, **post-processing refinements**, and **diarization pipeline**. Total: 30+ commits over ~6 weeks.

### v1.3.0-rc1

Released **2026-04-20**. First release candidate. Contains 3 last-minute fixes found during the VM test round.

🔗 [Release page](https://github.com/rcspam/dictee/releases/tag/v1.3.0-rc1) · 8 assets (CPU + CUDA `.deb`/`.rpm` + plasmoid + tarballs).

**Fixes on top of beta5:**
- `72ec24f` — **Theme-aware banner** on fresh KDE Fedora session (`kreadconfig6 ColorScheme` returns empty → fall back to Qt palette)
- `44649bb` — **Wizard translation sync** + **130 target languages** in dropdown + combo widths aligned
- `130ab95` — **Plasmoid popup**: language combo compact, dropdown popup wide enough for 5-char codes (`pt-BR`, `zh-CN`), popup closes on window deactivate

### v1.3.0-beta5

Released **2026-04-19**. Pre-RC candidate.

**Features (beta3 → beta5):**
- `f9cff13` — **Plasmoid cross-process toggles**: LLM / Short / Meeting switches synchronized across tray, plasmoid, and `dictee.conf`
- `d11c9b3` — **Batch diarize** binary compiled + **long-file warning** in `dictee-transcribe` when `>10 min + diarization + CUDA`
- `b179143` — **French hour formatting** (`"14 h 30"`) + **surrounded equal signs** (`"deux égale deux"` → `"2 = 2"`)
- `3ccadf4`, `50366af` — Rules tab UI fixes (combo widths, scrollbar, split "Ajouter une règle" row)

**CUDA build improvements:**
- `bbca0f9` — **Bundle CUDA libs via pip venv** instead of OS packages — no more system-wide `cuda-cudart-12` dependency
- `d60ba9f` — Bundle `libonnxruntime_providers_cuda.so` inside the package

### v1.3.0-betas

Earlier beta series (**beta1 → beta4**, 2026-04-15 → 2026-04-17):

**Short-text keepcaps exceptions** (7 languages):
- New dialog for per-language acronym preservation (SDK, API, GPT-4…)
- Extended match mode toggle (beyond short_text)
- ~50 default exceptions per language

**Multi-user safe:**
- UID suffix on `/dev/shm` state files → no more cross-user conflicts
- `keepcaps.conf` now in `~/.config/dictee/` (user-specific)

**LibreTranslate improvements:**
- Purge unused models button in setup
- Volume size refreshed asynchronously
- Docker container management from wizard

**Post-processing:**
- Continuation + translate whitespace preservation
- Version number dictation (`"un point trois point zéro"` → `"1.3.0"`)
- Decimal commas for French (`"un virgule cinq"` → `"1,5"`)

**Test coverage:**
- 682 post-processing tests (was ~400 in v1.2)
- 148 pipeline tests (new)
- CI job with isolated `XDG_CONFIG_HOME`

**Packaging:**
- 8 → **10 release assets** (added RPM variants for Fedora/openSUSE)
- Arch PKGBUILD updated for v1.3
- Installer supports `/releases?per_page=1` to fetch prereleases

---

## v1.2.0

Released **2025-12**. Major backend overhaul.

**Features:**
- **4 ASR backends** unified (Parakeet, Canary, Whisper, Vosk)
- **Canary-1B v2** with built-in translation (25 European languages ↔ EN, 48 pairs)
- **Post-processing pipeline** formalized into 12 steps
- **Quick backend switching** via `dictee-switch-backend`
- **First-run wizard** (was optional before)
- **`dictee-test-rules`** CLI tool
- **Sidebar UI** with dual pipeline diagrams

**Breaking changes:**
- `onnx-asr` Python dependency **removed** — Canary now runs via native Rust ONNX wrapper (same code path as Parakeet)
- Old `dictee.conf` format migrated automatically on first run

---

## v1.1.0

Released **2025-09**. Translation backends added.

**Features:**
- LibreTranslate integration
- Ollama integration
- Google + Bing via `translate-shell`
- Target language selector in plasmoid
- `DICTEE_LANG_TARGET` environment variable

---

## v1.0.0

Released **2025-05**. Initial public release.

**Features:**
- Parakeet-TDT 0.6B v3 ASR
- KDE Plasma 6 plasmoid
- PyQt6 tray icon
- Setup wizard
- Basic post-processing (rules, dictionary)
- Keyboard shortcuts (KDE + GNOME)
- `.deb` packaging only

---

## Roadmap v1.3 final

Target: 2026-05. Should land before a stable v1.3.0 is tagged.

- **Auto-chunking pipeline** for long files + diarization
  - Binary `transcribe-diarize-batch` compiled in RC1, not yet wired into UI
  - Prototype validated: 54-min keynote in 122 s, 94% speaker labeling accuracy
- **Unit tests for `_is_dark_theme()`** — extract `dictee_theme_detect.py` with isolated logic, add 4+ mock tests (KDE-dark, KDE-light, KDE-empty-ColorScheme, GNOME-*, headless)
- **Auto-restart `dictee-setup` after install** — `pkill -HUP dictee-setup` in postinst, or intra-app "Update available, restart" detected via `mtime(/usr/bin/dictee-setup) > start_time`
- **Rules tab regression tests** — re-verify `50366af` + `49b7540` fixes are visually correct

---

## Roadmap v1.4+

Tentative scope for v1.4 (ordered by value/complexity ratio):

- **Whisper translate** — multi-target translation via `task="translate"` (EN only, offline alternative to Canary's 4 language pair limit)
- **Hotword boosting** — bias ASR decoding toward custom names / terms without retraining (shallow fusion on TDT logits, Parakeet only)
- **Moonshine** CPU backend — ultra-fast English-only ASR for low-power setups
- **CLI speech-to-text** — pipe audio, get text (headless use, server dictation)
- **VAD (Voice Activity Detection)** — hands-free dictation without push-to-talk
- **Streaming transcription** with live text display — merge Vosk streaming mode with plasmoid live text field
- **Built-in overlay** — replace external `animation-speech` with in-process fullscreen overlay
- **AppImage / Flatpak packaging** — portable install without system packages
- **COSMIC applet** + **GNOME Shell extension** — feature parity with KDE plasmoid on other desktops
- **Passthrough mode** (video calls) — pw-loopback mix mic + app audio → diarization of the meeting
- **Silence threshold per source** — adaptive RMS threshold based on source type (mic / monitor / app)

Tracked in the project memory and in GitHub Projects. Contributions welcome on any of these.

---

## Next steps

- [Release page](https://github.com/rcspam/dictee/releases) — download the latest artifacts
- [FAQ](FAQ) — why these design decisions?
- [Developer-Guide#contributing](Developer-Guide#contributing) — how to contribute
