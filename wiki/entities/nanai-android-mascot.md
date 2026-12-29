---
title: "nanai-android-mascot (nam)"
type: entity
description: "Android 向けを主目標としつつ Windows First で開発・検証する、Rust + Tauri v2 + WASM 製の伺か・SSP 互換マスコットベースウェアおよび Scoop 配布バケット。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - entity/project
  - rust/tauri
  - ukagaka/baseware
  - platform/android
  - platform/windows
status: stable
sources:
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-29T01:30:00Z"
x-kc-complements:
  - "/wiki/entities/nanai-ghost.md"
  - "/wiki/entities/cross-platform-baseware-projects.md"
  - "/wiki/concepts/nam-and-ghost-ecosystem-architecture.md"
  - "/wiki/concepts/shiori-out-of-process-stdio-ipc.md"
  - "/wiki/sources/basewares-catalog.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
  - "/wiki/synthesis/ukagaka-baseware-expansion-plan.md"
aliases:
  - "nam"
  - "nanai-android-mascot"
  - "nanai-android-mascot-scoop-bucket"
---

# `nanai-android-mascot` (`nam`)

## Overview

- **Repository**: https://github.com/nanaisisi/nanai-android-mascot (`MIT OR Apache-2.0`)
- **Windows Scoop Bucket**: https://github.com/nanaisisi/nanai-android-mascot-scoop-bucket (`Unlicense`)
- **Companion Spec Mirrors**:
  - `doc-nam-spec`: https://github.com/nanaisisi/doc-nam-spec（`main` / `v0.2.2` = リリース版独自仕様、`dev` = 開発中仕様）
  - `doc-ssp-inferred-spec`: https://github.com/nanaisisi/doc-ssp-inferred-spec（旧名 `doc-ssp-spec`。公式 `ukadoc-spec` / `ukadoc-ssp` 未記載挙動の実機検証・推測メモ。非公式）
- **Catalog ID**: `UKG-02-06` (`nam`; Scoop Bucket は本体配布チャネルとして本ノートに記載)

`nanai-android-mascot`（`nam`）は、レガシーな C++ SHIORI DLL・さくらスクリプト・SERIKO・バルーン・`.nar` エコシステムを現代の **Windows および Android** 上で動作させる、SSP 互換ファーストの伺かマスコットベースウェアである。

## Architecture & Workspace Layout

- **技術スタック**: Rust (Edition 2024), Tauri v2, TypeScript, Vite, HTML5 Canvas 2D, WASM (`wasm-bindgen` / `tsify`), 静的リンク C++ SHIORI（`cc`/NDK）, Kotlin Android オーバーレイプラグイン, `tauri-specta`（型付き TS バインディング `ui/bindings.ts`）, `quinn`/`h3`（HTTP/3 QUIC）。
- **主要ワークスペースクレート**:
  - `src-tauri`: アプリ本体・コマンド・ウィンドウ制御
  - `crates/nam-engine`: コアエンジンおよび内蔵・互換 SAORI 群
  - `crates/nam-wasm`: WebView V8 上で動作する WASM バインディング
  - `crates/nam-surface`: サーフェス解析・PNA/クロマキー合成
  - `crates/nam-shiori-vm` / `crates/nam-vfs`: SHIORI VM 抽象・仮想ファイルシステム
  - `crates/tauri-plugin-android-overlay`: Android オーバーレイプラグイン
- **独立クレート**:
  - `crates/nam-shiori-host`: Windows x86/x64/ARM64 向けアウトオブプロセス SHIORI DLL プロキシ
  - `crates/nam-mcp-bridge`: AI エージェント連携向け stdio-to-TCP MCP ブリッジ

## Key Design Invariants

- **SHIORI ハイブリッド実行戦略**: `satoriya` / `yaya` / `kawari` は `cc`/NDK による静的リンクを標準とし、Rust 製 `pasta_shiori` も統合。Windows レガシー DLL は `nam-shiori-host` 経由で隔離実行（背景・注意点は [SHIORI Out-of-Process Helper & stdio Pipe IPC](../concepts/shiori-out-of-process-stdio-ipc.md) を参照）、Android は Google Play DFM およびサイドロード `.so` に対応。
- **ウィンドウ・HiDPI・スナップ不変条件**: `monitor.work_area()` 基準。バルーンは Y 軸のみ厳格クランプ（X 自由）、シェルは境界クランプなしで X/Y 独立スナップ（`Initial` / `Monitor` / `Character`、`Ctrl` で一時無効化）、ドラッグ追従は `requestAnimationFrame` コアレス。
- **3 層仕様ガバナンス**: `docs/doc/`（内部仕様）× `docs/ukadoc-spec/`・`docs/ukadoc-ssp/`（公式サブモジュール）× `docs/spec/`（適合マトリクス）を `npm run verify:spec` で検証。品質ゲートとして `cargo-coupling`（循環 0）・`deslop-please`・Biome を運用。独自仕様は `doc-nam-spec`（`main` = リリース版 / `dev` = 開発版）、非公式の SSP 実機推測・暗黙挙動メモは `doc-ssp-inferred-spec` として独立ミラーする。

## Distribution (Windows Scoop)

```powershell
scoop bucket add nanai-android-mascot https://github.com/nanaisisi/nanai-android-mascot-scoop-bucket
scoop install nanai-android-mascot/nanai-android-mascot
```

## Ecosystem Role & Expansion Lines

- **[nanai-ghost](nanai-ghost.md)**: `mock_nanai` を同梱リファレンス兼テストゴーストとして利用し、`Bad Apple!!` `.nar` で SSP とのベンチマーク比較を行う。
- **[Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md)**: `nam` を現行主力としつつ、独立検証ライン（厳密 C11 組み込み `nanai-qtgaka`、Android Web ラッパー PoC `nanai-engawa-android` / `nanai-ikagaka-android`）と知見を相互還流する。

## Related Notes

- [nanai-ghost](nanai-ghost.md)
- [Cross-Platform Baseware Projects](cross-platform-baseware-projects.md)
- [nam & nanai-ghost Ecosystem Architecture](../concepts/nam-and-ghost-ecosystem-architecture.md)
- [SHIORI Out-of-Process Helper & stdio Pipe IPC](../concepts/shiori-out-of-process-stdio-ipc.md)
- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
- [Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md)
