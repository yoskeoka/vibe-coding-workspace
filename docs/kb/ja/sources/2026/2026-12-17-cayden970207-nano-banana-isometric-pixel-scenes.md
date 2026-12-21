---
title: Cayden の Nano Banana 3 等角ピクセル場面 Skill
source_url: https://x.com/Cayden970207/status/2133619534431232369
source_type: post
original_language: zh
ingested_on: 2026-12-19
status: active
tags:
  - pixel-art
  - agent-skill
  - game-assets
  - ai-game-dev
related_pages:
  - ../../wiki/topics/ai-game-dev.md
  - ../../wiki/topics/pixel-art-ui.md
---

# Cayden の Nano Banana 3 等角ピクセル場面 Skill

## 要約

Cayden は Nano Banana 3 と AI coding agent を使い、細部のある2D等角ピクセル場面を作る open-source workflow を公開した。リンク先の長文記事は、一度の画像生成ではなく、段階を分けた制作 pipeline を説明している。

1. 画像生成前に3D greybox を作り、視点、形状、scale、歩行可能範囲、depth、前景の遮蔽を固定する。記事の最新版は Blender を必要としない browser-based Three.js template を説明している。
2. 小さな style seed を先に生成して確認し、場面全体へ広げる前に画風を決める。これにより追加生成にかかる前に方向性を選べる。
3. seed から高解像度の重なり合う tile で場面を広げ、位置合わせと seam 修正を行う。記事は edge protection、dynamic-programming による再縫合、局所的な seam bridging を説明している。
4. 背景を read-only の clean plate として保持し、変更可能な家具を別の binary-alpha patch にする。局所的に asset を変えても床を再描画せずに済む。
5. 場面に合う character sprite、動く pixel water、navigation、occlusion data を加え、engine 向けの layer を export する。

作者の[場面 Skill repository](https://github.com/cayden970207/nb3-pixel-scene-craft) は Antigravity、Claude Code、Cursor、Codex 向けに `npx skills add cayden970207/nb3-pixel-scene-craft` で導入する方法を記載している。関連する[Pixel Barista 集約 repository](https://github.com/cayden970207/pixel-barista) には character、water、その他の pixel-art Skill も分類されている。記事では独自の style template と asset を CC0、script と文書を MIT としているが、再利用時は各 repository の現在の license file を確認する。

## ワークスペースでの意義

再利用できる考え方は、geometry や runtime data を生成 pixel texture から分けることにある。art を磨く前に collision、navigation、scale、occlusion、scene layer を決める。seed の段階確認と局所 patch により、再生成の量と隣接 pixel への影響を抑えられる。作者自身が Skill は未完成で、見た目の確認が必要だとしているため、品質と互換性は保証としてではなく、確認対象の project として扱う。

## 出典

- X 投稿: https://x.com/Cayden970207/status/2133619534431232369
- リンク先の X 記事: https://x.com/i/article/2133593911327334400
- 長文を読むために使用した記事 mirror: https://teapawt.net/Cayden970207/article/2133619534431232369
- Scene Skill repository: https://github.com/cayden970207/nb3-pixel-scene-craft
