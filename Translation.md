# Translation

dictee supports **5 translation backends**, from fully offline (Canary, LibreTranslate, Ollama) to cloud-based (Google, Bing). Translation is optional — dictee first transcribes with your chosen [ASR backend](ASR-Backends), then optionally translates to a target language before pasting.

Choosing a translation backend is a trade-off between **privacy** (offline vs cloud), **language coverage** (4 to 130+), **quality** (LLM vs statistical MT), and **hardware cost** (CPU vs GPU vs external API). This page compares the five options and helps you pick the right one.

## Table of Contents
- [Backend comparison](#backend-comparison)
- [Privacy matrix](#privacy-matrix)
- [Canary-1B built-in](#canary-1b-built-in)
- [LibreTranslate (self-hosted)](#libretranslate)
- [Ollama (local LLM)](#ollama)
- [Google Translate (free API)](#google-translate)
- [Bing Translator (free API)](#bing-translator)
- [Switching backends](#switching-backends)
- [Continuation + translate edge case](#continuation--translate-edge-case)

> **Stub** — full content coming in wave V2.

## Quick comparison

| Backend | Offline | Languages | Quality | Hardware |
|---------|---------|-----------|---------|----------|
| **Canary-1B** | ✅ | 4 (EN/DE/ES/FR) | Excellent | GPU |
| **LibreTranslate** | ✅ | 30+ | Good | CPU |
| **Ollama** | ✅ | Any (LLM) | Excellent | GPU recommended |
| **Google** | ❌ | 130+ | Excellent | None |
| **Bing** | ❌ | 100+ | Very good | None |

For Ollama-specific setup (models, prompts, performance), see [Ollama-Setup](Ollama-Setup).
