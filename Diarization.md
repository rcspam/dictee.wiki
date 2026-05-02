🌐 Language: **English** | [Français](fr-Diarization)

# Diarization

**Diarization** answers *"who spoke when?"* in a multi-speaker recording. dictee labels each spoken segment with `Speaker 1`, `Speaker 2`, … (up to 4 speakers).

Two ways to use it:
- **Live (Meeting mode)** — diarize what you record on the fly, from the plasmoid or tray.
- **From a file** — load any audio in `dictee-transcribe` and tick *Diarization*.

> Diarization output **bypasses post-processing** by design (no auto-capitalization, no LLM cleanup) so speaker boundaries stay intact. For polished meeting minutes, run [LLM Diarization analysis](LLM-Diarization) afterwards.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-1_1.3.png" alt="Diarized output with speaker labels" width="960">
</p>

## Live: Meeting mode

1. Click the dictee plasmoid (or tray icon) to open the popup.
2. Click **Meeting** — dictee prepares the model and the button turns into **Start meeting**.
3. Click **Start meeting**, talk; click **Stop meeting** when you're done.
4. The diarized text is pasted in your active app:
   ```
   Speaker 1: Welcome everyone to today's meeting.
   Speaker 2: Thanks. Should we start with the roadmap?
   Speaker 1: Yes, let's. I'll share my screen.
   ```

While Meeting mode is active, the popup stays pinned and post-processing/translation are disabled.

CLI equivalent: `dictee --meeting`.

## From an audio file

1. Open `dictee-transcribe` (file → *Open*, or drag & drop an audio file onto the window).
2. Tick **Diarization (speaker identification)**.
3. (Optional) tweak the **Threshold** slider — lower = more sensitive (may split one person into two), higher = stricter (may merge).
4. Click **Transcribe**. After it's done you'll see speakers labeled `[Speaker 0]`, `[Speaker 1]`, …

Audio of any length is supported — long files are auto-chunked behind the scenes (the on-screen warning that used to cap at ~10 min has been removed).

## Rename speakers

Right after a diarization completes, an **accordion "Renommer les locuteurs"** appears, collapsed, in `dictee-transcribe`. Open it, type a name next to each color swatch (e.g. `Speaker 0 → Alice`) and click **Apply**: every view, every export and every later [LLM analysis](LLM-Diarization) will use the custom names.

Click **Reset** to fall back to the generic `Speaker N` labels.

## Practical limits

- **4 speakers max.** With 5+ real speakers, the model will merge some.
- **Audio quality matters.** Heavy noise, similar voices (same age/gender/accent), turns shorter than ~2 s, or cross-talk all degrade the result.
- **Speaker labels are anonymous.** dictee can't infer real names — use the rename accordion (above) for that.

## What's next

- [LLM Diarization analysis](LLM-Diarization) — run a Summary / Chapters / ASR-correction LLM pass on the diarized output.
- For developers and power-users: [dev-Diarization](dev-Diarization) (CLI, VRAM details, chunked pipeline internals, output formats).
