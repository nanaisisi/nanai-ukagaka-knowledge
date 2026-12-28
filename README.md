# `nanai-ukagaka-knowledge`

デスクトップマスコット文化・技術体系である **「伺か（Ukagaka）」** に関する一次仕様・SHIORI・ベースウェア・拡張モジュール・開発ツール・ポータル・歴史的アーカイブ資料群を体系的に分類・目録化する、**Obsidian Vault 対応・Open Knowledge Format (OKF v0.3) 準拠**の公開ナレッジベースです。

そのまま **Obsidian の保管庫（Vault）** として開くことで、ノート間の相互リンクやグラフビュー（`Ctrl+G`）、タグ・全文検索を使って資料群を探索できます。

## Obsidian で開く（推奨）

1. 本リポジトリをクローン（または ZIP ダウンロードして展開）します。
   ```bash
   git clone https://github.com/nanaisisi/nanai-ukagaka-knowledge.git
   ```
2. **Obsidian** を起動し、**「フォルダを保管庫として開く（Open folder as vault）」** から展開したフォルダを選択します。
3. [index.md](index.md) を起点にリンクを辿るほか、グラフビュー（`Ctrl+G`）で仕様・ベースウェア・SHIORI・設計ノート間のつながりを俯瞰できます。

> **Obsidian からの編集時のヒント**: `.obsidian/` は `.gitignore` で除外されているため、閲覧や個人カスタマイズはそのまま行えます。ノートを編集・コントリビュートする場合は、OKF v0.3 の相対 Markdown リンク形式を保つため、**設定 → ファイルとリンク →「Wikilink を使用」をオフ** にしておくことを推奨します。

## 目的と収録方針

1. **一次仕様を起点とした正確な目録化**: UKADOC Project・SSP 公式・`ukatech`・各 SHIORI 公式リポジトリ等の一次情報源を中核に整理します。
2. **一次/二次・死活・アーカイブの明示**: 長期運用される伺かエコシステムの特性を踏まえ、各資料に **出典区分（`primary` / `secondary` / `archive`）**・**リンク状態（`active` / `maintenance` / `legacy` / `dead-archived`）**・**アーカイブ参照先** を記録します。
3. **ベースウェア実装とゴースト制作の双方を支援**: 汎用的な伺か資料目録として公開可能な品質を保ちつつ、自作ベースウェア（`nanai-android-mascot` / `nam`）およびゴースト資産（`nanai-ghost`）の開発・互換検証に使う参照マップを併設します。

## 収録内容の偏りに関する注意

本リポジトリはメンテナ個人の調査・開発メモを整理して公開しているため、現時点では以下の偏りがあります。

- **自作リポジトリ・互換ベースウェア観点への偏り**: 汎用的な伺か資料目録を目指しつつも、メンテナ自身の開発プロジェクト（`nam` / `nanai-ghost` および組み込み・Android 向け派生検証計画等）の設計・検証ノートをそのまま同居させているため、自作系リポジトリやベースウェア実装者向けトピックの比率が高くなっています。掲載量や詳細度はエコシステム内での重要度・優劣を示すものではありません。
- **時代・時期の偏り**: 現行の `ukatech`・SSP・主要/新世代 SHIORI・近年の AI/MCP 連携ツール群や、公開アーカイブがまとまっている「うかべん（2006–2017）」の記述が厚い一方、2000 年代〜2010 年代の個人サイト・解説記事・各種 SAORI/PLUGIN・当時の開発文化全般には未調査・未収録の領域が多く残っています。

不足している一次資料や歴史資料の追加、偏りの是正につながる情報提供（Issue / Pull Request）を歓迎します。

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
- **`nam` 系アーキテクチャ＆拡張計画**: [nanai-android-mascot (`nam`)](wiki/entities/nanai-android-mascot.md) / [nanai-ghost](wiki/entities/nanai-ghost.md) / [Baseware Expansion Plan](wiki/synthesis/ukagaka-baseware-expansion-plan.md) / [SHIORI stdio Pipe IPC](wiki/concepts/shiori-out-of-process-stdio-ipc.md)
- **うかべん（`study.shillest.net`）知識ハブ＆全 19 回完全目録**: [Ukaben Thematic Knowledge Hub](wiki/synthesis/ukaben-study-knowledge-hub.md) / [Complete Session Catalog](wiki/sources/ukaben-complete-session-catalog.md)
- **Vault マスターインデックス**: [Master Index](index.md) / [Wiki Directory Index](wiki/index.md)
- **分類体系と目録メタデータ規約**: [Ukagaka Taxonomy & Catalog Schema](wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md)
- **伺か構造層（全体アーキテクチャ）**: [Ukagaka Architecture Layers](wiki/concepts/ukagaka-architecture-layers.md)
- **Vault 目的・方針**: [purpose.md](purpose.md)
- **OKF v0.3 記述規約・運用ガイド**: [GEMINI.md](GEMINI.md) / [AGENTS.md](AGENTS.md)
- **貢献ガイドライン・権利配慮ルール**: [CONTRIBUTING.md](CONTRIBUTING.md)
- **更新履歴（監査ログ）**: [log.md](log.md)

## ライセンス・クレジット・第三者著作物に関する注意

- **本リポジトリ独自の構成・目録メタデータ・要約文**: [クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)（全文は [LICENSE](LICENSE)）のもとで提供します。
- **一次仕様・上流ドキュメントのクレジット**:
  - 本リポジトリで参照・目録化している UKADOC（[ukadoc-spec](https://ukatech.shillest.net/ukadoc-spec/) / [ukadoc-ssp](https://ukatech.shillest.net/ukadoc-ssp/)）は **UKADOC project** により [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) のもとで公開されています（SSP 本体およびヘルプ図版・各 SHIORI 公式文書の権利表記の詳細は [NOTICE.md](NOTICE.md) を参照）。
- **リンク先・参照先の外部資料（第三者著作物）**: 本リポジトリのライセンスは**一切適用されません**。伺か界隈の資料には**無ライセンス（原則 All Rights Reserved）**や独自利用規約の作品が多く含まれるため、本リポジトリには外部本文・画像・スライド・辞書等の転載を含めず、書誌メタデータと URL のみを記録しています。各資料の利用時は必ず配布元・権利者の規約を確認してください。
