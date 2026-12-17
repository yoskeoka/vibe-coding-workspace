---
title: Talos Engine
last_reviewed: 2026-12-17
status: watch
sources:
  - ../../sources/2026/2026-12-17-sean-pinnock-talos-engine-launch.md
  - ../../sources/2026/2026-12-17-talos-engine-official-site.md
---

# Talos Engine

## 現在のシグナル

AI agent が編集と test の多くを担う game 開発向けの、watch 段階の engine 候補である。built-in の agent interface と、短く再現可能な edit-test-inspect loop を特徴としている。

## メモ

- ローンチ投稿では、決定論的な simulation と入力 replay、実行中の編集、CPU 上での複数 headless instance、gameplay state の確認や profiling を行う Argus tool を説明している。投稿中の性能・規模の数値は作者自身の報告として扱い、独立検証済み benchmark とはみなさない。
- 公式 product page では MCP 接続の assistant workflow、TypeScript scripting、自動 playtest と profiling を説明している。2026-12-17 時点の feature index では2Dは beta 表示。
- 同日時点で招待制の early beta。editor は Windows で動作し、Windows / Linux への export が可能、web export は preview。source は公開されていない。
- 公式 FAQ 自身が、人間による editor 作業が中心の場合や、console、大規模 asset store、長い運用実績が必要な場合は既存 engine を推奨している。Godot と比較する際は、これらの要件を明示しておく。

## 評価の観点

- 小さな代表 task を選び、setup、edit-test の待ち時間、debug evidence、agent の作業量を Godot の同じ task と比較する。
- 必要な2D、multiplayer、export feature の成熟度を確認する。beta 表示や対応 platform は変わる。
- shipped project で採用する前に access、platform、license 条件を再確認する。

## 関連ページ

- [godot](godot.md)
- [ai-game-dev](../topics/ai-game-dev.md)
