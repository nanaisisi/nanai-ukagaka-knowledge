---
title: "Ukagaka Taxonomy & Catalog Schema"
type: concept
description: "伺か資料群の 8 大分類（UKG-01〜UKG-08）と、一次/二次区分・リンク死活・アーカイブ参照を管理する目録メタデータ規約。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - concept/taxonomy
  - ukagaka/catalog
  - meta/schema
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T08:15:00Z"
x-kc-complements:
  - "/wiki/concepts/ukagaka-architecture-layers.md"
  - "/wiki/synthesis/master-resource-catalog.md"
aliases:
  - "伺か資料分類体系"
  - "目録メタデータ規約"
---

# Ukagaka Taxonomy & Catalog Schema

## 1. 8-Domain Classification (`UKG-01` – `UKG-08`)

本 Vault では、伺か（Ukagaka）の資料群を役割・抽象度・保守目的の観点から 8 つの排他的ドメインへ分類する。複数領域に跨る総合サイトは「主目的のドメイン」に 1 件だけ正本登録し、関連ドメインからは相対リンクで参照する。

| Code | Domain Name | Scope | Catalog / Synthesis Note |
| :--- | :--- | :--- | :--- |
| `UKG-01` | コア仕様・プロトコル・設定ファイル | UKADOC、`ukadoc-spec`、SSP ヘルプ、SHIORI/SAORI/MAKOTO/PLUGIN/SSTP 規格、さくらスクリプト、`surfaces.txt`、`descript.txt`、`metainfo-standard`、`ukagaka-doc` MCP | [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md) |
| `UKG-02` | ベースウェア（実行基盤） | SSP、`ninix-kagari` / `ninixw`、Ikagaka / Cuttlebone、`nam`、歴史的 MATERIA / C.R.O.W. / 偽林檎 | [Basewares Catalog](../sources/basewares-catalog.md) |
| `UKG-03` | SHIORI（思考エンジン・辞書処理系） | YAYA、里々（SATORI）、華和梨（KAWARI）、Pasta、蒼空（aosora）、湊（minato）、歴史的系譜 | [SHIORI Engines Catalog](../sources/shiori-engines-catalog.md) |
| `UKG-04` | 拡張モジュール・表現資産 | SAORI/1.0、SAORI over DirectSSTP、MAKOTO、PLUGIN/2.0、シェル（SERIKO / MAYUNA）、バルーン設計資料 | [Extensions & Assets Catalog](../sources/extensions-and-assets-catalog.md) |
| `UKG-05` | 開発ツール・テンプレート・AI 支援 | さとりすと2、`tamacs`、`kosui`、`ukagaka-developer`、`ukagaka-satori-helper`、テンプレート、CI/Pages 配布 | [Dev Tools & AI Workflows Catalog](../sources/dev-tools-and-ai-workflows-catalog.md) |
| `UKG-06` | 配布・検索・ポータル・ニュース・コミュニティ | ばぐとら研究所、ゴーストキャプターさくら、うかフィード、ghost-log、GHOST TOWN / BALLOON TOWN、うかろだ。2nd、Ukagaka Dream Team | [Portals, Community & Archives Catalog](../sources/portals-community-and-archives-catalog.md) |
| `UKG-07` | 歴史・文化・アーカイブ・消失資料保全 | 初期本家（うさださくら / MATERIA）、Disc-2、伺かwiki 過去ログ、Wayback Machine 参照基準、制作マナー・AI ガイドライン | [Portals, Community & Archives Catalog](../sources/portals-community-and-archives-catalog.md) |
| `UKG-08` | 互換実装・検証観点（`nam` & `nanai-ghost`） | 公開可能な粒度でのベースウェア互換実装・ゴースト制作の仕様参照マップと検証観点 | [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md) |

## 2. Controlled Vocabulary for Resource Metadata

伺かエコシステムは 20 年以上の歴史を持ち、公式仕様の現行保守系と個人サイトの過去資産・消失サイトが混在する。そのため、全目録エントリに以下の 3 属性を必須付与する。

### 2.1 `Authority`（出典・一次/二次区分）

| Value | Meaning | Guidance |
| :--- | :--- | :--- |
| `primary` | 公式仕様・標準規格・開発元一次リポジトリ・公式配布サイト | 仕様判断や実装適合の最終根拠（SSOT）として優先参照する。 |
| `secondary` | コミュニティ Wiki・有志解説・翻訳ドキュメント・入門記事・まとめブログ | 学習・実務 TIPS・横断探索に有用。仕様の細部は `primary` で裏取りする。 |
| `archive` | 開発終了済みの歴史的仕様・旧ポータル・過去ログ倉庫・Wayback 退避先 | 互換性の背景理解や歴史調査に使用。新規制作の前提にはしない。 |

### 2.2 `Status`（稼働・リンク死活状態）

| Value | Meaning | Action on Audit |
| :--- | :--- | :--- |
| `active` | 現行稼働・継続保守されている一次または現行コミュニティ資源 | 通常参照可。年次で URL 移転有無を確認。 |
| `maintenance` | 稼働しているが更新頻度が緩やか、または維持モード | 通常参照可。後継プロジェクトがある場合は備考へ明記。 |
| `legacy` | 開発終了済みだが Web サイト・リファレンスは残存している | 歴史的参照として保持し、現行代替（例: SSP / UKADOC）を併記。 |
| `dead-archived` | 本家ドメイン消失・接続不可のため Wayback Machine 等で参照 | 元 URL は記録として残し、`Archive` 列に退避 URL を必ず記載。 |
| `unverified` | 記録時点または長期未確認のため最新死活の再検証が必要 | 次回リンク監査時に疎通確認を行い、適切な状態へ確定させる。 |

### 2.3 `Archive`（退避・ミラー情報）

- Wayback Machine プレフィックス（`https://web.archive.org/web/*/<original-url>`）または公式ミラーリポジトリ（GitHub 等）を記載する。
- GitHub 公式リポジトリや現行公式サイトで特別な退避先が不要な場合は `-` とする。

## 3. Resource ID Convention

[Master Resource Catalog](../synthesis/master-resource-catalog.md) では、各資料へ安定識別子 `UKG-<domain>-<seq>`（例: `UKG-01-01`）を付与する。一度払い出した ID は、サイトが消失しても再利用せず `Status: dead-archived` へ遷移させて履歴を保全する。

## Related Notes

- [Ukagaka Architecture Layers](ukagaka-architecture-layers.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
- [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
