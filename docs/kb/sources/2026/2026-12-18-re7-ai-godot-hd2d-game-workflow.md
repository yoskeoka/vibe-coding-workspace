---
title: Re7_AI's AI-assisted Godot HD-2D game workflow
source_url: https://x.com/Re7_AI/status/2133761292511137960
source_type: post
original_language: zh
ingested_on: 2026-12-19
status: active
tags:
  - godot
  - ai-game-dev
  - pixel-art
  - blender-mcp
related_pages:
  - ../../wiki/topics/ai-game-dev.md
  - ../../wiki/topics/pixel-art-ui.md
---

# Re7_AI's AI-assisted Godot HD-2D game workflow

## Summary

Re7_AI's post links to a long guide about making an HD-2D RPG with no prior Godot skills. It says the creator used two days. The game has a forest town, a tavern, a path, and a boss fight. The time and quality claims come from the creator. No independent test is given.

The guide gives each tool a role:

- GPT-6.3 Astra writes code and fixes bugs.
- Nano Banana 3 draws 2D characters and icons.
- Blender with `mcp-for-blender` builds 3D props and scenery.
- Godot 4 runs the game.

The author suggests four small project records for use across agent sessions: a visual spec, an asset map, a task list, and a progress log.

The workflow uses character sprite templates to keep size and motion steady. It builds 3D props for the HD-2D scene. It then checks screenshots and adjusts surfaces, trees, camera, occlusion, and combat views.

It adds footsteps, sound effects, music, and voice after that. The author advises making a small playable MVP before a full RPG.

The creator links a [Whisperwood Travelers Godot project](https://github.com/Return7-T/whisperwood-travelers), a [playable web demo](https://whisperwood-travelers.nano-live2d-studio.workers.dev/), and Cayden's [pixel-character Skill](https://github.com/cayden970207/nb3-pixel-character-craft). These are useful to inspect with the guide. The creator's time and quality claims remain self-reported.

## Workspace relevance

This source adds an art-and-engine workflow for AI game prototypes. The four project records help an agent keep pixel sizes and file names steady across sessions. For a workspace game, check each asset in the target engine. Make sure changes leave the scene playable. Keep screenshots or checks tied to the feature in progress.

## Source

- X post: https://x.com/Re7_AI/status/2133761292511137960
- Linked X article: https://x.com/i/article/2133636970459066368
- Article mirror used to read the walkthrough: https://ai-pulse-lab.com/articles/2026-12-18/%E9%9B%B6%E5%9F%BA%E7%A1%80%E4%B8%A4%E5%A4%A9%E6%90%AD%E5%87%BAhd2d%E6%B8%B8%E6%88%8F-gpt-6-3-astra%E5%9B%9B%E6%AD%A5%E6%B5%81%E7%A8%8B
- Godot project: https://github.com/Return7-T/whisperwood-travelers
- Playable demo: https://whisperwood-travelers.nano-live2d-studio.workers.dev/
