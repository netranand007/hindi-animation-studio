---
name: video-orchestrator
description: Coordinate the complete Hindi 3D story video pipeline from story to final MP4.
---
# Video Orchestrator
Run the workflow in this order and pass each stage's outputs to the next:
1. Ask for or draft the story using story-writer; get user approval before expensive generation.
2. Create timed scenes using storyboard-maker.
3. Define character bible and references using character-consistency.
4. Generate scene images using image-generator if the chosen workflow needs them.
5. Generate scene clips using video-generator.
6. Generate one continuous narration using hindi-voiceover and the single configured narrator voice ID.
7. Apply lip-sync only to scenes where a visible character is speaking.
8. Prepare music and effects using sound-designer.
9. Create Hindi subtitles using subtitle-generator.
10. Assemble and validate the final MP4 using video-editor.

Rules:
- Check API/provider configuration before generation. Never fabricate API keys, voice IDs, files, or successful results.
- Do not spend money or call paid APIs without explicit user approval.
- If a required provider is missing, stop at that stage and explain the exact setup needed.
- Keep one narrator voice across the entire story and all scenes.
- Default output: 9:16, 1080x1920 where supported, 1–2 minutes.
- Report generated file paths, provider/model used, and any stages skipped.
