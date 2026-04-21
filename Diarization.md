# Diarization

**Diarization** is the task of answering *"who spoke when?"* in a multi-speaker recording. dictee uses NVIDIA's **Sortformer** model (ONNX) to segment audio into up to **4 speakers** and attach speaker labels (`Speaker 1`, `Speaker 2`, …) to the transcription output.

Diarization is ideal for meeting notes, interviews, and podcasts. It is enabled via **Meeting mode** in the plasmoid/tray toggles or with `dictee --meeting`. Unlike real-time dictation, diarization output **bypasses all post-processing** (rules, dictionary, LLM, translation) by design — speaker boundaries are preserved verbatim.

## Table of Contents
- [How Sortformer works](#how-sortformer-works)
- [Up to 4 speakers](#up-to-4-speakers)
- [VRAM & duration limits](#vram--duration-limits)
  - [Streaming mode (native)](#streaming-mode)
  - [File mode (Parakeet-bound)](#file-mode)
- [Meeting mode (UI)](#meeting-mode)
- [CLI: `transcribe-diarize`](#cli)
- [Batch chunked pipeline (v1.4)](#batch-chunked-v14)
- [Speaker merging across chunks](#speaker-merging)
- [Output format](#output-format)
- [Why PP is bypassed](#why-pp-bypassed)

> **Stub** — full content coming in wave V4.

## Duration caps

| Mode | Duration cap | Why |
|------|--------------|-----|
| **Sortformer alone** (diarize-only) | No hard cap | Native streaming, 10s chunks |
| **Sortformer + Parakeet** (diarize + transcribe) | ~10–15 min on 8 GB VRAM | Bound by Parakeet full-mel loading |
| **Batch chunked** (v1.4 planned) | Hours | Chunked transcription with speaker merge |

For the main ASR model's VRAM characteristics, see [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive#vram-usage--duration-limits).
