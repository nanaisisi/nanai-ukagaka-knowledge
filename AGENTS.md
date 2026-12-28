# Vault Governance & Agent Maintenance Rules (`AGENTS.md`)

本リポジトリ（`nanai-ukagaka-knowledge`）は、**Open Knowledge Format (OKF v0.3)** に準拠した**公開前提**の伺か資料目録・ナレッジベースである。人間および AI エージェントが協調して保守する際の不変条件を定める。OKF スキーマの詳細は [GEMINI.md](GEMINI.md) を参照すること。

## 1. 公開境界とプライバシー保護

- **完全公開前提**: 本リポジトリは公開運用を前提とする。個人情報、ローカル絶対パス（例: `C:\Users\...` やドライブ直結パス）、認証情報、非公開環境構成（`closed` 情報）を一切記載しない。
- **相対パスの厳守**: リポジトリ内ファイル間のリンクはすべて相対 Markdown リンク（OKF v0.3 準拠）を使用する。
- **他者著作物の尊重**: 外部サイト・他者ゴーストの本文・台詞・画像を無断転載しない。目録には URL・要約・技術的メタデータ・公開仕様への参照のみを記述する。

## 2. 読み取り手順（Progressive Disclosure）

1. [index.md](index.md) と [purpose.md](purpose.md) を読み、対象カテゴリとアンカーノートを特定する。
2. 全体俯瞰には [Master Resource Catalog](wiki/synthesis/master-resource-catalog.md) および [Ukagaka Taxonomy & Catalog Schema](wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md) を参照する。
3. 必要に応じてカテゴリ別目録（`wiki/sources/`）・エンティティ（`wiki/entities/`）・検証マップ（`wiki/synthesis/`）を読む。
4. 調査時の一次確認スナップショットが必要な場合のみ `raw/` を参照する。

## 3. 書き込み・編集の不変条件

1. **`raw/` の不変性**: 既存の `raw/` ファイルは改変・削除しない（新規調査スナップショットや一次資料メモの追加のみ許可）。
2. **OKF v0.3 準拠**: `wiki/` の作成・更新時は [GEMINI.md](GEMINI.md) のフロントマター規約・相対 Markdown リンク・`index.md` / `wiki/index.md` 同期・[log.md](log.md) 追記を守る。
3. **Markdown フォーマット規約**: テーブル内で `<br>` 等のインライン HTML タグを使用しない。また、テーブル内のリンクでパイプ記号をエスケープしない。
4. **URL・仕様の非推測原則**: URL・仕様項目・アーカイブ状況を推測で記述しない。未確認の項目は `unverified` として明示し、確認日を付記する。
5. **信頼ティア保護**: 人間レビュー前のノートに `verified:` を自動付与しない。
6. **破壊操作の禁止**: 既存ノートの削除や履歴書き換え（`git push --force` / `reset --hard`）は所有者の明示承認なしに行わない。

## 4. コミット規約

- 編集前に `git status` を確認し、未コミット作業を上書きしない。
- 意味のある単位でコミットし、AI エージェントが関与した場合は末尾に空行 1 行を挟んで `Co-authored-by:` トレーラーを付与する。
  - 例: `Co-authored-by: Antigravity <noreply@antigravity.google>`
