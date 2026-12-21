---
title: Dotomata validated pixel sprite pipeline
source_url: https://x.com/Maxdkhye/status/2134200349485420594
source_type: post
original_language: zh
ingested_on: 2026-12-20
status: watch
tags:
  - pixel-art
  - sprite-animation
  - asset-pipeline
  - codex
related_pages:
  - ../../wiki/topics/ai-game-dev.md
  - ../../wiki/topics/pixel-art-ui.md
---

# Dotomata validated pixel sprite pipeline

## Summary

The post introduces dotomata, which starts from a character concept image and aims to produce a validated animated pixel sprite sheet. Its approach is to generate a base pose, then use a programmatic pipeline for grid and background handling, palette limits, body-part separation, reusable joint and motion templates, and animation assembly.

The repository describes a Claude Code plugin and Python CLI with image generation through Codex. It includes build checks for dimensions, foot alignment, palette and transparency rules, cell boundaries, and required animation frame counts. dotomata verify rebuilds the output from saved sources and compares the result.

Useful command anchors from the post are uv tool install dotomata, dotomata init, dotomata assemble, dotomata build, and dotomata verify.

## Workspace relevance

This is a concrete example of turning generated art into a repeatable asset pipeline: generated images are inputs, while source data, build rules, and verification define the deliverable. Automated checks can catch format drift, but they do not judge whether animation reads well; keep visual review and engine import checks in the loop.

## Retrieval anchors

- Repository: https://github.com/zeikar/dotomata
- Output examples named in the post: sprite sheet PNG, mask PNG, motion JSON, preview GIF, and a quality report JSON

## Source

- X post: https://x.com/Maxdkhye/status/2134200349485420594
