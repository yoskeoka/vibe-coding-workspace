---
title: プロシージャルなワールド生成
last_reviewed: 2026-12-19
status: seed
sources:
  - ../../sources/2026/2026-12-18-maxdkhye-procedural-world-generation.md
---

# プロシージャルなワールド生成

## 基本の考え方

world を作る rule と seed を保存する。generator に version を付ける。AI model は theme や quest の案を考える手伝いに使う。地形、tile 配置、chunk 境界は固定 code で作る。

## 構成要素

- **ノイズ:** Perlin や Simplex noise は近くの地点に似た値を返す。高度、気温、雨の rule と scale を混ぜ、地形や biome を作る。
- **tile rule:** Wave Function Collapse は隣り合う tile の rule を守って配置する。この rule だけでは map 全体の接続や攻略可能性は分からない。map 全体を test する。
- **chunk:** map を chunk に分ける。player の近くを読み込み、遠い場所を解放する。境界が合うことと memory の上限を確認する。
- **世界の案:** LLM は theme、event、地域 rule を考えられる。案を保存して確認してから generator に渡す。

## 確認する実装例

投稿は具体例として [WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse)、[FastNoiseLite](https://github.com/Auburn/FastNoiseLite)、[Godot 向け Voxel Tools](https://github.com/Zylann/godot_voxel) を挙げている。利用前に現行機能と license を確認する。

## 小さな実験

generator の version と設定を固定する。再現可能な seed を使う。単一地形 layer、chunk load、資源配置 rule、path check から始める。seed ごとに次を確認する。

1. 同じ seed を再実行すると同じ map ができる。
2. 隣接 chunk の境界が一致する。
3. start 位置、exit、必須目標に到達できる。
4. 生成と streaming が frame time と memory の上限内に収まる。

小さな loop で遊べる空間を安定して作れたら、world や event を増やす。広い map にも、見つける価値のある内容が必要である。

## ワークスペースでの意義

この pattern は game prototype に生成 map の check を示す。AI の役割も明確にする。AI は世界の案や rule を考える。version 管理した code が map を作り、game 内で動く形に検査する。

## 関連ページ

- [ai-game-dev](../topics/ai-game-dev.md)
