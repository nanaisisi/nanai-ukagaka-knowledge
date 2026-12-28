---
title: "Ukagaka Tech Team (ukatech) & SSP Ecosystem"
type: entity
description: "現行の伺か技術標準・ベースウェア（SSP）・UKADOC 仕様書・主要 SHIORI 保守・AI 開発支援（MCP / ukagaka-developer）の中核を担う組織・プロジェクト群。"
created: "2026-12-28"
updated: "2026-12-29"
tags:
  - entity/organization
  - ukagaka/ssp
  - ukagaka/ukatech
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: shillest-ukaben-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-shillest-and-ukaben-survey.md"
  - id: community-ai-tools-mcp-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-community-ai-tools-and-mcp-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:55:00Z"
x-kc-complements:
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/sources/shiori-engines-catalog.md"
  - "/wiki/sources/dev-tools-and-ai-workflows-catalog.md"
aliases:
  - "ukatech"
  - "ばぐとら研究所"
  - "SSP"
---

# Ukagaka Tech Team (`ukatech`) & SSP Ecosystem

現代の伺か（Ukagaka）開発における事実上の技術中枢。**独立伺か研究施設 ばぐとら研究所（SSP 公式）**と **Ukagaka Tech Team (`ukatech`)** が、ベースウェア・仕様書・SHIORI 保守・メタ情報規格・AI 向け検索基盤を一体的に維持している。

## Key Anchors

| Asset | URL | Role |
| :--- | :--- | :--- |
| Shillest Net（親ハブ） | https://shillest.net/ | 各種伺かインフラ・サービスのルートハブ |
| ばぐとら研究所（SSP 公式） | https://ssp.shillest.net/ | 基準ベースウェア SSP の配布元・総合ポータル |
| 伺か開発情報検索 | https://ukadev.shillest.net/ | 伺か開発資料・Tips・Wiki 横断カスタム検索 |
| うかどん（Ukadon） | https://ukadon.shillest.net/ | 伺かコミュニティ向け Mastodon インスタンス |
| うかべん（伺的ソフトウェア勉強会） | https://study.shillest.net/ | 開発者向け勉強会の開催記録・スライド・音声アーカイブ |
| `ukatech` GitHub Organization | https://github.com/ukatech | 仕様書・SHIORI・ツール群のオープンソース管理組織 |
| UKADOC (`ukadoc-spec` / `ukadoc-ssp`) | https://ukatech.shillest.net/ukadoc-spec/ / https://ukatech.shillest.net/ukadoc-ssp/ | 現行仕様書（`ukadoc-spec`）・SSP の使い方ヘルプ（`ukadoc-ssp`）。いずれも UKADOC project による **CC BY 4.0** 公開（`llms.txt` 対応） |
| `ukagaka-doc` MCP | https://ssp.shillest.net/ukadoc/mcp | AI エージェントから一次仕様・各 SHIORI docs を横断検索するリモート MCP サーバー |
| SSP 内蔵 MCP サーバー (`mcp.exe`) | https://ssp.shillest.net/ukadoc/ssphelp/other.html#ssp%E5%86%85%E8%94%B5%E3%81%AEmcp%E3%82%B5%E3%83%BC%E3%83%90 | SSP 同梱の `data\mcp.exe` 経由で AI クライアントから稼働中 SSP を制御する MCP 連携機能 |
| ゴースト検索用リモート MCP | https://buynowforsale.shillest.net/ghosts/mcp | ゴーストキャプターさくら相当のゴースト検索を AI から利用するリモート MCP |
| 里々 / 華和梨 公式保守 | https://github.com/ukatech/satoriya-shiori / https://github.com/ukatech/kawari | `satori-docs`・`kawari-docs` を含む本体・文書保守 |
| `metainfo-standard` | https://github.com/ukatech/metainfo-standard | `.ukagaka/` メタ情報標準規格 |
| `ukagaka-developer` | https://github.com/ukatech/ukagaka-developer | AI 協調制作スキル＆検証スクリプト群 |

## Strategic Importance for This Vault

- **仕様の最終基準**: 本 Vault において仕様の解釈が競合した場合、`ukatech` / UKADOC の一次文書および最新 SSP の実挙動を最優先とする。
- **機械可読性の向上**: `ukadoc-spec` の Markdown 化、`llms.txt` 提供、`ukagaka-doc` MCP、`metainfo-standard` の整備により、人間だけでなく自動化ツールや AI エージェントからも正確に参照しやすい構造へ進化している。

## Rights & License Boundaries

- **UKADOC（`ukadoc-spec` / `ukadoc-ssp`）**: 原著作者クレジットは **UKADOC project**（ライセンス: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)、文書と `scripts/` を含む）。
- **SSP 本体**: 著作権は C.Ponapalt / DOIchan! に帰属する**フリーウェア**（[SSP の基本情報](https://github.com/ukatech/ukadoc-ssp/blob/main/about/ssp.md)）。
- **SSP ヘルプ図版（エミリとテディ）**: 著作権は Emily/Phase4.5 Project（[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)）。

## Related Notes

- [UKG-01: UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md)
- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
- [UKG-03: SHIORI Engines Catalog](../sources/shiori-engines-catalog.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](../sources/dev-tools-and-ai-workflows-catalog.md)
- [Ukaben (study.shillest.net) Thematic Knowledge Hub](../synthesis/ukaben-study-knowledge-hub.md)
