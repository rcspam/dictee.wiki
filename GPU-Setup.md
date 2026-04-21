# GPU Setup

dictee can run speech recognition and diarization on NVIDIA GPUs via ONNX Runtime + CUDA. GPU inference is **5–20× faster** than CPU depending on the model and audio length, and is required in practice for [Canary](ASR-Backends) built-in translation and real-time [Diarization](Diarization).

This page covers CUDA prerequisites per Linux distribution, driver/toolkit/cuDNN version matrix, GPU detection tooling, and CPU fallback behavior.

## Table of Contents
- [Requirements overview](#requirements-overview)
- [NVIDIA driver check](#nvidia-driver-check)
- [Distribution-specific setup](#distribution-specific-setup)
  - [Ubuntu 24.04 LTS](#ubuntu-2404)
  - [Ubuntu 22.04 LTS](#ubuntu-2204)
  - [Debian 12+](#debian-12)
  - [Fedora 40+](#fedora-40)
  - [Arch Linux](#arch-linux)
- [cuBLAS & cuDNN runtime](#cublas--cudnn-runtime)
- [Detection logic](#detection-logic)
- [CPU fallback](#cpu-fallback)
- [AMD ROCm / Intel oneAPI](#amd-rocm--intel-oneapi)
- [Troubleshooting](#troubleshooting)

> **Stub** — full content coming in wave V1. For known issues see [Troubleshooting](Troubleshooting).

**Supported GPUs**: NVIDIA with compute capability ≥ 6.0 (Pascal or newer). CUDA 12.x.

**AMD / Intel GPUs**: not currently supported — dictee falls back to CPU.
