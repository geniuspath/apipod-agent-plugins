---
name: apipod-generate-audio
description: "Generate, dub or separate audio with the APIPod MCP server (Seed Audio 1.5): text-to-audio scenes with voice cloning, video-to-audio scoring, 30-language video dubbing, and multi-track stem separation. Use for async audio workflows. Not for images, videos, or cost-only questions."
---

# Generate Audio

Read [shared rules](../apipod/references/shared-rules.md) once per task. If APIPod tools are missing, follow the "Not connected yet?" steps in the `apipod` skill.

Async audio jobs pre-charge based on estimated or probed duration and settle to the actual measured output duration on completion. Run `estimate_cost` first when the user has not confirmed a budget.

## Choose a model

Call `list_models({ category: "audio" })` when the user has not named a model. Pick the Seed Audio 1.5 variant that matches the job:

- **Text to audio (`seed-audio-1.5-t2a`):** Up to 6 minutes of spoken dialogue, sound effects, ambience and music in one pass. Optional 1–6 voice reference clips (`audio_urls`) or 1 scene reference image (`image_urls`) — mutually exclusive.
- **Video to audio (`seed-audio-1.5-v2a`):** Score a silent MP4 video (`video_url`, 4–360 s) with frame-aligned dialogue, foley, ambience and music; optional 1–6 voice reference clips (`audio_urls`).
- **Video dubbing (`seed-audio-1.5-dubbing`):** Translate and dub spoken dialogue in an MP4 video (`video_url`) into any of 30 target languages (`target_language`) while preserving timbre, cadence, foley and BGM.
- **Audio separation (`seed-audio-1.5-separation`):** Split mixed MP3/WAV audio (`audio_url`, 2–360 s) into clean isolated `speaker`, `sfx` and `bgm` stems, returning aligned `results[].url` and `tracks[].layer`.

Honor an explicit model name. If the user asks for sync TTS (`/v1/audio/speech`) or speech-to-text transcription (`/v1/audio/transcriptions`), note that those live on the REST API rather than MCP `generate_audio`.

Call `get_model_params({ model })` once to verify required fields, language enums and limits.

## Contract rules that avoid validation errors

- **Quoted dialogue is required for `t2a` and `v2a`:** Put exact spoken words inside double quotes (e.g., `Narrator: "Welcome back."`). Pure music-only or sound-effect-only prompts are rejected.
- **No unused fields:** Do not pass `prompt` to `seed-audio-1.5-dubbing`, do not pass `video_url` to `t2a` or `separation`, and do not combine `audio_urls` and `image_urls` on `t2a`.
- **Public HTTP(S) URLs:** `video_url`, `audio_url`, `audio_urls` and `image_urls` require public `http(s)` URLs (no `assetId://` or local file paths).
- **Output format:** `output_format` is `"mp3"` (default) or `"wav"`.

## Workflow

1. Clarify only what is missing: workflow type, source `video_url` / `audio_url`, quoted dialogue script (for `t2a`/`v2a`), `target_language` (for `dubbing`), and `output_format`.
2. `estimate_cost({ model, source_video_urls, source_audio_urls, reference_video_seconds, source_audio_seconds, dimensions: { output_format } })`. Note when `is_pre_deduct` is true (reserved at submit, settled to measured output seconds on completion).
3. One `generate_audio` call with only the fields that model accepts.
4. Poll `check_job({ job_id })` every 5–10 s until `status` is `completed` or `failed`.
5. Deliver every URL from `results[].url`; when `tracks` is present (stem separation), label each link with its `tracks[].layer` (`speaker`, `sfx`, `bgm`). State the final `cost_usd` from `check_job` and advise saving files promptly. One take per request — propose a revision before generating again.
