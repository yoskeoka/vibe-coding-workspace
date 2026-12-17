---
title: Talos Engine 公式 product pages
source_url: https://talosengine.ai/
source_type: docs
original_language: en
ingested_on: 2026-12-17
status: watch
tags:
  - talos-engine
  - game-engine
  - ai-game-dev
related_pages:
  - ../../wiki/tools/talos-engine.md
  - ../../wiki/tools/godot.md
  - ../../wiki/topics/ai-game-dev.md
---

# Talos Engine 公式 product pages

## 要約

Talos Engine は AI 補助による game / simulation 開発向け engine として紹介されている。公式 site では、coding assistant 用の built-in MCP server、変更の確認と revert ができる editor workflow、playtest / profiling tool、TypeScript scripting、決定論的な replay を説明している。feature index には2D tool、physics、rendering、world building、local network の rollback multiplayer が含まれる。

## 2026-12-17 時点の提供状況

- 公式 site は early beta、招待制としている。FAQ によると editor は Windows 10 / 11 で動作し、Windows / Linux build の export に対応、web export は preview。roadmap では Mac、mobile、console 対応を今後の項目としている。
- feature index では2Dを含む複数の領域が beta と表示される。採用前に、必要な機能ごとの状態を確認する。
- beta は規約に従い商用・非商用とも無料。engine source は公開されておらず、licensing page では別契約で source code への access を提供する場合があるとしている。release や調達の判断前に最新規約を確認する。
- FAQ は、人間が editor で主に作業する場合や、console、大規模 asset store、長い運用実績が必要な場合には、既存 engine の方が安全だとしている。そのため、Talos は Godot の一般的な drop-in replacement とみなすのではなく、評価候補として扱う。

## ワークスペースでの意義

agent による編集・実行・確認の loop を重視する用途で評価できる。Godot と比較するときは、workflow 上の利点と、成熟度、2D feature の状態、platform、source availability、人間の contributor の要件を分けて確認する。

## 出典

- Product site: https://talosengine.ai/
- AI editor と MCP tool: https://talosengine.ai/ai/
- feature と beta 表示: https://talosengine.ai/features/
- FAQ と platform 状況: https://talosengine.ai/faq/
- Licensing: https://talosengine.ai/licensing/
- Roadmap: https://talosengine.ai/roadmap/
