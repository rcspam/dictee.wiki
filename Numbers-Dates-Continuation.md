# Numbers, Dates & Continuation

This page covers three post-processing features that share a common theme: **contextual interpretation** of ASR output that would otherwise produce spelled-out or awkward text.

- **Numbers**: spoken cardinals, ordinals, version strings, and decimal commas become proper digits (`"one point three"` → `"1.3"`, `"vingt-trois"` → `"23"`, `"un virgule cinq"` → `"1,5"`).
- **Dates & times**: spoken times in French get smart formatting (`"quatorze heures trente"` → `"14 h 30"`).
- **Continuation buffer**: the last word(s) of a previous dictation are remembered across sessions, so you can continue a sentence naturally after a pause.

## Table of Contents
- [Numbers conversion](#numbers-conversion)
  - [Cardinal numbers](#cardinal)
  - [Ordinal numbers](#ordinal)
  - [Version strings (`1.3.0`)](#version-strings)
  - [Decimal commas (fr)](#decimal-commas)
- [Dates & times (FR)](#dates--times)
  - [Hour + minute conversion](#hour-minute)
- [Continuation buffer](#continuation-buffer)
  - [Trigger word per language](#trigger-word)
  - [Last-word memory](#last-word-memory)
  - [Audio context (timestamps)](#audio-context)
- [Limitations](#limitations)

> **Stub** — full content coming in wave V3.

## Trigger words per language

| Language | Continuation trigger |
|----------|---------------------|
| French | `minuscule` |
| English | `continue` |
| German | `klein` |
| Spanish | `minúscula` |
| Italian | `minuscola` |
| Portuguese | `minúscula` |
| Ukrainian | `рядкова` |

The trigger word appears at the **start** of the new dictation, not at the end of the previous one. See [Post-Processing-Overview](Post-Processing-Overview) for pipeline context.
