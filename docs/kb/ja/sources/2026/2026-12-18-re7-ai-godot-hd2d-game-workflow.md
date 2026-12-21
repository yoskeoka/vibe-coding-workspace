---
title: Re7_AI の AI 補助 Godot HD-2D ゲーム制作 workflow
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

# Re7_AI の AI 補助 Godot HD-2D ゲーム制作 workflow

## 要約

Re7_AI の投稿は、Godot の経験がない状態から『オクトパストラベラー』風 HD-2D RPG prototype を作る長文 walkthrough を紹介している。記事によると、森林の町、酒場、林道、boss 戦の4 scene を2日間で制作したという。所要時間と品質評価は作者の報告で、独立に再現された benchmark ではない。

記事が説明する tool の役割は、GPT-6.3 Astra が code と debugging、Nano Banana 3 が2D character と icon、`mcp-for-blender` を使う Blender が3D建物と背景、Godot 4 が playable project の実行を担当する構成である。複数の agent session をまたぐため、作者は次の4つの小さな project 記録を更新しておくよう勧める。visual / size spec、asset の path と名前の一覧、task list、progress log。

実作業の loop では、character sprite template で scale と animation の一貫性を保ち、HD-2D scene に平面の2D cutout を並べるのではなく実際の3D prop を作る。screenshot を確認して roughness、foliage、camera angle、遮蔽、戦闘時の構図を修正し、足音、効果音、music、voice を追加する。RPG全体へ広げる前に、遊べる小さな MVP を作るよう勧めている。

作者は [Whisperwood Travelers Godot project](https://github.com/Return7-T/whisperwood-travelers)、[web demo](https://whisperwood-travelers.nano-live2d-studio.workers.dev/)、Cayden の[pixel-character Skill](https://github.com/cayden970207/nb3-pixel-character-craft) を案内している。tutorial と合わせて実物の project を確認できるが、2日間という制作期間と品質評価は自己申告として扱う。

## ワークスペースでの意義

既存の AI game prototyping 参照に、art 制作と engine への組み込みを結ぶ具体例が加わる。agent の session をまたいで仕様と命名を保つための spec、asset map、task list、progress log は特に再利用しやすい。workspace の prototype では、生成 asset を採用 engine 上で確認し、反復後も scene が遊べることを確かめ、調整対象の feature と screenshot / test を結び付けておく。

## 出典

- X 投稿: https://x.com/Re7_AI/status/2133761292511137960
- リンク先の X 記事: https://x.com/i/article/2133636970459066368
- walkthrough を読むために使用した記事 mirror: https://ai-pulse-lab.com/articles/2026-12-18/%E9%9B%B6%E5%9F%BA%E7%A1%80%E4%B8%A4%E5%A4%A9%E6%90%AD%E5%87%BAhd2d%E6%B8%B8%E6%88%8F-gpt-6-3-astra%E5%9B%9B%E6%AD%A5%E6%B5%81%E7%A8%8B
- Godot project: https://github.com/Return7-T/whisperwood-travelers
- playable demo: https://whisperwood-travelers.nano-live2d-studio.workers.dev/
