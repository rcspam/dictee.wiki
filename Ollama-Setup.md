🌐 Language: **English** | [Français](fr-Ollama-Setup)

# Ollama Setup

[Ollama](https://ollama.com) is a local LLM runtime. dictee uses it for two independent features:

- **Translation** (see [Translation](Translation#ollama)) — when Ollama is selected as the translation backend
- **Post-processing correction** (see [LLM-Correction](LLM-Correction)) — optional fluency polish after ASR and before paste

Running LLMs locally gives you **privacy**, **no rate limits**, and **predictable latency** at the cost of GPU memory. This page covers Ollama install, recommended models for dictee's use cases, the structured prompts dictee sends, and performance tuning.

## Table of Contents
- [Install Ollama](#install-ollama)
- [Recommended models](#recommended-models)
- [First-run model pull](#first-run-model-pull)
- [VRAM budget](#vram-budget)
- [Structured prompts](#structured-prompts)
  - [Translation prompt](#translation-prompt)
  - [Post-processing correction prompt](#post-processing-correction-prompt)
- [Ollama server configuration](#ollama-server-configuration)
- [Performance tuning](#performance-tuning)
- [Updating models](#updating-models)
- [Shared VRAM with ASR](#shared-vram-with-asr)

---

## Install Ollama

**All Linux distros:**

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

This installs `ollama` to `/usr/local/bin/` and registers a systemd service listening on `http://localhost:11434`. Verify:

```bash
systemctl status ollama
curl http://localhost:11434/api/tags  # should return {"models": []}
```

**Distro packages** (alternative):

| Distro | Command |
|--------|---------|
| Arch Linux | `sudo pacman -S ollama` (or `ollama-cuda` / `ollama-rocm`) |
| Fedora | Copr: `sudo dnf copr enable ramzankor/ollama && sudo dnf install ollama` |
| Homebrew (macOS, not supported by dictee but handy for testing) | `brew install ollama` |

---

## Recommended models

dictee auto-detects available Ollama models on first use. The **default** is `gemma3:4b` — a good balance of quality and VRAM for translation + correction.

| Model | Size | VRAM | Latency | Best for |
|-------|------|------|---------|----------|
| **`gemma3:4b`** ⭐ default | 3.3 GB | ~4 GB | 2–3 s | Translation + correction, most languages |
| `qwen2.5:3b` | 2 GB | ~3 GB | 2 s | Low VRAM, Chinese/Asian langs |
| `llama3.2:3b` | 2 GB | ~3 GB | 2–3 s | Alternative to Gemma, solid EN quality |
| `gemma3:12b` | 8 GB | ~10 GB | 5–7 s | Best quality, high VRAM budget |
| `qwen2.5:7b` | 4.7 GB | ~6 GB | 3–4 s | Balanced upgrade from 3b |
| `mistral:7b-instruct` | 4.1 GB | ~5 GB | 3 s | Good multilingual, older but stable |

**Avoid on low VRAM**: anything ≥ 12B if you also run GPU-based ASR (Canary needs 5 GB, Parakeet 1–3 GB).

---

## First-run model pull

```bash
ollama pull gemma3:4b
```

First pull downloads ~3.3 GB. Subsequent runs load from `~/.ollama/models/`. The model stays resident in VRAM for ~5 minutes after last use (configurable, see [Performance tuning](#performance-tuning)).

You can verify it works:

```bash
ollama run gemma3:4b "Hello, how are you doing?"
```

---

## VRAM budget

Ollama loads the full model into GPU VRAM on first request. To see what's loaded:

```bash
ollama ps
# NAME             ID              SIZE    PROCESSOR          UNTIL
# gemma3:4b        a2af6cc3eb7f    5.3 GB  100% GPU           4 minutes from now
```

If your GPU runs out of memory (common on 8 GB cards when combining Parakeet + Ollama), Ollama **silently offloads to CPU**, which makes latency jump from 2–3 s to 15–30 s.

**Mitigation strategies:**

1. **Shrink the model**: use `gemma3:4b` instead of `gemma3:12b`
2. **Run Ollama on CPU only**: `OLLAMA_NUM_GPU=0 systemctl restart ollama` (slower but frees VRAM)
3. **Unload Ollama between uses**: `OLLAMA_KEEP_ALIVE=30s` reduces VRAM dwell
4. **Use Vosk/Whisper on CPU**: switch ASR to a lighter backend when LLM is on GPU

---

## Structured prompts

dictee uses **strict structured prompts** to prevent LLM hallucination (a major issue in v1.2 that was fixed for v1.3).

### Translation prompt

Sent by `dictee-translate --ollama`:

```
You are a translation engine. Translate the following text from French to English.
Output ONLY valid JSON in the format: {"translation": "..."}.
Do NOT add explanations, notes, or any text outside the JSON.

Source: "La réunion commence à quatorze heures."
```

Expected response:

```json
{"translation": "The meeting starts at 2 p.m."}
```

dictee parses the JSON; if parsing fails, it falls back to extracting the first quoted string or skips translation with a warning.

### Post-processing correction prompt

Sent by `dictee-postprocess` when LLM correction is enabled:

```
You are a text editor. Correct the spelling, punctuation, grammar, and fluency
of the following transcribed speech. Keep the meaning identical.
Output ONLY the corrected text on one line — no explanations, no quotes,
no added content.

Text: {raw_asr_output}
```

The LLM is instructed to be **conservative**: no rephrasing, no content addition. This keeps dictations deterministic and predictable.

See [LLM-Correction](LLM-Correction) for position tuning (before regex / after regex / hybrid).

---

## Ollama server configuration

Most users don't need to touch Ollama's config. If you do:

**Config file**: `/etc/systemd/system/ollama.service.d/override.conf` (create it):

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"   # listen on all interfaces (LAN use)
Environment="OLLAMA_KEEP_ALIVE=30s"        # unload after 30s idle
Environment="OLLAMA_NUM_GPU=0"             # force CPU (no GPU offload)
Environment="OLLAMA_MAX_LOADED_MODELS=1"   # prevent swapping between 2 models
Environment="OLLAMA_DEBUG=1"               # verbose logs in journal
```

Reload: `sudo systemctl daemon-reload && sudo systemctl restart ollama`.

**Custom endpoint for dictee** (if Ollama runs on another machine or port):

```bash
export DICTEE_OLLAMA_HOST=http://192.168.1.42:11434
```

---

## Performance tuning

| Parameter | Effect | Recommendation |
|-----------|--------|----------------|
| `OLLAMA_KEEP_ALIVE=30s` | Unload model after 30 s idle | Low VRAM users |
| `OLLAMA_KEEP_ALIVE=24h` | Keep model resident all day | High VRAM users (12+ GB) |
| `num_ctx=512` | Reduce context window (prompts are short anyway) | 30% speedup |
| `num_predict=100` | Cap output tokens (dictations are short) | Prevents runaway generation |
| `temperature=0.1` | Near-greedy decoding | Best for translation/correction (deterministic) |

Pass parameters via the dictee config (future) or by wrapping Ollama with a small `Modelfile`:

```
# ~/.ollama/modelfiles/gemma3-dictee/Modelfile
FROM gemma3:4b
PARAMETER temperature 0.1
PARAMETER num_ctx 512
PARAMETER num_predict 100
```

```bash
ollama create gemma3-dictee -f ~/.ollama/modelfiles/gemma3-dictee/Modelfile
export DICTEE_OLLAMA_MODEL=gemma3-dictee
```

---

## Updating models

```bash
# See what's installed
ollama list

# Pull latest version (same tag)
ollama pull gemma3:4b

# Remove old version
ollama rm gemma3:2b
```

Ollama does **not** auto-update. Major model improvements (like Gemma 3 → Gemma 4 when it releases) require manual `ollama pull`.

---

## Shared VRAM with ASR

On an 8 GB GPU you cannot fit **Canary + gemma3:4b** simultaneously (5 GB + 4 GB = 9 GB). Options:

1. **Use Parakeet (1.2 GB) + Gemma 3 4B**: fits comfortably on 8 GB
2. **Use Canary alone**: Canary has built-in translation, no need for Ollama
3. **Run Ollama on CPU**: `OLLAMA_NUM_GPU=0`, latency ~15 s but VRAM-free

dictee does **not** automatically swap models between ASR and Ollama — each has its own VRAM budget, and dictee can't load/unload on demand without restart overhead.

The 8 GB VRAM → Parakeet + Gemma 3 4B is the **sweet spot** for most laptop users.

---

## Next steps

- [Translation](Translation) — other translation backends compared
- [LLM-Correction](LLM-Correction) — Ollama in the post-processing pipeline
- [Troubleshooting](Troubleshooting#llm-empty) — Ollama returns empty text fix
- [Post-Processing-Overview](Post-Processing-Overview) — where LLM sits in the 12-step pipeline
