# Troubleshooting

Common issues, their symptoms, and fixes. Organized by category: install, GPU, audio, daemon, post-processing, and UI. If your problem isn't listed here, check [FAQ](FAQ) or open an issue at https://github.com/rcspam/dictee/issues.

For each issue, this page gives: **symptom** (what you see), **cause** (why it happens), **fix** (how to resolve). Log locations are listed at the bottom for collecting diagnostics to attach to bug reports.

## Table of Contents
- [Installation issues](#installation-issues)
  - [Package conflicts between CPU and CUDA variants](#pkg-conflicts)
  - [Missing dependencies on older distros](#missing-deps)
- [GPU issues](#gpu-issues)
  - [GPU not detected — silent CPU fallback](#gpu-not-detected)
  - [CUDA OOM on long audio](#cuda-oom)
  - [cuBLAS / cuDNN version mismatch](#cublas-mismatch)
- [Audio issues](#audio-issues)
  - [No sound captured (PipeWire)](#no-sound-pipewire)
  - [Microphone stays muted after dictation](#mic-stays-muted)
- [Daemon issues](#daemon-issues)
  - [`transcribe_daemon` socket permission denied](#daemon-socket)
  - [Daemon unresponsive after suspend/resume](#daemon-stuck)
- [Post-processing issues](#pp-issues)
  - [LLM correction returns empty text](#llm-empty)
  - [Rules not applied after edit](#rules-not-applied)
- [UI issues](#ui-issues)
  - [Plasmoid icon not visible](#plasmoid-hidden)
  - [Tray icon missing on GNOME](#tray-missing-gnome)
- [Collecting logs](#collecting-logs)

> **Stub** — full content coming in wave V5.

## Log locations

| Component | Path |
|-----------|------|
| Main dictation | `journalctl --user -t dictee` |
| Daemon | `journalctl --user -t transcribe_daemon` |
| Tray | `~/.cache/dictee/tray.log` |
| State | `/dev/shm/.dictee_state` |
| Socket | `$XDG_RUNTIME_DIR/transcribe.sock` |

For GPU-specific issues, see also [GPU-Setup](GPU-Setup).
