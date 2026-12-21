---
title: Dotomata による検証付き pixel sprite pipeline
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

# Dotomata による検証付き pixel sprite pipeline

## 要約

投稿は、キャラクターの concept image から検証済みの pixel animation sprite sheet を作る dotomata を紹介する。AI に複数 frame を描き直させるのではなく、base pose を生成したあと、grid と背景の処理、palette 制限、body part の分割、joint / motion template、animation 組み立てを programmatic な pipeline で行う。

repository は Claude Code plugin と Python CLI を提供し、image generation に Codex を使うと説明している。build は寸法、足位置、palette、透明 pixel、cell 境界、animation frame 数を検査し、dotomata verify で保存済み source から再 build して出力を比較できる。

投稿にある command は uv tool install dotomata、dotomata init、dotomata assemble、dotomata build、dotomata verify。

## ワークスペースでの意義

生成画像を単発の成果物ではなく、source data、build rule、verification で定義された再現可能な asset pipeline にする例である。自動検査は format のずれを検出できるが、animation の読みやすさまでは判断しない。visual review と engine への import 確認も残す。

## 検索アンカー

- repository: https://github.com/zeikar/dotomata
- 投稿にある output 例: sprite sheet PNG、mask PNG、motion JSON、preview GIF、quality report JSON

## 出典

- X 投稿: https://x.com/Maxdkhye/status/2134200349485420594
