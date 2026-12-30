---
name: hindi-voiceover
description: Generate Hindi narration using one persistent narrator voice identity across every scene and story.
---
# Hindi Voiceover
- Use exactly one configured Hindi narrator voice ID for the complete narration and across future projects.
- Prefer a deep, clear male voice if the user requests a scary male narrator.
- Keep the same voice identity; vary delivery through supported pacing, emphasis, and prosody controls only.
- Do not split dialogue into character voices.
- Store provider name and voice ID in environment/configuration, never hardcode secret API keys.
- Generate one continuous narration file when supported, plus timestamps/word alignment if available.
- If TTS is not configured, ask for provider setup and do not claim audio exists.
