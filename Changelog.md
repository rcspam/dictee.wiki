# Changelog

This page mirrors the [GitHub release notes](https://github.com/rcspam/dictee/releases) with additional context and cross-links into the wiki for features introduced in each version.

For the raw release artifacts (`.deb`, `.rpm`, `.plasmoid`, tarballs), always use the [Releases page](https://github.com/rcspam/dictee/releases). For upcoming versions, see the `## Roadmap` section at the bottom.

## Table of Contents
- [v1.3.0 (current)](#v130)
  - [v1.3.0-rc1](#v130-rc1)
  - [v1.3.0-beta1 → beta5](#v130-betas)
- [v1.2.x](#v12x)
- [v1.1.x](#v11x)
- [v1.0.0](#v100)
- [Roadmap (v1.4+)](#roadmap)

> **Stub** — full content coming in wave V5.

## v1.3.0 highlights (so far)

- **Short-text keepcaps** exceptions dialog (7 languages)
- **Extended match mode** toggle (beyond short_text)
- **LibreTranslate** purge models + async volume size
- **Continuation + translate** space preservation fix
- **Version number dictation** (`"1.3.0"` from `"un point trois point zéro"`)
- **Decimal commas** (`"un virgule cinq"` → `"1,5"`)
- **Multi-user safe** (UID suffix on `/dev/shm` files)
- **Plasmoid** LLM / Short / Meeting toggles with cross-process sync
- **Theme-aware** banner on fresh KDE Fedora session
- **Wizard** full 130 target languages + backend sync

## Roadmap (v1.4+)

- **Whisper translate** multi-target mode (EN-only via `task="translate"`)
- **Diarization** batch chunked pipeline (long files — prototype 54 min in 122 s)
- **Hotwords** (shallow fusion on TDT logits for Parakeet)
- **Moonshine** CPU backend
- See the [memory file](https://github.com/rcspam/dictee/blob/master/docs/) for the full v1.4+ backlog.
