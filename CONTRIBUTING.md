# Contributing & Rights Compliance Guide (`CONTRIBUTING.md`)

`nanai-ukagaka-knowledge` への資料追加・リンク死活更新・分類改善を行う際のガイドラインです。本リポジトリは公開運用を前提としており、特に **著作権および無ライセンス資料（All Rights Reserved）への配慮** を最優先不変条件とします。

## 1. Copyright & Unlicensed Material Rules (Mandatory)

伺か界隈の資料（個人サイト・講演スライド・ゴースト・シェル・旧 Wiki 等）には、明示的なオープンライセンスが付与されていない著作物（無ライセンス＝原則 All Rights Reserved）や、独自規約を持つ作品が多数含まれます。貢献時は以下を厳守してください。

1. **書誌メタデータのみを記録する**: 記載してよいのは URL・名称・作者/登壇者表記・公開日・一次/二次区分・リンク状態・公開形式・執筆者自身の言葉による短い概要に限ります。
2. **無断転載・全文引用・ミラーの禁止**: 外部サイトの文章コピペ、講演スライド（PDF/ODP）・音声・動画・画像・ゴースト辞書・`.nar` 本体の格納や内容転記を行わないでください。
3. **ライセンスの誤認・再許諾の禁止**: 無ライセンスの外部資料を「フリー」「自由利用可」と誤記しないでください。外部資料は本リポジトリの [LICENSE](LICENSE)（CC BY 4.0）の対象外です（上流クレジットおよび除外条項の詳細は [NOTICE.md](NOTICE.md) を参照）。
4. **プライバシー・秘匿情報の除外**: ローカル絶対パス、個人環境固有情報、非公開リポジトリ情報、認証情報を一切含めないでください。

## 2. How to Add or Update a Catalog Entry

1. **一次確認を行う**: 追加・更新する URL や仕様は推測で書かず、実際にアクセスまたは一次公式情報で確認する。未確認の項目は `Status: unverified` と明記する。
2. **不変ログへ記録する**: 新規調査・追加バッチは `raw/surveys/YYYY-MM-DD-<slug>.md` に追記する（既存の `raw/` ファイルは編集しない）。
3. **適切なドメインへ登録する**: [Ukagaka Taxonomy & Catalog Schema](wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md) に従い、`UKG-01`〜`UKG-08` の対応するカテゴリ別目録（`wiki/sources/`）および [Master Resource Catalog](wiki/synthesis/master-resource-catalog.md) を更新する。
4. **リンク切れ時の扱い**: 消失した URL は削除せず、`Status` を `dead-archived` へ変更し、`Archive` 列に Wayback Machine 等の退避先 URL を記録する。
5. **インデックスと監査ログの同期**: 新規ノートを追加した場合は [index.md](index.md)・[wiki/index.md](wiki/index.md)・[log.md](log.md) を同期する。

## 3. Formatting & OKF v0.3 Checks

- すべての内部リンクは相対 Markdown リンクを使用する（Obsidian から編集する場合は、**設定 → ファイルとリンク →「Wikilink を使用」をオフ** にすると標準 Markdown リンクが維持されます）。
- Markdown テーブル内で `<br>` などのインライン HTML タグを使用しない。
- `wiki/` 配下のノート（`wiki/index.md` を除く）は [GEMINI.md](GEMINI.md) の OKF v0.3 フロントマター規約に従う。
- エージェント生成・編集ノートに `verified:` を自動付与しない（人間レビュー後にのみ付与）。
