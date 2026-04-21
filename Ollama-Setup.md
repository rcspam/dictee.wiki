# Ollama Setup

[Ollama](https://ollama.com) is a local LLM runtime that dictee uses for two features: **translation** (see [Translation](Translation)) and **post-processing correction** (see [LLM-Correction](LLM-Correction)). Running LLMs locally gives you privacy, no rate limits, and predictable latency at the cost of GPU memory.

This page covers Ollama install, recommended models for dictee's use cases, the structured prompts dictee sends, and performance tuning. Both translation and LLM correction share the same Ollama daemon — you only install once.

## Table of Contents
- [Install Ollama](#install-ollama)
- [Recommended models](#recommended-models)
  - [Gemma 3 4B (default)](#gemma-3-4b)
  - [Qwen 2.5 / Llama 3.x alternatives](#alternatives)
- [First-run model pull](#first-run-model-pull)
- [VRAM budget](#vram-budget)
- [Structured prompts](#structured-prompts)
- [Ollama server configuration](#ollama-server-configuration)
- [Performance tuning](#performance-tuning)
- [Updating models](#updating-models)

> **Stub** — full content coming in wave V2.

## Quick install

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull gemma3:4b
```

Once Ollama is running on `localhost:11434`, dictee auto-detects it. Enable LLM correction in **Setup Wizard → Post-processing → LLM correction**.

For prompt structure and position (first/last/hybrid), see [LLM-Correction](LLM-Correction).
