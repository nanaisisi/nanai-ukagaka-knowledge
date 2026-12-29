---
title: "UKG-02: Basewares Catalog"
type: source-summary
description: "SSP を筆頭に、Linux/Windows（ninix 系・YASSP・areka）・macOS（Utatane・Ourin）・Web（Ikagaka・Engawa・Sumika）・Android（UKA-droid・Nanidroid・pono-droid・nam）および歴史的ベースウェア（MATERIA・C.R.O.W.・偽林檎）の目録。"
created: "2026-12-28"
updated: "2026-12-29"
tags:
  - ukagaka/baseware
  - ukagaka/ssp
  - catalog/ukg-02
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
  at: "2026-12-28T10:20:00Z"
x-kc-complements:
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/entities/cross-platform-baseware-projects.md"
  - "/wiki/concepts/ukagaka-architecture-layers.md"
  - "/wiki/concepts/ukagaka-cross-baseware-compatibility-pitfalls.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
  - "/wiki/entities/nanai-android-mascot.md"
  - "/wiki/synthesis/ukagaka-baseware-expansion-plan.md"
aliases:
  - "UKG-02"
  - "ベースウェア目録"
---

# `UKG-02`: Basewares (Runtime Engines)

ベースウェアは、ゴースト・シェル・バルーン・SHIORI・プラグインを統合実行する本体アプリケーションである。現行の基準実装は **SSP** であり、非 Windows 環境や現代的ランタイムへ展開する実装群と、歴史的系譜に大別される。

> **ID 監査注記（2026-12-29）**: 旧 `UKG-02-13`（`nanai-android-mascot Scoop Bucket`）はベースウェア本体ではなく `UKG-02-06` の Windows パッケージ配布チャネルの重複登録だったため廃止・欠番とし、[nanai-android-mascot](../entities/nanai-android-mascot.md) の配布情報へ統合した。

## 1. Active & Cross-Platform Basewares

