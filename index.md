---
okf_version: "0.3"
title: "Ukagaka Knowledge Vault Index"
description: "Master OKF v0.3 index for nanai-ukagaka-knowledge covering Ukagaka specifications, basewares, SHIORI engines, extensions, tools, portals, historical archives, and compatibility reference maps."
---

# 🗂️ Master Index

Welcome to the **Knowledge Compiler** master index for `nanai-ukagaka-knowledge`. This vault categorizes and catalogs **Ukagaka (伺か)** primary specifications, runtime basewares, SHIORI engines, visual/extension standards, development tools, community portals, and historical archives.

---

## 💡 Core Concepts & Schemas (`wiki/concepts/`)

| Concept | Domain | Key Architecture / Standard |
| :--- | :--- | :--- |
| [Ukagaka Taxonomy & Catalog Schema](wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md) | `concept/taxonomy` | 8 大分類（`UKG-01`〜`UKG-08`）と `Authority` / `Status` / `Archive`・ID 採番規約。 |
| [Ukagaka Architecture Layers](wiki/concepts/ukagaka-architecture-layers.md) | `concept/architecture` | Baseware・SHIORI・SAORI・MAKOTO・PLUGIN・SSTP・Shell・Balloon の疎結合構造モデル。 |

---

## 📥 Domain Resource Catalogs (`wiki/sources/`)

| Catalog | Code | Summary |
| :--- | :--- | :--- |
| [UKADOC & ukatech Specifications](wiki/sources/ukadoc-and-ukatech-specifications.md) | `UKG-01` | UKADOC Project・SSP ヘルプ・プロトコル仕様・設定ファイル・`metainfo-standard`・`ukagaka-doc` MCP の一次仕様目録。 |
| [Basewares Catalog](wiki/sources/basewares-catalog.md) | `UKG-02` | SSP・`ninix-kagari` / `ninixw`・Ikagaka / Cuttlebone・`nam` および歴史的 MATERIA / C.R.O.W. / 偽林檎の目録。 |
| [SHIORI Engines Catalog](wiki/sources/shiori-engines-catalog.md) | `UKG-03` | 三大 SHIORI（YAYA / 里々 / 華和梨）および次世代実装（Pasta / 蒼空 / 湊）の公式 docs・リポジトリ・選定比較。 |
| [Extensions & Visual Assets Catalog](wiki/sources/extensions-and-assets-catalog.md) | `UKG-04` | SAORI/1.0・MAKOTO・PLUGIN/2.0 の拡張規格と、シェル（SERIKO / MAYUNA / RGBA PNG）・バルーン仕様目録。 |
| [Dev Tools & AI Workflows Catalog](wiki/sources/dev-tools-and-ai-workflows-catalog.md) | `UKG-05` | さとりすと2・`kosui`・里々内蔵 Lint・`ukagaka-developer`・`ukagaka-satori-helper`・MCP・伺か開発情報検索。 |
| [Portals, Community & Historical Archives](wiki/sources/portals-community-and-archives-catalog.md) | `UKG-06` / `UKG-07` | Shillest Net・ばぐとら研究所・うかどん・うかべん・ゴーストキャプターさくら・うかフィード・ghost-log・GHOST TOWN・うかろだ。2nd・英語圏・消失アーカイブ。 |
| [Ukaben Complete Session Catalog (2006–2017)](wiki/sources/ukaben-complete-session-catalog.md) | `UKG-07` | うかべん（`study.shillest.net`）全 19 回（大阪 #0〜#9・横浜 #1〜#9）＋`other/` の書誌メタデータ完全目録。 |

---

## 🏢 Ecosystem Entities (`wiki/entities/`)

| Entity | Category | Key Description |
| :--- | :--- | :--- |
| [Ukagaka Tech Team (ukatech) & SSP Ecosystem](wiki/entities/ukatech-and-ssp-ecosystem.md) | `entity/organization` | ばぐとら研究所・SSP・UKADOC・SHIORI 保守・MCP・`ukagaka-developer` を束ねる現行技術中枢。 |
| [Ukagaka Dream Team](wiki/entities/ukagaka-dream-team.md) | `entity/community` | 英語圏を中心に UKADOC 英訳・YAYA 教材・国際コミュニティ支援を行うハブ。 |

---

## 🔬 Cross-Cutting Syntheses (`wiki/synthesis/`)

| Synthesis Document | Code / Focus | Highlights |
| :--- | :--- | :--- |
| [Master Resource Catalog](wiki/synthesis/master-resource-catalog.md) | `synthesis/catalog` | 全 66 エントリの横断一覧（安定 ID・一次/二次・死活・アーカイブ・次回監査キュー）。 |
| [nam & nanai-ghost Spec Reference Map](wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md) | `UKG-08` | 互換ベースウェア実装（`nam`）とマルチベースウェア対応ゴースト制作（`nanai-ghost`）の仕様参照・検証マップ。 |
| [Ukaben (study.shillest.net) Thematic Knowledge Hub](wiki/synthesis/ukaben-study-knowledge-hub.md) | `synthesis/hub` | うかべん全 19 回（2006–2017）の講演資料群を 6 知識クラスタ × `UKG-01`〜`UKG-08` 逆引きへ再編成したハブ索引。 |

---

## 🛠️ Governance & Audit Ledgers

| Ledger | Category | Purpose |
| :--- | :--- | :--- |
| [Vault Teleology & Strategic Anchors](purpose.md) | `meta/teleology` | 収録方針・公開境界・継続保守テーマ。 |
| [Wiki Directory Index](wiki/index.md) | `meta/index` | Frontmatter-free OKF v0.3 §8 progressive-disclosure directory index. |
| [Vault Schema & Compiler Protocol](GEMINI.md) | `meta/schema` | OKF v0.3 フロントマター・目録語彙・リンク不変条件。 |
| [Vault Governance Rules](AGENTS.md) | `meta/governance` | 公開境界・編集不変条件・コミット規約。 |
| [Contributing & Rights Guide](CONTRIBUTING.md) | `meta/governance` | 著作権・無ライセンス資料の扱い・転載禁止・追加手順。 |
| [License & Third-Party Rights Notice](LICENSE) | `meta/legal` | 独自記述部分 CC BY 4.0 と外部/無ライセンス資料除外条項。 |
| [Vault Activity Log](log.md) | `meta/audit` | Chronological audit log of repository operations. |
