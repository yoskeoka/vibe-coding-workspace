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

Re7_AI's post points to a long-form walkthrough about building an Octopath Traveler-inspired HD-2D RPG prototype with no prior Godot experience. The article attributes the work to a two-day effort and describes four scenes: a forest town, tavern, woodland path, and a boss encounter. These are the creator's reported results, not an independently reproduced time or quality benchmark.

The described tool roles are GPT-6.3 Astra for code and debugging, Nano Banana 3 for 2D characters and icons, Blender with `mcp-for-blender` for 3D buildings and scenery, and Godot 4 for the playable project. The author recommends keeping four small project records current across agent sessions: a visual and sizing spec, an asset path/name table, a task list, and a progress log.

The walkthrough describes a practical iteration loop: use character sprite templates to preserve scale and animation consistency; build actual 3D props for an HD-2D scene instead of filling the world with flat 2D cutouts; inspect screenshots and refine material roughness, foliage, camera angle, occlusion, and combat framing; then add separate footsteps, effects, music, and voice. It recommends a small playable MVP before expanding into a full RPG.

The creator links the [Whisperwood Travelers Godot project](https://github.com/Return7-T/whisperwood-travelers), a [playable web demo](https://whisperwood-travelers.nano-live2d-studio.workers.dev/), and Cayden's [pixel-character Skill](https://github.com/cayden970207/nb3-pixel-character-craft). The project repository is a useful artifact to inspect alongside the tutorial; the creator's two-day claim and quality assessment remain self-reported.

## Workspace relevance

This source adds a concrete art-and-engine workflow to the existing AI game-prototyping references. The project files that carry conventions across sessions (spec, asset map, task list, and progress log) are especially reusable when an agent has to preserve pixel dimensions and resource names. For a workspace prototype, validate generated assets in the target engine, check that the scene remains playable after iteration, and keep screenshots or tests tied to the feature being refined.

## Source

- X post: https://x.com/Re7_AI/status/2133761292511137960
- Linked X article: https://x.com/i/article/2133636970459066368
- Article mirror used to read the walkthrough: https://ai-pulse-lab.com/articles/2026-12-18/%E9%9B%B6%E5%9F%BA%E7%A1%80%E4%B8%A4%E5%A4%A9%E6%90%AD%E5%87%BAhd2d%E6%B8%B8%E6%88%8F-gpt-6-3-astra%E5%9B%9B%E6%AD%A5%E6%B5%81%E7%A8%8B
- Godot project: https://github.com/Return7-T/whisperwood-travelers
- Playable demo: https://whisperwood-travelers.nano-live2d-studio.workers.dev/
