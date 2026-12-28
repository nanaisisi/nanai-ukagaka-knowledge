---
title: "UKG-03: SHIORI Engines Catalog"
type: source-summary
description: "主要三大 SHIORI（YAYA・里々・華和梨）および次世代・モダン実装（Pasta・蒼空・湊）の公式ドキュメント・リポジトリ・選定比較目録。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - ukagaka/shiori
  - ukagaka/yaya
  - ukagaka/satori
  - ukagaka/kawari
  - ukagaka/pasta
  - catalog/ukg-03
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:20:00Z"
x-kc-complements:
  - "/wiki/sources/dev-tools-and-ai-workflows-catalog.md"
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/entities/yaya-shiori-project.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "UKG-03"
  - "SHIORI 目録"
---

# `UKG-03`: SHIORI Engines (Ghost Scripting & AI Middleware)

SHIORI（栞）はベースウェアから受け取ったイベントに対し、さくらスクリプトを返すゴーストの頭脳部である。現行エコシステムは実績ある**三大 SHIORI（YAYA / 里々 / 華和梨）**と、近年台頭する**次世代・モダン SHIORI（Pasta / 蒼空 / 湊）**の 2 層で構成される。

## 1. Major Traditional SHIORI Engines (Actively Maintained)

| ID | Engine | Paradigm / Strength | Primary Docs | Source Repository | Authority | Status | Archive |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-03-01` | **YAYA** (Yet Another AYA) | C 風汎用スクリプト。配列・ハッシュ・正規表現・豊富なシステム関数を備え、高機能ゴーストや SAORI 動作にも対応。 | https://yaya-shiori.github.io/yaya-docs/ | https://github.com/YAYA-shiori/yaya-shiori | `primary` | `active` | - |
| `UKG-03-02` | **YAYA システム辞書 (`yaya-dic`)** | YAYA ゴーストの標準イベント処理基盤。本体とは別に更新管理される。 | https://yaya-shiori.github.io/yaya-docs/ | https://github.com/YAYA-shiori/yaya-dic | `primary` | `active` | - |
| `UKG-03-03` | **里々 (SATORI / `satoriya-shiori`)** | 日本語台本風の簡潔な記法。ランダムトークや会話中心のゴーストに最適。整備班・`ukatech` により継続保守（`lint` 支援等も強化）。 | https://ukatech.shillest.net/satori-docs/ | https://github.com/ukatech/satoriya-shiori | `primary` | `active` | https://github.com/ukatech/satori-docs |
| `UKG-03-04` | **里々Wiki** | コミュニティ定番の里々解説・特殊記号・テンプレート（「ポストと狛犬」等）集約 Wiki。 | https://soliton.sub.jp/satori/ | - | `secondary` | `active` | https://web.archive.org/web/*/https://soliton.sub.jp/satori/ |
| `UKG-03-05` | **華和梨 (KAWARI Phase 9)** | 単語エントリ展開＋インラインスクリプト（KIS）によるプログラマブル準 AI 型。Phase 8 互換および 9.3.1+ で Phase 7 互換対応。 | https://ukatech.shillest.net/kawari-docs/ | https://github.com/ukatech/kawari | `primary` | `active` | - |

## 2. Modern & Next-Generation SHIORI Engines

| ID | Engine | Paradigm / Strength | Primary Docs | Source Repository | Authority | Status | Archive |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-03-06` | **Pasta** | 日本語フレンドリーな Pasta DSL を Lua / LuaJIT へトランスパイル。Rust 連携・クロスプラットフォーム親和性が高い。 | https://ekicyou.github.io/pasta/ | https://github.com/ekicyou/pasta | `primary` | `active` | - |
| `UKG-03-07` | **蒼空 (`aosora-shiori`)** | 里々風の直感的なトーク記法と JavaScript 風の関数記法を融合。VSCode 拡張も整備。 | https://github.com/kanadelab/aosora-shiori | https://github.com/kanadelab/aosora-shiori | `primary` | `active` | - |
| `UKG-03-08` | **湊 (`minato`)** | Rust 製 SHIORI。セリフとロジックを同一ブロックに記述できる設計。 | https://github.com/mizuki-yura/minato | https://github.com/mizuki-yura/minato | `primary` | `active` | - |

## 3. English & Secondary Learning Guides

| ID | Resource | Target Engine | URL | Authority | Status | Archive | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-03-09` | **YAYA Fundamentals** | YAYA | https://github.com/Zichqec/YAYA_Fundamentals | `secondary` | `active` | - | 英語圏コミュニティ（Ukagaka Dream Team 周辺）による YAYA 入門・基礎教材。 |

## 4. Machine-Readable Documentation Notes (LLM / AI Context)

- **YAYA (`yaya-docs`)** と **華和梨 (`kawari-docs`)** は AI・ツール向けに `llms.txt` や生 Markdown 参照導線を整備している。
- **里々 (`satori-docs`)** は `ukatech/satori-docs` に Markdown ソースが公開されており、また **`ukagaka-doc` MCP (`UKG-01-04`)** を通じて `yaya_docs` / `satori_docs` / `kawari_docs` / `aosora_wiki` / `minato_docs` / `pasta_docs` を横断検索できる。

## 5. Historical SHIORI Lineage (Reference Context)

既存ゴーストの保守や互換ベースウェア実装時に遭遇する歴史的 SHIORI 系譜の概要を整理する（新規制作では上記 1・2 節の現行保守系を選択すること）。

| Historical Engine | Era / Origin | Successor / Compatibility Notes |
| :--- | :--- | :--- |
| **文（AYA Ver.5）** | 初期〜2000 年代の代表的汎用スクリプト SHIORI | 開発終了後、**YAYA（Yet Another AYA / `UKG-03-01`）**が後方互換と機能拡張を継承。詳細は [YAYA SHIORI Project](../entities/yaya-shiori-project.md) を参照。 |
| **美坂（Misaka）** | 初期本家 MATERIA 作者系譜の SHIORI | クローズドソースであったため、初期の非 Windows ベースウェア（`ninix-aya` / `Ikagaka` 等）で互換再現の課題となった歴史的処理系。 |
| **華和梨 Phase 7 / Phase 8** | 2000 年代の華和梨旧系列 | 現行の **華和梨 Phase 9（`UKG-03-05`）**が Phase 8 互換および 9.3.1+ で Phase 7 互換（`kawari.ini`）を提供し、段階的移行が可能。 |

## 6. Practical Selection Matrix

| Use Case | Recommended SHIORI | Rationale |
| :--- | :--- | :--- |
| ランダムトーク・日常会話中心の軽量ゴースト | 里々 (SATORI) | 記法が自然文に近く、さとりすと2・テンプレート・`ukagaka-developer` の支援が厚い。 |
| 数値演算・タイマー・複雑な状態機械・ゲーム性 | YAYA | 汎用プログラミング機能・ハッシュ/正規表現・システム関数が充実。 |
| 単語組み合わせ生成・既存 Phase 7/8 資産の保守 | 華和梨 (KAWARI Phase 9) | エントリ展開＋KIS が強力で、Phase 9 系による後方互換・UTF-8 化移行経路がある。 |
| Rust / Lua 統合・モダン開発体験・クロスプラットフォーム | Pasta / 蒼空 / 湊 | 現代的なツールチェーンや DSL 設計を活かした新規制作向け。 |

## Related Notes

- [UKG-01: UKADOC & ukatech Specifications](ukadoc-and-ukatech-specifications.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](dev-tools-and-ai-workflows-catalog.md)
- [YAYA SHIORI Project](../entities/yaya-shiori-project.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
- [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
