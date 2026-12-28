---
title: "UKG-05: Dev Tools, Templates & AI Workflows Catalog"
type: source-summary
description: "辞書エディタ（さとりすと2）・静的検査/検証ツール・AI 協調開発スキル（ukagaka-developer / ukagaka-satori-helper）・MCP サーバー・配布標準の目録。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - ukagaka/tools
  - ukagaka/ai-workflow
  - ukagaka/dev
  - catalog/ukg-05
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: shillest-ukaben-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-shillest-and-ukaben-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T08:15:00Z"
x-kc-complements:
  - "/wiki/sources/shiori-engines-catalog.md"
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "UKG-05"
  - "開発ツール・AI ワークフロー目録"
---

# `UKG-05`: Dev Tools, Templates & AI-Assisted Workflows

現代の伺かゴースト制作は、従来の専用エディタ・テンプレート資産に加えて、CLI ベースの静的辞書検証・試験用 SSP 起動・オンライン MCP 仕様検索・GitHub Actions / GitHub Pages による `.nar`・ネットワーク更新自動化へと進化している。

## 1. Editors & Static Inspection Tools

| ID | Tool | Target | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-05-01` | **さとりすと / さとりすと2** (`Satolist2`) | 里々 (SATORI) | https://github.com/kanadelab/Satolist2 | `primary` | `active` | https://nanachi.sakura.ne.jp/satolist.html | 里々専用統合辞書エディタ。イベント整理・記述補助・テスト起動を支援（解説 Wiki: https://w.atwiki.jp/satolist/）。 |
| `UKG-05-02` | **幸水 (`kosui`)** | 華和梨 (KAWARI) | https://ukatech.shillest.net/kawari-docs/ | `primary` | `active` | https://github.com/ukatech/kawari | 華和梨 Phase 9 向けのコンソール実行・安全モード静的検査（`kosui --check`）ツール。 |
| `UKG-05-03` | **里々内蔵 Lint（`satori.dll` Mc206-1+）** | 里々 (SATORI) | https://ukatech.shillest.net/satori-docs/ | `primary` | `active` | https://github.com/ukatech/satoriya-shiori | 辞書を実行せずに構文誤り・飛び先・関数/単語名の表記揺れを静的検出する機能。 |

## 2. AI-Assisted Development Skills & MCP Infrastructure

| ID | Tool / Skill | Target | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-05-04` | **`ukagaka-developer`** | YAYA / 里々 / 華和梨 Phase 9 | https://github.com/ukatech/ukagaka-developer | `primary` | `active` | - | `ukatech` 提供の AI 協調ゴースト開発スキル＆検証スクリプト群（`doctor` / `check-dic` / `check-shell` / `lint` / 試験用 SSP 起動 / `.nar`・Pages 配布支援）。 |
| `UKG-05-05` | **`ukagaka-satori-helper`** | 里々 (SATORI) | https://github.com/earlduant/ukagaka-satori-helper | `secondary` | `active` | - | 選択肢・メニュー・一覧表示・好感度設計など、里々の発展的処理を支援する第三者スキル（MIT License）。 |
| `UKG-05-06` | **`ukagaka-doc` MCP サーバー** | 全仕様・主要 SHIORI docs | https://ssp.shillest.net/ukadoc/mcp | `primary` | `active` | - | Streamable HTTP MCP。単一語検索＋`source`（`ukadoc`, `ssp_help`, `yaya_docs`, `satori_docs`, `kawari_docs`, `aosora_wiki`, `minato_docs`, `pasta_docs`）絞り込みで仕様推測を排除。 |
| `UKG-05-07` | **伺か開発情報検索** | 公式・非公式開発資料全般 | https://ukadev.shillest.net/ | `primary` | `active` | - | `shillest.net` 提供のカスタム検索サービス。仕様書・Tips・Wiki 等の伺か開発情報を横断検索可能。 |

## 3. Publishing, CI & Authoring Guidelines

- **メタ情報公開 (`metainfo-standard`)**: GitHub や Web 上でゴーストを公開する際は、デフォルトブランチ直下に `.ukagaka/`（`UKG-01-05`）を配置することで、ゴーストキャプターさくら等の Web アプリ連携に対応できる。
- **AI 制作の文化的合意（マナー指針）**:
  - 他者ゴーストの台詞・シェル画像・辞書の流用・言い換え持ち込みを行わない（参照は公開仕様とテンプレート・自作資産に限る）。
  - 生成トークは作者が読んで確認したうえで公開し、無批判な大量生成を避ける。
  - 明示的要求なしに PC 環境へ副作用を与えるタグ（`\![open,...]`・`\![execute,...]`・`\-`・任意ファイル書き込み・未確認 SAORI 実行）を組み込まない。
- **検証の 3 段階**: 1. 静的構文・シェル検査（`check-dic` / `check-shell` / `lint`） → 2. SHIORI 単体評価（イベント応答確認） → 3. 試験用 readonly SSP 起動＋SSTP 送信によるエラーログ・未解釈タグ検証。

## Related Notes

- [UKG-01: UKADOC & ukatech Specifications](ukadoc-and-ukatech-specifications.md)
- [UKG-03: SHIORI Engines Catalog](shiori-engines-catalog.md)
- [ukatech & SSP Ecosystem](../entities/ukatech-and-ssp-ecosystem.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
