🌐 Language: **English** | [Français](fr-LLM-Diarization)

# LLM Diarization analysis

After a [diarization](Diarization), dictee can run a **configurable LLM** (Ollama local, OpenAI-compatible, or Anthropic) on the diarized transcript to produce a **summary**, a **chapter list**, **ASR-error corrections**, or any custom output you define.

Each result lands in a **brand-new tab** next to the raw transcript — your original output is never modified.

> Output is always written in **your native language** (`DICTEE_LANG_SOURCE` from `dictee.conf`), even if the recording is in another language. You set it in `dictee-setup` → **Translation** → *Source language* — that combo is also what dictation uses, so you change it once and it applies everywhere.

## Open the LLM Diarization page

In `dictee-setup`, sidebar → **LLM Diarization**:

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diarization.png" alt="LLM Diarization page in dictee-setup" width="880">
</p>

Two buttons: **Manage providers…** and **Manage profiles…**. Configure providers first, then profiles.

## Manage providers

Providers are the LLM endpoints (Ollama, OpenAI, Groq, Anthropic, …). dictee ships with built-ins; you can also add your own.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-manage.png" alt="Manage providers dialog" width="720">
</p>

### Add a provider

Click **Add…** to open the editor. Pick a **Preset** (Ollama local/cloud, LM Studio, Jan, vLLM, OpenAI, Groq, Google Gemini, Anthropic) — the type, URL and auth scheme are filled in automatically.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-addProvider.png" alt="Add provider dialog with presets" width="720">
</p>

The **API key** field is always editable. **Test** in the providers list pings the server and shows the live model list — handy to confirm the exact model name.

### Edit / delete

Select a provider and click **Edit…** or **Delete**. Built-ins can be edited too (URL, key, model overrides) — name and type stay frozen so a re-install always restores the canonical version.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-manage-edit-providers.png" alt="Edit provider dialog" width="720">
</p>

Don't forget **Save & Close** — Cancel discards your edits.

### Context window — where it lives per backend

Diarized transcripts grow with audio length: ~10–15 k tokens for 30 min, more for longer files. If the model's context window is too small, it only sees the **first few minutes** and the analysis silently drifts (Gemma 4B was capped at 2048 tokens by default — the rest of the audio was just dropped).

Where to set the context window depends on the backend:

| Backend | How to raise the context window |
|---|---|
| **Ollama** (local + Cloud) | The **Context window** field in dictee's Edit Provider dialog. Default 16384, raise to 32768+ for very long transcripts (≥ 1 h). |
| **LM Studio** | At model load, in LM Studio's UI: **Server → My Models → ⚙ → Context Length**. Set ≥ 16384. |
| **Jan** | At model load: model card → **Settings → Context Length**. Set ≥ 16384. |
| **vLLM** | Server boot flag: `--max-model-len 16384` (or higher). |
| **OpenAI / Groq / Anthropic / Gemini** | Fixed by the model: gpt-4o = 128 k, Claude = 200 k, Llama-Groq = 8 k–32 k. The dictee field is hidden for these backends — nothing to set client-side. |

The **Context window** field in the Edit Provider dialog is shown **only for Ollama** because it's the only backend whose API exposes a per-call `num_ctx` option. For everything else, the limit is fixed at server boot or by the model's own architecture.

### Disable thinking (reasoning models)

Reasoning models (qwen3, deepseek-r1, gpt-oss…) emit a long `<think>…</think>` block before their real answer by default. For a summary or chapter list this preamble is noise: it slows down the render and clutters the output.

The **Disable thinking** checkbox (shown **only for Ollama**, just below Context window) sets `think: false` in the payload so the model skips straight to the answer. Leave it checked for normal analysis profiles; uncheck only when you actually want to see the reasoning (e.g. debugging a prompt).

## Manage profiles

Profiles bundle a **prompt** + **mode** + **default provider/model**. Three are shipped:

| Profile | Mode | What it does |
|---|---|---|
| **Synthèse** | global | Markdown summary: Summary / Decisions / Action items / Open questions |
| **Chapitrage** | global | List of `[HH:MM:SS] Title` chapters, ~1 every 2-5 min |
| **Correction ASR** | per-segment | Cleaned-up diarized transcript (one LLM call per speaker turn) |

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diarize-edit_profile.png" alt="Edit profile dialog" width="780">
</p>

The model dropdown is **auto-populated** when the dialog opens (no need to click Refresh). Built-in profiles are read-only; click **Duplicate** to base a new profile on one of them.

### Writing your own prompt

A profile is just a **prompt template** sent to the LLM. dictee substitutes a few variables before sending — that's how the model sees the diarized transcript.

