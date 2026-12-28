---
title: "UKG-08: nam & nanai-ghost Specification Reference & Verification Map"
type: synthesis
description: "SSP 互換ベースウェア実装（nanai-android-mascot / nam）とマルチベースウェア対応ゴースト制作（nanai-ghost）において参照すべき一次仕様と検証観点の対応表。"
created: "2026-12-28"
updated: "2026-12-29"
tags:
  - synthesis/verification
  - ukagaka/compatibility
  - ukagaka/baseware
  - ukagaka/ghost
  - catalog/ukg-08
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:30:00Z"
x-kc-complements:
  - "/wiki/concepts/ukagaka-architecture-layers.md"
  - "/wiki/concepts/ukagaka-cross-baseware-compatibility-pitfalls.md"
  - "/wiki/concepts/ukagaka-distribution-and-community-conventions.md"
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/sources/basewares-catalog.md"
  - "/wiki/sources/shiori-engines-catalog.md"
  - "/wiki/synthesis/master-resource-catalog.md"
  - "/wiki/entities/nanai-android-mascot.md"
  - "/wiki/entities/nanai-ghost.md"
  - "/wiki/concepts/nam-and-ghost-ecosystem-architecture.md"
  - "/wiki/concepts/shiori-out-of-process-stdio-ipc.md"
  - "/wiki/synthesis/ukagaka-baseware-expansion-plan.md"
aliases:
  - "UKG-08"
  - "nam・nanai-ghost 仕様参照マップ"
---

# `UKG-08`: `nam` & `nanai-ghost` Specification Reference & Verification Map

本ノートは、公開可能な一般技術観点として、**互換ベースウェア側（`nanai-android-mascot` / `nam`）**と**ゴースト・シェル制作側（`nanai-ghost`）**の双方が SSP 互換性を維持するために参照すべき一次仕様（`UKG-01`〜`UKG-05`）および検証観点を対応付けたものである。

## 1. Baseware Implementation Track (`nam` Perspective)

互換ベースウェアの設計・適合検証では、UKADOC 仕様と最新 SSP の実挙動を基準契約とする。

| Subsystem | Primary Spec IDs | Key Verification Points |
| :--- | :--- | :--- |
| **SHIORI/3.0 & Multi-SHIORI Execution** | `UKG-01-07`, `UKG-01-08`, `UKG-01-09`, `UKG-01-13`, `UKG-03-01`–`UKG-03-08` | `Charset`（UTF-8 / Shift_JIS）変換、`Reference0..N` の順序と空値扱い、静的リンク SHIORI（YAYA / 里々 / 華和梨 / Pasta）と外部 DLL プロキシ隔離の透過性。 |
| **Sakura Script Parser & State Machine** | `UKG-01-06`, `UKG-01-12` | `\0`/`\1`/`\p[n]` スコープ切替、`\s[n]`、`\_q`、`\q[...]`、`\![...]`、`\w`、`\_w`、`%property[...]` のエスケープと解釈順序。 |
| **Shell Rendering (`surfaces.txt` / SERIKO / MAYUNA)** | `UKG-01-15`, `UKG-01-16`, `UKG-04-04`, `UKG-04-05` | 32bit RGBA PNG・PNA マスク・左上ピクセルクロマキーの透過合成、`element` 重畳、`animation*.interval`、`bindgroup` 着せ替え、`collision` / `collisionex`、`point.basepos` 基準配置。 |
| **Balloon & Window Layout** | `UKG-01-17`, `UKG-04-06` | `work_area` 基準配置、バルーンのテキスト矩形・選択肢描画・クランプ、HiDPI スケーリング、シェルとの相対オフセット追従。 |
| **SAORI / MAKOTO / FMO / SSTP / Archive** | `UKG-01-10`, `UKG-01-11`, `UKG-01-18`, `UKG-01-19`, `UKG-01-22`–`UKG-01-25`, `UKG-04-01`–`UKG-04-03`, `UKG-04-08`, `UKG-04-09` | `internal_*` / `ssu` 互換 SAORI、FMO/Mutex・SSTP 受信と未解釈タグ通知、PLUGIN/HEADLINE/MAKOTO 拡張境界、`.nar` 展開・`install.txt`・`updates2.dau` 差分更新。 |

## 2. Ghost & Shell Authoring Track (`nanai-ghost` Perspective)

