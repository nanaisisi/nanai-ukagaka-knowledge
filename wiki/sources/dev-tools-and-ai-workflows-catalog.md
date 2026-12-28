---
title: "UKG-05: Dev Tools, Templates & AI Workflows Catalog"
type: source-summary
description: "辞書エディタ（さとりすと2）・静的検査/検証ツール（Tama/tamacs・幸水・里々 Lint）・公式テンプレートゴースト（紺野ややめ・ポストと狛犬）・AI 協調開発スキル・MCP サーバーの目録。"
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
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:20:00Z"
x-kc-complements:
  - "/wiki/sources/shiori-engines-catalog.md"
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/entities/yaya-shiori-project.md"
  - "/wiki/concepts/ukagaka-distribution-and-community-conventions.md"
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
| `UKG-05-08` | **Tama / `tamacs` (`YAYA-shiori/tama`)** | YAYA / AYA5 | https://github.com/YAYA-shiori/tama | `primary` | `active` | - | AYA5/YAYA 用コンソール＆CLI 検証ツール。SSP を起動せずに辞書の静的チェックや SHIORI リクエスト評価を実施可能。 |

## 2. Official Starter Template Ghosts

| ID | Template Ghost | Target SHIORI | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-05-09` | **紺野ややめ (`konnoyayame`)** | YAYA | https://github.com/YAYA-shiori/konnoyayame | `primary` | `active` | - | YAYA 公式代表テンプレートゴースト。標準構成と AI/CLI 検証フロー（`tamacs` 等）に対応。 |
| `UKG-05-10` | **ポストと狛犬 (`POST_and_KOMAINU_V2`)** | 里々 (SATORI) | https://github.com/ukatech/POST_and_KOMAINU_V2 | `primary` | `active` | - | 里々の公式代表サンプル・テンプレートゴースト。UTF-8・Unicode 版 `satori.dll` および最新 SSP 向けに改修保守。 |

## 3. AI-Assisted Development Skills & MCP Infrastructure

| ID | Tool / Skill | Target | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-05-04` | **`ukagaka-developer`** | YAYA / 里々 / 華和梨 Phase 9 | https://github.com/ukatech/ukagaka-developer | `primary` | `active` | - | `ukatech` 提供の AI 協調ゴースト開発スキル＆検証スクリプト群（`doctor` / `check-dic` / `check-shell` / `lint` / 試験用 SSP 起動 / `.nar`・Pages 配布支援）。 |
| `UKG-05-05` | **`ukagaka-satori-helper`** | 里々 (SATORI) | https://github.com/earlduant/ukagaka-satori-helper | `secondary` | `active` | - | 選択肢・メニュー・一覧表示・好感度設計など、里々の発展的処理を支援する第三者スキル（MIT License）。 |
| `UKG-05-06` | **`ukagaka-doc` MCP サーバー** | 全仕様・主要 SHIORI docs | https://ssp.shillest.net/ukadoc/mcp | `primary` | `active` | - | Streamable HTTP MCP。単一語検索＋`source`（`ukadoc`, `ssp_help`, `yaya_docs`, `satori_docs`, `kawari_docs`, `aosora_wiki`, `minato_docs`, `pasta_docs`）絞り込みで仕様推測を排除。 |
| `UKG-05-07` | **伺か開発情報検索** | 公式・非公式開発資料全般 | https://ukadev.shillest.net/ | `primary` | `active` | - | `shillest.net` 提供のカスタム検索サービス。仕様書・Tips・Wiki 等の伺か開発情報を横断検索可能。 |

## 4. Publishing, CI & Authoring Guidelines

配布パッケージ・フリーシェル規約・AI 制作ガイドラインの詳細は [Ukagaka Distribution & Community Conventions](../concepts/ukagaka-distribution-and-community-conventions.md) を参照。

- **メタ情報公開 (`metainfo-standard`)**: GitHub や Web 上でゴーストを公開する際は、デフォルトブランチ直下に `.ukagaka/`（`UKG-01-05`）を配置することで、ゴーストキャプターさくら等の Web アプリ連携に対応できる。
- **検証の 3 段階**: 1. 静的構文・シェル検査（`check-dic` / `check-shell` / `lint` / `tamacs` / `kosui --check`） → 2. SHIORI 単体評価（イベント応答確認） → 3. 試験用 readonly SSP 起動＋SSTP 送信によるエラーログ・未解釈タグ検証。

## Related Notes

- [UKG-01: UKADOC & ukatech Specifications](ukadoc-and-ukatech-specifications.md)
- [UKG-03: SHIORI Engines Catalog](shiori-engines-catalog.md)
- [Distribution & Community Conventions](../concepts/ukagaka-distribution-and-community-conventions.md)
- [ukatech & SSP Ecosystem](../entities/ukatech-and-ssp-ecosystem.md)
- [YAYA SHIORI Project](../entities/yaya-shiori-project.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
