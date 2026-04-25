🌐 Language: **English** | [Français](fr-Rules-and-Dictionary)

# Rules and Dictionary

The **rules** and **dictionary** are user-editable data files that power four of the 12 post-processing steps. Rules use Python regex for pattern-based transformations (word boundaries, suffixes, ASR variants, voice commands). The dictionary handles literal substitutions (misrecognized words, proper nouns, technical vocabulary).

Both ship with curated defaults for **7 languages** (English, French, German, Spanish, Italian, Portuguese, Ukrainian) and can be customized via the [Setup Wizard](Installation) **Rules** tab. User edits persist in `~/.config/dictee/rules.conf` and `~/.config/dictee/dictionary.conf`.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-regex.png" alt="Rules editor — pipeline visualization + rules + live test panel" width="960">
</p>

## Table of Contents
- [File locations](#file-locations)
- [Rules syntax](#rules-syntax)
- [Rule categories](#rule-categories)
- [Dictionary syntax](#dictionary-syntax)
- [Per-language rule sets (7 langs)](#per-language-rule-sets)
- [Voice commands (punctuation + newlines)](#voice-commands)
- [Testing rules live](#testing-rules-live)
- [ReDoS protection](#redos-protection)
- [Import / export](#import--export)
- [ASR variants](#asr-variants)

---

## File locations

```
/usr/share/dictee/                        # system defaults
├── rules.conf.default                    # ~500 lines of pre-built rules
├── dictionary.conf.default               # common ASR corrections
├── continuation.conf.default             # per-language trigger words
└── short_text_keepcaps.conf.default      # acronym exceptions

~/.config/dictee/                         # user overrides (merged on top)
├── rules.conf
├── dictionary.conf
└── short_text_keepcaps.conf
```

The **system defaults** are patched on every dictee upgrade. **User files** are never touched — your customizations are always preserved.

---

## Rules syntax

Format: `[lang] /PATTERN/REPLACEMENT/FLAGS`

Where:

| Field | Type | Values |
|-------|------|--------|
| `lang` | ISO 639-1 | `fr`, `en`, `de`, `es`, `it`, `pt`, `uk`, or `*` (all languages) |
| `PATTERN` | Python regex | Full regex syntax (lookaheads, groups, backrefs) |
| `REPLACEMENT` | String | Supports backrefs `\1`, `\2`, `\n`, `\t`, Unicode |
| `FLAGS` | String | `i` (case insensitive), `g` (global — all occurrences), `m` (multiline), or empty |

**Comments** start with `#` and go to end of line. **Blank lines** are ignored.

### Example rules

```
# French filler words (case-insensitive, global)
[fr] /[,.\s]*\b(euh|euhm?|hum|ben|hein)\b[,.\s]*/ /ig

# English voice command "new line"
[en] /[,.\s]*new line[,.\s]*/\n/ig

# Any language: strip leading punctuation
[*] /^[.,;:!?\s]+//

# French elisions: "le arbre" → "l'arbre"
[fr] /\b(le|la|de|que|ne|se|ce|je|me|te)\s+([aàâeéèêiîoôuû])/\1'\2/ig

# Capitalize after sentence-ending punctuation
[*] /([.!?])\s+([a-zà-ÿ])/\1 \U\2/g
```

### Ordering matters

Rules are applied **top-to-bottom** in the config file. If two rules compete, the first match wins. Put **broad** rules later (after specific ones) to avoid over-matching.

---

## Rule categories

The default `rules.conf.default` is organized into **12 sections** (not to be confused with the 12-step pipeline):

| Section | Purpose | Example |
|---------|---------|---------|
| 1. Non-speech annotations | Strip Whisper/Parakeet markers | `(inaudible)`, `[music]`, `<unk>` |
| 2. Filler words | Remove hesitations | `euh`, `hmm`, `um`, `mmm` |
| 3. Voice commands | Inject punctuation/newlines | `point`, `virgule`, `à la ligne` |
| 4. Acronym protection | Preserve `SDK`, `API`, `GPT-4` | Case sensitive passthrough |
| 5. ASR variants | Canonical form normalization | `can not` → `can't` |
| 6. Elisions (FR/IT) | Apostrophe injection | `le arbre` → `l'arbre` |
| 7. Spacing | Normalize whitespace | Collapse multi-spaces |
| 8. Punctuation | Smart quotes, ellipsis, dashes | `...` → `…`, `--` → `—` |
| 9. Numbers hints | Pre-text2num adjustments | `vingt trois` → `vingt-trois` |
| 10. Capitalization | First letter + sentence start | |
| 11. Cyrillic fallback (FR) | Fix Parakeet FR→RU misdetection | |
| 12. Final polish | Cleanup trailing whitespace, stray symbols | |

Count: ~500 rules shipped in the default config.

---

## Dictionary syntax

Format: one `word=replacement` pair per line, optionally prefixed with `[lang]`.

```
# All-language proper nouns
[*] Raphaël=Raphaël
[*] dictee=dictée

# Technical terms (English)
[en] gpt=GPT
[en] api=API
[en] sdk=SDK

# Misrecognized words (French)
[fr] disette=dictée
[fr] ssh=SSH
[fr] api=API
```

The dictionary is **case-sensitive** by default. Use `[fr-i]` (with `-i` suffix) for case-insensitive per-language entries:

```
[fr-i] bonjour=Bonjour     # matches "bonjour", "Bonjour", "BONJOUR"
```

### Order of operations

1. Rules "variants" section runs first → normalizes ASR output
2. Dictionary substitution runs second → fixes what's left
3. Remaining rules (pre-LLM) process the cleaned text

This order is important: if the dictionary ran before variants, you'd need N dictionary entries per word variant.

---

## Per-language rule sets

dictee ships **curated defaults** for 7 languages:

| Language | Rules count | Coverage |
|----------|-------------|----------|
| `en` | ~60 | Voice commands, contractions, common misrecognitions |
| `fr` | ~120 | Most extensive — elisions, continuation, Cyrillic fallback, numbers |
| `de` | ~45 | Fillers, voice commands, compound words |
| `es` | ~35 | Fillers, inverted punctuation `¿`, `¡` |
| `it` | ~35 | Elisions, fillers |
| `pt` | ~30 | Fillers, PT-PT + PT-BR variants |
| `uk` | ~25 | Cyrillic punctuation normalization |

**Not shipped** (but supported by Parakeet): Dutch, Russian, Polish, Czech, Slovak, Slovenian, Croatian, Bulgarian, Romanian, Hungarian, Greek, Baltic, Nordic, Finnish. Users can add their own `[xx]` rules — contributions welcome via PR.

---

## Voice commands

> **Reference:** see [Voice-Commands](Voice-Commands) for the complete user-facing list of voice commands per language.

```mermaid
flowchart LR
    A["🎙 Spoken"] --> B{"Regex match?"}
    B -- "virgule" --> C1[","]
    B -- "à la ligne" --> C2["\\n"]
    B -- "point d'interrogation" --> C3["?"]
    B -- "new line" --> C4["\\n"]
    B -- "no match" --> D["Keep word"]
    C1 --> E["📝 Output"]
    C2 --> E
    C3 --> E
    C4 --> E
    D --> E
```

Voice commands are a major use-case for rules. Examples from the default FR set:

```
# Combined punctuation + newline
[fr] /[,.\s]*point d'interrogation (?:[à|a] )?la ligne[,.\s]*/?\n/ig
[fr] /[,.\s]*virgule (?:[à|a] )?la ligne[,.\s]*/,\n/ig

# Simple punctuation
[fr] /[,.\s]*point d'interrogation[,.\s]*/?/ig
[fr] /[,.\s]*virgule[,.\s]*/,/ig
[fr] /[,.\s]*deux points[,.\s]*/:/ig

# Newline alone
[fr] /^[,.\s]*(?:[àÀaA] )?la ligne[,.\s]*/\n/igm
```

The tricky part: Parakeet-TDT produces **native punctuation** for most phrases, so you see `. la ligne` rather than `point la ligne`. Both forms need to match — hence the "text form" + "symbol form" duplicate rules.

See the full commented set in `rules.conf.default` at `/usr/share/dictee/`.

---

## Testing rules live

The **Rules tab** of the Setup Wizard includes a live test panel:

1. Type raw ASR text in the top box
2. Post-processed output appears in the bottom box
3. Click any matched rule in the right sidebar to see the before/after
4. Edit rules on the left, output updates instantly

You can also test from the command line:

```bash
# One-shot test
echo "hello comma how are you" | dictee-postprocess --lang en
# → "hello, how are you"

# Full pipeline + LLM
echo "rough asr output" | dictee-postprocess --lang en --llm-position last

# Test a specific rule file
dictee-test-rules --rules ~/my-custom-rules.conf
```

---

## ReDoS protection

Regex patterns are compiled with a **timeout wrapper** to prevent catastrophic backtracking:

```python
# Internal to dictee-postprocess
compiled = re.compile(pattern, flags)
result = timeout_regex_sub(compiled, replacement, text, timeout_ms=100)
```

If a pattern takes > 100 ms on typical input, the rule is skipped with a warning. This prevents a malicious (or just poorly-written) rule from freezing the pipeline.

There's a 25-test suite specifically for ReDoS protection in `tests/test-postprocess.py` — any new rule in `rules.conf.default` must pass it.

---

## Import / export

**Export your rules for sharing:**

```bash
# Export user rules + dictionary
tar czf my-dictee-rules.tar.gz \
  ~/.config/dictee/rules.conf \
  ~/.config/dictee/dictionary.conf \
  ~/.config/dictee/short_text_keepcaps.conf
```

**Import someone else's rules:**

```bash
tar xzf their-rules.tar.gz -C ~/
# No restart needed — next dictation picks up the new rules
```

No rule format versioning yet — the `[lang] /pat/repl/flags` format has been stable since v1.0.

---

## ASR variants

The "variants" section normalizes output differences between ASR backends:

```
# Whisper sometimes outputs "can not", Parakeet outputs "can't"
[en] /\b(cant|can not|can't)\b/can't/ig

# Vosk outputs lowercase proper nouns that others capitalize
[en] /\b(united states|u\.?s\.?a\.?)\b/United States/i

# Whisper adds stray "uhh" in short audio
[en] /^\s*uhh?\s+//i
```

This is why rules run **before** the dictionary — you want a canonical form first, then one dictionary entry per word (not N).

---

## Next steps

- [Post-Processing-Overview](Post-Processing-Overview) — where rules fit in the 12-step pipeline
- [LLM-Correction](LLM-Correction) — when rules aren't enough, LLM polishes the rest
- [Numbers-Dates-Continuation](Numbers-Dates-Continuation) — numeric rules are separate from regex
- [CLI-Reference](CLI-Reference#dictee-test-rules) — testing rules from the terminal
