🌐 Language: **English** | [Français](fr-Diarization)

# Diarization

**Diarization** is the task of answering *"who spoke when?"* in a multi-speaker recording. dictee uses NVIDIA's **Sortformer** model (ONNX) to segment audio into up to **4 speakers** and attach speaker labels (`Speaker 1`, `Speaker 2`, …) to the transcription output.

Diarization is ideal for **meeting notes**, **interviews**, and **podcasts**. It is enabled via the **Meeting mode** toggle in the plasmoid/tray, or with `dictee --meeting`. Unlike real-time dictation, diarization output **bypasses the entire [post-processing pipeline](Post-Processing-Overview)** by design — speaker boundaries are preserved verbatim.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-1_1.3.png" alt="Diarization output with speaker labels" width="960">
</p>

## Table of Contents
- [How Sortformer works](#how-sortformer-works)
- [Up to 4 speakers](#up-to-4-speakers)
- [VRAM & duration limits](#vram--duration-limits)
  - [Streaming mode (native)](#streaming-mode)
  - [Combined transcription mode](#combined-transcription-mode)
  - [Batch chunked mode (auto for long audio)](#batch-chunked-mode)
- [Meeting mode (UI)](#meeting-mode-ui)
- [CLI binaries](#cli-binaries)
- [Output format](#output-format)
- [Speaker merging across chunks](#speaker-merging-across-chunks)
- [Why post-processing is bypassed](#why-post-processing-is-bypassed)
- [Limitations](#limitations)

---

## How Sortformer works

**Sortformer** is NVIDIA's end-to-end neural diarization model. Unlike traditional diarization pipelines (VAD + x-vector embedding + clustering), Sortformer is a single transformer that takes raw audio and emits per-speaker attention weights frame-by-frame.

**Key properties:**

- **Streaming-native**: processes 10-second chunks internally with overlap
- **Fixed speaker count**: trained for **up to 4 speakers** (extensions to more exist but aren't packaged here)
- **No speaker enrollment**: speaker labels are anonymous (`Speaker 1`, not "Alice")
- **Language-agnostic**: diarization quality depends on speech presence, not content

dictee's Rust implementation (in `src/sortformer.rs`) runs the model via ONNX Runtime with optional CUDA backend. CPU fallback works but is slower than GPU by a factor of 5–10.

---

## Up to 4 speakers

Sortformer hard-caps at 4 speakers. In practice:

| Speakers actually present | Quality |
|----------------------------|---------|
| 1 | Trivial — always `Speaker 1` |
| 2 | Excellent — best use case |
| 3 | Very good — minor confusion on short interjections |
| 4 | Good — occasional mislabeling |
| 5+ | Some speakers merged together — model forced to fit 4 labels |

For > 4 speakers (large panels, conferences), split the recording by time segments or use a dedicated diarization tool like `pyannote.audio` externally.

---

## VRAM & duration limits

The VRAM situation depends on which pipeline you use:

### Streaming mode

**Sortformer alone** (`transcribe-stream-diarize`, EN only via Nemotron) streams natively in 10-second chunks:

| Audio duration | VRAM peak |
|----------------|-----------|
| 1 min | ~1.2 GB |
| 10 min | ~1.2 GB |
| 1 hour | ~1.2 GB |
| 10 hours | ~1.2 GB |

**No effective duration limit.** Memory is bounded by the chunk size.

### Combined transcription mode

**Sortformer + Parakeet** (`transcribe-diarize`) is bound by **Parakeet's full-mel loading**:

| Audio duration | Parakeet VRAM | Combined VRAM |
|----------------|---------------|---------------|
| 5 min | ~2.2 GB | ~3.4 GB |
| 10 min | ~3.1 GB | ~4.3 GB |
| **15 min** | **~4.0 GB** | **~5.2 GB** (near 8 GB cap) |
| 20 min | ~5.0 GB | ~6.2 GB |
| 30 min | ~6.8 GB | ~8.0 GB ❌ OOM on 8 GB GPU |

**Practical cap on 8 GB GPU: ~10–15 minutes.** Past this, you get an ONNX OOM on `/pre_encode/conv/conv.0/Conv`.

See [Parakeet-TDT-Deep-Dive#vram-usage--duration-limits](Parakeet-TDT-Deep-Dive#vram-usage--duration-limits) for the raw Parakeet numbers.

### Batch chunked mode

Shipped in v1.3 as `transcribe-diarize-batch` — and **the Transcribe UI now switches to it automatically** when audio > 10 min + diarization is checked + the CUDA build is detected. The diarize tooltip reads "Works on any duration thanks to the auto-chunking pipeline." The pipeline:

1. Runs Sortformer **once** on the full audio (streaming, no duration cap)
2. Chunks the audio into overlapping 10-min segments via `ffmpeg`
3. Transcribes each chunk with Parakeet-TDT in sequence (`transcribe-diarize-batch --no-diarize`)
4. Merges speaker labels across chunks using the global Sortformer timestamps (argmax overlap)

**Field validation:**
- 29-min keynote on 8 GB CUDA → **04:56** (RC3 production run, real user audio)
- 54-min keynote, 3 speakers → **122 s** on RTX 4070 (8 GB) — 94% speaker-labeling accuracy vs ground truth
- No OOM, no information loss for ≥ 1-hour recordings

**Edge cases (not blocking, listed for awareness):**
- 4 GB VRAM, or 8 GB with Ollama already loaded → Parakeet OOMs. There is no minimum-VRAM guard yet.
- A token landing in a silence gap between two global Sortformer segments may be tagged `UNKNOWN: <text>`. Predictable, non-critical fallback.

---

## Meeting mode (UI)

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
    D --> E["Merge by timestamps"]
    E --> F["Speaker 1: text<br/>Speaker 2: text<br/>Speaker 3: text"]
```

The easiest way to trigger diarization is the **Meeting toggle** in the plasmoid or tray:

1. Open the plasmoid popup or tray right-click menu
2. Toggle **"Meeting mode"** ON
3. Start dictation normally — audio is diarized automatically
4. Output is pasted with speaker labels:

   ```
   Speaker 1: Welcome everyone to today's meeting.
   Speaker 2: Thanks. Should we start with the roadmap?
   Speaker 1: Yes, let's. I'll share my screen.
   ```

Meeting mode is **mutually exclusive** with regular dictation: while on, standard post-processing and translation are bypassed.

### CLI equivalent

```bash
dictee --meeting
```

---

## CLI binaries

Three diarization binaries are shipped (from the Rust workspace):

| Binary | Purpose | ASR backend | Streaming | Max duration |
|--------|---------|-------------|-----------|--------------|
| `transcribe-diarize` | File mode, Sortformer + Parakeet | Parakeet-TDT | ❌ | ~15 min (8 GB) — UI auto-promotes to `-batch` past this |
| `transcribe-stream-diarize` | File mode, Sortformer + Nemotron | Nemotron (EN only) | ✅ | No limit |
| `transcribe-diarize-batch` | File mode, chunked pipeline | Parakeet-TDT | ⚠ Chunked | No limit |

**Example:**

```bash
# Quick diarization of a meeting recording
transcribe-diarize meeting.wav --sortformer-model /usr/share/dictee/sortformer/ \
  --parakeet-model /usr/share/dictee/tdt/ --lang en
```

Output is written to stdout with speaker labels.

---

## Output format

dictee's diarization output is **plain text with speaker prefix lines**:

```
Speaker 1: Welcome to the second quarter review.
Speaker 2: Thanks. Should we dive into the numbers?
Speaker 1: Yes, I've got the deck ready.
Speaker 3: Quick question before we start — is the call being recorded?
Speaker 1: Yes, for internal minutes only.
```

Each speaker change gets a new line with the `SpeakerN:` prefix. The `Speaker N` label is arbitrary — Sortformer can't infer names.

**Optional output formats** (via CLI flags):

- `--format=rttm` — standard diarization format (frame-level speaker IDs)
- `--format=json` — JSON with timestamps, speaker IDs, confidence scores
- `--format=srt` — subtitle format with timestamps

The plain-text default is what gets pasted by `dictee --meeting`.

---

## Speaker merging across chunks

When using `transcribe-diarize-batch` (chunked), the speaker labels from separate chunks need to be **merged into a consistent global labeling**.

**Algorithm:**

1. Run Sortformer once on the **full audio** to get global speaker timestamps
2. Chunk the audio into 10-min segments with 10-s overlap
3. Transcribe each chunk with Parakeet-TDT (produces token-level timestamps)
4. For each transcribed word, look up its global speaker via the Sortformer output
5. Emit the result with consistent `Speaker N` labels

Overlap windows are used to verify that the merge is seamless: words near the boundary from both sides must agree on the speaker.

Merge details are in `src/bin/transcribe_diarize_batch.rs`.

---

## Why post-processing is bypassed

When Meeting mode is ON, the [12-step post-processing pipeline](Post-Processing-Overview) is **completely skipped**. This is a deliberate design choice:

| Step | Why it would break diarization |
|------|-------------------------------|
| 5/7. Regex rules | Voice commands (`point`, `virgule`) could be inserted in the wrong speaker's turn |
| 6. LLM correction | LLMs don't preserve speaker boundaries — they reflow text freely |
| 8/9. Keepcaps | Acronym handling is per-phrase, not per-speaker |
| 10. Capitalization | Sentence-start capitalization conflicts with speaker-start capitalization |
| 11. Translation | Translation of multi-speaker transcripts is rarely coherent |

The only formatting applied to diarization output is:
- Whitespace cleanup (collapse multi-spaces)
- Speaker prefix insertion
- Final `\n` after each turn

If you want LLM-polished meeting minutes, run the raw diarization output through `dictee-postprocess` manually after the fact.

---

## Limitations

### Speaker count hard-capped at 4

No runtime configuration exists to use 5+ speakers. Would require retraining / different model weights.

### Speaker naming is anonymous

Labels are `Speaker 1`, `Speaker 2`, etc. If you want "Alice said…" / "Bob said…", run a separate naming pass by matching voice embeddings against known-voice samples (not provided by dictee).

### Quality depends on audio quality

Sortformer struggles with:
- Heavy background noise
- Speakers with similar voices (same gender + age + accent)
- Very short turns (< 2 s)
- Overlapping speech (cross-talk)

### CUDA fallback to CPU is silent

If CUDA initialization fails, `transcribe-diarize-batch` silently falls back to CPU (code at `diarize_only.rs:122-128`). Inference still works but is 5–10× slower.

---

## Next steps

- [Parakeet-TDT-Deep-Dive#vram-usage--duration-limits](Parakeet-TDT-Deep-Dive#vram-usage--duration-limits) — VRAM context
- [Post-Processing-Overview#diarization-bypass](Post-Processing-Overview#diarization-bypass) — why PP is skipped
- [CLI-Reference#transcribe-diarize](CLI-Reference) — command-line flags
- [Troubleshooting](Troubleshooting) — diarization-specific issues
