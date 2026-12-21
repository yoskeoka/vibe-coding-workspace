---
title: Codex と Godot-MCP-Native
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

# Codex と Godot-MCP-Native

## 要約

投稿は、agent と Godot editor の feedback loop を短くする方法として Godot-MCP-Native を紹介する。agent に project を確認・変更させ、game を実行して engine の feedback を返すことで、人間が毎回 screenshot や error を転送する手順を減らす狙いがある。

repository は Godot plugin、Godot native MCP server、gdmcp CLI、関連 skill を説明している。Node.js dependency なしで script、scene、node、resource を扱えるとうたっている。

## ワークスペースでの意義

engine integration の候補として扱い、実際に導入する前に現行の Godot 対応 version、tool、install 方法、操作 permission を確認する。engine に直接アクセスできても、変更の正しさや game の操作感まで保証されるわけではない。

## 検索アンカー

- project: https://github.com/yurineko73/Godot-MCP-Native
- repository 内の CLI / skill path: cli/gdmcp、skills/gdmcp

## 出典

- X 投稿: https://x.com/Maxdkhye/status/2134173768000197031