| Variable | What it gets replaced with | When to use |
|---|---|---|
| `{TRANSCRIPT}` | The full diarized transcript (or one segment in **per-segment** mode) | **Required** — this is the actual text the LLM analyses |
| `{PREVIOUS_SEGMENT}` | The previous speaker turn's text | **per-segment** mode only — gives the LLM context for ASR-correction |
| `{DICTIONARY}` | Your user dictionary (when supplied via the CLI `--dictionary`) | Optional — useful for project-specific names/jargon |

**Two modes** — pick one in the *Mode* dropdown:

- **`global`** — one LLM call with the whole transcript inside `{TRANSCRIPT}`. Good for **summaries, chapters, action lists**.
- **`per-segment`** — one LLM call per speaker turn. `{TRANSCRIPT}` then contains a single segment's text; `{PREVIOUS_SEGMENT}` gives you the prior turn for context. Good for **fixing ASR errors** without merging speakers.

**Skeleton template** (what you get when you click *Add…*):

```
<role>
You are an expert assistant who…
</role>
<instructions>
- bullet 1
- bullet 2
</instructions>
<input>
{TRANSCRIPT}
</input>
```

The `<role>` / `<instructions>` / `<input>` tags are just a clean structure — they're not interpreted, they help the LLM parse your intent.

**Concrete example — meeting action items, global mode:**

```
<role>
You are a meeting assistant who extracts action items from a diarized transcript.
</role>
<instructions>
- For each speaker, list the actions THEY committed to ("I will…", "we'll…").
- Group by speaker. One bullet per action.
- If a speaker took no actions, write "_None_".
- Keep dates and numbers verbatim.
</instructions>
<input>
{TRANSCRIPT}
</input>
```

**Concrete example — ASR cleanup, per-segment mode:**

```
<role>
You are an ASR-correction assistant. You receive one speaker turn at a time.
</role>
<instructions>
- Fix obvious transcription errors (homophones, missing accents, punctuation).
- DO NOT rephrase or reorder. DO NOT add words.
- Output ONLY the corrected text, no preamble, no quotes.
- If the segment looks correct, output it unchanged.
</instructions>
<context>
Previous turn (do not include in your output): {PREVIOUS_SEGMENT}
</context>
<input>
{TRANSCRIPT}
</input>
```

> **Output language is forced** to your `DICTEE_LANG_SOURCE` regardless of what the prompt says — even if the prompt is entirely in English, the LLM will reply in your native language. You can still phrase your `<role>` / `<instructions>` in any language you prefer.

**Tips:**

- Mention the **expected output format** explicitly (markdown? bullet list? per-speaker headings?). LLMs follow examples; show, don't just tell.
- For sensitive use-cases, add `Do not invent.` or `If unsure, write "_unclear_".`
- Click **Duplicate** on a built-in to start from a working prompt instead of the empty skeleton.

## Run an analysis

Once providers and profiles are configured, open **`dictee-transcribe`**, load an audio file, run a diarization, then click **LLM analysis…** next to the Export buttons.

1. Pick a **Profile** — the dialog auto-selects its preferred Provider + Model.
2. Override Provider or Model if you want; the **🔄 Refresh** button re-pulls the live model list with explicit feedback.
3. Click **Generate**. A new tab named `LLM: <profile>` appears immediately with a braille spinner (`⠋⠙⠹⠸…`); the spinner stops when the result lands.
4. Run **multiple analyses** on the same transcript — each lands in its own tab.

> If you renamed `Speaker 1 → Alice` in the rename accordion, the LLM receives `[Alice]` instead — useful for "who said what" prompts.

> **Cancellation**: closing the result tab (or clicking its ✕) while the LLM is still generating immediately aborts the HTTP stream. No cloud tokens (OpenAI / Anthropic / Groq) burned in the background, and the GPU is freed at once on Ollama.

## Export the result

On any LLM tab, click **Export…** to save as **Markdown** (`.md`) or **PDF** with an editable filename and target folder. The PDF is rendered via `QTextDocument.setMarkdown()` + `QPrinter` — same look as the on-screen tab.

## Tips & limits

- **Output language** is forced to `DICTEE_LANG_SOURCE` (your native language). If your transcripts are in English but you want a French summary, that just works.
- **Local LLM + diarization on the same GPU**: run **diarization first, then LLM** — the diarization/transcription pipeline releases its VRAM before the LLM call, so they don't compete for memory.
- **Groq / Cloudflare-fronted endpoints**: dictee sends `User-Agent: dictee/1.3 …` so requests don't 403.

## What's next

- [dev-LLM-Diarization](dev-LLM-Diarization) — internals: storage paths, JSON schema, prompt variables, CLI usage, full troubleshooting matrix.
