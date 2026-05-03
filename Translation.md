🌐 Language: **English** | [Français](fr-Translation)

# Translation

dictee supports **5 translation backends**, from fully offline (Canary, LibreTranslate, Ollama) to cloud-based (Google, Bing). Translation is optional — dictee first transcribes with your chosen [ASR backend](ASR-Backends), then optionally translates the result before pasting into the active application.

Choosing a translation backend is a trade-off between **privacy** (offline vs cloud), **language coverage** (4 to 130+), **quality** (LLM vs statistical MT), and **hardware cost** (CPU vs GPU vs external API). This page compares the five options and helps you pick the right one.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/translate_page.gif" alt="Translation tab cycling through Google, Bing, LibreTranslate and Ollama backends" width="900">
</p>

## Table of Contents
- [Translating an audio file (dictee-transcribe)](#translating-an-audio-file-dictee-transcribe)
- [Backend comparison](#backend-comparison)
- [Privacy matrix](#privacy-matrix)
- [Canary-1B built-in](#canary-1b-built-in)
- [LibreTranslate (self-hosted)](#libretranslate)
- [Ollama (local LLM)](#ollama)
- [Google Translate](#google-translate)
- [Bing Translator](#bing-translator)
- [Switching backends](#switching-backends)
- [Source & target language selection](#source--target-language-selection)
- [Continuation + translate edge case](#continuation--translate)
- [Always-ephemeral translate mode](#always-ephemeral)

---

## Translating an audio file (dictee-transcribe)

When you transcribe a file (`.wav`, `.mp3`, `.m4a`…) through the **dictee-transcribe** window, an orange **Translate pad** appears on the right, below the violet Transcribe pad. It is fully independent from the live dictation flow (shortcut → paste into the active app) — each pad stores its own choices in QSettings and **never writes to `dictee.conf`**, so your dictation shortcut keeps its own configuration.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/transcribe-translate-window.png" alt="dictee-transcribe window with the orange Translate pad visible on the right" width="900">
</p>

### The Translate pad

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/transcribe-translate-pad.png" alt="Translate pad: Auto-translate, Backend, Translate to, Backend settings, Translate button" width="900">
</p>

Four controls, left to right:

- **Auto-translate the transcription** *(toggle)* — when on, translation kicks off automatically as soon as a transcription finishes (handy when you're batching several files into the same target language).
- **Backend** *(combo)* — four choices:
  - **Google (cloud)** — `trans` tool (translate-shell), 130+ languages, fast, **text sent to Google**;
  - **Bing (cloud)** — same tool, 100+ languages, automatic fallback when Google rate-limits, **text sent to Microsoft**;
  - **Ollama** — local LLM (typically `translategemma:4b`), 55 languages, excellent quality, fully offline;
  - **LibreTranslate** — self-hosted local service, 30+ languages, fully offline.
  The `(cloud)` tag is spelled out for the first two — useful when transcribing sensitive data: you see at a glance whether the text leaves the machine.
- **Translate to** *(combo)* — **40 languages** by default (English, French, German, Spanish, Italian, Portuguese, Dutch, Polish, Russian, Ukrainian, Japanese, Korean, Chinese, Arabic, Hebrew, Hindi, etc.). The list **filters dynamically** when you pick LibreTranslate: only the languages actually loaded in your LT container (`LT_LOAD_ONLY=…`) remain selectable.
- **Backend settings…** *(button)* — shortcut to the chosen backend's configuration page in `dictee-setup` (to pull a missing Ollama model or tweak the LT URL).

On the right, the large **orange Translate button** runs the translation on the active tab. No source-language combo: dictee auto-detects the transcribed text's language (`_detect_language()`), regardless of the audio's language.

### Result in a separate tab

The translation lands in a **new tab** `Translation: <lang-code>` next to the transcription. **The original tab is never modified** — so you can translate the same transcription into several languages, each in its own tab, and use **Export…** to save any of them independently.

If the active source for the translation is a tab that was *already* translated, dictee always falls back to the **original tab** (the raw transcription) as the source — no EN→FR→DE cascading that would degrade quality.

### Per-file persistence vs dictation

The pad's Backend / Translate to choices persist in **QSettings** (`~/.config/dictee/transcribe.conf` on the Qt side) under `translate/backend` and `translate/target_lang`. They apply **only to the dictee-transcribe window**. The dictation shortcut (`dictee --translate`) is still driven by `DICTEE_TRANSLATE_BACKEND` / `DICTEE_LANG_TARGET` in `dictee.conf` — see [Source & target language selection](#source--target-language-selection) further down.

---

## Backend comparison

| Backend | Offline | Languages | Latency | Quality | Hardware |
|---------|---------|-----------|---------|---------|----------|
| **Canary-1B** | ✅ | 25 ↔ EN (48 pairs) | Built-in with ASR | Excellent | GPU required |
| **LibreTranslate** | ✅ | 30+ | 0.1–0.3 s | Good | CPU (1 GB model) |
| **Ollama (translategemma)** | ✅ | 55 languages | 1–3 s | Excellent | GPU recommended |
| **Google Translate** | ❌ | 130+ | 0.2–0.7 s | Excellent | None (via `trans`) |
| **Bing Translator** | ❌ | 100+ | 1.7–2.2 s | Very good | None (via `trans`) |

**Canary is special**: it's an ASR backend that *also* translates in the same forward pass. If you use Canary as your ASR backend and enable `--translate`, there's no separate translation step. See [Canary-1B built-in](#canary-1b-built-in) below.

---

## Privacy matrix

| Backend | Audio stays local | Text stays local | Requires internet |
|---------|-------------------|-------------------|-------------------|
| **Canary-1B** | ✅ | ✅ | ❌ |
| **LibreTranslate** (self-hosted) | ✅ | ✅ | ❌ |
| **Ollama** | ✅ | ✅ | ❌ |
| **Google Translate** | ✅ (ASR is local) | ❌ sent to Google | ✅ |
| **Bing Translator** | ✅ (ASR is local) | ❌ sent to Microsoft | ✅ |

Audio is **always transcribed locally** (that's the whole point of dictee). Only the transcribed *text* is sent out if you use Google or Bing.

For dictations containing sensitive information (credentials, medical data, company internals), stick to Canary / LibreTranslate / Ollama.

---

## Canary-1B built-in

Canary-1B v2 transcribes and translates in a **single forward pass** — the translation is not a separate network, it's the same decoder re-prompted with a target-language token.

**Supported pairs:** 25 European languages ↔ **English** (48 pairs: 24 → EN + EN → 24).

| Direction | Languages |
|-----------|-----------|
| X → EN | any of the 24 non-English supported languages → English |
| EN → X | English → any of the 24 non-English supported languages |

Supported set (same 25 as Parakeet): EN, FR, DE, ES, IT, PT, NL, UK, RU, PL, CS, SK, SL, HR, BG, RO, HU, EL, ET, LV, LT, FI, SV, DA, MT.

> **Note:** non-English pairs (e.g., FR → DE) are not supported in a single pass. Use Ollama or LibreTranslate if you need arbitrary language pairs.

**Setup:**

```bash
# 1. Switch ASR backend to Canary
dictee-switch-backend asr canary

# 2. Use --translate (Canary is auto-selected as translate backend)
DICTEE_LANG_SOURCE=fr DICTEE_LANG_TARGET=en dictee --translate
```

**Trade-offs:**
- Best translation quality of all offline options
- English-hub only: non-English pairs need a two-step translation (FR → EN → DE)
- Requires ~5 GB VRAM (GPU only — CPU inference impractical)

---

## LibreTranslate

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-libretranslate.png" alt="Setup — LibreTranslate backend with language picker + purge/stop controls" width="880">
</p>

[LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) is a self-hosted MT service running Argos Translate models. dictee integrates with a local LibreTranslate instance (default `http://localhost:5000`).

**Setup via Docker:**

```bash
# Minimal (English + 1 language, ~600 MB RAM)
docker run -d --name libretranslate \
  -p 5000:5000 \
  -e LT_LOAD_ONLY=en,fr,es,de \
  -v libretranslate-models:/home/libretranslate/.local/share/argos-translate \
  libretranslate/libretranslate:latest

# Full (all 30+ languages, ~4 GB RAM)
docker run -d --name libretranslate \
  -p 5000:5000 \
  libretranslate/libretranslate:latest
```

dictee's [Setup Wizard](Installation) can:
- Launch the LibreTranslate Docker container for you
- **Purge unused models** (new in v1.3) via a button in the Translation tab
- Show the **volume size** asynchronously (refreshes on dialog open)

**Switch to LibreTranslate:**

```bash
dictee-switch-backend translate libretranslate
```

**Trade-offs:**
- 100% local, 100% open source
- Decent quality for European languages (Argos models)
- Lower quality on exotic language pairs than Google/Ollama

---

## Ollama

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-ok.png" alt="Setup — Ollama backend with model picker and Force CPU toggle" width="880">
</p>

[Ollama](https://ollama.com) runs a local LLM (`translategemma` by default — a Gemma 3 fine-tuned for translation, covering 55 languages) via structured prompts. Since v1.3 the prompt is strictly JSON-structured to avoid hallucination.

**Quick setup:**

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull translategemma
```

**Switch to Ollama:**

```bash
dictee-switch-backend translate ollama
```

dictee sends a prompt like:

```
You are a translation engine. Translate the following text from {source} to {target}.
Return ONLY valid JSON: {"translation": "..."}
Source text: "{text}"
```

**Recommended models** (VRAM-ordered):

| Model | Size | VRAM | Latency | Quality |
|-------|------|------|---------|---------|
| `translategemma` (default — 4B, 55 languages) | 3.3 GB | ~4 GB | 1–3 s | Excellent |
| `translategemma:12b` (12B) | 8 GB | ~10 GB | 5–7 s | Best |

**Trade-offs:**
- Best offline quality on any language pair
- Slower than Canary/LibreTranslate (LLM inference)
- Requires Ollama to be running (separate process)
- Higher VRAM footprint if you also run ASR on GPU

Full setup guide: [Ollama-Setup](Ollama-Setup).

---

## Google Translate

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-google.png" alt="Setup — Google Translate backend (default)" width="880">
</p>

Google Translate is accessed via the `trans` command-line tool (package `translate-shell`). No API key needed — uses the public web endpoint.

**Switch to Google:**

```bash
dictee-switch-backend translate google
```

**Trade-offs:**
- 130+ languages (widest coverage)
- Fastest cloud option (0.2–0.7 s)
- **Text sent to Google servers** (not private)
- Can hit rate limits on heavy usage (dictee falls back to Bing automatically)

---

## Bing Translator

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-bing.png" alt="Setup — Bing Translator backend" width="880">
</p>

Same `translate-shell` tool, different backend:

```bash
dictee-switch-backend translate bing
```

**Trade-offs:**
- 100+ languages
- Slightly slower than Google (1.7–2.2 s)
- **Text sent to Microsoft servers** (not private)
- Used as automatic fallback when Google rate-limits

---

## Switching backends

No restart needed:

```bash
dictee-switch-backend status
# → ASR: parakeet (dictee.service, active)
# → Translate: google (trans)

# Change translation only
dictee-switch-backend translate ollama

# List all available
dictee-switch-backend list
```

The [Tray-Icon](Tray-Icon), [Plasmoid-Widget](Plasmoid-Widget), and [Setup Wizard](Installation) all include translation backend sub-menus.

---

## Source & target language selection

Two environment variables control the translation pair:

```bash
# Source language (what you speak)
export DICTEE_LANG_SOURCE=fr

# Target language (what gets pasted)
export DICTEE_LANG_TARGET=en

# Then trigger translation
dictee --translate
```

Defaults:
- **`DICTEE_LANG_SOURCE`**: inherited from `$LANG` / `$LC_ALL`. For French locale, defaults to `fr`.
- **`DICTEE_LANG_TARGET`**: `en` (English).

Persistent setup: put the exports in `~/.config/dictee.conf` or configure via **Setup Wizard → Translation → Target language**.

Supported target languages depend on the backend: Canary = 25 (but only ↔ EN, 48 pairs), LibreTranslate = 30+, Ollama = any, Google/Bing = 100+. The setup wizard shows the dynamic list from `dictee-translate-langs <backend>`.

---

## Continuation + translate

The [Continuation buffer](Numbers-Dates-Continuation#continuation-buffer) (speaking the trigger word at the start of a new dictation to continue the previous sentence) works with translation **with one caveat**: the *translated* output of the previous dictation is what gets continued, not the raw source. Example:

```
Dictation 1 (FR → EN translate):
  Spoken: "The meeting starts at two"
  Translated output pasted: "The meeting starts at two"

Dictation 2 with continuation (FR → EN):
  Spoken: "minuscule p.m."
  Continuation merges with: "The meeting starts at two" (EN, not FR)
  Final paste: "The meeting starts at two p.m."
```

dictee preserves whitespace correctly across the continuation boundary (fixed in v1.3-beta5).

---

## Always-ephemeral

`DICTEE_TRANSLATE=1` is **never persisted** to `dictee.conf`. The `--translate` flag and its environment variable are always ephemeral: they apply to the current invocation only.

This is a deliberate design choice — the dictate-only and dictate-translate shortcuts are meant to be independent. Persisting `DICTEE_TRANSLATE=1` would cause "normal" dictations to silently translate until manually disabled, which is a confusing UX trap.

To enable translation by default, use the `--translate` keyboard shortcut (bound by default alongside the dictate shortcut) rather than changing `dictee.conf`.

---

## Next steps

- [Ollama-Setup](Ollama-Setup) — deep dive into Ollama install, models, prompts
- [ASR-Backends](ASR-Backends) — Canary ASR + translation in one pass
- [Keyboard-Shortcuts](Keyboard-Shortcuts) — binding the translate shortcut
- [CLI-Reference](CLI-Reference) — all `--translate` flag variants
