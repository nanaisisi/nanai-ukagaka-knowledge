---
title: "Ukagaka Distribution & Community Conventions"
type: concept
description: "伺かエコシステムにおける .nar 配布・ネットワーク更新・GitHub Pages 公開・フリーシェル/バルーン利用規約・AI 協調制作の文化的合意を整理した概念ノート。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - concept/conventions
  - ukagaka/distribution
  - ukagaka/community
  - ukagaka/governance
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:25:00Z"
x-kc-complements:
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/sources/extensions-and-assets-catalog.md"
  - "/wiki/sources/dev-tools-and-ai-workflows-catalog.md"
  - "/wiki/sources/portals-community-and-archives-catalog.md"
aliases:
  - "伺か配布慣習・コミュニティ規約"
  - "フリーシェル・AI 制作ガイドライン"
---

# Ukagaka Distribution & Community Conventions

伺かは中央集権ストアを持たず、作者の個人サイト・アップローダー・GitHub による分散配布と、長年のコミュニティ慣習（`readme.txt`・利用規約・クレジット表記）によって維持されてきた文化圏である。技術仕様と合わせて以下の運用慣習を理解しておくことが重要になる。

## 1. Standard Distribution Artifacts

| Artifact | Role | Primary Spec Anchor |
| :--- | :--- | :--- |
| **`.nar` (Nanika Archive)** | ZIP 形式の配布パッケージ。ルートに `install.txt` を含み、ベースウェアへドラッグ＆ドロップで導入する。 | `UKG-01-18` / `UKG-01-27` (`dev_nar.html`) |
| **`updates2.dau` & `homeurl`** | ネットワーク差分更新マニフェスト。ゴースト配布ディレクトリ直下に配置し、ファイル相対パスとハッシュで差分更新を行う。 | `UKG-01-19` (`dev_update.html` / `spec_update_file.html`) |
| **`.narignore` / `.updateignore` / `delete.txt`** | 開発用一時ファイル・セーブデータの配布除外、および旧ファイル削除指示を行う補助定義。 | `UKG-01-18` (`descript_install.html`) |
| **`.ukagaka/` (`metainfo-standard`)** | GitHub リポジトリや Web 上に配置し、ゴーストキャプターさくら等の Web カタログへ基本情報・サムネイルを提供する標準メタ情報。 | `UKG-01-05` (`metainfo-standard`) |

## 2. Modern Static Hosting & Link-Rot Resilience

- **個人レンタルサーバー移転・終了問題**: 伺か界隈では個人サイトの契約終了や無料サーバー閉鎖により `homeurl` が到達不能になりやすい。
- **GitHub Pages / GitHub Actions 活用**: 近年はリポジトリ上で辞書・シェルを管理し、GitHub Actions で静的検査・`.nar` 生成・`updates2.dau` 自動生成を行い、GitHub Pages を恒久的な `homeurl` 兼配布サイトとして運用する手法が広まっている（`ukagaka-developer` でも支援）。
- **公開通知・カタログ連携**: 公開・更新後は、ゴーストキャプターさくら（`UKG-06-02`）、うかフィード（`UKG-06-03`）、GHOST TOWN / BALLOON TOWN（`UKG-06-05` / `UKG-04-07`）、うかぼーど（`UKG-06-10`）等へ登録・告知するのが一般的である。

## 3. Rights, Free Shells & Community Etiquette

- **無ライセンス資料の原則**: 伺か界隈の多くの作品・個人サイト・フリーシェル・バルーンには MIT や CC 等の標準ライセンス表記がなく、個別の `readme.txt` や配布ページで条件が定められている。明示的な許可がない限り**無断再配布・無断転載・素材流用は厳禁**である。
- **フリーシェル（Free Shell）利用時の確認事項**:
  - 検索起点として `freeshell Wiki*`（`UKG-04-11`）等があるが、実際の利用条件は必ず各作者の最新配布ページ・同梱 `readme.txt` を一次確認する。
  - 主な確認軸：ゴースト同梱配布の可否、加筆・改変（着せ替え追加・表情差分追加）の可否、R-15/R-18 表現の制限、クレジット表記方法、AI 利用可否。
- **テンプレートゴースト利用**: 紺野ややめ（`UKG-05-09`）やポストと狛犬（`UKG-05-10`）等の公式テンプレートをベースにする場合も、同梱ライセンス・注意書きに従い、サンプル画像やデフォルト名を残さず差し替える。

## 4. AI-Assisted Ghost Authoring Etiquette

`ukagaka-developer`（`UKG-05-04`）等の現代的 AI 協調制作フローでは、以下の文化的合意・安全指針が推奨されている。

1. **著作権・創作尊重**: 他者ゴーストの台詞・辞書・シェル画像の読み込み・言い換え・流用を行わず、参照対象は公開仕様書・公式テンプレート・自作資産に限定する。
2. **作者による品質確認**: AI が生成したトークや設定は必ず作者が通読・調整してから公開し、無精査な大量出力を避ける。
3. **副作用タグの安全管理**: 明示的要求なく外部ファイル実行・URL 自動起動・終了・任意ファイル書込み（`\![open,...]`・`\![execute,...]`・`\-`・未検証 SAORI 実行等）を組み込まない。

## Related Notes

- [UKG-01: UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md)
- [UKG-04: Extensions & Visual Assets Catalog](../sources/extensions-and-assets-catalog.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](../sources/dev-tools-and-ai-workflows-catalog.md)
- [UKG-06 & UKG-07: Portals, Community & Archives Catalog](../sources/portals-community-and-archives-catalog.md)
