---
title: プロシージャルなワールド生成
last_reviewed: 2026-12-19
status: seed
sources:
  - ../../sources/2026/2026-12-18-maxdkhye-procedural-world-generation.md
---

# プロシージャルなワールド生成

## 基本の考え方

version を付けた少量の rule と seed から world を生成できるようにする。地域の theme や quest の意図など意味の判断が必要なものと、地形値、tile 配置、chunk 境界など決定論的であるべき空間処理を分ける。

## 構成要素

- **連続ノイズ:** Perlin、Simplex などの noise function は近接する位置に関連した値を与える。複数 scale と高度、気温、湿度などの明示的な rule を組み合わせ、地形や地域を作る。
- **局所制約による生成:** Wave Function Collapse は tile を選びながら隣接 rule を伝播する。局所的に正しくても、map 全体の接続性、攻略可能性、よい player experience は保証されない。生成後に全体を検査する。
- **Chunk streaming:** world を読み込み可能な区画に分け、player の近くの chunk を準備する。chunk 境界をまたいでも生成が決定論的であること、load / unload が memory budget に収まることを確認する。
- **意味の設計:** LLM は theme、event、地域制約を提案できる。その出力を保存・検証してから、決定論的な generator に渡す。

## 確認する実装例

出典の投稿は、具体的な調査対象として [WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse)、[FastNoiseLite](https://github.com/Auburn/FastNoiseLite)、[Godot 向け Voxel Tools](https://github.com/Zylann/godot_voxel) を挙げている。採用前に各 repository の現時点の機能と license を確認する。

## 小さな実験

generator の version と parameter を固定し、再現可能な seed、単一の地形 layer、chunk load、簡単な資源配置 rule、到達可能性 check から始める。各 seed について次を確認する。

1. 同じ seed を再実行すると同じ map ができる。
2. 隣接 chunk の境界が一致する。
3. start 位置、exit、必須目標に到達できる。
4. 生成と streaming が frame time と memory の上限内に収まる。

小さな loop で遊べる空間を安定して作れるようになってから world を広げ、意味的な event 生成を加える。map の広さは、発見する価値のある内容の代わりにはならない。

## ワークスペースでの意義

この pattern は今後の game prototype に、生成 map の具体的な acceptance check を与える。また AI model の役割も明確にする。意味と制約の設計を補助し、game 内で実行する geometry は version 管理した algorithm が生成して検査する。

## 関連ページ

- [ai-game-dev](../topics/ai-game-dev.md)
