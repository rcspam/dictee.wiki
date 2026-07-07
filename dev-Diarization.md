🌐 Language: **English** | [Français](fr-dev-Diarization)

# Diarization — developer reference

User-facing intro: [Diarization](Diarization).

## Sortformer model

NVIDIA's **Sortformer** (ONNX), single-transformer end-to-end diarization. Streams natively in 10-second chunks with overlap. Hard-capped at 4 speakers (model property, not a config). Language-agnostic. Rust impl in `src/sortformer.rs` via ONNX Runtime; CUDA backend with silent CPU fallback (`diarize_only.rs:122-128`) — 5–10× slower on CPU.

## Multi-speaker engine (v1.4, `src/diar/`)

In-house pipeline with **no speaker-count cap**, inspired by [speakrs](https://github.com/avencera/speakrs) (Apache-2.0, credited in `NOTICE`): pyannote *segmentation-3.0* (ONNX) → powerset decoding → WeSpeaker ResNet34 embeddings (ONNX) → AHC + PLDA + VBx clustering → speaker turns. Pure-Rust linear algebra (`src/diar/linalg.rs`, nalgebra) — deliberately **no BLAS/LAPACK** in the dependency tree. Benchmarked at exact DER parity with the pyannote *community-1* Python pipeline (7.9 / 13.2 DIHARD on the AISHELL-4 / VoxConverse subsets vs 27.4 / 26.5 for Sortformer).

- **Binary**: `diarize-multi [--num-speakers N] [--threshold 0.0-2.0] [--models-dir DIR] [--rttm ID] <audio>` — same stdout contract as `diarize-only` (`start end speaker_id` per line), so it is a drop-in replacement in the two-phase pipelines. Requires the `diar` cargo feature.
- **Models**: ~57 MB, downloaded from `dictee-setup` ("Multi-speaker diarization"), installed into `~/.local/share/dictee/diar` or `/usr/share/dictee/diar` (sentinel: `segmentation-3.0.onnx`).
- **Routing**: when binary + models are present, `dictee-transcribe` prefers `diarize-multi` over `diarize-only` for file diarization (chunked phase 2 and two-phase). Live Meeting mode keeps Sortformer (streaming; this engine is offline by nature). The UI threshold slider maps to the AHC distance threshold (`slider/100 × 1.2`, 50 % → 0.6).
- **Performance**: GPU RTF ~0.075 (262 s diarized in ~20 s on an RTX 4070 laptop); CPU RTF ~0.9. On long files the CPU-side clustering dominates.
- `--num-speakers` forces the exact speaker count (AHC dendrogram count cut). Auto mode is the default and usually beats a forced count.

## VRAM & duration limits

### Streaming mode (`transcribe-stream-diarize`, EN-only via Nemotron)

| Audio duration | VRAM peak |
|----------------|-----------|
| 1 min … 10 hours | ~1.2 GB (constant) |

No effective duration limit; memory is bounded by the chunk size.

### Batch chunked mode (`transcribe-diarize-batch`, default for the UI)

The single-shot `transcribe-diarize` runs Parakeet against the full mel in one pass → Parakeet alone hits a **~5:20 min hard cap on every GPU** due to a fixed-shape attention mask in the Parakeet-TDT v3 ONNX export (independent of VRAM — see [project-parakeet-tdt-attention-mask-bug](https://github.com/rcspam/dictee/issues) tracking). The chunked pipeline `transcribe-diarize-batch` keeps each chunk under 320 s and lifts the ceiling. Since v1.3.4, the `dictee-transcribe` UI auto-routes any file longer than one chunk through it, regardless of GPU build or diarize toggle.

Pipeline:
1. Run Sortformer **once** on full audio (streaming, no cap)
2. Chunk audio into overlapping 10-min segments via `ffmpeg`
3. Transcribe each chunk with Parakeet-TDT (`transcribe-diarize-batch --no-diarize`)
4. Merge speaker labels across chunks via the global Sortformer timestamps (argmax overlap)

Field validation:
- 29-min keynote, 8 GB CUDA → 04:56
- 54-min keynote, 3 speakers, RTX 4070 (8 GB) → 122 s, 94 % speaker accuracy vs ground truth

Edge cases:
- 4 GB VRAM, or 8 GB with Ollama already loaded → Parakeet OOM (no minimum-VRAM guard yet)
- Token landing in a silence gap between two global Sortformer segments → tagged `UNKNOWN: <text>` (predictable, non-critical)

## CLI binaries

| Binary | Purpose | ASR backend | Streaming | Max duration |
|---|---|---|---|---|
| `transcribe-diarize` | File mode, single-shot | Parakeet-TDT | ❌ | ~5:20 min (ONNX attention-mask bug, any GPU) |
| `transcribe-stream-diarize` | File mode, streaming | Nemotron (EN) | ✅ | unlimited |
| `transcribe-diarize-batch` | File mode, chunked | Parakeet-TDT | ⚠ chunked | unlimited |

```bash
transcribe-diarize meeting.wav \
  --sortformer-model /usr/share/dictee/sortformer/ \
  --parakeet-model   /usr/share/dictee/tdt/ \
  --lang en
```

Output goes to stdout.

## Output formats

Default text format with speaker prefix lines:

```
Speaker 1: Welcome to the second quarter review.
Speaker 2: Thanks. Should we dive into the numbers?
Speaker 3: Quick question — is the call being recorded?
```

CLI flags:
- `--format=rttm` — frame-level speaker IDs (standard diarization format)
- `--format=json` — timestamps + speaker IDs + confidence
- `--format=srt` — subtitle format with timestamps

## Speaker merging across chunks

Used by `transcribe-diarize-batch`:
1. Sortformer once on full audio → global speaker timestamps
2. Chunk audio (10 min, 10 s overlap)
3. Parakeet-TDT per chunk → token-level timestamps
4. For each transcribed word, look up its global speaker via Sortformer output (argmax overlap)
5. Emit with consistent `Speaker N` labels

Source: `src/bin/transcribe_diarize_batch.rs`.

## Why post-processing is bypassed

Meeting mode skips the [12-step pipeline](Post-Processing-Overview) entirely:

| Step | Why it would break diarization |
|---|---|
| 5/7. Regex rules | Voice commands inserted in wrong speaker's turn |
| 6. LLM correction | Reflows text, merges speaker turns into a monologue |
| 8/9. Keepcaps | Acronym handling is per-phrase, not per-speaker |
| 10. Capitalization | Sentence-start vs speaker-start conflict |
| 11. Translation | Multi-speaker translation is rarely coherent |

Only formatting kept on diarize output: whitespace cleanup, speaker prefix insertion, trailing `\n`.

For polished output, use [LLM Diarization analysis](LLM-Diarization) — built specifically for diarized input.

## Mermaid pipeline

```mermaid
flowchart TB
    A["🎙 Audio (N speakers)"] --> B["Sortformer<br/>(streaming, 10s chunks)"]
    B --> C1["Speaker 1 timestamps"]
    B --> C2["Speaker 2 timestamps"]
    B --> C3["Speaker 3 timestamps"]
    B --> C4["Speaker 4 timestamps"]
    C1 --> D["Parakeet-TDT<br/>(transcription)"]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E["Merge by timestamps<br/>(argmax overlap)"]
    E --> F["Speaker 1: text<br/>Speaker 2: text<br/>Speaker 3: text"]
```

## See also

- [Parakeet-TDT-Deep-Dive#vram-usage--duration-limits](Parakeet-TDT-Deep-Dive#vram-usage--duration-limits) — VRAM context
- [Post-Processing-Overview#diarization-bypass](Post-Processing-Overview#diarization-bypass) — full bypass rationale
- [CLI-Reference#transcribe-diarize](CLI-Reference) — exhaustive flag list
- [Troubleshooting](Troubleshooting) — diarize-specific issues
