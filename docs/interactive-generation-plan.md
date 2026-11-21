# Plan: interactive podcast generation and automatic stitching

## Goal

Make `podcast-from-transcript` usable without arguments: ask sequential questions, generate WAV chunks, then automatically stitch the current run into an MP3. Preserve the existing argument-driven workflow.

## Proposed behavior

### 0. Interactive setup

- Enter interactive mode only when invoked with **no CLI arguments**. Any argument retains non-interactive behavior, including the existing requirement for `--input`; `--help` remains normal argparse help. If stdin is not a terminal, fail clearly rather than hanging.
- Ask for a transcript path, defaulting to the most recently modified `.md` file recursively under `transcripts/` relative to the working directory. Break mtime ties deterministically. If none exists, require a path. Expand `~`, validate using `require_file`, and reprompt for invalid or empty files.
- Parse with the existing `transcript_to_turns`; list distinct labeled speakers in first-appearance order. Ask for a Gemini **voice** for each speaker. For an unlabeled transcript, ask for its narration voice instead. Preserve the existing parser's interpretation of labels and pause markers.
- Display up to three recently used distinct voices in brackets as suggestions; accept a voice name, and allow `h` to display available voices before returning to the same question. Use the existing `bin/lsvoices -a` behavior, handling missing credentials or network failures without losing the prompt. Do not silently reject unfamiliar voice names based on a stale local list.
- Derive recent suggestions from `metadata.json` files under the selected output base, newest first, reading `speaker_voices` and `voice`; tolerate missing or malformed metadata. No new history file is required. If no history exists, suggest the existing default voices. Define and document what Enter selects at each voice prompt.
- Ask sequentially for the remaining settings with existing defaults: output directory, API key environment-variable name (never the secret), model, style, and chunk size. Validate chunk size (minimum 500) before generating. Handle an existing output directory explicitly: offer resume, overwrite with confirmation, or cancel; never overwrite generated audio without confirmation. Explain resume's existing behavior of reusing chunk files.
- Handle EOF and Ctrl-C cleanly; do not create output or call Gemini until setup and validation succeed.

### 1. Generate

- Convert the answers into the same configuration used by the existing CLI; keep explicit `--speaker`, default voice behavior, and existing flags compatible in argument-driven mode.
- Retain ordered WAV filenames and `metadata.json`. Display the resolved transcript, voice mapping, model, and output directory. Do not run stitching after generation fails.

### 2. Stitch automatically

- Extend `bin/stitch_latest_audio_chunks` with a non-interactive mode that accepts the **exact current output directory and ordered chunk paths** (or a manifest derived from the current run), rather than searching for the latest output. Keep its current interactive mode unchanged for manual use. This supports custom output directories and avoids accidentally including stale chunks from an earlier longer run.
- After all chunks and metadata are successfully written, invoke the helper for both interactive and argument-driven runs. Use a deterministic default MP3 filename matching the helper's current convention. Ensure the helper is available when the CLI is installed, or move shared stitching logic into the Python package and make the helper a wrapper; do not assume the caller's working directory is the repository root.
- Never overwrite an existing MP3 silently: ask for confirmation on a TTY; otherwise fail with a clear actionable message. Keep this separate from `--overwrite`, which already authorizes replacing generated WAV output. On resume, use exactly the current run's expected chunk list.
- Check for `ffmpeg`/`libmp3lame` and report actionable errors. If stitching fails, return a nonzero status and retain the WAVs and metadata so the user can retry with the helper; print their location. Print the final MP3 path on success.

## Implementation sequence

1. Refactor argument/configuration setup into testable functions; add no-argument interactive mode and transcript validation.
2. Add speaker/voice prompts, history lookup, help, and remaining settings; keep CLI mode backward compatible.
3. Add deterministic non-interactive stitching and wire it to successful generation, with explicit overwrite and failure handling.
4. Update `README.md` with both workflows, `h`, defaults, prerequisites, resume/overwrite behavior, and MP3 output.

## Verification

- Automated tests with mocked input, Gemini, and ffmpeg: no-argument prompts and defaults; explicit arguments never prompt during setup; non-TTY and `--help`; missing/invalid transcript, no speakers, repeated speakers, history ordering and malformed metadata, voice help failure, invalid chunk size, and cancellation.
- Test stitching the exact current chunks in order, custom output paths, stale extra chunks, resume, missing ffmpeg, failed encoding, existing MP3 with approval/refusal/non-TTY, and generation failure. Verify WAVs/metadata survive stitching failures and existing audio is not silently replaced.
- Run a manual TTY smoke test with a small transcript and, when credentials and ffmpeg are available, verify the resulting MP3 plays.
