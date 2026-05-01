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
- **Output**: Markdown with sections **Summary / Decisions / Action items / Open questions** — the prompt instructs the LLM to translate every heading into the transcript's language (French transcript → "Résumé / Décisions / Actions à faire / Questions ouvertes", German → "Zusammenfassung / Entscheidungen / …", etc.).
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

> **Per-machine overrides on built-ins.** The built-in profiles are read-only, but you can change their `default_provider_id` and `default_model` from the dialog: the override is persisted under `builtin_overrides` in `~/.config/dictee/llm-profiles.json`. Name, mode and prompt remain frozen, so a re-install always restores the canonical version while keeping your provider/model picks.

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

`Settings → LLM Diarization → Manage providers…` supports three protocol types behind a curated **Preset** menu:

| Type | Endpoint | Auth | Model listing |
|------|----------|------|---------------|
| **Ollama** | `http://host:port` (default `localhost:11434`, or `https://ollama.com` for Ollama Cloud) | optional API key (Cloud only) | `GET /api/tags` |
| **OpenAI-compatible** | URL ending in `/v1` (OpenAI, Groq, Together, Mistral, vLLM, LM Studio, Jan…) | `Bearer <api-key>` | `GET /v1/models` |
| **Anthropic** | `https://api.anthropic.com` | `x-api-key` | `GET /v1/models` |

Adding a provider opens a dialog with a **Preset combo** that prefills the right type / URL / auth scheme:

- **Ollama (local)** — `http://localhost:11434`
- **Ollama Cloud** — `https://ollama.com` (API key required)
- **LM Studio** — `http://localhost:1234/v1`
- **Jan** — `http://localhost:1337/v1`
- **vLLM** — `http://localhost:8000/v1`
- **OpenAI** — `https://api.openai.com/v1`
- **Groq** — `https://api.groq.com/openai/v1`
- **Google Gemini** — OpenAI-compatible endpoint
- **Anthropic** — `https://api.anthropic.com`

The **API key field is always editable** (Ollama Cloud needs one; local Ollama doesn't). Click **Test** in the provider list and dictee opens a popup with the **full live model list** fetched from the server (not just a count) — handy to verify the exact model name you'll later type into a profile.

A default `User-Agent: dictee/1.3 …` header is sent on every HTTP call so Cloudflare-fronted endpoints (Groq, Anthropic) don't 403 on the bare urllib UA.

You can add as many providers as you want and delete any of them — none is hardcoded as non-deletable.

---

## Using it from the Transcribe window

1. Open `dictee-transcribe`, load an audio file (or **drag & drop** it onto the window — `mp3 / wav / flac / ogg / m4a / opus / aac / webm / mp4 / mkv / wma`), and run a **diarization**.
2. Click **LLM analysis…** next to the **Export** buttons.
3. Pick a **Profile** — the dialog auto-selects the profile's preferred Provider and Model. Override either if you want; the **🔄 Refresh** button next to the Model combo re-pulls the live model list with explicit feedback (loading / success / error). When you switch provider, an orange hint appears if the auto-load fails — no more silent empty list.
4. Click **Generate**. A new tab named `LLM: <profile>` is created **immediately** with a braille spinner (`⠋⠙⠹⠸…`) on its title; the spinner stops when the result lands. On error the empty tab is dropped automatically.
5. Progress is shown in the dialog (indeterminate for `global`, per-segment counter for `per-segment`).
6. Run **multiple analyses** on the same transcript — each lands in its own tab.
7. Click **Export…** on an LLM tab to save the result as **Markdown** or **PDF** with an editable filename and target folder (PDF rendered via `QTextDocument.setMarkdown()` + `QPrinter`).

> **Speaker names are forwarded to the LLM.** If you renamed `Speaker 1 → Alice` in the rename accordion, the model receives `[Alice]` instead of `[Speaker 1]` — useful when the prompt asks for "who said what" or per-speaker action items.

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

**`HTTP 403` from Groq / Cloudflare-fronted endpoints** — fixed in v1.3: dictee now sends a `User-Agent: dictee/1.3 …` header on every call so the bare urllib UA isn't blocked anymore. If you still see a 403, double-check the API key.

**Provider switch lost the model list** — pre-1.3 the dialog failed silently when changing the provider. Now an orange hint appears, and you can click **🔄** next to the Model combo to retry the fetch.

**Profile/Provider not found after edit** — make sure you clicked **Save & Close** in the management dialog. Cancel discards in-memory edits.
