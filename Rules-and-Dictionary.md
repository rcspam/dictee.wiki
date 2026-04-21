# Rules and Dictionary

The **rules** and **dictionary** are user-editable data files that power four of the 12 post-processing steps. Rules use Python regex for pattern-based transformations (word boundaries, suffixes, ASR variants). The dictionary handles literal substitutions (misrecognized words, proper nouns, technical vocabulary).

Both are shipped with sensible defaults for 7 languages (English, French, German, Spanish, Italian, Portuguese, Ukrainian) and can be customized via the [Setup Wizard](Installation) **Rules** tab. Changes persist in `~/.config/dictee/rules.conf` and `~/.config/dictee/dictionary.conf`.

## Table of Contents
- [File locations](#file-locations)
- [Rules syntax](#rules-syntax)
  - [Pattern + replacement](#pattern--replacement)
  - [Flags (case, word boundary)](#flags)
  - [Suffix anchors](#suffix-anchors)
  - [ASR variants](#asr-variants)
- [Dictionary syntax](#dictionary-syntax)
  - [Simple substitution](#simple-substitution)
  - [Proper nouns & technical terms](#proper-nouns)
- [Per-language rule sets (7 langs)](#per-language-rule-sets)
- [Testing rules live](#testing-rules-live)
- [ReDoS protection](#redos-protection)
- [Import / export](#import--export)

> **Stub** — full content coming in wave V3.

## Rule example

```
# English — normalize ASR variants of "can't"
(?i)\b(cant|can not|can't)\b	can't

# French — suffixes
(?i)\bfinal(es?)?\b	final\1
```

For the broader post-processing context, see [Post-Processing-Overview](Post-Processing-Overview). For LLM-based correction (fluency), see [LLM-Correction](LLM-Correction).
