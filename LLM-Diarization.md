🌐 Language: **English** | [Français](fr-LLM-Diarization)

# LLM Diarization Analysis

**LLM Diarization analysis** runs a configurable LLM (Ollama local, OpenAI-compatible, or Anthropic) on a **diarized transcript** to produce a summary, a chapter list, ASR-error corrections, or any custom output you define. Unlike [LLM-Correction](LLM-Correction) (which runs **per-dictation** as part of the 12-step pipeline), this feature is **on-demand**, **post-diarization**, and **does not modify the original transcript** — every result lands in a brand-new tab next to the raw output.

> **Why it's separate from the rest of the pipeline.** Diarization is intentionally exempt from the 12-step post-processing pipeline (see [Post-Processing-Overview](Post-Processing-Overview)). Speaker labels (`[Speaker 1]` etc.) would be defaced by capitalization, smart quotes, or pattern rules, and a generic "fix grammar" prompt would almost certainly merge speaker turns into a fluent monologue. LLM-Diarization solves both problems: each profile is purpose-built for diarized output, and the **per-segment** mode never even shows speaker labels to the LLM.

## Table of Contents
- [When to use](#when-to-use)
- [Built-in profiles](#built-in-profiles)
  - [Summary](#summary)
  - [Chapters](#chapters)
  - [Contextual ASR correction](#contextual-asr-correction)
- [Custom profiles](#custom-profiles)
- [Provider configuration](#provider-configuration)
- [Using it from the Transcribe window](#using-it-from-the-transcribe-window)
- [CLI usage](#cli-usage)
- [Storage & security](#storage--security)
- [Latency & cost](#latency--cost)
- [Troubleshooting](#troubleshooting)

---

## When to use

You probably want this if you regularly diarize **meetings, interviews, podcasts, lectures**. The raw diarized output is faithful but rarely the final deliverable — you want a quick summary, a navigable chapter list, or a cleaned-up transcript that fixes obvious ASR errors without rewriting the conversation.

You probably **don't** want it if your diarization output is short or already curated, or if you need deterministic byte-for-byte output (legal/forensic transcripts).

---

## Built-in profiles

Three profiles ship with dictee. They are read-only but you can **duplicate** any of them to customize the prompt or defaults.

### Summary

- **Mode**: `global` — single LLM call, full transcript fed in once.
- **Output**: Markdown with sections **Résumé / Décisions / Actions à faire / Questions ouvertes**.
- **Defaults**: Ollama local + `gemma3:4b`.
- **Latency**: ~3–10 s for a 30-min transcript.

The prompt enforces fidelity (no inventions, no rephrasing) and falls back to `_Aucun_` when a section is empty.

### Chapters

- **Mode**: `global`.
- **Output**: List of `[HH:MM:SS] Title (3-7 words)` entries, 1 chapter every 2-5 minutes.
- **Defaults**: Ollama local + `gemma3:4b`.
- **Latency**: ~3–8 s.

Useful in combination with the bidirectional text↔slider sync — click a chapter to jump straight to that point in the audio.

### Contextual ASR correction

- **Mode**: `per-segment` — one LLM call per speaker turn, with the previous segment as context.
- **Output**: Reassembled diarized transcript in the same `[start - end] Speaker N: text` format, with corrections applied to text only.
- **Defaults**: Ollama local + `gemma3:4b`.
- **Latency**: scales with N segments. Roughly `N × 1–2 s` on `gemma3:4b`. A 30-min meeting with 60 turns ≈ 1–2 minutes.

The LLM **never sees the speaker labels** — labels are stripped before each call and reattached after. This makes it impossible for the model to merge or misattribute turns.

---

## Custom profiles

In `Settings → LLM Diarization → Manage profiles…` you can:

- **Add** a fresh profile from a template (`<role>` / `<instructions>` / `<input>` skeleton).
- **Duplicate** any built-in to customize its prompt without losing the original.
- **Edit / Delete** your own profiles.
- **Import / Export** a profile as a single JSON file (great for sharing prompts across machines).

Available variables in the prompt:

| Variable | Contents |
|----------|----------|
| `{TRANSCRIPT}` | Formatted full transcript (or single segment text in per-segment mode) |
| `{PREVIOUS_SEGMENT}` | Previous segment text (per-segment mode only) |
| `{DICTIONARY}` | User dictionary, when provided via CLI |

---

## Provider configuration

`Settings → LLM Diarization → Manage providers…` supports three provider types:

| Type | Endpoint | Auth | Model listing |
|------|----------|------|---------------|
| **Ollama** | `http://host:port` (default `localhost:11434`) | none | `GET /api/tags` |
| **OpenAI-compatible** | URL ending in `/v1` (OpenAI, Groq, Together, Mistral, vLLM, LM Studio…) | `Bearer <api-key>` | `GET /v1/models` |
| **Anthropic** | `https://api.anthropic.com` | `x-api-key` | `GET /v1/models` |

Click **Test** in the provider list to verify reachability — dictee will fetch the live model list and display the count.

The single built-in provider is **Ollama (local)**. Add more freely; **only Ollama (local) is non-deletable**.

---

## Using it from the Transcribe window

1. Open `dictee-transcribe`, load an audio file (or **drag & drop** it onto the window), and run a **diarization**.
2. Click **LLM analysis…** next to the **Export** buttons.
3. Pick a **Profile** — the dialog auto-selects the profile's preferred Provider and Model. Override either if you want.
4. Click **Generate**. Progress is shown in the dialog (indeterminate for `global`, per-segment counter for `per-segment`).
5. On success: a new tab named `LLM: <profile>` appears next to the raw transcript. You can run **multiple analyses** on the same transcript — each lands in its own tab.

The dialog reuses the **diarized segments stored on the active tab** — running the analysis on the original tab will analyze the diarized data verbatim, even if you've manually edited the on-screen text.

---

## CLI usage

The same logic is available standalone via `dictee-diarize-llm`:

```bash
# List available profiles and providers
dictee-diarize-llm --list-profiles
dictee-diarize-llm --list-providers

# Ping a provider and list its models
dictee-diarize-llm --test-provider ollama-local

# Run a profile against a diarize file (stdout = result)
dictee-diarize-llm --profile synthese --input meeting.txt > summary.md

# Override provider / model
dictee-diarize-llm --profile synthese \
                   --provider my-openai \
                   --model gpt-4o-mini \
                   --input meeting.txt

# Stdin input
dictee-transcribe-diarize meeting.wav | dictee-diarize-llm --profile chapitrage
```

The CLI parses the same `[X.XXs - Y.YYs] Speaker N: text` format produced by `transcribe-diarize` and `transcribe-diarize-batch`.

---

## Storage & security

| File | Purpose | Permissions |
|------|---------|-------------|
| `~/.config/dictee/llm-providers.json` | User-defined providers (URL + API key) | `0600` |
| `~/.config/dictee/llm-profiles.json` | User-defined profiles (prompts + defaults) | `0600` |

Built-ins are **never written to these files** — they're hardcoded in `/usr/bin/dictee-diarize-llm` so a re-install always brings them back.

> **API keys are stored in plain text** at mode `0600` (owner-readable only). This is sufficient for personal-machine use, but **don't share these files** without first stripping the `api_key` field. The Export button does this automatically; manual copies do not.

---

## Latency & cost

**Local (Ollama)** — free, but VRAM-bound:

| Model | VRAM | Tokens/s (8 GB GPU) | Quality (FR test) |
|-------|------|---------------------|-------------------|
| `gemma3:1b` | ~1.5 GB | ~90 | ⚠ misses accents |
| `gemma3:4b` | ~3 GB | ~11 | ✅ recommended |
| `qwen3.5:4b` | ~3 GB | ~11 | ✅ requires `--think=false` |

**Important**: on an 8 GB GPU, Gemma 3 4B alone consumes ~4.3 GB. **Run diarization first, then the LLM analysis** — the diarization releases its VRAM before the LLM call starts. Trying to keep Parakeet loaded while invoking Ollama Gemma 3 4B will OOM.

**Remote (OpenAI / Anthropic)** — instant, but billable per 1k tokens. A 30-min transcript ≈ 8 000–15 000 tokens depending on speaker density.

---

## Troubleshooting

**"No diarized segments available"** — the active tab doesn't have segments attached. Run a diarization (not just a transcription) first, or switch back to the original tab if you've added analysis tabs since.

**"Failed: Network error: …"** — the provider is unreachable. For Ollama, check `systemctl --user status ollama` and `curl http://localhost:11434/api/tags`. For remote providers, check API key + URL.

**OOM mid-analysis** (per-segment mode) — Gemma 3 4B + Parakeet exceeded GPU. Either decrease the model (`gemma3:1b`), set `OLLAMA_NUM_GPU=0` to push the LLM to CPU, or close the diarization tab before launching the LLM.

**Output truncated** — Anthropic profiles have `max_tokens=4096` by default. For very long summaries (rare), duplicate the profile and edit the JSON config to bump it.

**Profile/Provider not found after edit** — make sure you clicked **Save & Close** in the management dialog. Cancel discards in-memory edits.
