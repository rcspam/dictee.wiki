# CLI Reference

Complete reference for every command shipped by the dictee packages. Each command is listed with its purpose, synopsis, options, environment variables, and exit codes. All commands are installed in `/usr/bin/` (system) or `~/.local/bin/` (user install).

Three categories: **shell entrypoints** (`dictee`, `dictee-setup`, `dictee-switch-backend`), **Python helpers** (`dictee-tray`, `dictee-postprocess`, `dictee-test-rules`), and **Rust binaries** (`transcribe`, `transcribe_daemon`, `transcribe_client`, `transcribe-diarize`, `transcribe-stream-diarize`, `transcribe-diarize-batch`).

## Table of Contents
- [Shell entrypoints](#shell-entrypoints)
  - [`dictee`](#dictee)
  - [`dictee-setup`](#dictee-setup)
  - [`dictee-switch-backend`](#dictee-switch-backend)
  - [`dictee-transcribe`](#dictee-transcribe)
- [Python helpers](#python-helpers)
  - [`dictee-tray`](#dictee-tray)
  - [`dictee-postprocess`](#dictee-postprocess)
  - [`dictee-test-rules`](#dictee-test-rules)
- [Rust binaries](#rust-binaries)
  - [`transcribe`](#transcribe)
  - [`transcribe_daemon` / `transcribe_client`](#daemon-client)
  - [`transcribe-diarize`](#transcribe-diarize)
  - [`transcribe-stream-diarize`](#transcribe-stream-diarize)
  - [`transcribe-diarize-batch` (v1.4)](#transcribe-diarize-batch)
- [Environment variables](#environment-variables)
  - [`DICTEE_*` vars](#dictee-vars)
- [Exit codes](#exit-codes)
- [State files](#state-files)

> **Stub** — full content coming in wave V5.

## Most used commands

```bash
dictee                      # toggle dictation (or bound to shortcut)
dictee --translate          # dictate + translate
dictee --cancel             # cancel current dictation
dictee-setup                # open setup wizard (PyQt6)
dictee-switch-backend list  # show available ASR backends
dictee-test-rules           # test regex rules live
```

For binary-level internals, see [Developer-Guide](Developer-Guide).
