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
| [Ukagaka Cross-Baseware Compatibility Pitfalls](wiki/concepts/ukagaka-cross-baseware-compatibility-pitfalls.md) | `concept/compatibility` | 文字コード・透過優先順位・`surfaces.txt`・HiDPI・非 Windows SAORI 互換の落とし穴と対策。 |
| [Ukagaka Distribution & Community Conventions](wiki/concepts/ukagaka-distribution-and-community-conventions.md) | `concept/conventions` | `.nar`・`updates2.dau`・GitHub Pages 配布・フリーシェル利用規約・AI 協調制作の文化的合意。 |
| [nam & nanai-ghost Ecosystem Architecture](wiki/concepts/nam-and-ghost-ecosystem-architecture.md) | `concept/architecture` | `nam` × `nanai-ghost` の 2 リポジトリ連携、SHIORI 3 経路統合、3 層仕様ガバナンス、視覚・座標不変条件。 |
| [SHIORI Out-of-Process Helper & stdio Pipe IPC](wiki/concepts/shiori-out-of-process-stdio-ipc.md) | `concept/ipc` | Windows CRT ヒープ不一致、`SHIORI4` アロケータ注入 C ABI vs 別プロセス `stdio` パイプ通信、`nam-shiori-host` 実装チェックリスト。 |

---

## 📥 Domain Resource Catalogs (`wiki/sources/`)

| Catalog | Code | Summary |
| :--- | :--- | :--- |
| [UKADOC & ukatech Specifications](wiki/sources/ukadoc-and-ukatech-specifications.md) | `UKG-01` | UKADOC Project・SSP ヘルプ・プロトコル仕様（SHIORI/SAORI/SSTP/FMO/PLUGIN/HEADLINE/MAKOTO）・設定ファイル・`metainfo-standard`・`ukagaka-doc` MCP の一次仕様目録。 |
| [Basewares Catalog](wiki/sources/basewares-catalog.md) | `UKG-02` | SSP・`ninix` 系・`YASSP`・`areka`・`Utatane`・`Ourin`・Ikagaka / Cuttlebone・`Engawa`・`Sumika`・`UKA-droid`・`Nanidroid`・`pono-droid`・`nam` および歴史的 MATERIA / C.R.O.W. / 偽林檎の目録。 |
| [SHIORI Engines Catalog](wiki/sources/shiori-engines-catalog.md) | `UKG-03` | 三大 SHIORI（YAYA / 里々 / 華和梨）・次世代実装（Pasta / 蒼空 / 湊）・歴史的系譜（文 / 美坂）の公式 docs・選定比較。 |
| [Extensions & Visual Assets Catalog](wiki/sources/extensions-and-assets-catalog.md) | `UKG-04` | SAORI/1.0・MAKOTO・PLUGIN/2.0 仕様、`csaori` / `ssu` / `ukadonyu`、シェル・バルーン仕様と `freeshell Wiki*` 目録。 |
| [Dev Tools & AI Workflows Catalog](wiki/sources/dev-tools-and-ai-workflows-catalog.md) | `UKG-05` | さとりすと2・`kosui`・里々内蔵 Lint・`Tama/tamacs`・公式テンプレート（紺野ややめ / ポストと狛犬）・`nanai-ghost`・AI スキル・MCP（`ukagaka-doc` / SSP 内蔵 / ゴースト検索）・公式 `llms.txt`・伺か開発情報検索。 |
| [Portals, Community & Historical Archives](wiki/sources/portals-community-and-archives-catalog.md) | `UKG-06` / `UKG-07` | Shillest Net・ばぐとら研究所・うかどん・うかぼーど・伺か Advent Calendar・うかべん・ゴーストキャプターさくら・うかフィード・ghost-log・GHOST TOWN・英語圏・消失アーカイブ。 |
| [Ukaben Complete Session Catalog (2006–2017)](wiki/sources/ukaben-complete-session-catalog.md) | `UKG-07` | うかべん（`study.shillest.net`）全 19 回（大阪 #0〜#9・横浜 #1〜#9）＋`other/` の書誌メタデータ完全目録。 |

---

