---
name: video-generator
description: Generate animated video clips for each storyboard scene using a configured video provider.
---
# Video Generator
- Use the configured video-generation provider and its documented API.
- Generate clips in storyboard order and use character reference conditioning when supported.
- Respect provider duration, resolution, aspect ratio, and safety limits.
- Save each clip and record its scene ID, duration, and file path.
- If provider credentials are missing, stop and report the missing configuration instead of pretending to render.
