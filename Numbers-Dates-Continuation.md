🌐 Language: **English** | [Français](fr-Numbers-Dates-Continuation)

# Numbers, Dates & Continuation

This page covers three post-processing features that share a common theme: **contextual interpretation** of ASR output that would otherwise produce spelled-out or awkward text.

- **Numbers**: spoken cardinals, ordinals, version strings, and decimal commas become proper digits (`"one point three"` → `"1.3"`, `"vingt-trois"` → `"23"`, `"un virgule cinq"` → `"1,5"`).
- **Dates & times**: spoken times in French get smart formatting (`"quatorze heures trente"` → `"14 h 30"`).
- **Continuation buffer**: the last word(s) of the previous dictation are remembered across sessions, so you can continue a sentence naturally after a pause.

## Table of Contents
- [Numbers conversion](#numbers-conversion)
  - [Cardinal numbers](#cardinal-numbers)
  - [Ordinal numbers](#ordinal-numbers)
  - [Version strings (`1.3.0`)](#version-strings)
  - [Decimal commas / points](#decimal-commas-points)
- [Dates & times](#dates--times)
  - [French hour formatting](#french-hour-formatting)
  - [Surrounded equal signs](#surrounded-equal-signs)
- [Continuation buffer](#continuation-buffer)
  - [Trigger word per language](#trigger-word-per-language)
  - [Last-word memory](#last-word-memory)
  - [Resetting the continuation context](#resetting-the-continuation-context)
  - [Audio context (timestamps)](#audio-context-timestamps)
  - [Continuation + translate](#continuation--translate)
- [Limitations](#limitations)

---

## Numbers conversion

Implemented in `dictee-postprocess` (Python) using the [`text2num`](https://pypi.org/project/text2num/) library. Language-aware: French uses decimal comma `,`, English uses decimal point `.`.

### Cardinal numbers

Simple integers, spoken as words, converted to digits:

Supported languages: **fr, en, de, es, it, pt** (via text_to_num). **uk is not supported** by text_to_num — number conversion is skipped for Ukrainian dictations.

| Spoken (input) | Converted (output) |
|----------------|---------------------|
| `"vingt-trois"` (fr) | `"23"` |
| `"cent quatre-vingt-douze"` (fr) | `"192"` |
| `"deux mille vingt-six"` (fr) | `"2026"` |
| `"twenty-three"` (en) | `"23"` |
| `"one hundred ninety-two"` (en) | `"192"` |
| `"two thousand twenty-six"` (en) | `"2026"` |
| `"dreiundzwanzig"` (de) | `"23"` |
| `"hundertzweiundneunzig"` (de) | `"192"` |
| `"veintitrés"` (es) | `"23"` |
| `"ciento noventa y dos"` (es) | `"192"` |
| `"ventitré"` (it) | `"23"` |
| `"centonovantadue"` (it) | `"192"` |
| `"vinte e três"` (pt) | `"23"` |
| `"cento e noventa e dois"` (pt) | `"192"` |

**Edge cases handled:**

- Isolated `"un"` / `"one"` / `"zéro"` / `"zero"` are **not** converted by default (text2num limitation) — preserved as words unless a rule forces conversion.
- Hyphenation: `"vingt trois"` (without hyphen) → normalized to `"vingt-trois"` → then converted to `"23"`.

### Ordinal numbers

Ordinals (first, second, third…) are converted when followed by a context marker:

| Spoken | Converted |
|--------|-----------|
| `"chapitre premier"` (fr) | `"chapitre 1er"` |
| `"troisième édition"` (fr) | `"3e édition"` |
| `"twenty-first century"` (en) | `"21st century"` |

Ordinal conversion is more conservative than cardinal — an isolated `"premier"` won't be converted (could be a name, Prime Minister, etc.).

### Version strings

A special case: `"version un point trois point zéro"` → `"version 1.3.0"`.

Detected pattern: `"N point N (point N)*"` where each N is a cardinal word. Triggered by the leading word `"version"` or by surrounding regex rules.

```
Spoken: "the update is version one point three point zero"
Output: "the update is version 1.3.0"
```

**Added in v1.3.** Previous versions required manual regex rules.

### Decimal commas / points

Language-specific. The decimal separator follows the locale convention: comma (`,`) for fr/de/es/it/pt, point (`.`) for en. **uk is not supported** (no text_to_num backend).

| Spoken (fr — `virgule`) | Output |
|-------------|-------------|
| `"un virgule cinq"` | `"1,5"` |
| `"zéro virgule sept"` | `"0,7"` |
| `"trois virgule quatorze"` | `"3,14"` |

| Spoken (en — `point`) | Output |
|-------------|-------------|
| `"one point five"` | `"1.5"` |
| `"zero point seven"` | `"0.7"` |
| `"three point one four"` | `"3.14"` |

| Spoken (de — `Komma`) | Output |
|-------------|-------------|
| `"eins komma fünf"` | `"1,5"` |
| `"null komma sieben"` | `"0,7"` |
| `"drei komma eins vier"` | `"3,14"` |

⚠ German caveat: composite words after `komma` (`"drei komma vierzehn"` for 3.14) are **not** converted — text_to_num leaves `"3 komma 14"`. Use digit-by-digit form (`"drei komma eins vier"`) for accurate decimals.

| Spoken (es — `coma`) | Output |
|-------------|-------------|
| `"uno coma cinco"` | `"1,5"` |
| `"cero coma siete"` | `"0,7"` |
| `"tres coma catorce"` | `"3,14"` |

| Spoken (it — `virgola`) | Output |
|-------------|-------------|
| `"uno virgola cinque"` | `"1,5"` |
| `"zero virgola sette"` | `"0,7"` |
| `"tre virgola quattordici"` | `"3,14"` |

| Spoken (pt — `vírgula`) | Output |
|-------------|-------------|
| `"um vírgula cinco"` | `"1,5"` |
| `"zero vírgula sete"` | `"0,7"` |
| `"três vírgula catorze"` | `"3,14"` |

**Added in v1.3** for French. The other languages reuse the same pipeline (text_to_num + the post-processing regex `_DECIMAL_COMMA_RE` that compacts `"1, 5"` → `"1,5"`).

---

## Dates & times

### French hour formatting

French time expressions are converted to the canonical `HH h MM` format:

| Spoken | Output |
|--------|--------|
| `"quatorze heures trente"` | `"14 h 30"` |
| `"huit heures quarante-cinq"` | `"8 h 45"` |
| `"midi et demi"` | `"12 h 30"` |
| `"minuit et quart"` | `"0 h 15"` |
| `"trois heures pile"` | `"3 h 00"` |

Edge cases:
- `"demi"` (half) → `30`
- `"quart"` (quarter) → `15`
- `"trois quarts"` (three quarters) → `45`
- `"pile"` / `"tapantes"` (on the dot) → `00`

**Added in v1.3.** English time formatting is planned but not yet implemented.

### Surrounded equal signs

A niche but requested feature: `"trois égale trois"` → `"3 = 3"` in French (and equivalents in other languages). The `=` sign is inserted only when surrounded by digits to avoid false positives in regular text.

```
Spoken: "deux égale deux"
Output: "2 = 2"

Spoken: "c'est égal à combien"
Output: "c'est égal à combien"  (not converted — "égal" alone, no surrounding digits)
```

**Added in v1.3.**

---

## Continuation buffer

The continuation feature lets you **pause mid-sentence and resume naturally**. When you speak the **continuation trigger word** at the **start** of a new dictation, dictee merges with the previous dictation's last word(s).

### Trigger word per language

| Language | Trigger word |
|----------|--------------|
| French | `minuscule` |
| English | `continue` |
| German | `klein` |
| Spanish | `minúscula` |
| Italian | `minuscola` |
| Portuguese | `minúscula` |
| Ukrainian | `рядкова` |

Configured in `/usr/share/dictee/continuation.conf.default` (can be customized via `~/.config/dictee/continuation.conf`).

**Important**: the trigger word appears at the **beginning** of the **new** dictation, **not** at the end of the previous one. This is a common source of confusion:

```
Dictation 1: "J'ai commencé le projet"
             (user stops, thinks, starts recording again)
Dictation 2: "minuscule hier après-midi"
             (dictee sees trigger word, continues)
             
Final output: "J'ai commencé le projet hier après-midi"
```

### Last-word memory

The pipeline saves the last 1–3 words + the lowercase state + the last whitespace to `/dev/shm/.dictee_continuation` (tmpfs, cleared on reboot). This allows:

- **Preserving case** at the continuation boundary (if previous ended with `"."`, next starts capitalized; otherwise lowercase)
- **Preserving whitespace** (space vs no-space, newline)
- **Detecting recent** vs stale continuation (cleared after 60 s of inactivity)

### Resetting the continuation context

The continuation buffer can be cleared to start a fresh sentence cleanly (no leading space, no `>>` indicator, first letter capitalized).

**Three mechanisms**:

| Mechanism | When | Action |
|---|---|---|
| **Auto-reset on startup** | 1st dictation after reboot | The stale buffer (`/dev/shm/.dictee_last_word-UID`) is wiped silently via a session marker (also in `/dev/shm`, so cleared on reboot) |
| **`new line` voice command** | You want to type a line break AND reset the context | Types `\n` + wipes |
| **`new sentence` voice command** | The cursor has already moved (keyboard Enter, click in the doc) AND you want to avoid a leading space | Wipes only, **nothing typed** |

> **See also:** [Voice-Commands](Voice-Commands) — full reference of all voice commands across 7 languages.

#### Voice command per language (`new sentence`)

| Language | Command |
|---|---|
| French | `nouvelle phrase` / `nouvelles phrases` |
| English | `new sentence` / `new sentences` |
| German | `neuer Satz` / `neue Sätze` |
| Spanish | `nueva frase` / `nuevas frases` |
| Italian | `nuova frase` / `nuove frasi` |
| Portuguese | `nova frase` / `novas frases` |
| Ukrainian | `нове речення` / `нові речення` |

Configured in `rules.conf.default` (section « 3a-bis »). The command is **anchored at the start of the dictation** — saying "A new sentence appears in this text" does not trigger it (the keyword is mid-sentence, not at the start).

#### Example

```
Dictation 1: "Hello."
(you press Enter on the physical keyboard)
Dictation 2: "new sentence, how are you"

→ Typed: "How are you" (capitalized, no leading space)
```

#### Standalone vs inline form

- **Standalone**: saying just "new sentence" → wipe only, nothing typed. Useful before relaunching a clean dictation.
- **Inline**: saying "new sentence, the rest of my sentence" → wipe + typing the rest with automatic first-letter capitalization.

#### Difference vs `new line`

| | `new line` | `new sentence` |
|---|---|---|
| Types a newline (`\n`) | ✓ | ✗ |
| Wipes continuation context | ✓ | ✓ |
| Use case | You want to break to a new line by voice | Cursor is already on a new line (keyboard Enter or click) |

### Audio context (timestamps)

For even smoother continuation, dictee can pass **audio-level context** to Parakeet-TDT: the last 1–2 seconds of the previous recording are concatenated to the start of the new one, and timestamp-based trimming removes the overlap after transcription.

This eliminates ASR boundary artifacts (lost syllables, phantom pauses). Implemented via:

1. **Pre-concatenation**: `sox` joins last 2 s of prev + full new recording
2. **Dual transcription**: Canary transcribes both the standalone new + the combined → extracts only the new content via token timestamps
3. **Fallback**: if either transcription fails, fall back to pure text-based continuation

Audio context is **enabled by default** for Parakeet and Canary, **disabled** for Whisper large-v3/turbo/distil (degraded DTW timestamps).

### Continuation + translate

Continuation works with translation, with one caveat: the **translated** output of the previous dictation is what gets continued, not the raw source.

```
Dictation 1 (FR → EN translate):
  Spoken:         "La réunion commence à deux heures"
  Translated:     "The meeting starts at two"

Dictation 2 (FR → EN translate, with continuation):
  Spoken:         "minuscule p.m."
  Translated:     "p.m."
  Continuation:   merges with "The meeting starts at two" (EN)
  Final paste:    "The meeting starts at two p.m."
```

**Whitespace preservation** at the boundary is guaranteed (fixed in v1.3-beta5 — was buggy in beta1–4).

---

## Limitations

### Number conversion

- Isolated `"un"` / `"one"` / `"zéro"` / `"zero"` are not converted (would break normal prose)
- Very large numbers (billions) are converted but can be slow on CPU
- Scientific notation (`"trois virgule quatorze fois dix puissance deux"`) is **not** handled — use regex rules

### French hours

- `"quatorze heures"` (no minutes) → `"14 h 00"` or `"14 h"`? The latter is chosen (no trailing `00`).
- 24h vs 12h: `"huit heures"` defaults to `"8 h"` (ambiguous). For 20h use `"vingt heures"` explicitly.

### Continuation

- Maximum gap: 60 s between dictations (after that, buffer is cleared)
- Only the last **word** is memorized reliably — multi-word continuation exists but has edge cases with punctuation
- No continuation across different users (UID suffix isolates buffers)

---

## Next steps

- [Post-Processing-Overview](Post-Processing-Overview) — where these steps fit in the pipeline
- [Rules-and-Dictionary](Rules-and-Dictionary) — regex rules for cases text2num doesn't handle
- [LLM-Correction](LLM-Correction) — LLM can fix subtleties text2num misses
- [Troubleshooting](Troubleshooting) — continuation buffer not triggering, wrong number conversion
