---
title: "Cross-Platform Baseware Projects (ninix, Ikagaka, Utatane, nam)"
type: entity
description: "Windows 中心で発展した伺か文化を Linux・macOS・Web ブラウザ・Android へ展開する主要オープンソース互換ベースウェア開発群の系譜と役割。"
created: "2026-12-28"
updated: "2026-12-29"
tags:
  - entity/ecosystem
  - ukagaka/baseware
  - ukagaka/cross-platform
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
  at: "2026-12-28T10:25:00Z"
x-kc-complements:
  - "/wiki/sources/basewares-catalog.md"
  - "/wiki/concepts/ukagaka-cross-baseware-compatibility-pitfalls.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
  - "/wiki/entities/nanai-android-mascot.md"
  - "/wiki/synthesis/ukagaka-baseware-expansion-plan.md"
aliases:
  - "クロスプラットフォーム互換ベースウェア群"
  - "ninix / Ikagaka / Utatane"
---

# Cross-Platform Baseware Projects (`ninix`, `Ikagaka`, `Utatane`, `nam`)

伺かの基準実装である SSP（`UKG-02-01`）は Windows を主対象としている。これに対し、Unix/Linux・macOS・Web ブラウザ・Android 上で伺かゴーストを動作させるため、各時代・各プラットフォームで独立した互換ベースウェア開発群が形成されてきた。

## Major Lineages & Active Projects

| Project / Lineage | Target OS / Runtime | Key Repositories | Catalog IDs | Technical Characteristics |
| :--- | :--- | :--- | :--- | :--- |
| **`ninix` 系譜（`ninix-aya` → `ninix-kagari` / `ninixw`）** | Linux / Unix 系（X11 / Wayland） | https://github.com/Tatakinov/ninix-kagari / https://github.com/Tatakinov/ninixw | `UKG-02-02`, `UKG-02-03` | Linux 向け老舗 `ninix-aya` の思想を引き継ぎ、現代 Linux デスクトップ環境向けに保守・再設計されているオープンソース系譜。 |
| **`Ikagaka` / `Cuttlebone`** | Web Browser / Electron | https://github.com/Ikagaka / https://github.com/Ikagaka/cuttlebone | `UKG-02-04`, `UKG-02-05` | Emscripten / WebAssembly 等による SHIORI のブラウザ実行と、DOM/Canvas 描画ライブラリ（Cuttlebone）のモジュール化を開拓。 |
| **`Utatane`（転寝）** | macOS 14+ (Apple Silicon / Intel) | https://github.com/opera7133/Utatane | `UKG-02-10` | 歴史的な偽林檎（`UKG-02-09`）に代わり、現代 macOS で `.nar`・SSTP・HEADLINE・ネイティブ SAORI 互換（`mciaudior` 等）を実現する実装。 |
| **`Engawa` / `pono-droid` (`ukagaka-irono`)** | Web Browser / Android | https://github.com/ukagaka-irono/Engawa / https://github.com/ukagaka-irono/pono-droid | `UKG-02-11`, `UKG-02-12` | モダンブラウザ向け WASM 同梱ベースウェア `Engawa` と、Kotlin ネイティブ Android ベースウェア `pono-droid` の現役プロジェクト群。 |
| **`nanai-android-mascot` (`nam`)** | Android / Windows (Rust + Tauri v2 + WASM) | https://github.com/nanaisisi/nanai-android-mascot | `UKG-02-06`, `UKG-02-13` | SSP 互換ファーストを掲げ、静的リンク SHIORI・DLL プロキシ隔離・Canvas 2D でモバイル/デスクトップ両対応を目指す実装（詳細: [nanai-android-mascot](nanai-android-mascot.md)）。 |

## Shared Engineering Challenges

- **SSP 実挙動との整合**: UKADOC 一次仕様を基準としつつ、既存ゴーストが暗黙に依存する SSP の挙動（文字コードフォールバック、`surfaces.txt` の寛容な解釈、透過優先順位）への追従が鍵となる。
- **ネイティブ DLL 依存の吸収**: Windows 専用 SHIORI/SAORI DLL をそのまま実行できない環境では、オープンソース SHIORI のネイティブ/WASM 組み込みと、定番 SAORI の互換内蔵実装が共通解となっている。

詳細は [Ukagaka Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md) を参照。

## Related Notes

- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
- [Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md)
- [ukatech & SSP Ecosystem](ukatech-and-ssp-ecosystem.md)
- [nanai-android-mascot (nam)](nanai-android-mascot.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
- [Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md)
