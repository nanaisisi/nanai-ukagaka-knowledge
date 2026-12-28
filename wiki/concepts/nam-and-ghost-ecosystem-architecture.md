---
title: "nam & nanai-ghost Ecosystem Architecture"
type: concept
description: "nanai-android-mascot（nam）と nanai-ghost を結ぶ、3層仕様ガバナンス・マルチ SHIORI 実行戦略・視覚座標不変条件・SSP 互換ファーストの設計体系。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - concept/architecture
  - ukagaka/ssp
  - ukagaka/shiori
  - ukagaka/baseware
status: stable
sources:
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-29T01:30:00Z"
x-kc-complements:
  - "/wiki/entities/nanai-android-mascot.md"
  - "/wiki/entities/nanai-ghost.md"
  - "/wiki/concepts/shiori-out-of-process-stdio-ipc.md"
  - "/wiki/concepts/ukagaka-cross-baseware-compatibility-pitfalls.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
  - "/wiki/synthesis/ukagaka-baseware-expansion-plan.md"
aliases:
  - "nam・nanai-ghost 設計体系"
  - "Ukagaka Baseware & Ghost Ecosystem"
---

# `nam` & `nanai-ghost` Ecosystem Architecture

## Two-Repository Synergy

[nanai-android-mascot (`nam`)](../entities/nanai-android-mascot.md)（ベースウェア実装）と [nanai-ghost](../entities/nanai-ghost.md)（ゴースト・シェル・ベンチマーク資産）は、**SSP 互換仕様（UKADOC / SHIORI/3.0 / さくらスクリプト / SERIKO）**を共通契約として疎結合に連携する。

```mermaid
flowchart LR
    UKADOC["Official Specs\nukadoc-spec / ukadoc-ssp"] --> SpecMatrix["nam 3-Layer Spec Governance\nverify:spec"]
    GhostRepo["nanai-ghost\nmock_nanai / simple2000 / Bad Apple .nar"] -->|"SHIORI/3.0 + surfaces.txt + .nar"| NAM["nanai-android-mascot (nam)\nWindows First + Android"]
    GhostRepo -->|"Standard Compatibility"| SSP["SSP (Reference Baseware)"]
```

## Core Architectural Patterns

1. **SHIORI 実行の 3 経路統合**:
   - **静的リンク標準**: `satoriya` / `yaya` / `kawari` を `cc`/NDK で静的リンクし、CRT 差異・`dlopen` 依存を回避しつつ LTO 最適化を効かせる。
   - **モダン Rust ネイティブ**: `pasta_shiori` による現代的 DSL + Lua + Android 親和トラック。
   - **レガシー互換隔離**: Windows ではアウトオブプロセス DLL プロキシ（`nam-shiori-host`、x86/x64/ARM64）で CRT 不一致・ABI 差異・クラッシュを隔離（設計背景は [SHIORI Out-of-Process Helper & stdio Pipe IPC](shiori-out-of-process-stdio-ipc.md)）、Android では Google Play DFM / サイドロード `.so` を用いる。
2. **SHIORI 選定マトリクス（`nanai-ghost`）**:
   - 軽量対話・反応系 → **里々（SATORI）**
   - 時間・数値・高フレーム制御（`Bad Apple!!` 等） → **YAYA**
   - 会話＋Lua ロジック＋Android/Rust 親和 → **Pasta**
3. **視覚・座標不変条件**:
   - **ベースウェア側（`nam`）**: `monitor.work_area()` 基準、バルーン Y 軸厳格クランプ（X 自由）、シェル無制限配置＋X/Y 独立スナップ（`Initial` / `Monitor` / `Character`）、ドラッグ追従は `requestAnimationFrame` コアレス。
   - **シェル側（`nanai-ghost`）**: `point.basepos` によるタスクバー接地座標の 0px 固定、`bindgroup` による着せ替えモジュール設計、32-bit RGBA PNG 出力。
4. **3 層仕様ガバナンス**:
   - 内部仕様（`docs/doc/`）× 公式仕様サブモジュール（`docs/ukadoc-spec/`・`docs/ukadoc-ssp/`）× 適合マトリクス（`docs/spec/`）を自動検証（`npm run verify:spec`）で結び、仕様ドリフトを防ぐ。

## Related Notes

- [nanai-android-mascot (nam)](../entities/nanai-android-mascot.md)
- [nanai-ghost](../entities/nanai-ghost.md)
- [SHIORI Out-of-Process Helper & stdio Pipe IPC](shiori-out-of-process-stdio-ipc.md)
- [Ukagaka Architecture Layers](ukagaka-architecture-layers.md)
- [Ukagaka Cross-Baseware Compatibility Pitfalls](ukagaka-cross-baseware-compatibility-pitfalls.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
- [Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md)
