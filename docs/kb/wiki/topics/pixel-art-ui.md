---
title: Pixel Art UI
last_reviewed: 2026-12-20
status: seed
sources:
  - ../../sources/2026/2026-04-11-phaser-pixui.md
  - ../../sources/2026/2026-05-15-npaka-agent-sprite-forge.md
  - ../../sources/2026/2026-05-16-gigazine-sprite-fusion-pixel-snapper.md
  - ../../sources/2026/2026-11-28-hugo-dz-spritefusion-pixel-snapper-repo.md
  - ../../sources/2026/2026-12-17-cayden970207-nano-banana-isometric-pixel-scenes.md
  - ../../sources/2026/2026-12-20-maxdkhye-dotomata-pixel-sprite-pipeline.md
---

# Pixel Art UI

## Current signal

Pixel-art-specific UI tooling is worth tracking because generic UI stacks often fight the visual constraints of retro-style games.

## Why it matters here

- Future Phaser prototypes may need crisp pixel UI without bespoke widget work.
- UI readability is often one of the slowest polish phases in hobby game projects.
- AI-assisted asset generation adds a second concern: "pixel-art style" outputs often need cleanup before they behave like real pixel art inside a game.

## Reusable anchors

- Cayden's `nb3-pixel-scene-craft` records a scene-generation workflow with separate greybox, style-seed, overlapping-tile, seam-repair, and furniture-patch stages. Define navigation, occlusion, and scale before generating the art.
- `PixUI` remains the main UI-specific reference for Phaser-side widget work.
- `Agent Sprite Forge` is relevant when a prototype needs pixel-adjacent sprites, maps, or prop packs generated fast enough to unblock implementation.
- `Sprite Fusion Pixel Snapper` is the post-processing anchor when AI outputs are visually close but fail actual grid or palette discipline.
- Its open-source repository adds a native Rust CLI for single images and directory batches, explicit `--pixel-size` / `--palette` controls, and a WebAssembly `process_image` interface for in-browser pipelines.

- Dotomata is a reference for turning a generated character concept into a checked animation sheet with reusable body parts and motion templates. Its build checks can enforce dimensions, palette and frame rules; visual motion review is still needed.

## Practical rule

Treat generated pixel art as a pipeline, not a prompt result:

- generate candidate assets
- clean transparency, alignment, and slicing
- if needed, snap the result back onto a real pixel grid and reduce palette noise
- for animation sheets, check frame count, feet alignment, palette and cell boundaries during build
- only then evaluate whether the asset is good enough for in-game UI or prototype art

## Related pages

- [phaser](../tools/phaser.md)
- [agent-sprite-forge](../tools/agent-sprite-forge.md)
