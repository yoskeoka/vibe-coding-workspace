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

Cayden shares a free Skill for making 2D isometric pixel scenes. It uses Nano Banana 3 with an AI coding agent. The linked article splits the work into stages:

1. Build a 3D greybox. Set view, shape, scale, walk paths, depth, and blockers before making art. The latest version has a Three.js template that runs in a browser. Blender is optional.
2. Draw one small style seed. Review it, then grow the scene. This sets the look before more image runs.
3. Build the scene from high-res tiles that overlap. Align them and fix seams. The article uses edge guards, dynamic programming, and local seam fixes.
4. Lock the base image as read-only. Put furniture on separate binary-alpha patches. Swap props without repainting the floor.
5. Add character sprites, moving water, navigation, and occlusion data. Export the layers for a game engine.

Install the [scene Skill repo](https://github.com/cayden970207/nb3-pixel-scene-craft) with `npx skills add cayden970207/nb3-pixel-scene-craft`. Its README lists Antigravity, Claude Code, Cursor, and Codex. The [Pixel Barista collection](https://github.com/cayden970207/pixel-barista) groups it with character, water, and other pixel-art Skills. The article says original art assets use CC0. Its tools and docs use MIT. Check license files before reuse.

## Workspace relevance

Separate geometry and game data from generated pixel art. Set collision, navigation, scale, and scene layers before art polish. Review the small seed first. Use local patches to reduce reruns and protect nearby pixels. The author says the Skill has gaps and needs visual review. Check its quality and compatibility before reuse.

## Source

- X post: https://x.com/Cayden970207/status/2133619534431232369
- Linked X article: https://x.com/i/article/2133593911327334400
- Article mirror used to read the long-form description: https://teapawt.net/Cayden970207/article/2133619534431232369
- Scene Skill repository: https://github.com/cayden970207/nb3-pixel-scene-craft
