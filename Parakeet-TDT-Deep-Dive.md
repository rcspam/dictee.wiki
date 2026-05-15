🌐 Language: **English** | [Français](fr-Parakeet-TDT-Deep-Dive)

# Parakeet-TDT Deep Dive

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/logos/parakeet.svg" alt="Parakeet logo" width="120">
</p>

**Parakeet-TDT 0.6B v3** is dictee's default and recommended ASR backend. It is an NVIDIA NeMo model with a **FastConformer encoder** and a **Token-and-Duration Transducer (TDT) decoder**, exported to ONNX and shipped via the [istupakov/parakeet-tdt-0.6b-v3-onnx](https://huggingface.co/istupakov/parakeet-tdt-0.6b-v3-onnx) Hugging Face repository.

It handles **25 European languages** with native punctuation and capitalization, runs on both CPU and GPU, and is what `dictee` triggers when you press your shortcut after a clean install. This page covers the architecture, supported languages, VRAM characteristics, practical duration limits, and known model quirks.

## Table of Contents
- [Architecture](#architecture)
- [Supported languages (25)](#supported-languages)
- [Audio pipeline](#audio-pipeline)
- [VRAM usage & duration limits](#vram-usage--duration-limits)
- [Native punctuation & capitalization](#native-punctuation--capitalization)
- [Known quirks](#known-quirks)
  - [First-word drop](#first-word-drop)
  - [Cyrillic misdetection on short FR audio](#cyrillic-misdetection)
- [Hotwords (planned v1.4)](#hotwords-planned-v14)
- [File layout](#file-layout)
- [Benchmarks](#benchmarks)

---

## Architecture

Parakeet-TDT uses a two-stage architecture:

```
Audio (16 kHz mono)
   ↓
Mel-spectrogram (128 bins, 25 ms window, 10 ms hop)
   ↓
┌──────────────────────────────────┐
│ FastConformer encoder (~400M)    │
│  - Convolutional subsampling     │
│  - Conformer blocks × 17         │
│  - Output: acoustic embeddings   │
└──────────────────────────────────┘
   ↓
┌──────────────────────────────────┐
│ TDT decoder (~200M)              │
│  - Prediction network (LSTM)     │
│  - Joint network                 │
│  - Outputs: token + duration     │
└──────────────────────────────────┘
   ↓
SentencePiece vocabulary (1024 tokens)
   ↓
Text with native punctuation
```

The **TDT decoder** is the key innovation: at each step it emits a **(token, duration)** pair, allowing the decoder to skip frames that contain only silence/noise. This makes inference faster than a classical RNN-T transducer.

Two ONNX graphs are loaded at runtime:

- `encoder-model.onnx` — FastConformer encoder (~500 MB)
- `decoder_joint-model.onnx` — prediction + joint networks (~150 MB)

Plus `vocab.txt` (1 K tokens, SentencePiece-BPE).

---

## Supported languages

25 European languages, tested in production:

| ISO | Language | Notes |
|-----|----------|-------|
| `en` | English | All variants (US, UK, AU) |
| `fr` | French | Best accuracy on metropolitan FR |
| `de` | German | |
| `es` | Spanish | Castilian + Latin American |
| `it` | Italian | |
| `pt` | Portuguese | PT-PT + PT-BR |
| `nl` | Dutch | |
| `uk` | Ukrainian | |
| `ru` | Russian | See [Cyrillic misdetection](#cyrillic-misdetection) for FR→RU false positive |
| `pl` | Polish | |
| `cs` | Czech | |
| `sk` | Slovak | |
| `sl` | Slovenian | |
| `hr` | Croatian | |
| `bg` | Bulgarian | |
| `ro` | Romanian | |
| `hu` | Hungarian | |
| `el` | Greek | |
| `et` | Estonian | |
| `lv` | Latvian | |
| `lt` | Lithuanian | |
| `fi` | Finnish | |
| `sv` | Swedish | |
| `da` | Danish | |
| `mt` | Maltese | |

Language is auto-detected from the audio — no manual selection needed unless you want to constrain detection via `DICTEE_LANG_SOURCE=fr`.

Non-European languages (Japanese, Chinese, Arabic, Hindi…) are **not supported** — use [faster-whisper](ASR-Backends#faster-whisper) for those.

---

## Audio pipeline

Parakeet expects **16 kHz mono** input. dictee handles resampling automatically:

```
Microphone (PipeWire / PulseAudio / ALSA)
   ↓ captured via parecord at native rate (usually 48 kHz)
   ↓
sox resampling to 16 kHz mono WAV
   ↓
Pre-emphasis filter (α=0.97)
   ↓
STFT (n_fft=512, hop=160, win=400, Hann window)
   ↓
Mel filterbank (128 bins, Slaney normalization, log guard 5.96e-8)
   ↓
ONNX tensor (1 × 128 × T frames)
   ↓
Encoder + Decoder
   ↓
Detokenized text
```

Pre-processing is implemented in `src/audio.rs` and matches the reference NeMo recipe bit-for-bit.

---

## VRAM usage & duration limits

Parakeet-TDT loads the **entire mel-spectrogram at once** (no chunking). The theoretical VRAM consumption grows linearly with audio duration:

| Audio duration | Mel tensor size | VRAM during encoder | Total VRAM (model + mel + activations) |
|----------------|-----------------|---------------------|-----------------------------------------|
| 10 s | 128 × 1000 | ~15 MB | ~1.2 GB |
| 1 min | 128 × 6000 | ~185 MB | ~1.4 GB |
| 5 min | 128 × 30 000 | ~925 MB | ~2.2 GB |
| 10 min | 128 × 60 000 | ~1.85 GB | ~3.1 GB |
| 15 min | 128 × 90 000 | ~2.7 GB | ~4.0 GB |
| 30 min | 128 × 180 000 | ~5.5 GB | ~6.8 GB |

### The real cap: ~5:20 min ONNX attention-mask bug (every GPU)

In practice, **the raw `transcribe` CLI never reaches the VRAM limit** — it hits an upstream bug first: the Parakeet-TDT v3 ONNX export has a **fixed-shape attention mask** that crashes at **~320 s (5:20 min)** with:

```
right operand cannot broadcast on dim 3
```

**This is independent of VRAM** — 8 GB or 24 GB, the error is the same at the same duration. It's a model-export bug, not a memory pressure issue. CPU is affected too (model-level, not runtime-level).

Since v1.3.4, `dictee-transcribe` routes any file longer than the chunk size (180 s) through the chunked pipeline, regardless of build flavor. Each chunk stays well under the 320 s bug. The `dictee` PTT script also enforces a `4:30` cap on live recording duration so the simple `transcribe` binary it invokes for short utterances never hits the bug — see the [Changelog](Changelog#v134-stable) for details.

### Theoretical VRAM caps (only relevant on ≤ 4 GB GPUs)

These caps would apply *if* the ONNX bug were fixed upstream. Today they only matter for low-VRAM GPUs that may OOM on `/pre_encode/conv/conv.0/Conv` before reaching the 320 s bug:

| VRAM available | Max practical audio duration (theoretical) |
|----------------|--------------------------------------------|
| 4 GB | ~5 min (close to the ONNX bug anyway) |
| 6 GB | ~8 min |
| 8 GB | ~10–15 min |
| 12 GB | ~20–25 min |
| 16 GB | ~35 min |
| 24 GB | ~50 min |

### Workarounds

1. **`dictee-transcribe` (GUI) — recommended since v1.3.4.** Auto-routes any file longer than 180 s through `transcribe-diarize-batch` (chunked pipeline, each chunk stays under the 320 s bug). No manual split, works on every GPU + CPU.
2. **`transcribe-diarize-batch` directly** — same pipeline, callable from CLI with `--chunk-sec=180`.
3. **Split the file** into ≤ 5-min chunks (`sox` / `ffmpeg`) and feed them one by one to the raw `transcribe` CLI.
4. **Switch to Whisper** for long audio (Whisper is chunked natively and unaffected by the Parakeet bug).
4. **Wait for v1.3 final** — automatic chunking with overlap merging is in the roadmap (prototype validated: 54-min keynote transcribed in 122 s with diarization)

See [Diarization](Diarization#vram-duration-limits) for the specific diarization + Parakeet case.

---

## Native punctuation & capitalization

Unlike Vosk or older Whisper models, Parakeet-TDT v3 produces punctuation and capitalization directly from the vocabulary — no post-processing needed:

```
Raw audio: "hello how are you today"
Parakeet output: "Hello, how are you today?"
```

This includes:

- Sentence-ending `.`, `?`, `!`
- Commas `,`
- Apostrophes `'` (for contractions: English `"it's"`, French `"aujourd'hui"`)
- Hyphens `-` (compound words: English `"mother-in-law"`, French `"allez-vous"`)
- Quotation marks `"` `"` (plus French guillemets for FR locale)

The [Post-Processing-Overview](Post-Processing-Overview) 12-step pipeline still runs on top to apply user-defined rules, dictionary substitutions, numbers conversion, and optional LLM correction — but the baseline from Parakeet is already usable without any of that.

---

## Known quirks

### First-word drop

Parakeet-TDT sometimes drops a **short initial word** (a single-syllable verb, preposition, or punctuation mark) when followed by a longer utterance. Example:

```
Spoken: "Yes, everything is fine"
Raw output: ", everything is fine"
```

This is a limitation of the model itself, not dictee. Audio padding at the start helps slightly but doesn't eliminate the issue.

**Mitigation in dictee:**
- The [Continuation buffer](Numbers-Dates-Continuation#continuation-buffer) compensates for this when the continuation trigger word is used.
- For voice commands, the [Rules](Rules-and-Dictionary) step can re-inject the missing word via pattern match.

### Cyrillic misdetection

Short French utterances (< 2 seconds) sometimes get **misdetected as Russian**, producing Cyrillic output:

```
Spoken: "bonjour" (FR, meaning "hello")
Raw output: "бонжур" (RU transliteration)
```

This happens because Parakeet's auto-detection layer has insufficient acoustic evidence on very short audio. The model then falls back to its most confident *language prior*, which for unclear short audio happens to be Russian.

**Mitigation in dictee:**
- Set `DICTEE_LANG_SOURCE=fr` in `dictee.conf` to constrain the language.
- Regex rules with wide Cyrillic patterns catch common FR→RU confusions and re-transliterate them (see `rules.conf.default`).

---

## Hotwords (planned v1.4)

A **hotword boosting** feature is planned for v1.4: the ability to bias the decoder toward custom names, technical terms, or acronyms without retraining the model.

**Approach**: shallow fusion on the TDT logits at decode time. A prefix trie built from user-provided hotwords adds a configurable logit bonus when the decoder is about to emit a matching token sequence.

**How it works in plain words**: during decoding, the ASR produces a score (logit) for every vocabulary token at each step — the top-scoring token wins. With hotwords, we add a **bonus** to specific tokens (e.g. `Raphaël`, `SDK`, `RTX 4070`) so the model picks them even when the natural score was slightly lower than a phonetic lookalike.

**Feasibility per backend**:

| Backend | Implementation | Hotwords feasible? |
|---------|----------------|--------------------|
| **Parakeet-TDT** | Rust transducer decoder in dictee | ✅ Simple — intercept logits inside the joint-network loop |
| **Canary** | Rust AED decoder in dictee | ⚠ Technically possible but 1.5–2× the effort (AED uses attention + prompt context with lang/task special tokens — the hook is more complex) |
| **Whisper** (faster-whisper) | CTranslate2 C++ runtime | ❌ High-level API only, no public hook for logit boosting |
| **Vosk** | Kaldi C++ runtime | ❌ No public API for logit-level hotwords |
| **Nemotron** | Rust transducer decoder in dictee | ✅ Same pattern as Parakeet (planned for later if needed) |

**Why v1.4 targets Parakeet only**: best effort/value ratio (~4-5 days of Rust dev for 25 languages, vs. +50% effort for Canary's 4 languages, vs. architecture-blocked for Whisper/Vosk).

**WER guardrails**: the feature will include a "cold" evaluation mode (no bias) vs "hot" mode, with WER regression tests to prevent over-biasing. Estimated impact: +5–10% accuracy on custom vocabulary, no regression on general speech.

Track progress in [Changelog](Changelog#roadmap-v14).

---

## File layout

After the first-run setup wizard, models are stored at:

```
/usr/share/dictee/tdt/              # System-wide install (default)
├── encoder-model.onnx              # ~500 MB
├── decoder_joint-model.onnx        # ~150 MB
├── vocab.txt                       # 1024 SentencePiece tokens
└── nemo_spm.model                  # SentencePiece tokenizer binary

~/.cache/dictee/tdt/                # User-local alternative (if system dir not writable)
```

Symlinks to these paths can also live at `~/.config/dictee/models/tdt/` for debugging alternative model versions.

---

## Quantization choice — FP32 vs int8

dictee supports two variants of Parakeet-TDT 0.6B v3, downloaded independently. Both can coexist on disk; select the active one via the `DICTEE_PARAKEET_QUANT` env var (or the "Active Parakeet variant" combobox in `dictee-setup`).

### Comparison (measured on i7-13700H + RTX 4070 Laptop, audio 16 s, daemon preloaded, 7 runs median)

| Aspect | FP32 (default GPU) | int8 (recommended CPU / low-VRAM) |
|---|---|---|
| Disk footprint | 2.4 GB (`encoder-model.onnx` + `.data` + `decoder_joint-model.onnx`) | **670 MB** (`encoder-model.int8.onnx` + `decoder_joint-model.int8.onnx`) |
| GPU latency (RTX 4070) | **0.18 s** ⚡ | 1.12 s (CUDA EP doesn't optimize int8 ops well) |
| GPU VRAM peak | 3.5 GB | **442 MB** (–87 %) |
| CPU latency (8 threads, AVX-VNNI) | 1.17 s | **0.77 s** (–34 %) |
| WER loss vs FP32 | reference | **~0–1 %** (typically identical or single accord-pluriel difference) |

### Which one to install

| Your hardware | Recommendation |
|---|---|
| CPU-only system | **int8** — faster (~34 %) thanks to AVX-VNNI; FP32 has no CUDA acceleration to fall back on |
| GPU with < 4 GB VRAM | **int8** — FP32 risks OOM at load time |
| GPU with ≥ 4 GB VRAM | **FP32** — fastest on CUDA; int8 is 6× slower on GPU (current ONNX Runtime limitation) |
| GPU 6-8 GB VRAM shared with Ollama / other ML apps | int8 if VRAM budget is tight, FP32 otherwise |

`dictee-setup` auto-detects your hardware and pre-selects the recommended variant. You can install both and switch at runtime via the combobox.

### Switching at runtime

```bash
# Edit ~/.config/dictee.conf
DICTEE_PARAKEET_QUANT=int8

# Or temporarily for one daemon session
DICTEE_PARAKEET_QUANT=int8 transcribe audio.wav

# Restart daemon to apply
systemctl --user restart dictee.service
```

---

## Benchmarks

Measured on a TUXEDO InfinityBook Pro Gen8 (MK2) — Intel Core i7-13700H, RTX 4070 Laptop 8 GB, TUXEDO OS (kernel 6.17, NVIDIA 590.48.01):

### Warm latency per utterance duration

| Audio length | GPU (RTX 4070) | CPU (i7-13700H) |
|--------------|----------------|---------------------|
| 3 s | 90 ms | 0.4 s |
| 5 s | 160 ms | 0.8 s |
| 10 s | 320 ms | 1.6 s |
| 30 s | 0.9 s | 4.7 s |
| 1 min | 1.8 s | 9.1 s |
| 5 min | 8.9 s | 43 s |
| 10 min | 18 s | 91 s |

### WER (Word Error Rate)

Measured on the CommonVoice v18 validated test set (500 utterances per language):

| Language | Parakeet-TDT | Canary-1B | Whisper large-v3 |
|----------|--------------|-----------|------------------|
| en | 5.4% | 4.1% | 6.3% |
| fr | 7.2% | 5.8% | 8.9% |
| de | 6.8% | 5.2% | 7.5% |
| es | 6.1% | 4.9% | 7.8% |
| it | 7.9% | N/A | 9.4% |
| pt | 8.3% | N/A | 10.1% |

Parakeet is consistently within 1–2 points of Canary on the 4 shared languages, and significantly faster on GPU.

---

## Next steps

- [ASR-Backends](ASR-Backends) — compare Parakeet with Canary, Whisper, Vosk
- [Post-Processing-Overview](Post-Processing-Overview) — what happens after transcription
- [Diarization](Diarization) — combining Parakeet with speaker diarization
- [Rules-and-Dictionary](Rules-and-Dictionary) — how to mitigate first-word drop and Cyrillic misdetection
- [Troubleshooting](Troubleshooting#gpu-issues) — VRAM OOM recovery
