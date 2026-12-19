---
title: Cayden's Nano Banana 3 isometric pixel-scene Skill
source_url: https://x.com/Cayden970207/status/2133619534431232369
source_type: post
original_language: zh
ingested_on: 2026-12-19
status: active
tags:
  - pixel-art
  - agent-skill
  - game-assets
  - ai-game-dev
related_pages:
  - ../../wiki/topics/ai-game-dev.md
  - ../../wiki/topics/pixel-art-ui.md
---

# Cayden's Nano Banana 3 isometric pixel-scene Skill

## Summary

Cayden announces an open-source workflow for making detailed 2D isometric pixel scenes with Nano Banana 3 and an AI coding agent. The linked article describes a staged production pipeline rather than one-shot image generation:

1. Build a 3D greybox to lock perspective, geometry, scale, walkable areas, depth and foreground occlusion before generating art. The current article describes a browser-based Three.js template intended to avoid requiring Blender for this step.
2. Generate and review one small style seed before expanding the whole scene, so the user can settle the visual direction before spending more image generations.
3. Expand the scene from that seed in overlapping high-resolution tiles, then align and repair seams. The article describes edge protection, dynamic-programming restitching, and localized seam bridging.
4. Keep a read-only clean background and place changeable furniture on separate binary-alpha patches, so a local asset change does not require repainting the floor.
5. Add compatible character sprites, animated pixel water, navigation and occlusion data, then export scene layers for an engine.

The author's [scene Skill repository](https://github.com/cayden970207/nb3-pixel-scene-craft) includes a `npx skills add cayden970207/nb3-pixel-scene-craft` install path for Antigravity, Claude Code, Cursor, and Codex. The related [Pixel Barista collection](https://github.com/cayden970207/pixel-barista) groups it with the author's character, water, and other pixel-art Skills. The article describes CC0 terms for original style templates and assets and MIT for the scripts and documentation; check the repository's current license files before reuse.

## Workspace relevance

The durable idea is to separate geometry and runtime data from generated pixel texture: decide collision, navigation, scale, occlusion, and scene layers before polishing art. The staged seed review and local patch workflow also limit expensive re-generation and reduce damage to neighboring pixels. The author explicitly describes the Skill as imperfect and requiring visual review, so treat its quality and compatibility claims as a project to inspect rather than a guarantee.

## Source

- X post: https://x.com/Cayden970207/status/2133619534431232369
- Linked X article: https://x.com/i/article/2133593911327334400
- Article mirror used to read the long-form description: https://teapawt.net/Cayden970207/article/2133619534431232369
- Scene Skill repository: https://github.com/cayden970207/nb3-pixel-scene-craft
