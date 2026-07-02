---
name: WhisperSubTranslate
description: |
  Guide users through offline video subtitle extraction and translation
  using WhisperSubTranslate — a free Electron desktop app powered by
  whisper.cpp and the bundled Hy-MT2 translation model.
---

# WhisperSubTranslate — Offline Video Subtitles & Translation

Help users install, configure, and operate
[WhisperSubTranslate](https://github.com/Blue-B/WhisperSubTranslate) to
extract SRT subtitles from video files locally and optionally translate them
into 14 target languages, all without cloud uploads or API keys.

Provenance: shaped from
[Blue-B/WhisperSubTranslate](https://github.com/Blue-B/WhisperSubTranslate)
(142 stars, Electron + whisper.cpp + Hy-MT2). Discovery source:
[r/software post](https://www.reddit.com/r/software/comments/1moukcj/i_built_a_free_opensource_offline_tool_to_extract/).

## When to use this skill

- User has a video file and needs SRT subtitles (speech-to-text).
- User wants to translate existing or freshly generated subtitles offline.
- User needs help choosing a Whisper model size for their GPU/VRAM.
- User encounters subtitle sync drift and needs the Sync model.
- User wants to set up optional online translation engines (DeepL, Gemini,
  OpenAI) with their own API keys.

## Required inputs

- **Video file** or a description of the video (language, duration, content
  type) so the skill can recommend model and settings.
- **Target language** for translation (if translation is desired).
- **Hardware context** (GPU model, VRAM, OS) to recommend the right Whisper
  model size.

## Workflow

### 1. Installation

- **Windows**: download the portable archive from
  [Releases](https://github.com/Blue-B/WhisperSubTranslate/releases),
  extract, run `WhisperSubTranslate.exe`.
- **Dev / Linux**: `npm install && npm start` (Node >= 20.19 or >= 22.12).
  Linux needs `cmake build-essential git ffmpeg`. CUDA toolkit optional for
  GPU acceleration.

### 2. Model selection

Recommend a whisper.cpp model based on user hardware:

| Model | Size | VRAM | Best for |
|---|---|---|---|
| tiny / base | 75-142 MB | ~1 GB | Quick drafts, low-end GPU |
| small | 466 MB | ~1 GB | Balanced accuracy/speed |
| medium | 1.5 GB | ~2 GB | High accuracy |
| large-v3-turbo (default) | 809 MB | ~2 GB | Best all-round |
| large-v3 | 3 GB | ~4 GB | Maximum transcription quality |
| large-v2 Sync / Sync Lite | 4.4 GB | ~3-4.5 GB | Fix subtitle timing drift (best for CJK) |

Models auto-download on first use into `_models/`.

### 3. Transcription

Guide the user to drop a video into the app. WhisperSubTranslate uses
whisper.cpp to produce an SRT file from the audio track. Key points:

- 100+ languages recognized automatically.
- CUDA used when available; falls back to CPU.
- Queue and live progress are built-in.
- If subtitles drift out of sync, switch to the Sync or Sync Lite model
  (separate Faster-Whisper engine, auto-downloaded).

### 4. Translation (optional)

If the user wants subtitles in another language, recommend an engine:

| Engine | Offline | API key | Cost | Notes |
|---|---|---|---|---|
| Hy-MT2 1.8B (default) | Yes | No | Free | ~1.13 GB, VRAM 2 GB |
| Hy-MT2 7B | Yes | No | Free | ~6.16 GB, VRAM 8 GB |
| MyMemory | No | No | Free | ~50K chars/day limit |
| DeepL | No | Yes | Free 500K/mo | Deterministic |
| Gemini 3 Flash | No | Yes | Free/low | Best budget online option |
| OpenAI GPT | No | Yes | Paid | Context-aware |

Target languages: ko, en, ja, zh, es, fr, de, it, pt, ru, hu, ar, pl, fa.

For videos over 1 hour, avoid MyMemory (daily limit); suggest Gemini or
DeepL instead.

### 5. Troubleshooting

- **Sync drift**: switch to large-v2 Sync model.
- **High VRAM usage**: drop to a smaller model or use Sync Lite (int8).
- **Translation stalls**: check MyMemory daily limit; switch engine.
- **Linux build errors**: ensure cmake, build-essential, git, ffmpeg are
  installed; for CUDA, install NVIDIA CUDA Toolkit before `npm install`.

## Output

- SRT subtitle file in the source language.
- Optionally, a translated SRT in the target language.
- Model and engine recommendations tailored to the user's hardware.

## Data privacy

All processing is local. Videos never leave the user's machine. API keys
(if used for online engines) are stored in OS-level safe storage at
`%APPDATA%\whispersubtranslate\translation-config-safe.json`.
