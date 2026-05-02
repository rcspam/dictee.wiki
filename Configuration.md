🌐 Language: **English** | [Français](fr-Configuration)

# Configuration

This page is the **reference for the `dictee-setup` UI**. Every tab and sub-section is documented below with a screenshot and a short description. For the conceptual details behind each feature, follow the cross-links to the dedicated pages — this page is meant as an at-a-glance tour of the settings window.

`dictee-setup` is the single place where every option is tunable; it writes its decisions to `~/.config/dictee/dictee.conf`. The **[Setup Wizard](Setup-Wizard)** is the same binary in first-run mode; this page covers the classic sidebar mode you get once the first setup is done.

> **New in v1.3.0** — a dedicated **LLM Diarization** sidebar page lets you manage LLM providers and analysis profiles used to summarise / chapter / clean up diarized transcripts. Full walkthrough on the [LLM-Diarization](LLM-Diarization) page.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-welcome.png" alt="dictee-setup welcome screen" width="900">
</p>

## Table of Contents
- [Launching dictee-setup](#launching-dictee-setup)
- [ASR backend](#asr-backend)
  - [Parakeet-TDT](#parakeet-tdt) · [faster-whisper](#faster-whisper) · [Vosk](#vosk) · [Canary](#canary) · [Nemotron](#nemotron)
- [Translation](#translation)
  - [Google](#google) · [Bing](#bing) · [LibreTranslate](#libretranslate) · [Ollama](#ollama) · [Canary built-in](#canary-built-in)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Microphone](#microphone)
- [Visual feedback](#visual-feedback)
- [Notifications](#notifications)
- [Options](#options)
- [Post-processing](#post-processing)
  - [Regex rules](#regex-rules)
  - [Continuation](#continuation)
  - [Language rules](#language-rules)
  - [Dictionary](#dictionary)
  - [LLM correction](#llm-correction)
  - [Test panel](#test-panel)
- [About](#about)
- [Where is the config file?](#where-is-the-config-file)

---

## Launching dictee-setup

Four entry points, all open the same binary:

| Method | Command / Action |
|---|---|
| **Terminal** | `dictee-setup` (classic sidebar) — `dictee-setup --wizard` (force the first-run flow) |
| **App launcher** | Search for **« Dictee Configuration »** (Settings · Accessibility) |
| **Tray icon** | Right-click the dictee tray icon → **Configure Dictée** |
| **Plasmoid widget** | Right-click the dictee plasmoid → **Configure** (KDE Plasma 6) |

The first time you launch it (no `~/.config/dictee/dictee.conf`) the guided **[Setup Wizard](Setup-Wizard)** opens automatically. After completion, the same command re-opens in sidebar mode documented below.

---

## ASR backend

Pick the speech-recognition engine that turns your voice into text. dictee ships with **five backends**, each surfacing its own specific options (model variant, language, hotwords, VAD, beam size, compute type) in the ASR tab.

### Parakeet-TDT

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-parakeet.png" alt="ASR backend — Parakeet-TDT configuration" width="900">
</p>

Recommended default — 25 languages, native punctuation + capitalization, best accuracy on GPU. VRAM-friendly thanks to the TDT decoder (factored duration prediction). Covers most European + Asian languages.

👉 Deep dive: [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive).

### faster-whisper

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-whisper.png" alt="ASR backend — faster-whisper configuration" width="900">
</p>

Runs OpenAI Whisper models (tiny → large-v3) locally via ctranslate2. Exposes VAD, beam size, hotwords, initial prompt, and compute type (int8 / float16). Great for languages outside Parakeet's coverage.

### Vosk

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-vosk.png" alt="ASR backend — Vosk configuration" width="900">
</p>

Lightweight CPU-friendly backend with per-language models. Lower accuracy than Parakeet / Whisper but runs on low-power devices (Raspberry Pi, ARM SBCs, older laptops).

### Canary

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-canary.png" alt="ASR backend — Canary 1B v2 configuration" width="900">
</p>

Same Rust engine as Parakeet, with one extra feature: **built-in translation** (48 language pairs directly from ASR, no extra translation backend). Select your target language in the translation tab — the Canary model does both ASR and translation passes in one go.

### Nemotron

Streaming-capable, English-only backend. Best choice for real-time captions when you need low latency over multilingual coverage. Uses a separate daemon binary.

👉 Full backend comparison + when-to-choose-which: [ASR-Backends](ASR-Backends) · GPU tuning: [GPU-Setup](GPU-Setup).

## Translation

Translation is **optional** and **off by default**. When enabled, dictee first transcribes with your ASR backend, then translates the result before pasting. Five backends: two cloud-based, three self-hosted.

### Google

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-google.png" alt="Translation — Google backend" width="900">
</p>

Default choice. Uses `translate-shell` under the hood, 100+ languages, no API key needed. Requires an internet connection and sends each utterance to Google.

### Bing

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-bing.png" alt="Translation — Bing backend" width="900">
</p>

Also via `translate-shell`, similar language coverage to Google. Use as a fallback, or if you prefer Bing's phrasing over Google's.

### LibreTranslate

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-libretranslate.png" alt="Translation — LibreTranslate (Docker)" width="900">
</p>

**Self-hosted**, Docker-based, fully offline. Pick the language packs you need — dictee runs the matching `docker run` for you and the UI exposes purge / stop / start buttons for lifecycle management.

### Ollama

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-no-model.png" alt="Ollama model not yet pulled" width="900">
  <br>
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-model-downloading.png" alt="Ollama model downloading" width="900">
  <br>
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-ok.png" alt="Ollama model ready" width="900">
</p>

**Self-hosted LLM** (translategemma, aya, etc.) via Ollama. The three states above — no model yet, downloading, ready — are all handled inline: the **Download** button pulls the selected model without leaving the window.

### Canary built-in

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-canary-translate.png" alt="Translation — Canary built-in translation tab" width="900">
</p>

No extra backend needed: Canary's ASR model does the translation itself (**48 language pairs**, 25 languages ↔ English) in the same pass. Pick your source and target languages in the translation tab — the panel shows a green notice reminding you that Canary handles this natively, and hides the backend picker (not applicable). For pairs outside the 48 supported ones, switch to a different ASR backend + cloud/self-hosted translation. See [Canary](#canary) in the ASR section above.

👉 Full backend comparison + privacy matrix: [Translation](Translation) · detailed Ollama install: [Ollama-Setup](Ollama-Setup).

## Keyboard shortcuts

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-shortcut.png" alt="Keyboard shortcuts tab" width="900">
</p>

Assign the global hotkeys that start / stop dictation, toggle meeting mode, open the post-processing test panel, cancel, and more. Click a row to capture a new combination; defaults are F9 / Alt+F9 / Ctrl+F9.

👉 Full catalogue + KDE/GNOME specifics: [Keyboard-Shortcuts](Keyboard-Shortcuts).

## Microphone

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-micro.png" alt="Microphone tab" width="900">
</p>

Pick the input device, tune the silence-detection threshold, enable auto-unmute (lets dictee unmute the mic for the duration of a dictation then remute it), and configure pre-emphasis.

## Visual feedback

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-visual-feedback.png" alt="Visual feedback tab" width="900">
</p>

Choose how dictee signals recording / transcribing / offline states — tray icon, Plasmoid widget, both, or none. Different icon themes are available (active, recording, transcribing…).

👉 Details: [Tray-Icon](Tray-Icon) · [Plasmoid-Widget](Plasmoid-Widget).

## Notifications

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-notification.png" alt="Notifications tab" width="900">
</p>

Toggle desktop notifications for success / failure / long dictation / translation results. Uses your desktop's native notification stack (KDE, GNOME, etc.).

## Options

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-options.png" alt="Options tab" width="900">
</p>

Extras that don't fit in other tabs: debug logging, auto-start on login, update channel, meeting-mode silence behaviour, daemon autostart, and similar toggles.

## Post-processing

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp.png" alt="Post-processing — overview with SVG pipeline" width="900">
</p>

Overview of the **12-step post-processing pipeline** with an interactive SVG diagram. Two tracks: **normal dictation** (blue) and **translation** (orange) — each step can be enabled/disabled independently. Click a step in the SVG to jump to its dedicated sub-tab.

👉 Concept + step-by-step: [Post-Processing-Overview](Post-Processing-Overview).

### Regex rules

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-regex.png" alt="Post-processing — regex rules editor" width="900">
</p>

Pattern-based text transformations (e.g. « comma » → `,`). Live editor with syntax highlighting, per-row enable toggle, priority ordering, and ReDoS guard. Rules live in `~/.config/dictee/rules.conf`.

👉 Rule syntax, built-in defaults, test strategies: [Rules-and-Dictionary](Rules-and-Dictionary).

### Continuation

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-continuation.png" alt="Post-processing — continuation" width="900">
</p>

Recalls the last dictation to avoid capitalising the first word of a new dictation when it continues the previous sentence. Also covers numbers and dates normalisation (`forty-two` → `42`).

👉 Details: [Numbers-Dates-Continuation](Numbers-Dates-Continuation).

### Language rules

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-lang-rules.png" alt="Post-processing — language-specific rules" width="900">
</p>

Per-language overrides on top of the generic regex rules — typically punctuation differences (French guillemets vs. English quotes, German umlauts, etc.).

👉 [Rules-and-Dictionary](Rules-and-Dictionary) (language-rules section).

### Dictionary

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-dict.png" alt="Post-processing — user dictionary" width="900">
</p>

Word-level corrections (e.g. recurring ASR mistakes on proper nouns), ASR variants mapping, and hotwords / biasing for engines that support it.

👉 [Rules-and-Dictionary](Rules-and-Dictionary) (dictionary section).

### LLM correction

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-llm.png" alt="Post-processing — LLM correction" width="900">
</p>

Optional LLM polish applied at **first**, **last**, or **hybrid** position in the pipeline. Uses a local Ollama instance. Download button inline: pulls the chosen model without leaving the UI.

👉 Concept + trade-offs: [LLM-Correction](LLM-Correction) · Ollama install: [Ollama-Setup](Ollama-Setup).

### Test panel

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-test.png" alt="Post-processing — live test panel" width="900">
</p>

Interactive sandbox: type or dictate a phrase, see how each pipeline step transforms it, toggle steps solo to isolate effects, and iterate on your rules without having to run a real dictation.

## About

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-about.png" alt="About tab" width="900">
</p>

Version, licence, credits, links to the repository and release notes.

## Where is the config file?

Every decision made in `dictee-setup` lands in a single flat KEY=value file:

```
~/.config/dictee/dictee.conf
```

The file is safe to edit by hand once you're familiar with the keys (`dictee-setup` preserves unknown keys on save). Some options additionally rely on sidecar files:

| Feature | File |
|---|---|
| Regex rules | `~/.config/dictee/rules.conf` |
| User dictionary | `~/.local/share/dictee/user.dict` |
| Hotwords (per-backend) | `~/.config/dictee/hotwords.<backend>` |
| Custom LLM prompt | `~/.config/dictee/llm-custom.prompt` |

To **reset** the whole configuration, delete `dictee.conf` and relaunch `dictee-setup` — the first-run wizard kicks in again.

---

## Next steps

- Guided first-run walkthrough: [Setup-Wizard](Setup-Wizard).
- Pick an ASR engine: [ASR-Backends](ASR-Backends).
- Something not working? [Troubleshooting](Troubleshooting) · [FAQ](FAQ).
