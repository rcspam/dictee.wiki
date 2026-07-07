🌐 Language: **English** | [Français](fr-Diarization)

# Diarization

**Diarization** answers *"who spoke when?"* in a multi-speaker recording. dictee labels each speaker turn with `Speaker 0`, `Speaker 1`, … — and you can rename them (Alice, Bob, …) in two clicks. Since v1.4, file transcription has **no speaker-count limit** (see [the box below](#more-than-4-speakers)); live Meeting mode identifies up to 4 speakers.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-demo_1.3.gif" alt="Demo: diarizing a file in dictee-transcribe" width="960">
</p>

Two ways to use it:

- **Live (Meeting mode)** — diarize what you record on the fly, from the plasmoid or tray.
- **From a file** — load any audio in `dictee-transcribe` and tick *Diarization*.

> Diarized output **bypasses post-processing** by design (no auto-capitalization, no LLM cleanup) so speaker boundaries stay intact. For polished meeting minutes, run [LLM Diarization analysis](LLM-Diarization) afterwards.

## Live: Meeting mode

1. Click the **dictee plasmoid** (or tray icon) to open the popup.
2. Click **Meeting** — dictee preps the model, the button becomes **Start meeting**.
3. Click **Start meeting**, talk; click **Stop meeting** when you're done.
4. The diarized text is pasted in your active app:
   ```
   Speaker 1: Welcome everyone to today's meeting.
   Speaker 2: Thanks. Should we start with the roadmap?
   Speaker 1: Yes, let's. I'll share my screen.
   ```

While Meeting mode is active, the popup stays pinned and post-processing / translation are automatically disabled.

CLI equivalent: `dictee --meeting`.

## From an audio file

1. Open `dictee-transcribe` (*File → Open*, or **drag-and-drop** an audio file onto the window).
2. Tick **Diarization (speaker identification)**.
3. *(Optional)* tweak the **Threshold** slider — see the box below to understand it.
4. Click the big **violet "Transcribe"** button on the right.

<a id="more-than-4-speakers"></a>
> **💡 More than 4 speakers? (v1.4)**
>
> Out of the box, dictee identifies up to 4 speakers. To go beyond, open
> **dictee-setup**, pick the *Parakeet* backend section and install the
> **Multi-speaker diarization** model (a ~60 MB download). That's it:
> from then on, file transcription uses it automatically — no switch to
> flip — and there is **no limit on the number of speakers** anymore.
> It is also noticeably more accurate at telling voices apart, even with
> 2 or 3 speakers, so it's worth installing in any case.

> **💡 Understanding the Threshold slider**
>
> <p align="center"><img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-threshold_1.3.png" alt="Threshold slider at 50%" width="313"></p>
>
> The threshold sets how easily dictee decides that two voices are two
> *different* people:
>
> | Position | Behaviour | When to use |
> |---|---|---|
> | **Low** (0-40 %) | Splits easily → **more speakers** detected. | Lively dialogue, very distinct voices. Trade-off: a single person can sometimes get split in two if their voice shifts slightly. |
> | **50 %** (default) | Balanced. | **Most cases.** Normal meetings, podcasts, interviews. |
> | **High** (60-100 %) | Stricter → **fewer speakers** detected. | Noisy audio, similar voices (siblings, colleagues of the same age), or when you see several "Speaker N"s that are really one person. Inverse risk: two close-sounding people may get merged. |
>
> If the result isn't great, change the slider and **re-run** — a new tab is created for each attempt (title shows the value, e.g. `#2 Diarize 70%`), so you can compare side by side.

While work is running (with a spinner turning in the tab title) you're free to switch tabs or windows — dictee will hand control back when it's done. Changed your mind? **Close the running tab**: diarization aborts cleanly and releases the GPU.

Once finished, you'll see speakers labeled next to each turn, with a **dedicated colour per speaker** (red, blue, green, orange) that also shows on the audio player's timeline:

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-timeline_1.3.png" alt="Diarized timeline: per-speaker coloured bands + red playback triangle" width="960">
</p>

- **Coloured bands** on the timeline show who's speaking when
- The **red triangle** above the timeline indicates the playback position
- Click the **⏮ / ⏭** buttons (double-arrow with bar) next to the player to jump to the previous / next segment — handy to replay a single turn

### Sync audio and text

Three toggles, just under the "Rename speakers" accordion header, **link audio playback to the displayed text** both ways. All three are remembered across sessions.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-sync_1.3.png" alt="Audio/text sync toggles below the Rename speakers accordion" width="960">
</p>

| Toggle | What it does | When to enable |
|---|---|---|
| **Follow playback in text** | The text cursor moves in real time while the audio plays. You see exactly *where* you are as it speaks. | For slow re-reading: you listen, your eyes follow. |
| **Auto-play on text click** | Clicking any segment in the text seeks audio playback to that exact position. | To quickly check *"did I really say that?"* — one click on the sentence, audio plays. |
| **Highlight current segment** | The segment whose audio is currently playing is underlined in the text. | To never lose your place on long, dense recordings — your eye finds its spot at a glance. |

You can enable them independently or all together — the *"Follow + Highlight"* combo is particularly useful when going through a meeting transcript turn by turn.

> 💡 **Audio length**: no limit. Long files (1 h, 2 h, more) are **chunked automatically** behind the scenes. You see chunk-by-chunk progress in the status line.

## Rename speakers

Right after a diarization completes, a **"Rename speakers" accordion** shows, collapsed, below the Transcribe / Translate sections. Open it, type a real name next to each colour swatch (`Speaker 0 → Alice`) and click **Apply**: *every* view (text, timeline, exports) and *every* later [LLM analysis](LLM-Diarization) will use the custom names. **Reset** falls back to the generic `Speaker N` labels.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-rename_1.3.png" alt="Rename speakers accordion: name fields + Apply / Reset" width="960">
</p>

## Export

The **Export…** button (bottom of the window) offers:

- **Plain text** (`.txt`) — a simple `Speaker: line` export;
- **SRT** (`.srt`) — subtitles with timestamps, ready for your video;
- **JSON** (`.json`) — full segment list with `start`, `end`, `speaker`, `text` (great for scripts).

The dialog exports the **currently active tab** — its name is shown at the top (`Tab: …`). Tick one or more formats, edit the filename prefix if you want, pick the output directory and click **Export**. To export another tab (raw transcription, an LLM summary, etc.), switch to it in the main window and reopen **Export…**.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/export-tab.png" alt="Export dialog: active tab, format(s), filename prefix, output directory" width="520">
</p>

Custom names from the rename accordion propagate to every export format.

## Going further with an LLM

Once the diarization is ready (or the raw transcription if you didn't tick Diarize), the **LLM analysis…** button activates under the current tab. Click it to open the dialog:

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/llm-analysis.png" alt="LLM analysis dialog: profile, provider and model selection" width="720">
</p>

You pick three things:

- **Profile** — Summary / report, Chapters, Contextual ASR correction (built-ins) or one of your custom profiles. The list is filtered by tab type: a diarized tab only shows diarized profiles; a plain tab only shows plain-text ones. Edit profiles via *dictee-setup → LLM Diarization → Manage profiles…*
- **Provider** — the LLM endpoint to call (Ollama, OpenAI, Claude, Gemini, Mistral, DeepSeek, Cerebras, OpenRouter, LM Studio, Jan, vLLM…). Configured via *Manage providers…*
- **Model** — pre-filled with the profile's `default_model`; you can override it for this run only (e.g. try `gpt-oss:120b-cloud` instead of `gemma3:4b`).

The result lands in a **new tab** `LLM: <profile> · <model>` next to the transcription, **streamed live** (you see text appear as it generates). The original tab is never modified. Output is in **your native language** (`DICTEE_LANG_SOURCE`), regardless of the audio's language.

> **Cancel mid-generation**: just close the `LLM: …` tab — the HTTP request is aborted immediately (handy to free VRAM or stop an Ollama model that's reasoning forever).

### Export the LLM result

On an LLM tab, the **Export…** button opens a dedicated dialog (different from the text/SRT/JSON export of the transcription):

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/export-llm.png" alt="LLM export dialog: Markdown or PDF" width="520">
</p>

Two formats:

- **Markdown** (`.md`) — the LLM already produces Markdown, the file is written as-is (great for Obsidian, Joplin, Logseq, GitHub…);
- **PDF** (`.pdf`) — rendered via Qt from the Markdown: clean headings, lists, bold, tables for sharing or archiving.

You can tick both to generate both files in one click. Filename and directory are editable.

Full details (prompt editing, per-profile options, context-window table per backend, disable thinking) on the [LLM Diarization analysis](LLM-Diarization) page.

## Practical limits

- **Live Meeting mode: 4 speakers max.** The live preview relies on the streaming model, which tops out at 4. With 5+ real speakers, it will merge some.
- **File transcription: no speaker limit** once the [Multi-speaker diarization model](#more-than-4-speakers) is installed (v1.4). Without it, the 4-speaker limit applies there too.
- **Audio quality matters.** Heavy noise, similar voices (same age/gender/accent), turns shorter than ~2 s, or cross-talk all degrade the result.
- **Speaker labels are anonymous.** dictee can't infer real names — use the rename accordion above.

## What's next

- [LLM Diarization analysis](LLM-Diarization) — Summary / Chapters / ASR-correction LLM passes on top of the diarized output.
- For developers and power-users: [dev-Diarization](dev-Diarization) (CLI, VRAM details, chunked pipeline internals, raw output formats).
