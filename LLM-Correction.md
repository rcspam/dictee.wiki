# LLM Correction

**LLM correction** uses a local [Ollama](Ollama-Setup) instance to polish the ASR output for fluency, punctuation, and coherence — corrections that pattern-based [Rules-and-Dictionary](Rules-and-Dictionary) cannot easily express. It is optional and **off by default**.

dictee lets you choose **where the LLM runs** in the 12-step pipeline: **first** (before regex rules, raw ASR as input), **last** (after everything, final polish), or **hybrid** (both positions). Each position has different trade-offs on quality, latency, and hallucination risk.

## Table of Contents
- [When to enable LLM correction](#when-to-enable)
- [Position: first / last / hybrid](#position)
  - [First — LLM before regex rules](#first-position)
  - [Last — LLM after everything](#last-position)
  - [Hybrid — LLM at both positions](#hybrid-position)
- [Structured prompts](#structured-prompts)
- [Recommended models](#recommended-models)
  - [Gemma 3 4B (default)](#gemma-3-4b)
- [Latency budget](#latency-budget)
- [Hallucination mitigation](#hallucination-mitigation)
- [Multi-language behavior](#multi-language-behavior)
- [Disabling for sensitive dictations](#disabling)

> **Stub** — full content coming in wave V3.

## Quick enable

1. Install and start [Ollama](Ollama-Setup) with the Gemma 3 4B model.
2. Open **Setup Wizard → Post-processing → LLM correction**.
3. Toggle **Enable LLM correction**.
4. Choose position: **First** (recommended for raw ASR noise), **Last** (fluency polish), or **Hybrid**.

For post-processing pipeline context, see [Post-Processing-Overview](Post-Processing-Overview).
