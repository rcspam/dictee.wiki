# Developer Guide

Everything you need to build, test, and contribute to dictee. The project combines **Rust** (ASR engine via ONNX Runtime), **Python/PyQt6** (setup wizard + tray), **QML** (KDE plasmoid), and **Bash** (main orchestration script). Build artifacts are packaged as `.deb`, `.rpm`, Arch PKGBUILD, and a portable tarball.

This guide covers repo layout, Cargo features, build scripts, testing harnesses, i18n (gettext for setup/tray, Plasma translations for plasmoid), and the contribution workflow. For architecture-only context (without build), see the [architecture docs in the repo](https://github.com/rcspam/dictee/tree/master/docs).

## Table of Contents
- [Repo layout](#repo-layout)
- [Source of truth vs packaged files](#source-of-truth)
- [Building from source](#building-from-source)
  - [Rust ASR engine](#rust-asr-engine)
  - [Cargo features (CPU / CUDA / diarization)](#cargo-features)
  - [Python UI (setup + tray)](#python-ui)
  - [Plasma plasmoid](#plasma-plasmoid)
- [Build packages](#build-packages)
  - [`build-deb.sh`](#build-deb)
  - [`build-rpm.sh`](#build-rpm)
  - [Arch PKGBUILD](#arch-pkgbuild)
- [Audio pipeline internals](#audio-pipeline-internals)
- [Runtime state & IPC](#runtime-state--ipc)
  - [State file (`/dev/shm/.dictee_state`)](#state-file)
  - [Socket protocol (daemon)](#socket-protocol)
- [Testing](#testing)
  - [682 postprocess tests](#postprocess-tests)
  - [148 pipeline tests](#pipeline-tests)
  - [UI checklist (manual)](#ui-checklist)
  - [Vocal protocol (manual)](#vocal-protocol)
- [Internationalization](#internationalization)
  - [gettext (setup + tray)](#gettext)
  - [Plasma translations](#plasma-translations)
- [Contributing](#contributing)
  - [Git workflow](#git-workflow)
  - [Issue templates](#issue-templates)
  - [Adding a new ASR backend](#adding-a-new-asr-backend)
  - [Adding a new language](#adding-a-new-language)

> **Stub** — full content coming in wave V5.

## Quick build

```bash
git clone https://github.com/rcspam/dictee.git
cd dictee

# CPU only
cargo build --release

# CUDA + diarization
cargo build --release --features "cuda,sortformer"

# Full package build (all artifacts)
./build-deb.sh
```

For the release process, see [Changelog](Changelog) and the repo's `build-deb.sh` / `build-rpm.sh`.