## 🏢 Ecosystem Entities (`wiki/entities/`)

| Entity | Category | Key Description |
| :--- | :--- | :--- |
| [Ukagaka Tech Team (ukatech) & SSP Ecosystem](wiki/entities/ukatech-and-ssp-ecosystem.md) | `entity/organization` | ばぐとら研究所・SSP・UKADOC・SHIORI 保守・MCP・`ukagaka-developer` を束ねる現行技術中枢。 |
| [Ukagaka Dream Team](wiki/entities/ukagaka-dream-team.md) | `entity/community` | 英語圏を中心に UKADOC 英訳・YAYA 教材・国際コミュニティ支援を行うハブ。 |
| [YAYA SHIORI Project (`YAYA-shiori`)](wiki/entities/yaya-shiori-project.md) | `entity/organization` | 文（AYA Ver.5）を継承する YAYA 本体・システム辞書・`yaya-docs`・`tama`・紺野ややめを保守する組織。 |
| [Cross-Platform & Alternative Baseware Projects](wiki/entities/cross-platform-baseware-projects.md) | `entity/ecosystem` | Linux/Windows（`ninix` 系・`YASSP`・`areka`）・macOS（`Utatane`・`Ourin`）・Web（`Ikagaka`・`Engawa`・`Sumika`）・Android（`UKA-droid`・`Nanidroid`・`pono-droid`・`nam`）の互換ベースウェア群と周辺系譜。 |
| [nanai-android-mascot (nam)](wiki/entities/nanai-android-mascot.md) | `entity/project` | Rust + Tauri v2 + WASM の Windows First / Android 互換ベースウェア `nam` 本体および Scoop 配布バケットの設計・構成。 |
| [nanai-ghost](wiki/entities/nanai-ghost.md) | `entity/content` | SSP・`nam` 互換リファレンスゴースト（`mock_nanai`）・`simple2000` モジュラーシェル群・`Bad Apple!!` ベンチマーク資産。 |

---

## 🔬 Cross-Cutting Syntheses (`wiki/synthesis/`)

| Synthesis Document | Code / Focus | Highlights |
| :--- | :--- | :--- |
| [Master Resource Catalog](wiki/synthesis/master-resource-catalog.md) | `synthesis/catalog` | 全 95 エントリの横断一覧（安定 ID・一次/二次・死活・アーカイブ・次回監査キュー）。 |
| [nam & nanai-ghost Spec Reference Map](wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md) | `UKG-08` | 互換ベースウェア実装（`nam`）とマルチベースウェア対応ゴースト制作（`nanai-ghost`）の仕様参照・検証マップ。 |
| [Ukagaka Baseware Expansion Plan](wiki/synthesis/ukagaka-baseware-expansion-plan.md) | `synthesis/planning` | 主力 `nam` ＋組み込み厳密 C（`nanai-qtgaka`）＋Android Web ラッパー（`Engawa` / `Ikagaka`）の 4 ライン拡張・比較計画。 |
| [nanai-qtgaka Phase 0 Strict-C Design](wiki/synthesis/nanai-qtgaka-phase0-design.md) | `synthesis/design` | 車両・航空機級 QM/DAL-E 非干渉境界、MISRA C / Power of 10 規約、C11 ABI ヘッダ骨格、極薄 Qt 6 アダプタ設計。 |
| [Android Web-Wrapper Baseware Phase 0 Design](wiki/synthesis/nanai-android-web-wrappers-phase0-design.md) | `synthesis/design` | `Engawa` / `Ikagaka` 上流ライセンス監査、最小 Kotlin 透過 WebView オーバーレイ外殻（`WebViewAssetLoader` / SAF / タッチ貫通）設計と APK 実測。 |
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
| [License (CC BY 4.0)](LICENSE) | `meta/legal` | 独自記述部分の CC BY 4.0 ライセンス全文。 |
| [Third-Party Rights & Attributions Notice](NOTICE.md) | `meta/legal` | UKADOC (CC BY 4.0)・SSP・SHIORI 上流クレジットと外部/無ライセンス資料除外条項。 |
| [Vault Activity Log](log.md) | `meta/audit` | Chronological audit log of repository operations. |
