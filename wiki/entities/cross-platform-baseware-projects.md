---
title: "Cross-Platform & Alternative Baseware Projects"
type: entity
description: "Windows/SSP 中心で発展した伺か文化を Linux・macOS・Web ブラウザ・Android・次世代 Windows ランタイムへ展開する主要互換ベースウェア群と周辺系譜。"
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
  - id: baseware-expansion-audit-2026-12-29
    resource: "/raw/surveys/2026-12-29-baseware-catalog-expansion-and-ukg-02-13-audit.md"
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
  - "Cross-Platform Baseware Projects (ninix, Ikagaka, Utatane, nam)"
  - "クロスプラットフォーム互換ベースウェア群"
  - "ninix / YASSP / Ourin / Utatane / Ikagaka / Sumika / Engawa / UKA-droid / areka"
---

# Cross-Platform & Alternative Baseware Projects

伺かの基準実装である SSP（`UKG-02-01`）は Windows を主対象としている。これに対し、Linux/Unix・macOS・Web ブラウザ・Android、さらに次世代 Windows ネイティブ環境で既存ゴーストを動作させるため、各時代・各プラットフォームで独立した互換ベースウェア開発群が形成されてきた。

## 1. Linux & Cross-Platform Desktop

| Project / Lineage | Target OS / Runtime | Key Repositories | Catalog IDs | Technical Characteristics |
| :--- | :--- | :--- | :--- | :--- |
| **`ninix` 系譜（`ninix-aya` → `ninix-kagari` / `ninixw`）** | Linux / Unix 系（Ruby / Go） | https://github.com/Tatakinov/ninix-kagari / https://github.com/Tatakinov/ninixw | `UKG-02-02`, `UKG-02-03` | Linux 向け老舗 `ninix-aya` の思想を引き継ぎ、`ninix-kagari`（Ruby、ばぐとら研究所掲載）および Go 製後継 `ninixw` として保守・再設計されているオープンソース系譜。 |
| **`YASSP`** (`cronfox/YASSP`) | Linux / Windows（Zig + wxWidgets） | https://github.com/cronfox/YASSP | `UKG-02-14` | *Yet Another SakuraScript Player*（BSD-3-Clause、β）。wxGTK / wxMSW ブリッジを用いた SSP 互換志向の常駐ベースウェアで、SHIORI/3.0・NAR 導入/作成・Explorer・Taromati2 相互運用性検証を備える。 |
| **`areka`** (`ekicyou/areka`) | Windows 11 x64 / arm64（Rust + WUC/Direct2D） | https://github.com/ekicyou/areka | `UKG-02-19` | `pasta` 作者による非 SSP 系 Windows 向け新世代互換ベースウェア（MIT、α）。GPU 合成の透過描画と x86/x64/arm64 補助 exe による 32bit SHIORI 分離実行を実装。 |

## 2. macOS Native

| Project / Lineage | Target OS / Runtime | Key Repositories | Catalog IDs | Technical Characteristics |
| :--- | :--- | :--- | :--- | :--- |
| **`Utatane`（転寝）** | macOS 14+ (Apple Silicon / Intel, Swift) | https://github.com/opera7133/Utatane | `UKG-02-10` | 歴史的な偽林檎（`UKG-02-09`）以降の現代 macOS 向け実装（MIT、ばぐとら研究所掲載）。`.nar`・SSTP・RSS/HEADLINE・ネイティブ SAORI 互換（`mciaudior` 等）を実現。 |
| **`Ourin`（桜鈴）** | macOS (Apple Silicon / Intel, Swift) | https://github.com/eightman999/Ourin | `UKG-02-15` | ばぐとら研究所掲載の macOS ネイティブ互換ベースウェア（独自コードは Apache-2.0）。Windows 向けゴーストを辞書改変なしで動かすことを目指す。 |

## 3. Web Browser (Cross-Platform Web Runtimes)

