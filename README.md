# `nanai-ukagaka-knowledge`

デスクトップマスコット文化・技術体系である **「伺か（Ukagaka）」** に関する一次仕様・SHIORI・ベースウェア・拡張モジュール・開発ツール・ポータル・歴史的アーカイブ資料群を体系的に分類・目録化する、**Open Knowledge Format (OKF v0.3)** 準拠の公開ナレッジベース（Vault）です。

## 目的と収録方針

1. **一次仕様を起点とした正確な目録化**: UKADOC Project・SSP 公式・`ukatech`・各 SHIORI 公式リポジトリ等の一次情報源を中核に整理します。
2. **一次/二次・死活・アーカイブの明示**: 長期運用される伺かエコシステムの特性を踏まえ、各資料に **出典区分（`primary` / `secondary` / `archive`）**・**リンク状態（`active` / `maintenance` / `legacy` / `dead-archived`）**・**アーカイブ参照先** を記録します。
3. **ベースウェア実装とゴースト制作の双方を支援**: 汎用的な伺か資料目録として公開可能な品質を保ちつつ、自作ベースウェア（`nanai-android-mascot` / `nam`）およびゴースト資産（`nanai-ghost`）の開発・互換検証に使う参照マップを併設します。

## 8 大分類（Taxonomy）

| Code | Domain | Primary Catalog / Note |
| :--- | :--- | :--- |
| `UKG-01` | コア仕様・プロトコル・設定ファイル | [UKADOC & ukatech Specifications](wiki/sources/ukadoc-and-ukatech-specifications.md) |
| `UKG-02` | ベースウェア（実行基盤） | [Basewares Catalog](wiki/sources/basewares-catalog.md) |
| `UKG-03` | SHIORI（思考エンジン・辞書処理系） | [SHIORI Engines Catalog](wiki/sources/shiori-engines-catalog.md) |
| `UKG-04` | 拡張モジュール・表現資産（SAORI / MAKOTO / PLUGIN / シェル / バルーン） | [Extensions & Assets Catalog](wiki/sources/extensions-and-assets-catalog.md) |
| `UKG-05` | 開発ツール・テンプレート・AI 支援・ワークフロー | [Dev Tools & AI Workflows Catalog](wiki/sources/dev-tools-and-ai-workflows-catalog.md) |
| `UKG-06` | 配布・検索・ポータル・ニュース・コミュニティ | [Portals, Community & Archives Catalog](wiki/sources/portals-community-and-archives-catalog.md) |
| `UKG-07` | 歴史・文化・アーカイブ・消失資料保全 | [Portals, Community & Archives Catalog](wiki/sources/portals-community-and-archives-catalog.md) |
| `UKG-08` | 互換実装・検証観点（`nam` & `nanai-ghost` 参照マップ） | [nam & nanai-ghost Spec Reference Map](wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md) |

## クイックナビゲーション

- **全資料横断マスター目録**: [Master Resource Catalog](wiki/synthesis/master-resource-catalog.md)
- **Vault マスターインデックス**: [Master Index](index.md) / [Wiki Directory Index](wiki/index.md)
- **分類体系と目録メタデータ規約**: [Ukagaka Taxonomy & Catalog Schema](wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md)
- **伺か構造層（全体アーキテクチャ）**: [Ukagaka Architecture Layers](wiki/concepts/ukagaka-architecture-layers.md)
- **Vault 目的・方針**: [purpose.md](purpose.md)
- **OKF v0.3 記述規約・運用ガイド**: [GEMINI.md](GEMINI.md) / [AGENTS.md](AGENTS.md)
- **更新履歴（監査ログ）**: [log.md](log.md)
