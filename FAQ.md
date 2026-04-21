# Frequently Asked Questions

Design decisions, scope, and comparisons. If you're looking for a step-by-step fix, see [Troubleshooting](Troubleshooting) instead.

This page answers the *why* questions — why dictee uses Rust, why it doesn't stream Whisper, whether it supports multiple users on the same machine, and how it compares to alternatives. For the *how* questions, see the [CLI-Reference](CLI-Reference) or the topical pages.

## Table of Contents

### Design
- [Why is the ASR engine in Rust?](#why-rust)
- [Why not use Whisper streaming?](#why-not-whisper-streaming)
- [Why not Vosk for streaming?](#why-not-vosk-streaming)
- [Why ONNX and not PyTorch?](#why-onnx)
- [Why NeMo Parakeet over other models?](#why-parakeet)

### Features
- [Does dictee run 100% offline?](#fully-offline)
- [Can I use multiple ASR backends at the same time?](#multiple-backends)
- [Does dictee work on Wayland?](#wayland)
- [Does dictee work in a Flatpak / Snap?](#flatpak-snap)

### Multi-user / security
- [Multi-user safe?](#multi-user)
- [Does LLM correction send my text to the cloud?](#llm-cloud)
- [Does the ASR model phone home?](#model-telemetry)

### Comparison
- [dictee vs nerd-dictation](#vs-nerd-dictation)
- [dictee vs talon](#vs-talon)
- [dictee vs Whisper.cpp](#vs-whispercpp)

### Hardware
- [Minimum hardware?](#minimum-hardware)
- [Does it work on AMD / Intel GPUs?](#amd-intel-gpus)
- [Does it work on Apple Silicon?](#apple-silicon)

> **Stub** — full content coming in wave V5.

For architecture details, see [Developer-Guide](Developer-Guide).
