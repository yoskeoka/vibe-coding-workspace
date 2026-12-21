---
title: Codex and Godot-MCP-Native
source_url: https://x.com/Maxdkhye/status/2134173768000197031
source_type: post
original_language: zh
ingested_on: 2026-12-20
status: watch
tags:
  - godot
  - mcp
  - codex
  - ai-game-dev
related_pages:
  - ../../wiki/tools/godot.md
  - ../../wiki/topics/ai-game-dev.md
---

# Codex and Godot-MCP-Native

## Summary

The post recommends Godot-MCP-Native for shortening the feedback loop between an agent and the Godot editor. The intended loop is to let an agent inspect or change project content, run the game, and use engine feedback instead of relying on a person to relay every screenshot or error.

The repository describes a Godot plugin with a Godot-native MCP server, a gdmcp CLI, and related skills. It says the server can work with project scripts, scenes, nodes, and resources without a Node.js dependency.

## Workspace relevance

Treat this as an engine-integration candidate. Check the repository's current Godot compatibility, supported operations, installation path, and operation permissions before using it in a project. Engine access can make the edit-run-inspect loop more direct, but it does not establish that generated changes are correct or that a game feels good.

## Retrieval anchors

- Project: https://github.com/yurineko73/Godot-MCP-Native
- CLI and skill paths in the repository: cli/gdmcp, skills/gdmcp

## Source

- X post: https://x.com/Maxdkhye/status/2134173768000197031
