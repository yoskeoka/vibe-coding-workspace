---
title: Godot
last_reviewed: 2026-12-20
status: seed
sources:
  - ../../sources/2026/2026-03-18-classmethod-godot-codex-three-themes.md
  - ../../sources/2026/2026-12-17-sean-pinnock-talos-engine-launch.md
  - ../../sources/2026/2026-12-17-talos-engine-official-site.md
  - ../../sources/2026/2026-12-20-maxdkhye-godot-mcp-native.md
---

# Godot

## 現在のシグナル

Godot は runtime engine としてだけでなく、gameplay code と editor extension を横断して AI 補助の検証を行える共通環境として有用である。

## メモ

- 今のところ最も強い KB signal は、`Godot 4.6.1` と `Codex` を 2D action、小規模 multiplayer、`EditorPlugin` tooling に適用した Classmethod の比較記事である。
- この比較における Godot の価値は、操作感が重要な runtime task と editor UX task の両方を、ひとつの toolchain で試せる点にある。
- AI が生成した first pass は動く土台として十分強いが、難所は依然として人間が確認する側に残る。movement feel、synchronization correctness、editor usability の粗さがそれに当たる。
- `Multiplayer Bomber Demo`、`EditorPlugin`、`GraphEdit` は今後の Godot 実験でも useful retrieval anchor になる。
- [Talos Engine](talos-engine.md) は、AI agent が編集や test の多くを担う場合に比較できる候補である。early beta、2D feature の成熟度、対応 target、license を比較し、ローンチ投稿の速度・networking 数値は作者自身の test 報告として扱う。

- Godot-MCP-Native は、Godot native MCP server、CLI、skill を説明する community plugin 候補である。agent を project file や editor operation に接続する前に、対応 engine version と operation permission を確認する。

## 関連ページ

- [ai-game-dev](../topics/ai-game-dev.md)
- [talos-engine](talos-engine.md)