| Project / Lineage | Target OS / Runtime | Key Repositories | Catalog IDs | Technical Characteristics |
| :--- | :--- | :--- | :--- | :--- |
| **`Ikagaka` / `Cuttlebone`** | Web Browser / Electron | https://github.com/Ikagaka / https://github.com/Ikagaka/cuttlebone | `UKG-02-04`, `UKG-02-05` | Emscripten / WebAssembly 等による SHIORI のブラウザ実行と、DOM/Canvas 描画ライブラリ（Cuttlebone）のモジュール化を開拓。 |
| **`Engawa`** (`ukagaka-irono/Engawa`) | Web Browser (TypeScript + Vite + WASM) | https://github.com/ukagaka-irono/Engawa | `UKG-02-11` | モダンブラウザ向け WASM 同梱ベースウェア。単一 HTML や埋め込み IIFE を生成でき、Web サイト上での軽量展開を志向。 |
| **`Sumika`（住処）** (`Heyuri/Sumika`) | Web Browser (JavaScript) | https://github.com/Heyuri/Sumika | `UKG-02-16` | 里々・YAYA/AYA5・華和梨の既存ゴーストを元ファイルのまま通常ブラウザタブで実行できる静的サイト対応ベースウェア（MIT）。 |

## 4. Android & Mobile / Hybrid

| Project / Lineage | Target OS / Runtime | Key Repositories / Distribution | Catalog IDs | Technical Characteristics |
| :--- | :--- | :--- | :--- | :--- |
| **`UKA-droid`** | Android | https://play.google.com/store/apps/details?id=com.hiro.ukadroid | `UKG-02-17` | ばぐとら研究所掲載の Android 向け互換ベースウェア。オーバーレイ常駐・`.nar` インポート・ML Kit オンデバイス翻訳に対応。 |
| **`Nanidroid`** | Android | https://play.google.com/store/apps/details?id=com.cattailsw.nanidroid | `UKG-02-18` | ばぐとら研究所掲載の老舗 Android 向け互換ベースウェア。モバイル展開の先駆け的存在。 |
| **`pono-droid`** (`ukagaka-irono/pono-droid`) | Android (Kotlin ネイティブ) | https://github.com/ukagaka-irono/pono-droid | `UKG-02-12` | `Engawa` 同作者による Android 向け Kotlin ネイティブ互換ベースウェア（Apache-2.0）。 |
| **`nanai-android-mascot` (`nam`)** | Android / Windows (Rust + Tauri v2 + WASM) | https://github.com/nanaisisi/nanai-android-mascot | `UKG-02-06` | SSP 互換ファーストを掲げ、静的リンク SHIORI・DLL プロキシ隔離・Canvas 2D でモバイル/デスクトップ両対応を目指す実装（詳細: [nanai-android-mascot](nanai-android-mascot.md)）。 |

## 5. Compatibility Layers, Historical Rebuilds & Spiritual Successors

既存の伺か互換ベースウェア（`UKG-02`）とは位置づけが異なるが、非 Windows 運用や設計比較の文脈で重要となる周辺系譜は以下の通りである。

- **SSP on Wine**: ばぐとら研究所（`UKG-02-01`）は公式に Wine 互換環境（Wine 10 以外・Wine 11 検証済、Wayland での移動時の補足あり）での動作情報を案内しており、Linux/macOS 上で完全な Windows DLL 互換を要する場合の実務解となっている。
- **佇か（`tatazuka`）**（https://github.com/AideaHandesen-dvs/tatazuka 、MIT）: Linux の X11/Wayland 透過ウィンドウ差異を回避するため、Node.js 標準のみの WebSocket サーバーとブラウザ端末（VRM / CSS フォールバック、独自 `protocol v0`）に分離した「伺かの精神的後継」。既存 `.nar` / SHIORI 互換ベースウェアではないが、非 Windows 描画アーキテクチャの対照事例として参照価値が高い。
- **UkagakaW**（https://github.com/GrayNekoBean/UkagakaW 、C++ / GPL-3.0）: 2020 年頃まで開発されていた非公式再実装プロジェクト。

## Shared Engineering Challenges

- **SSP 実挙動との整合**: UKADOC 一次仕様を基準としつつ、既存ゴーストが暗黙に依存する SSP の挙動（文字コードフォールバック、`surfaces.txt` の寛容な解釈、透過優先順位）への追従が鍵となる。
- **ネイティブ DLL 依存の吸収**: Windows 専用 SHIORI/SAORI DLL をそのまま実行できない環境では、オープンソース SHIORI のネイティブ/WASM 組み込みと、定番 SAORI の互換内蔵実装が共通解となっている。Windows 64bit 環境でも 32bit SHIORI 実行には補助プロセス分離（`areka` や `nam` の out-of-process host）が採用されている。

詳細は [Ukagaka Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md) を参照。

## Related Notes

- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
- [Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md)
- [ukatech & SSP Ecosystem](ukatech-and-ssp-ecosystem.md)
- [nanai-android-mascot (nam)](nanai-android-mascot.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
- [Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md)
