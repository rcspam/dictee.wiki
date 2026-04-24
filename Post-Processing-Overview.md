🌐 Language: **English** | [Français](fr-Post-Processing-Overview)

# Post-Processing Overview

Raw ASR output is rarely perfect. dictee runs a **configurable 12-step pipeline** to fix common recognition errors, apply user-defined rules, correct numbers and dates, optionally invoke an LLM for fluency polish, and finally paste the result into the active application.

Every step is configurable via the [Setup Wizard](Installation) **Post-processing** tab, and can be tested live via the integrated **Test panel** without running real dictation. This page gives a bird's-eye view; dedicated pages cover each major subsystem ([Rules-and-Dictionary](Rules-and-Dictionary), [LLM-Correction](LLM-Correction), [Numbers-Dates-Continuation](Numbers-Dates-Continuation)).

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp.png" alt="Post-processing tab with sidebar navigation" width="960">
</p>

## Table of Contents
- [Pipeline diagram](#pipeline-diagram)
- [12 steps in detail](#12-steps-in-detail)
- [Live test panel](#live-test-panel)
- [Enabling / disabling steps](#enabling--disabling-steps)
- [Per-language rule sets](#per-language-rule-sets)
- [Diarization bypass](#diarization-bypass)
- [Where post-processing runs](#where-post-processing-runs)
- [Performance budget](#performance-budget)

---

## Pipeline diagram

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/microphone-symbolic-dark.svg" alt="mic" width="48" title="Microphone input">
  &nbsp;→&nbsp;
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/asr-symbolic-dark.svg" alt="ASR" width="48" title="ASR transcription">
  &nbsp;→&nbsp;
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/translate-symbolic-orange-dark.svg" alt="translate (optional)" width="48" title="Translation (optional)">
  &nbsp;→&nbsp;
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/workspacelistentryicon-pencilandpaper-symbolic-dark.svg" alt="final text" width="48" title="Final text typed into the active application">
</p>

Read it as: 🎙 **mic** (audio input) → **ASR** (transcription) → 🔤 **translate** *optional* → ✏️ **final text** typed into the active application (by default via `dotool type` — clipboard paste is an alternative). The post-processing steps (detailed below) sit between ASR and the final text. It's the same icon set as the pipeline visualization at the top of the Post-processing tab in `dictee-setup`.

```
┌─────────────────────────────────┐
│  ASR output (raw text + lang)   │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 1. ASR variants normalization   │
│ 2. Dictionary substitution      │
│ 3. Numbers & dates conversion   │
│ 4. Continuation buffer merge    │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 5. Regex rules (pre-LLM)        │
└──────────────┬──────────────────┘
               ↓
         ┌─────┴─────┐
         │ LLM on?   │
         └──┬──────┬─┘
          yes      no
            ↓      ↓
┌──────────────────────────┐
│ 6. LLM correction        │
│    (Ollama, first pos)   │
└──────────────┬───────────┘
               ↓
┌─────────────────────────────────┐
│ 7. Regex rules (post-LLM)       │
│ 8. Short-text keepcaps          │
│ 9. Extended match mode          │
│ 10. Final capitalization        │
└──────────────┬──────────────────┘
               ↓
         ┌─────┴─────┐
         │ Translate?│
         └──┬──────┬─┘
          yes      no
            ↓      ↓
┌──────────────────────────┐
│ 11. Translation          │
│     (selected backend)   │
└──────────────┬───────────┘
               ↓
┌─────────────────────────────────┐
│ 12. Paste / inject (dotool)     │
└─────────────────────────────────┘
```

---

## 12 steps in detail

### 1. ASR variants normalization

**What**: maps different textual variants of the same word produced by different ASR backends to a canonical form. Example: `(?i)\b(cant|can not|can't)\b → can't`.

**Why**: pattern-based rules and dictionary lookups downstream expect a single canonical form. Without this step, you'd need N variants of every rule.

**Config**: `rules.conf` section `[variants]`. 7 languages × ~50 rules each shipped by default.

### 2. Dictionary substitution

**What**: literal word-for-word substitutions (misrecognized words, proper nouns, technical vocabulary).

**Why**: ASR models mis-recognize domain-specific terms (names of your colleagues, product codenames, acronyms like GPT/SDK/API).

**Config**: `dictionary.conf`. See [Rules-and-Dictionary](Rules-and-Dictionary#dictionary-syntax).

### 3. Numbers & dates conversion

**What**: spoken numbers → digits. `"twenty-three"` → `"23"`, `"one point five"` → `"1.5"`, and French-specific forms like `"quatorze heures trente"` → `"14 h 30"`.

**Why**: most apps expect digits in fields. Text-to-number conversion is language-aware (French uses comma for decimals, English uses period).

**Config**: toggle via wizard. Implementation in `dictee-postprocess` (Python, uses `text2num`).

**Details**: [Numbers-Dates-Continuation](Numbers-Dates-Continuation).

### 4. Continuation buffer merge

**What**: if the dictation starts with the **continuation trigger word** (French `minuscule`, English `continue`, etc.), merges with the last-word buffer from the previous dictation.

**Why**: ASR models don't see context across separate recordings. Continuation lets you pause mid-sentence and resume naturally.

**Config**: per-language trigger word in `rules.conf`. Buffer persists in `/dev/shm/.dictee_continuation`.

**Details**: [Numbers-Dates-Continuation#continuation-buffer](Numbers-Dates-Continuation#continuation-buffer).

### 5. Regex rules (pre-LLM)

**What**: user-defined Python regex patterns applied before LLM correction.

**Why**: deterministic transformations you don't want the LLM to mess with (voice commands like "new line" → `\n`, "comma" → `,`).

**Config**: `rules.conf` section `[rules_pre]`. See [Rules-and-Dictionary#rules-syntax](Rules-and-Dictionary#rules-syntax).

### 6. LLM correction (optional)

**What**: Ollama polishes spelling, punctuation, grammar, and fluency without changing meaning.

**Why**: catches errors that regex rules can't express (subject-verb agreement, missing accents in French, etc.).

**Position**: configurable — first (before post-LLM rules), last (after everything), or hybrid (both).

**Config**: wizard toggle + position selector. See [LLM-Correction](LLM-Correction).

### 7. Regex rules (post-LLM)

**What**: same as step 5 but runs **after** the LLM (or just after step 5 if LLM is off).

**Why**: rules that would conflict with LLM output (e.g., forcing specific capitalization the LLM would undo).

### 8. Short-text keepcaps (new in v1.3)

**What**: preserves user-defined capitalization on short utterances (< 4 words). Prevents auto-lowercasing of dictations like "GPT-4" or "SDK" that final capitalization would otherwise normalize.

**Why**: per-language exceptions list for acronyms, product names, code identifiers.

**Config**: wizard dialog "Exceptions keepcaps" per language.

### 9. Extended match mode (new in v1.3)

**What**: toggle to apply keepcaps logic beyond the 4-word short-text threshold.

**Why**: for coding-heavy dictations where preserving identifiers always matters.

**Config**: wizard toggle.

### 10. Final capitalization

**What**: capitalize the first letter of the output. Optional: capitalize after sentence-ending `.` `!` `?`.

**Why**: Parakeet-TDT produces native capitalization, but other backends (Vosk especially) don't. This step normalizes.

**Config**: wizard toggle.

### 11. Translation (optional)

**What**: if `--translate` was used, send the fully post-processed text to the selected [translation backend](Translation) and replace the output with the translation.

**Why**: after post-processing, the text is cleaner → translation quality is higher.

**Config**: `dictee --translate` flag + translation backend choice.

### 12. Paste / inject

**What**: simulate keyboard input via `dotool` to type the final text into the active application.

**Why**: works with **any** application, any window manager, any text field — no clipboard copy/paste required (though clipboard paste is an alternative route).

**Config**: wizard's "Paste method" setting. Default: `dotool type`.

---

## Animated pipeline demo

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/postprocess.gif" alt="Post-processing pipeline in action" width="900">
</p>

## Live test panel

The Setup Wizard's Post-processing tab includes a **Test panel** where you can:

1. Paste any raw ASR text
2. See how it transforms at each of the 12 steps
3. Highlight which rule matched (clickable rule index)
4. Tweak rules and see the effect instantly (no dictation needed)

The panel supports **3 modes**:
- **Single text**: type one line, see the output
- **Live config**: edit rules in one tab, see the effect in another
- **WAV file**: load a real audio file, see the full pipeline (ASR → post-processing → output)

Screenshots in the [project README](https://github.com/rcspam/dictee/blob/master/README.md#post-processing).

---

## Enabling / disabling steps

All 12 steps are individually toggleable from the Setup Wizard. Useful cases:

- **Diarization mode**: the pipeline is bypassed entirely (see below)
- **Debug a specific step**: disable everything else to isolate
- **Low-latency mode**: disable LLM correction (saves 2–3 s on every dictation)

Runtime state is stored in `~/.config/dictee/dictee.conf`. Each step has a corresponding `DICTEE_PP_*` env var you can override for testing:

```bash
DICTEE_PP_LLM=0 dictee   # one-off dictation without LLM
```

---

## Per-language rule sets

Rules and dictionary are split per language:

```
/usr/share/dictee/rules/
├── rules-en.conf
├── rules-fr.conf        # default install includes a curated set
├── rules-de.conf
├── rules-es.conf
├── rules-it.conf
├── rules-pt.conf
└── rules-uk.conf
```

User customizations live in:

```
~/.config/dictee/
├── rules.conf           # overrides (merged on top of system rules)
└── dictionary.conf
```

See [Rules-and-Dictionary](Rules-and-Dictionary).

---

## Diarization bypass

When [Diarization](Diarization) is enabled (Meeting mode), the **entire 12-step pipeline is bypassed by design**:

- Speaker labels (`Speaker 1:`, `Speaker 2:`) must be preserved verbatim
- Inter-speaker boundaries would be broken by regex rules or LLM reflow
- Translation of a multi-speaker transcript produces incoherent output

Only minimal formatting is applied (whitespace cleanup, speaker prefix). For a meeting transcript that needs corrections, run it through the test panel manually after the fact.

---

## Where post-processing runs

The pipeline is implemented in `pkg/dictee/usr/bin/dictee-postprocess` (Python, PyQt6-independent). It's invoked by:

- The main `dictee` shell script (step 3 of `main()`)
- The test panel in `dictee-setup`
- Direct CLI: `echo "raw text" | dictee-postprocess --lang fr --llm-position first`

Pipeline execution is sequential, not parallel. All 12 steps run in ~50–80 ms without LLM, 2–3 s with LLM.

---

## Performance budget

Typical latency breakdown for a 5-second French dictation with full post-processing + LLM + translation:

| Step | Time |
|------|------|
| 1–4. Variants + dict + numbers + continuation | ~15 ms |
| 5. Regex rules (pre-LLM) | ~5 ms |
| 6. LLM correction (Ollama Gemma 3 4B, GPU) | ~2.5 s |
| 7. Regex rules (post-LLM) | ~5 ms |
| 8. Short-text keepcaps | ~2 ms |
| 9. Extended match | ~5 ms |
| 10. Final capitalization | ~1 ms |
| 11. Translation (Google) | ~0.5 s |
| 12. Paste via dotool | ~50 ms |
| **Total post-processing** | **~3.1 s** |

Without LLM + translation: **~80 ms**. LLM is by far the most expensive step.

---

## Next steps

- [Rules-and-Dictionary](Rules-and-Dictionary) — regex syntax, dictionary, variants, 7 languages
- [LLM-Correction](LLM-Correction) — first/last/hybrid position tuning
- [Numbers-Dates-Continuation](Numbers-Dates-Continuation) — number conversion, continuation buffer, trigger words
- [Translation](Translation) — translation backends compared
- [Diarization](Diarization) — why post-processing is bypassed in meeting mode