SSP と `nam` の双方で無改変動作させるゴースト・シェル資産（例: リファレンスゴースト、モジュラーシェル、性能ベンチマーク用 `.nar`）の制作観点。

| Authoring Area | Primary Spec IDs | Authoring & Portability Checkpoints |
| :--- | :--- | :--- |
| **SSP Compatibility First** | `UKG-01-01`, `UKG-01-06`, `UKG-01-07`, `UKG-01-14` | ベースウェア独自拡張にロックインせず、標準 SHIORI/3.0・さくらスクリプト・SERIKO で完結させる。 |
| **SHIORI Selection & Encoding** | `UKG-03-01`, `UKG-03-03`, `UKG-03-05`, `UKG-03-06` | 軽量会話＝里々、高頻度数値/時間制御＝YAYA、モダン Rust/Lua 統合＝Pasta 等を用途選定。`descript.txt` と辞書の文字コード（UTF-8 / Shift_JIS）を厳密一致させる。 |
| **Shell Geometry & Modular Assets** | `UKG-01-15`, `UKG-01-16`, `UKG-04-04` | 32bit RGBA PNG 出力、`point.basepos` による接地座標固定（サイズ違いサーフェス切替時の 0px ズレ防止）、`bindgroup` のモジュール分割、`collisionex` 定義。 |
| **Automated Validation & Distribution** | `UKG-01-04`, `UKG-01-05`, `UKG-01-18`, `UKG-01-19`, `UKG-05-04` | 静的辞書/シェル検証・試験用 readonly SSP でのエラーログ確認（未解釈タグ 0 件）・`.nar` 生成・`updates2.dau`・公開時の `.ukagaka/` (`metainfo-standard`) 付与。 |

## 3. Recommended Lookup Workflow During Development

1. 仕様が曖昧なタグ・イベント・設定項目に遭遇したら、推測で実装・記述せず **`ukagaka-doc` MCP (`UKG-01-04`)** または **`ukadoc-spec` (`UKG-01-02`)** を一次確認する。
2. SHIORI 固有挙動は各公式ドキュメント（`UKG-03-01` / `UKG-03-03` / `UKG-03-05` / `UKG-03-06`）を確認し、必要に応じて単体評価ツールや `kosui` / `satori.dll` Lint で検証する。
3. ベースウェア間の挙動差（SSP vs `nam` / `ninixw` 等）が見つかった場合は、仕様書側の記述と SSP 実挙動を切り分け、リファレンスゴースト上の再現ケースへ落とし込む。
4. 公式ドキュメントに明記されない SSP 実機検証・推測メモは、一次仕様（`ukadoc-spec` / `ukadoc-ssp`）とは分離した非公式ノート（[doc-ssp-inferred-spec](https://github.com/nanaisisi/doc-ssp-inferred-spec)）として管理し、`nam` 独自仕様（[doc-nam-spec](https://github.com/nanaisisi/doc-nam-spec)）と混在させない。

## Related Notes

- [Ukagaka Architecture Layers](../concepts/ukagaka-architecture-layers.md)
- [Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md)
- [Distribution & Community Conventions](../concepts/ukagaka-distribution-and-community-conventions.md)
- [UKG-01: UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md)
- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
- [UKG-03: SHIORI Engines Catalog](../sources/shiori-engines-catalog.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](../sources/dev-tools-and-ai-workflows-catalog.md)
- [Cross-Platform Baseware Projects](../entities/cross-platform-baseware-projects.md)
- [nanai-android-mascot (nam)](../entities/nanai-android-mascot.md)
- [nanai-ghost](../entities/nanai-ghost.md)
- [nam & nanai-ghost Ecosystem Architecture](../concepts/nam-and-ghost-ecosystem-architecture.md)
- [SHIORI Out-of-Process Helper & stdio Pipe IPC](../concepts/shiori-out-of-process-stdio-ipc.md)
- [Ukagaka Baseware Expansion Plan](ukagaka-baseware-expansion-plan.md)
- [nanai-qtgaka Phase 0 Architecture & Strict-C Design Specification](nanai-qtgaka-phase0-design.md)
- [Android Web-Wrapper Baseware Phase 0 Design](nanai-android-web-wrappers-phase0-design.md)
- [Master Resource Catalog](master-resource-catalog.md)
