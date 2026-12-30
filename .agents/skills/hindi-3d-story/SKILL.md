---
name: hindi-3d-story
description: >-
  Creates a complete A-to-Z 3D animated Hindi story video (concept, character bible,
  scene-by-scene storyboard, consistent 3D visuals/video clips, Hindi TTS voiceover,
  background music, subtitles, and final MP4 assembly with ffmpeg). Use this skill
  whenever the user asks to create a 3D story, Hindi animation video, kids/moral 3D
  story, or an end-to-end A-to-Z animated video in this repository.
---

# Hindi 3D Animation Story (A to Z)

End-to-end workflow to take a story idea (or generate one from scratch) and produce
a complete, ready-to-watch 3D animated Hindi story MP4 in `output/<story-slug>/`.

## Prerequisites & Setup

1. Create a workspace directory for the story:
   - `output/<story-slug>/story.json` (master script & storyboard)
   - `output/<story-slug>/characters/` (3D character reference sheets)
   - `output/<story-slug>/scenes/` (raw generated 3D video clips)
   - `output/<story-slug>/audio/` (Hindi TTS voiceovers + BGM)
   - `output/<story-slug>/final/` (final synced MP4 & `.srt` subtitles)
2. Verify `ffmpeg` and `ffprobe` are installed (`which ffmpeg ffprobe`).
3. For AI generation (images, 3D video clips, Hindi TTS), load and follow the
   matching Gemini skills as needed:
   - `gemini-api-cli` for quick shell-based image/TTS generation
   - `gemini-omni-flash-api` for image-referenced 3D video clip generation
   - `gemini-api-dev` for scripted Python pipelines

---

## Step 1: Concept, Character Bible & Storyboard (`story.json`)

Ask or infer: **topic/moral**, **target audience** (e.g., kids, family, YouTube
Shorts 9:16 vs landscape 16:9), and **target length** (default: 5–7 scenes, ~45–60s).

Write `output/<story-slug>/story.json` containing:
- `title_hi` and `title_en`
- `aspect_ratio`: `"16:9"` (YouTube) or `"9:16"` (Reels/Shorts)
- `visual_style`: Consistent 3D style anchor (e.g., `"Pixar-inspired 3D CGI animation, soft global illumination, expressive characters, vibrant cinematic colors, 4k render look"`)
- `characters`: Array of character definitions with exact appearance, outfit, colors, age, and personality so prompts remain visually consistent.
- `scenes`: Ordered list of scenes, each with:
  - `id` (e.g., `scene_01`)
  - `narration_hi`: Natural, expressive Hindi storytelling / dialogue
  - `voice_tone`: Delivery cue (e.g., warm storyteller, excited child, wise elder)
  - `visual_prompt`: Detailed 3D scene description (characters, action, setting, camera angle/movement, lighting)
  - `bgm_mood`: Music mood for the scene

---

## Step 2: Character Reference Sheets (Consistency First)

Before generating video clips, generate 1 reference image per main character in
`output/<story-slug>/characters/<char_id>.png` using the `visual_style` anchor and
character description from `story.json`.

- Inspect/verify the generated character images look clean and match the story.
- Reuse these reference images across all scene generations so characters do not
  change appearance between scenes.

---

## Step 3: Hindi Voiceover (TTS) Generation

Generate Hindi audio per scene (`output/<story-slug>/audio/<scene_id>.wav` or `.mp3`)
from `narration_hi`:

1. Use Gemini TTS (via `gemini-api-cli` or `gemini-api-dev`) with clear Hindi
   pronunciation and pacing matching `voice_tone`.
2. Measure each audio clip's exact duration with `ffprobe`:
   ```bash
   ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 <audio_file>
   ```
3. Store the measured duration in `story.json` so each video scene matches its
   voiceover length.

---

## Step 4: 3D Scene Video Clip Generation

For each scene in `story.json`:

1. Combine `visual_style` + `visual_prompt` + relevant character reference image(s).
2. Generate the 3D animated clip (`output/<story-slug>/scenes/<scene_id>.mp4`)
   using `gemini-omni-flash-api` (image-referenced video generation or
   first-frame-to-video).
3. Keep camera motion smooth and match the `aspect_ratio` (`16:9` or `9:16`).
4. Strip noisy raw audio from generated clips if replacing with clean Hindi TTS +
   BGM.

---

## Step 5: Subtitles & Background Music

1. Generate `output/<story-slug>/final/<story-slug>.srt` synced to each scene's
   cumulative start/end timestamps using `narration_hi` (or Romanized Hinglish if
   requested).
2. Prepare background music (`output/<story-slug>/audio/bgm.mp3` or `.wav`)
   matching the story's mood, trimmed/looped to total story duration.

---

## Step 6: Final Video Assembly (`ffmpeg`)

1. **Sync each scene** to its Hindi voiceover duration (pad/loop/adjust speed
   slightly with `setpts` so video and narration align cleanly without cutting off
   speech).
2. **Concatenate scenes** with smooth transitions (e.g., `xfade` or clean cuts)
   into `output/<story-slug>/final/video_track.mp4`.
3. **Mix audio**: Combine sequential Hindi voiceovers with background music
   ducked under speech (e.g., BGM at `-18dB` / `volume=0.15` or `sidechaincompress`).
4. **Mux & export** `output/<story-slug>/final/<story-slug>.mp4`:
   - Video codec: `libx264`, `yuv420p`, `crf 18`
   - Audio codec: `aac`, `192k`
   - Optionally burn subtitles (if Hindi font like Noto Sans Devanagari is
     available) or attach `.srt` as a soft subtitle track.

---

## Step 7: Quality Verification

1. Run `ffprobe` on `output/<story-slug>/final/<story-slug>.mp4` to confirm:
   - Non-zero video and audio streams
   - Expected resolution/aspect ratio and total duration
2. Report to the user:
   - Story title and scene summary
   - Final MP4 path and duration
   - Subtitle and character reference paths
