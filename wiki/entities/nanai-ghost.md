---
title: "nanai-ghost"
type: entity
description: "SSP および nanai-android-mascot の双方で無改変動作する伺かゴースト・追加シェル群（mock_nanai / simple2000 等）の制作・仕様・ベンチマークリポジトリ。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - entity/content
  - ukagaka/ghost
  - ukagaka/shell
status: stable
sources:
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-29T01:30:00Z"
x-kc-complements:
  - "/wiki/entities/nanai-android-mascot.md"
  - "/wiki/concepts/nam-and-ghost-ecosystem-architecture.md"
  - "/wiki/sources/dev-tools-and-ai-workflows-catalog.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
  - "/wiki/synthesis/ukagaka-baseware-expansion-plan.md"
aliases:
  - "mock_nanai"
  - "simple2000"
---

# `nanai-ghost`

## Overview

- **Repository**: https://github.com/nanaisisi/nanai-ghost
- **Catalog ID**: `UKG-05-15`

`nanai-ghost` は、標準 **SSP** と自作ベースウェア [nanai-android-mascot (`nam`)](nanai-android-mascot.md)（および関連検証ライン）の双方で無改変動作することを前提とした、伺かゴースト・追加シェル・設計文書・画像合成スクリプトのリポジトリである。

## Contents & Assets

| Directory / Doc | Category | Highlights |
| :--- | :--- | :--- |
| `mock_nanai/` | 同梱リファレンスゴースト | `nam` のテスト・同梱用（`\0` `ちぇっか`＋`\1` `てすた`、SATORI Shift_JIS）。`AGENTS.md` / `GHOST.md` で `ukagaka-developer` スキルと連携。 |
| `ai_desktop/` | 追加シェル | SIMPLE 2000 系シェル「AI」（`mock_nanai` 互換サーフェス `0,1,2,10`）。 |
| `simple2000/` | モジュラーシェル・ゴースト 5 種 | `concent`（コンセント/タップ/AC アダプタ `bindgroup`）、`nae`（猫草・エンバク育成 14 段階＋分岐 3 種＋雑草 2 種）、`pc`（UOS 搭載カスタマイズ PC）、`server_rack`（16U サーバーラック）、`terminal`（CRT/フラット/テレタイプ）。 |
| `docs/nae-design.md` | シェル設計規約 | 鉢座標と `point.basepos`（`160, 440`）を通常 `320x440`・イベント `520x440` で完全固定し接地ズレ 0px を実現。 |
| `docs/shiori-comparison.md` | SHIORI 選定指針 | 軽量対話＝里々（SATORI）、時間・数値・高負荷制御＝YAYA、次世代 Rust/Lua/Android 統合＝Pasta。 |
| `docs/bad-apple-ghost-plan.md` | 性能ベンチマーク計画 | 著作権素材を Git へ入れず再現スクリプトで `.nar` を生成し、SSP vs `nam`（Windows/Android）他ベースウェアの描画・フレーム負荷を比較。 |

## Key Invariants

- **SSP 互換ファースト**: ベースウェア独自拡張にロックインせず、標準 SHIORI/3.0・さくらスクリプト・SERIKO・`\![sound,...]` で完結させる。
- **アセット生成パイプライン**: `scripts/build-shell-png.ps1`（PowerShell + ImageMagick）と 32-bit RGBA PNG、`surfaces.txt`（`collisionex` / `bindgroup` / `point.basepos`）で管理。
- **横断テスト資産**: `mock_nanai`（最小疎通）・`simple2000`（実用表示）・`Bad Apple!!` `.nar`（高フレーム負荷）を、SSP・`nam` および [Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md) の各検証ライン共通のテスト対象として活用する。

## Related Notes

- [nanai-android-mascot (nam)](nanai-android-mascot.md)
- [nam & nanai-ghost Ecosystem Architecture](../concepts/nam-and-ghost-ecosystem-architecture.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](../sources/dev-tools-and-ai-workflows-catalog.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
- [Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md)
