---
title: "Ukagaka Architecture Layers"
type: concept
description: "ベースウェア・SHIORI・SAORI・MAKOTO・PLUGIN・SSTP・シェル・バルーンが疎結合に協調する伺かの構造層モデル。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - concept/architecture
  - ukagaka/protocol
  - ukagaka/overview
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T08:15:00Z"
x-kc-complements:
  - "/wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md"
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "伺かの基本構造"
  - "伺かアーキテクチャ層"
---

# Ukagaka Architecture Layers

伺か（Ukagaka）は、実行本体（ベースウェア）とキャラクターの思考（SHIORI）・見た目（シェル）・吹き出し（バルーン）・外部拡張（SAORI / MAKOTO / PLUGIN / SSTP）を**テキストベースのプロトコルとファイル規約で分離**したプラグイン型デスクトップマスコット基盤である。

## Layered Interaction Model

```mermaid
flowchart TB
    Ext["External Apps / AI / Tools"] -->|SSTP / DirectSSTP| Baseware["Baseware (SSP / ninix / nam)"]
    Plugin["PLUGIN/2.0"] <-->|Event / Script| Baseware
    Baseware -->|SHIORI/3.0 Request| SHIORI["SHIORI Engine (YAYA / SATORI / KAWARI / Pasta / etc.)"]
    SHIORI -->|Sakura Script Response| Makoto["MAKOTO (Translator Filter)"]
    SHIORI <-->|SAORI/1.0| SAORI["SAORI Modules (External DLL / Internal)"]
    Makoto -->|Filtered Sakura Script| Baseware
    Baseware -->|SERIKO / MAYUNA / surfaces.txt| Shell["Shell (Character Images & Collisions)"]
    Baseware -->|descript.txt / balloon*.png| Balloon["Balloon (Speech Bubble UI)"]
```

## Component Responsibilities

| Layer | Role | Primary Spec Anchor | Taxonomy Code |
| :--- | :--- | :--- | :--- |
| **Baseware** | ウィンドウ管理・イベント発生・さくらスクリプト解釈・シェル/バルーン描画・ネットワーク更新 | [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md) / [Basewares Catalog](../sources/basewares-catalog.md) | `UKG-02` |
| **Ghost (`ghost/master/`)** | キャラクターの人格定義・辞書群・`descript.txt`・設定ファイル | [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md) | `UKG-01` |
| **SHIORI** | ベースウェアからのイベント（起動・クリック・撫で・秒時等）を受け、さくらスクリプトを返す思考エンジン | [SHIORI Engines Catalog](../sources/shiori-engines-catalog.md) | `UKG-03` |
| **SAORI** | SHIORI から呼び出される外部機能モジュール（計算・OS 連携・音声・正規表現など） | [Extensions & Assets Catalog](../sources/extensions-and-assets-catalog.md) | `UKG-04` |
| **MAKOTO** | SHIORI 出力のさくらスクリプトや文字列を置換・変換するトランスレータフィルタ | [Extensions & Assets Catalog](../sources/extensions-and-assets-catalog.md) | `UKG-04` |
| **PLUGIN** | ベースウェア自体を拡張し、全ゴースト横断でイベント受信・機能提供を行う常駐プラグイン | [Extensions & Assets Catalog](../sources/extensions-and-assets-catalog.md) | `UKG-04` |
| **Shell (`shell/master/`)** | 立ち絵画像（RGBA PNG / PNA）・`surfaces.txt`・SERIKO アニメーション・MAYUNA 着せ替え・当たり判定 | [Extensions & Assets Catalog](../sources/extensions-and-assets-catalog.md) | `UKG-04` |
| **Balloon** | セリフ表示領域・選択肢描画・スクロール・文字色等を定義する吹き出しスキン | [Extensions & Assets Catalog](../sources/extensions-and-assets-catalog.md) | `UKG-04` |
| **SSTP / DirectSSTP** | 外部アプリケーションからベースウェアへメッセージやさくらスクリプトを送信する通信プロトコル | [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md) | `UKG-01` |
| **Archive & Distribution (`.nar` / `updates2.dau` / `.ukagaka/`)** | 配布パッケージ形式、差分ネットワーク更新、Web アプリ向けメタ情報（`metainfo-standard`） | [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md) | `UKG-01` |

## Why This Separation Matters for Catalog Design

- **多対多の互換性**: 1 つのベースウェアが複数の SHIORI を動かし、1 つのゴーストが複数のシェル・バルーンや複数ベースウェア（SSP / `ninix-kagari` / `nam`）で動作する。
- **仕様の多層性**: プロトコル仕様（`UKG-01`）と処理系固有仕様（`UKG-03`）と実行基盤固有拡張（`UKG-02`）が独立して進化するため、目録上もこれらを明確に分けて管理する必要がある。

## Related Notes

- [Ukagaka Taxonomy & Catalog Schema](ukagaka-taxonomy-and-catalog-schema.md)
- [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md)
- [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
