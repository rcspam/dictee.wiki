🌐 Language: **English** | [Français](fr-LLM-Correction)

# LLM Correction

**LLM correction** uses a local [Ollama](Ollama-Setup) instance to polish the ASR output for fluency, punctuation, and coherence — corrections that pattern-based [Rules-and-Dictionary](Rules-and-Dictionary) cannot easily express. It is **optional** and **off by default**.

dictee lets you choose **where the LLM runs** in the 12-step pipeline: **first** (before regex rules, raw ASR as input), **last** (after everything, final polish), or **hybrid** (both positions). Each position has different trade-offs on quality, latency, and hallucination risk.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/Dictee-LLM-1.3.gif" alt="LLM correction tab: toggle, position selector, model picker" width="900">
</p>

## Table of Contents
- [When to enable LLM correction](#when-to-enable-llm-correction)
- [Position: first / last / hybrid](#position)
  - [First — LLM before regex rules](#first-position)
  - [Last — LLM after everything](#last-position)
  - [Hybrid — LLM at both positions](#hybrid-position)
- [Structured prompt](#structured-prompt)
- [Recommended models](#recommended-models)
- [Latency budget](#latency-budget)
- [Hallucination mitigation](#hallucination-mitigation)
- [Multi-language behavior](#multi-language-behavior)
- [Disabling for sensitive dictations](#disabling-for-sensitive-dictations)

---

## When to enable LLM correction

Enable LLM correction if any of these apply:

- Your ASR backend has **imperfect punctuation** (Vosk, older Whisper)
- You dictate in **multiple languages** and want consistent quality across them
- You want **automatic correction** of subject-verb agreement, accents (FR), gender agreement — things rules can't reliably catch
- You're willing to accept **+2–3 s latency** per dictation for better output

Do **not** enable if any of these apply:

- You need **deterministic** output (e.g., coding dictations where spelling must be preserved)
- You're dictating **commands** or **technical content** (LLM may "correct" valid syntax)
- You're on a **low-VRAM GPU** (LLM competes with ASR for memory)

---

## Position

The LLM can sit at one of three positions in the [12-step pipeline](Post-Processing-Overview):

### First position

LLM runs at step 6 — **before** the post-LLM regex rules (step 7).

```
ASR output → [variants+dict+numbers+continuation] → [pre-LLM rules]
  → 🔵 LLM correction 🔵
  → [post-LLM rules] → [keepcaps] → [capitalization] → [translation] → paste
```

**When to use:**
- Your ASR output is noisy (Vosk without punctuation model)
- You have regex rules that depend on clean text (e.g., smart quotes, spacing)
- You want the LLM to see raw ASR mistakes, not rule-corrected text

**Trade-off:**
- LLM may "correct" intentional patterns your rules produce
- Regex rules downstream have to handle LLM output variations

### Last position

LLM runs at step 6 too, but post-LLM rules (7) are skipped. Equivalent to moving LLM to **just before capitalization**.

```
ASR output → [variants+dict+numbers+continuation] → [pre-LLM rules]
  → [post-LLM rules if LLM skipped]
  → 🟢 LLM correction 🟢
  → [keepcaps] → [capitalization] → [translation] → paste
```

**When to use:**
- You want rules to run first (deterministic behavior guaranteed)
- You want the LLM to polish what rules couldn't catch
- You have **few** custom rules and rely on LLM for the heavy lifting

**Trade-off:**
- LLM sees already-processed text, may misinterpret rule-inserted punctuation
- Harder to debug: if output is wrong, is it the rule or the LLM?

### Hybrid position

LLM runs **twice** — both at first and last positions.

```
ASR output → [variants+dict+numbers+continuation] → [pre-LLM rules]
  → 🔵 LLM pass 1 🔵
  → [post-LLM rules]
  → 🟢 LLM pass 2 🟢
  → [keepcaps] → [capitalization] → [translation] → paste
```

**When to use:**
- You want maximum quality and can afford 4–6 s latency
- Complex dictations where both raw ASR and final polish benefit from LLM

**Trade-off:**
- 2× LLM latency cost
- 2× hallucination risk
- Diminishing returns on top of a single-pass LLM

---

## Structured prompt

dictee sends a **strict prompt** to Ollama to minimize hallucination:

```
You are a text editor. Correct the spelling, punctuation, grammar,
and fluency of the following transcribed speech. Keep the meaning
IDENTICAL. Do NOT rephrase, add content, or remove information.

Output ONLY the corrected text on ONE LINE. No explanations,
no quotes, no markdown, no prefixes.

Language: {lang}
Text: {raw_asr_output}
```

The LLM is instructed to be **conservative**:
- No rephrasing (preserve the speaker's voice)
- No content addition (don't invent facts)
- No content removal (don't drop words)
- Output format strictly one line of text

If the LLM returns malformed output (multiple lines, JSON, explanations), dictee extracts the first content line and strips quotes. If extraction fails, the raw ASR output is used (graceful fallback).

---

## Recommended models

Same as [Ollama-Setup](Ollama-Setup#recommended-models), but the sweet spot for **correction specifically** differs from translation:

| Model | VRAM | Latency | Correction quality | Notes |
|-------|------|---------|---------------------|-------|
| **`gemma3:4b`** ⭐ default | ~4 GB | 2–3 s | Excellent | Best balance, all languages |
| `qwen2.5:3b` | ~3 GB | 2 s | Good for EN | Weaker on French accents |
| `llama3.2:3b` | ~3 GB | 2–3 s | Good | Can over-correct informal speech |
| `gemma3:12b` | ~10 GB | 5–7 s | Best | Noticeable quality jump |
| `mistral:7b-instruct` | ~5 GB | 3 s | Good | Can hallucinate on noisy input |

**Recommendation**: start with `gemma3:4b` and only upgrade to `gemma3:12b` if you have the VRAM and care about marginal quality gains.

---

## Latency budget

For a typical 5-second dictation with LLM correction enabled (Gemma 3 4B on RTX 4070):

| Pipeline step | Time |
|---------------|------|
| Steps 1–5 (variants → pre-LLM rules) | ~20 ms |
| **LLM correction (first position)** | **~2.5 s** |
| Steps 7–10 (post-LLM rules → capitalization) | ~15 ms |
| Step 11 (translation via Google, optional) | ~0.5 s |
| Step 12 (paste via dotool) | ~50 ms |
| **Total with LLM, no translate** | **~2.6 s** |
| **Total with LLM + translate** | **~3.1 s** |

Without LLM: **~80 ms** total. LLM is by far the most expensive step.

For quick dictations where you don't want the 2.5 s hit, bind a **second shortcut** that sets `DICTEE_PP_LLM=0`:

```bash
# Bind Alt+F9 (or equivalent) to
DICTEE_PP_LLM=0 dictee
```

---

## Hallucination mitigation

LLMs can hallucinate, especially on:
- Very short dictations (< 3 words)
- Ambiguous audio (speaker trailed off, microphone cut)
- Technical jargon (LLM "corrects" real terms into common words)

**Mitigations built into dictee:**

1. **Strict prompt** — conservative, format-constrained (see above)
2. **Length check** — if LLM output is < 50% or > 200% of input length, fall back to input
3. **JSON-like wrapper mode** (experimental) — wrap the output in `{"text": "..."}` for easier parsing
4. **Disable for short text** — LLM correction is **skipped automatically** if input is < 4 words (tied to keepcaps threshold)

Users can tune the threshold:

```bash
# Skip LLM for dictations < 10 words
export DICTEE_LLM_MIN_WORDS=10
```

---

## Multi-language behavior

The LLM is **language-aware** via the `Language: {lang}` line in the prompt. Gemma 3 4B and Qwen 2.5 3B both handle the 7 ISO 639-1 codes dictee ships with (`en`, `fr`, `de`, `es`, `it`, `pt`, `uk`) well.

For **rare languages** (Asian scripts, Nordic, etc.), your ASR backend supports more than the LLM does. In that case, disable LLM correction and rely on rules + dictionary.

dictee passes the language detected by the ASR backend — no manual override needed unless the ASR detection is wrong (see [Parakeet-TDT-Deep-Dive#cyrillic-misdetection](Parakeet-TDT-Deep-Dive#cyrillic-misdetection)).

---

## Disabling for sensitive dictations

Dictations containing passwords, PII, medical data, or company secrets should **bypass the LLM** — even though Ollama runs locally, you may have logging enabled or share your Ollama instance on the LAN.

Three ways to disable for a specific dictation:

1. **Environment variable** (one-off):
   ```bash
   DICTEE_PP_LLM=0 dictee
   ```

2. **Second shortcut** without LLM (recommended setup):
   - Bind `F9` to `dictee` (with LLM)
   - Bind `Ctrl+F9` to `DICTEE_PP_LLM=0 dictee` (without LLM)

3. **Wizard toggle** — turn off LLM globally for a session

All three leave `rules.conf` and `dictionary.conf` untouched — only step 6 of the pipeline is skipped.

---

## Next steps

- [Ollama-Setup](Ollama-Setup) — install, models, tuning
- [Post-Processing-Overview](Post-Processing-Overview) — where LLM sits in the 12-step pipeline
- [Rules-and-Dictionary](Rules-and-Dictionary) — pattern-based alternative to LLM
- [Troubleshooting](Troubleshooting#llm-empty) — when LLM returns nothing
