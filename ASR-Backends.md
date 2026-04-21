# ASR Backends

dictee supports **4 speech recognition backends**, each with different trade-offs on accuracy, language coverage, hardware requirements, and streaming capabilities. The default and recommended backend is [Parakeet-TDT](Parakeet-TDT-Deep-Dive).

Switching between backends is instant at runtime via `dictee-switch-backend` or the [Setup Wizard](Installation). All backends read the same audio pipeline and feed the same [Post-Processing-Overview](Post-Processing-Overview).

## Table of Contents
- [Comparison table](#comparison-table)
- [When to choose which](#when-to-choose-which)
- [Parakeet-TDT (default)](#parakeet-tdt)
- [Canary-1B](#canary-1b)
- [faster-whisper](#faster-whisper)
- [Vosk](#vosk)
- [Benchmarks](#benchmarks)
- [Switching at runtime](#switching-at-runtime)

> **Stub** — full content coming in wave V1.

## Quick reference

| Backend | Languages | GPU required | Best for |
|---------|-----------|--------------|----------|
| **Parakeet-TDT 0.6B v3** | 25 | Optional | Default, best accuracy multilingual |
| **Canary-1B v2** | EN / DE / ES / FR | Yes | Built-in translation |
| **faster-whisper** | 99 | Optional | Wide language coverage |
| **Vosk** | 20+ | No | Minimal resources, strict offline |

For the main Parakeet-TDT model, see the [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive).
