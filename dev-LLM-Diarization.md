🌐 Language: **English** | [Français](fr-dev-LLM-Diarization)

# LLM Diarization — developer reference

User-facing intro: [LLM-Diarization](LLM-Diarization).

## Storage & permissions

| File | Purpose | Permissions |
|---|---|---|
| `~/.config/dictee/llm-providers.json` | User-defined providers (URL + API key) | `0600` |
| `~/.config/dictee/llm-profiles.json` | User-defined profiles + `builtin_overrides` | `0600` |

Built-ins are **never written to these files** — they're hardcoded in `/usr/bin/dictee-diarize-llm`. A re-install always brings them back. Built-in `default_provider_id` / `default_model` overrides are persisted under `builtin_overrides`; name, mode and prompt stay frozen.

> **API keys are stored in plain text** at mode `0600` (owner-readable only). Don't share these files without first stripping `api_key`. The Export button does it; manual copies don't.

## Provider protocols

| Type | Endpoint | Auth | Model listing |
|---|---|---|---|
| **Ollama** | `http://host:port` (`localhost:11434`, or `https://ollama.com` for Cloud) | optional Bearer (Cloud only) | `GET /api/tags` |
| **OpenAI-compatible** | URL ending in `/v1` (OpenAI, Groq, Together, Mistral, vLLM, LM Studio, Jan…) | `Bearer <api-key>` | `GET /v1/models` |
| **Anthropic** | `https://api.anthropic.com` | `x-api-key` | `GET /v1/models` |

Default `User-Agent: dictee/1.3 …` header on every HTTP call so Cloudflare-fronted endpoints (Groq, Anthropic) don't 403.

## Prompt variables

| Variable | Contents |
|---|---|
| `{TRANSCRIPT}` | Formatted full transcript (or single segment text in per-segment mode) |
| `{PREVIOUS_SEGMENT}` | Previous segment text (per-segment mode only) |
| `{DICTIONARY}` | User dictionary, when supplied via CLI |

## Output language enforcement

The output is forced to `DICTEE_LANG_SOURCE` (read from `dictee.conf`) via two layers:

1. **System prompt** sent through the API's `system` field (Ollama `system`, OpenAI `role: system` message, Anthropic `system`):
   > "You MUST write the entire response in {LANG}. Never reply in another language…"
2. **Suffix appended to the user prompt**, last thing the model reads before generating:
   > "IMPORTANT: Write your entire response in {LANG}, regardless of the language of the transcript above…"

Empirically, the system prompt alone was insufficient on small/constrained models (Gemma 4B, Groq gpt-oss) which followed the transcript's language. The user-prompt suffix fixes it reliably.

Code: `_lang_system_prompt()` and `_lang_user_suffix()` in `dictee-diarize-llm.py`.

## Per-segment mode

`Correction ASR` profile uses `per-segment`. dictee:
1. Strips speaker labels before each call (LLM never sees `[Speaker N]` — it can't merge or misattribute turns)
2. Sends segment text + `{PREVIOUS_SEGMENT}` as context
3. Reattaches labels in the output, keeping the `[X.XXs - Y.YYs] Speaker N: text` format compatible with `DIARIZE_RE` parsing

A failing segment falls back to the original text, with a stderr warning.

## CLI usage

```bash
# List
dictee-diarize-llm --list-profiles
dictee-diarize-llm --list-providers

# Test connectivity + dump model list
dictee-diarize-llm --test-provider ollama-local

# Run a profile
dictee-diarize-llm --profile synthese --input meeting.txt > summary.md

# Override provider / model
dictee-diarize-llm --profile synthese \
                   --provider my-openai \
                   --model gpt-4o-mini \
                   --input meeting.txt

# Stdin pipe
transcribe-diarize meeting.wav | dictee-diarize-llm --profile chapitrage
```

CLI parses the `[X.XXs - Y.YYs] Speaker N: text` format produced by `transcribe-diarize` and `transcribe-diarize-batch`.

## Latency & VRAM

**Local (Ollama)** — free, VRAM-bound:

| Model | VRAM | Tokens/s (8 GB GPU) | Quality (FR) |
|---|---|---|---|
| `gemma3:1b` | ~1.5 GB | ~90 | ⚠ misses accents |
| `gemma3:4b` | ~3 GB | ~11 | ✅ recommended default |
| `qwen3.5:4b` | ~3 GB | ~11 | ✅ requires `--think=false` |

On 8 GB: Gemma 3 4B alone consumes ~4.3 GB. **Run diarization first, then LLM** — Parakeet releases its VRAM before the LLM call.

**Remote (OpenAI / Anthropic)** — instant, billable per 1k tokens. 30-min transcript ≈ 8 000–15 000 tokens depending on speaker density.

## Module loading

`/usr/bin/dictee-diarize-llm` has **no `.py` extension**, which makes `importlib.util.spec_from_file_location()` return `None`. dictee uses an explicit `SourceFileLoader` + `spec_from_loader` to load the module from setup / transcribe.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| **"No diarized segments available"** | Active tab has no segments. Run a diarize first or switch back to original tab. |
| **"Failed: Network error: …"** | Provider unreachable. For Ollama, `systemctl --user status ollama` + `curl http://localhost:11434/api/tags`. Remote: check API key + URL. |
| **OOM mid-analysis** (per-segment) | Gemma 3 4B + Parakeet exceeded GPU. Use `gemma3:1b`, set `OLLAMA_NUM_GPU=0`, or close diarize tab before launching LLM. |
| **Output truncated** | Anthropic profiles default `max_tokens=4096`. Duplicate the profile and bump if needed. |
| **`HTTP 403` from Groq** | Fixed since v1.3 via `User-Agent: dictee/1.3 …` header. If still seeing 403, double-check API key. |
| **Provider switch lost the model list** | Pre-1.3 silent fail. Now an orange hint appears + click 🔄 to retry. |
| **Model list empty when dialog opens** | Pre-rc3 needed manual Refresh. Since rc3, auto-populated via `QTimer.singleShot(0, …)` in `LLMProcessDialog.__init__` and `LLMProfileEditDialog.__init__`. |
| **Profile/Provider not found after edit** | Save & Close discarded. Cancel doesn't persist in-memory edits. |

## See also

- [LLM-Correction](LLM-Correction) — the per-dictation LLM step in the 12-step pipeline (different feature)
- [Ollama-Setup](Ollama-Setup) — installing Ollama + pulling models
- [dev-Diarization](dev-Diarization) — diarization internals (sortformer, chunked pipeline)
