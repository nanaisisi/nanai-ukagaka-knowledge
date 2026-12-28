---
title: "UKG-02: Basewares Catalog"
type: source-summary
description: "SSP を筆頭に、Linux 向け ninix 系・macOS 向け Utatane・Web 向け Ikagaka・自作クロスプラットフォーム実装 nam・歴史的ベースウェア（MATERIA / C.R.O.W. / 偽林檎）の目録。"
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

## 1. Active & Cross-Platform Basewares

| ID | Baseware | Target Platform | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-02-01` | **SSP**（ばぐとら研究所） | Windows（Wine 経由での利用事例あり） | https://ssp.shillest.net/ | `primary` | `active` | - | 現行デファクトスタンダード。UKADOC 仕様の基準実装で、ほぼすべての現代ゴーストが前提とする。 |
| `UKG-02-02` | **ninix-kagari** | Linux / Unix 系 | https://github.com/Tatakinov/ninix-kagari | `primary` | `maintenance` | - | `ninix-aya` 系譜の Linux 向けオープンソースベースウェア。 |
| `UKG-02-03` | **ninixw** | Linux / クロスプラットフォーム | https://github.com/Tatakinov/ninixw | `primary` | `active` | - | `ninix-kagari` の系譜を継ぐ後継実装プロジェクト。 |
| `UKG-02-04` | **Ikagaka** (`Ikagaka.js`) | Web Browser / Electron | https://github.com/Ikagaka | `primary` | `maintenance` | https://ikagaka.github.io/Ikagaka.demo/ | JavaScript/Web 技術で伺か互換環境を再現するオープンソースプロジェクト群。 |
| `UKG-02-05` | **Cuttlebone** | Web Browser (DOM / Canvas) | https://github.com/Ikagaka/cuttlebone | `primary` | `maintenance` | - | Ikagaka エコシステムで利用されるシェル＆バルーン描画エンジンライブラリ。 |
| `UKG-02-06` | **nanai-android-mascot (`nam`)** | Android / Windows (Rust + Tauri v2 + WASM) | https://github.com/nanaisisi/nanai-android-mascot | `primary` | `active` | https://github.com/nanaisisi/nanai-android-mascot-scoop-bucket | SSP 互換ファーストを掲げ、静的リンク SHIORI・アウトオブプロセス DLL プロキシ・Canvas 2D でモバイル/デスクトップ両対応を目指す実装（詳細: [nanai-android-mascot](../entities/nanai-android-mascot.md)）。 |
| `UKG-02-10` | **Utatane（転寝）** | macOS 14+ (Apple Silicon / Intel) | https://github.com/opera7133/Utatane | `primary` | `active` | https://dl.wmsci.com/utatane/ | macOS 向けのオープンソース互換ベースウェア。`.nar` 読み込み、SSTP、RSS/HEADLINE、ネイティブ SAORI 互換（`mciaudior` 等）を実装。 |
| `UKG-02-11` | **Engawa** (`ukagaka-irono/Engawa`) | Web Browser (TypeScript + Vite + WASM) | https://github.com/ukagaka-irono/Engawa | `primary` | `active` | - | 伺々彩乃氏によるモダンブラウザ向けベースウェア。ビルド済み WASM SHIORI/SAORI を同梱し、単一 HTML および埋め込み IIFE を出力（`package.json` に MIT 明記）。 |
| `UKG-02-12` | **pono-droid** (`ukagaka-irono/pono-droid`) | Android (Kotlin ネイティブ) | https://github.com/ukagaka-irono/pono-droid | `primary` | `active` | - | 伺々彩乃氏による Android 向けネイティブ互換ベースウェア（Apache-2.0）。 |
| `UKG-02-13` | **nanai-android-mascot Scoop Bucket** | Windows (Scoop 配布) | https://github.com/nanaisisi/nanai-android-mascot-scoop-bucket | `primary` | `active` | - | `nam`（`nanai-android-mascot`）および関連ツール向け公式 Windows Scoop 配布バケット（Unlicense）。 |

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
