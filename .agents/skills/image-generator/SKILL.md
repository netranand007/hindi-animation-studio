---
name: image-generator
description: Generate 3D animated character references and scene images through a configured image provider.
---
# Image Generator
- Read provider, model, aspect ratio, and credentials from project configuration/environment.
- Generate character references first, then scene images using references where supported.
- Use 9:16 by default for vertical short-form video unless the user requests 16:9.
- Save outputs in the project output folder and record filenames against scene IDs.
- If no provider/API is configured, return prompts and a clear setup checklist; do not claim images were generated.
