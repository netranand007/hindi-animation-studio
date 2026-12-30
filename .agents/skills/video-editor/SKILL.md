---
name: video-editor
description: Assemble scene clips, one narrator track, subtitles, music, and effects into a validated MP4 using FFmpeg.
---
# Video Editor
- Use FFmpeg to join clips in storyboard order, fit/crop to target aspect ratio, mix audio, and burn or mux subtitles as requested.
- Keep one continuous narrator track as the primary audio.
- Normalize levels and prevent clipping; duck music under narration.
- Export MP4 with broadly compatible H.264 video and AAC audio unless user requests otherwise.
- Validate that the output exists and contains video and audio streams before reporting success.
