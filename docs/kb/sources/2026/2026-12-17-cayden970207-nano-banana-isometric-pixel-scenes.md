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

# Cayden's Nano Banana 3 isometric pixel-scene skill

## Summary

Cayden shares an open-source workflow for making 2D isometric pixel scenes. It uses Nano Banana 3 and an AI coding agent. The linked article breaks the work into stages:

1. Build a 3D greybox. Set the view, shape, scale, walk paths, depth, and foreground blockers before making art. The latest article uses a browser based Three.js template, so Blender is optional.
2. Draw one small style seed and review it. Then expand the scene. This lets users pick a style before they pay for more image runs.
3. Build the scene from high resolution tiles that overlap. Align the tiles and fix their seams. The article uses edge guards, dynamic programming to join tiles, and local seam fixes.
4. Keep the base image read-only. Put changeable furniture on separate binary-alpha patches. This lets users swap a prop without repainting the floor.
5. Add character sprites, moving water, navigation, and occlusion data. Export the scene layers to a game engine.

The author's [scene Skill repo](https://github.com/cayden970207/nb3-pixel-scene-craft) gives this install command: `npx skills add cayden970207/nb3-pixel-scene-craft`. It lists Antigravity, Claude Code, Cursor, and Codex as supported agents. The [Pixel Barista collection](https://github.com/cayden970207/pixel-barista) groups this tool with the author's character, water, and other pixel-art Skills. The article says its original art assets use CC0 and its tools and docs use MIT. Check the current license files before reuse.

## Workspace relevance

Separate geometry and game data from generated pixel art. Set collision, navigation, scale, and scene layers before art polish. Review the small seed first. Use local patches to reduce reruns and protect nearby pixels. The author says the Skill has gaps and needs visual review. Check its quality and compatibility before reuse.

## Source

- X post: https://x.com/Cayden970207/status/2133619534431232369
- Linked X article: https://x.com/i/article/2133593911327334400
- Article mirror used to read the long-form description: https://teapawt.net/Cayden970207/article/2133619534431232369
- Scene Skill repository: https://github.com/cayden970207/nb3-pixel-scene-craft
