🌐 Language: **English** | [Français](fr-LLM-Diarization)

# LLM Diarization analysis

After a [diarization](Diarization), dictee can run a **configurable LLM** (Ollama local, OpenAI-compatible, or Anthropic) on the diarized transcript to produce a **summary**, a **chapter list**, **ASR-error corrections**, or any custom output you define.

Each result lands in a **brand-new tab** next to the raw transcript — your original output is never modified.

> Output is always written in **your native language** (`DICTEE_LANG_SOURCE` from `dictee.conf`), even if the recording is in another language.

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

## Manage profiles

Profiles bundle a **prompt** + **mode** + **default provider/model**. Three are shipped:

| Profile | Mode | What it does |
|---|---|---|
| **Synthèse** | global | Markdown summary: Summary / Decisions / Action items / Open questions |
| **Chapitrage** | global | List of `[HH:MM:SS] Title` chapters, ~1 every 2-5 min |
| **Correction ASR** | per-segment | Cleaned-up diarized transcript (one LLM call per speaker turn) |

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-manage-edit-profiles.png" alt="Edit profile dialog" width="780">
</p>

The model dropdown is **auto-populated** when the dialog opens (no need to click Refresh). Built-in profiles are read-only; click **Duplicate** to base a new profile on one of them.

## Run an analysis

Once providers and profiles are configured, open **`dictee-transcribe`**, load an audio file, run a diarization, then click **LLM analysis…** next to the Export buttons.

1. Pick a **Profile** — the dialog auto-selects its preferred Provider + Model.
2. Override Provider or Model if you want; the **🔄 Refresh** button re-pulls the live model list with explicit feedback.
3. Click **Generate**. A new tab named `LLM: <profile>` appears immediately with a braille spinner (`⠋⠙⠹⠸…`); the spinner stops when the result lands.
4. Run **multiple analyses** on the same transcript — each lands in its own tab.

> If you renamed `Speaker 1 → Alice` in the rename accordion, the LLM receives `[Alice]` instead — useful for "who said what" prompts.

## Export the result

On any LLM tab, click **Export…** to save as **Markdown** (`.md`) or **PDF** with an editable filename and target folder. The PDF is rendered via `QTextDocument.setMarkdown()` + `QPrinter` — same look as the on-screen tab.

## Tips & limits

- **Output language** is forced to `DICTEE_LANG_SOURCE` (your native language). If your transcripts are in English but you want a French summary, that just works.
- **Local LLM (Ollama Gemma 3 4B)** uses ~3 GB VRAM. On an 8 GB GPU, run **diarization first, then LLM** — Parakeet releases its VRAM before the LLM call.
- **Groq / Cloudflare-fronted endpoints**: dictee sends `User-Agent: dictee/1.3 …` so requests don't 403.

## What's next

- [dev-LLM-Diarization](dev-LLM-Diarization) — internals: storage paths, JSON schema, prompt variables, CLI usage, full troubleshooting matrix.