| ID | Baseware | Target Platform | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-02-01` | **SSP**（ばぐとら研究所） | Windows（Wine 11 等での動作検証あり） | https://ssp.shillest.net/ | `primary` | `active` | - | 現行デファクトスタンダード。UKADOC 仕様の基準実装で、ほぼすべての現代ゴーストが前提とする。 |
| `UKG-02-02` | **ninix-kagari** | Linux / Unix 系 (Ruby) | https://github.com/Tatakinov/ninix-kagari | `primary` | `maintenance` | - | `ninix-aya` 系譜の Linux 向けオープンソースベースウェア（GPL-2.0）。ばぐとら研究所トップ掲載。 |
| `UKG-02-03` | **ninixw** | Linux / クロスプラットフォーム (Go) | https://github.com/Tatakinov/ninixw | `primary` | `active` | - | `ninix-kagari` の思想を継ぐ Go 製の後継実装プロジェクト（MIT）。 |
| `UKG-02-14` | **YASSP** (`cronfox/YASSP`) | Linux / Windows (Zig + wxWidgets) | https://github.com/cronfox/YASSP | `primary` | `active` | - | *Yet Another SakuraScript Player*（BSD-3-Clause、β）。SSP 互換志向の常駐ベースウェア。SHIORI/3.0・NAR 導入/作成・Explorer・Taromati2 相互運用性検証を備える。 |
| `UKG-02-19` | **areka** (`ekicyou/areka`) | Windows 11 (x64 / arm64, Rust) | https://github.com/ekicyou/areka | `primary` | `active` | - | `pasta` 作者による Windows 向け新世代互換ベースウェア（MIT、α）。WUC/Direct2D/DirectWrite 描画と x86/x64/arm64 補助 exe による 32bit SHIORI 分離実行を実装。 |
| `UKG-02-10` | **Utatane（転寝）** | macOS 14+ (Apple Silicon / Intel, Swift) | https://github.com/opera7133/Utatane | `primary` | `active` | https://dl.wmsci.com/utatane/ | macOS 向けオープンソース互換ベースウェア（MIT）。ばぐとら研究所トップ掲載。`.nar`・SSTP・RSS/HEADLINE・ネイティブ SAORI 互換（`mciaudior` 等）を実装。 |
| `UKG-02-15` | **Ourin（桜鈴）** | macOS (Apple Silicon / Intel, Swift) | https://github.com/eightman999/Ourin | `primary` | `active` | - | ばぐとら研究所トップ掲載の macOS ネイティブ互換ベースウェア（独自コードは Apache-2.0）。Windows 向けゴーストを辞書改変なしで動かすことを目指す。 |
| `UKG-02-04` | **Ikagaka** (`Ikagaka.js`) | Web Browser / Electron | https://github.com/Ikagaka | `primary` | `maintenance` | https://ikagaka.github.io/Ikagaka.demo/ | JavaScript/Web 技術で伺か互換環境を再現するオープンソースプロジェクト群。 |
| `UKG-02-05` | **Cuttlebone** | Web Browser (DOM / Canvas) | https://github.com/Ikagaka/cuttlebone | `primary` | `maintenance` | - | Ikagaka エコシステムで利用されるシェル＆バルーン描画エンジンライブラリ。 |
| `UKG-02-11` | **Engawa** (`ukagaka-irono/Engawa`) | Web Browser (TypeScript + Vite + WASM) | https://github.com/ukagaka-irono/Engawa | `primary` | `active` | - | 伺々彩乃氏によるモダンブラウザ向けベースウェア。ビルド済み WASM SHIORI/SAORI を同梱し、単一 HTML および埋め込み IIFE を出力（`package.json` に MIT 明記）。 |
| `UKG-02-16` | **Sumika（住処）** (`Heyuri/Sumika`) | Web Browser (JavaScript) | https://github.com/Heyuri/Sumika | `primary` | `active` | - | 里々・YAYA/AYA5・華和梨ゴーストを元ファイルのまま通常ブラウザタブ上で動かす静的サイト対応ベースウェア（MIT）。 |
| `UKG-02-17` | **UKA-droid** | Android (Google Play) | https://play.google.com/store/apps/details?id=com.hiro.ukadroid | `primary` | `active` | - | ばぐとら研究所トップ掲載の Android 向け互換ベースウェア。オーバーレイ表示・`.nar` インポート・ML Kit オンデバイス翻訳に対応。 |
| `UKG-02-18` | **Nanidroid** | Android (Google Play) | https://play.google.com/store/apps/details?id=com.cattailsw.nanidroid | `primary` | `maintenance` | - | ばぐとら研究所トップ掲載の老舗 Android 向け互換ベースウェア。 |
| `UKG-02-12` | **pono-droid** (`ukagaka-irono/pono-droid`) | Android (Kotlin ネイティブ) | https://github.com/ukagaka-irono/pono-droid | `primary` | `active` | - | 伺々彩乃氏による Android 向けネイティブ互換ベースウェア（Apache-2.0）。 |
| `UKG-02-06` | **nanai-android-mascot (`nam`)** | Android / Windows (Rust + Tauri v2 + WASM) | https://github.com/nanaisisi/nanai-android-mascot | `primary` | `active` | - | SSP 互換ファーストを掲げ、静的リンク SHIORI・アウトオブプロセス DLL プロキシ・Canvas 2D でモバイル/デスクトップ両対応を目指す実装（Windows Scoop 配布情報は [nanai-android-mascot](../entities/nanai-android-mascot.md) を参照）。 |

## 2. Historical & Legacy Basewares

| ID | Baseware | Era / Platform | URL | Authority | Status | Archive | Historical Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-02-07` | **MATERIA**（うさださくら） | 初期本家 / Windows | https://usada.sakura.vg/ | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/ | 「任意（何か）」〜「伺か」文化の原点となった公式本家ベースウェア。開発終了済み。 |
| `UKG-02-08` | **C.R.O.W.** (`crow`) | 2000 年代 / Windows | http://crow.aqrs.jp/ | `archive` | `legacy` | https://web.archive.org/web/*/http://crow.aqrs.jp/ | 軽量な Windows 向け互換ベースウェア。現在は開発終了だが仕様リファレンスが歴史資料として残る。 |
| `UKG-02-09` | **偽林檎（NiseRingo）** | Mac OS X (Classic/初期 OS X) | http://www.ps.sakura.ne.jp/~phonohawk/ | `archive` | `dead-archived` | https://web.archive.org/web/*/http://www.ps.sakura.ne.jp/~phonohawk/ | macOS 向けの代表的な歴史的オープンソースベースウェア。本家ドメインは DNS 消失確認済み（2026-12-28）。 |

## Compatibility & Selection Notes

- **ゴースト制作の基準**: 現代のゴースト開発・検証は **SSP 最新版**を第一基準とし、他ベースウェア対応を謳う場合は `surfaces.txt` の記述ゆれ・文字コード（UTF-8 vs Shift_JIS）・ネイティブ DLL 依存（SAORI / SHIORI）の差異に注意する。
- **互換ベースウェア開発**: `UKG-01` の UKADOC 仕様と SSP 実挙動の双方を基準にするのが定石である（詳細は [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md) を参照）。

## Related Notes

- [UKG-01: UKADOC & ukatech Specifications](ukadoc-and-ukatech-specifications.md)
- [Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md)
- [ukatech & SSP Ecosystem](../entities/ukatech-and-ssp-ecosystem.md)
- [Cross-Platform Baseware Projects](../entities/cross-platform-baseware-projects.md)
- [nanai-android-mascot (nam)](../entities/nanai-android-mascot.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
- [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
- [Ukagaka Baseware Expansion Plan](../synthesis/ukagaka-baseware-expansion-plan.md)
