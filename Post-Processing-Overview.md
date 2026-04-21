# Post-Processing Overview

Raw ASR output is rarely perfect. dictee runs a **12-step post-processing pipeline** to fix common recognition errors, apply user-defined rules, correct numbers and dates, optionally invoke an LLM for fluency correction, and finally paste the result into the active application.

Every step is configurable via the [Setup Wizard](Installation) **Post-processing** tab, and can be tested live via the integrated **Test panel** without running real dictation. This page gives a bird's-eye view of the pipeline; detailed pages cover each major subsystem.

## Table of Contents
- [Pipeline diagram](#pipeline-diagram)
- [Step order & rationale](#step-order--rationale)
- [12 steps in detail](#12-steps-in-detail)
  1. ASR variants normalization
  2. Dictionary substitution
  3. Numbers & dates conversion
  4. Continuation buffer merge
  5. Regex rules (pre-LLM)
  6. LLM correction (optional, first position)
  7. Regex rules (post-LLM)
  8. Short-text exceptions (keepcaps)
  9. Extended match mode
  10. Final capitalization
  11. Translation (optional)
  12. Paste / inject
- [Live test panel](#live-test-panel)
- [Enabling / disabling steps](#enabling--disabling-steps)
- [Per-language rule sets](#per-language-rule-sets)
- [Diarization bypass](#diarization-bypass)

> **Stub** — full content coming in wave V2.

## Detailed pages

- [Rules-and-Dictionary](Rules-and-Dictionary) — steps 1, 2, 5, 7
- [LLM-Correction](LLM-Correction) — step 6
- [Numbers-Dates-Continuation](Numbers-Dates-Continuation) — steps 3, 4

Diarization output bypasses all post-processing steps by design (see [Diarization](Diarization)).
