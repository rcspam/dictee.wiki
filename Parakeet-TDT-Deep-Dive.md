# Parakeet-TDT Deep Dive

**Parakeet-TDT 0.6B v3** is dictee's default and recommended ASR backend. It is a NVIDIA NeMo model based on a FastConformer encoder with a **Token-and-Duration Transducer (TDT)** decoder, exported to ONNX and shipped via the [istupakov/parakeet-tdt-0.6b-v3-onnx](https://huggingface.co/istupakov/parakeet-tdt-0.6b-v3-onnx) Hugging Face repo.

It handles 25 European languages, produces native punctuation and capitalization, and runs on both CPU and GPU — though CPU is significantly slower. This page covers the architecture, supported languages, VRAM characteristics, practical duration limits, and known model quirks.

## Table of Contents
- [Architecture](#architecture)
- [Supported languages (25)](#supported-languages)
- [Audio pipeline](#audio-pipeline)
- [VRAM usage & duration limits](#vram-usage--duration-limits)
- [Native punctuation & capitalization](#native-punctuation--capitalization)
- [First-word drop quirk](#first-word-drop-quirk)
- [Cyrillic misdetection on short FR](#cyrillic-misdetection)
- [Hotwords (planned v1.4)](#hotwords-planned-v14)
- [Benchmarks](#benchmarks)

> **Stub** — full content coming in wave V1.

## Key specs

- **Model**: FastConformer encoder + TDT decoder
- **Parameters**: 0.6B
- **Files**: `encoder-model.onnx`, `decoder_joint-model.onnx`, `vocab.txt`
- **Sample rate**: 16 kHz mono
- **Mel spectrogram**: 128 bins, Slaney normalization
- **VRAM**: ~185 MB per minute of audio (full-mel loading, no streaming)
- **Practical cap**: ~10–15 min on 8 GB VRAM, ~20–25 min on 12 GB, ~50 min on 24 GB

For general backend comparison see [ASR-Backends](ASR-Backends).
