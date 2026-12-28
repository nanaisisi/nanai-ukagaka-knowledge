---
title: "Vault Teleology & Strategic Anchors"
type: meta
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - meta/teleology
  - ukagaka/catalog
status: stable
---

# Vault Teleology & Strategic Anchors

本 Vault（`nanai-ukagaka-knowledge`）は、デスクトップマスコット文化・ソフトウェアエコシステムである **「伺か（Ukagaka）」** の技術仕様・処理系・ツール・コミュニティ・歴史的資料を網羅的に分類し、**参照元（一次/二次）と生存状態（現行/レガシー/消失アーカイブ）を含めて長期保守するための公開ナレッジベース**である。

## Core Objectives

1. **散逸しやすい伺か資料群の地図化**: 2000 年初頭の `materia` 時代から現代の `ukatech`・SSP・新世代 SHIORI（Pasta / 蒼空 / 湊）・AI 支援（MCP / スキル）に至る資料を、8 大分類（`UKG-01`〜`UKG-08`）で一貫して整理する。
2. **一次仕様への最短導線**: 仕様を推測せず常に一次情報源（UKADOC / `ukadoc-spec` / SSP ヘルプ / 各 SHIORI 公式 docs / `ukagaka-doc` MCP）へ到達できる構造を維持する。
3. **リンク切れ・歴史的資料の保全**: 伺か界隈は個人サイト移転・閉鎖が多いため、`dead-archived` 状態や Wayback Machine 退避先をメタデータとして明示し、歴史的文脈の断絶を防ぐ。
4. **実装と制作の実用ハブ**: 汎用的な公開目録でありつつ、SSP 互換ベースウェア実装（`nanai-android-mascot` / `nam`）およびマルチベースウェア対応ゴースト制作（`nanai-ghost`）で必要となる仕様参照・検証観点を構造化する。

## Scope & Boundaries

| Axis | Included | Excluded |
| :--- | :--- | :--- |
| Public Technical Specs & Tools | UKADOC、SSP、各種 SHIORI、ベースウェア、SAORI/MAKOTO/PLUGIN、開発ツール、MCP/スキル | プライベート環境固有のローカルパス・認証情報・非公開メモ |
| Community & Historical Records | ポータル、検索・更新フィード、英語圏コミュニティ、歴史的ベースウェア・過去ログ・Wayback 案内 | 個別ゴーストの台詞・画像・辞書の無断転載や網羅的レビュー |
| Implementation Reference (`UKG-08`) | `nam` / `nanai-ghost` に共通する公開可能な仕様参照マトリクスと互換検証観点 | 非公開リポジトリの内部運用・個人端末インベントリ |

## Open Maintenance Theses

- **定期リンク死活確認とアーカイブ補完**: 個人運営の解説サイト・アップローダー・旧 Wiki の死活を定期点検し、消失時は `Status` を `dead-archived` へ更新して Wayback Machine の特定スナップショット URL を補完する。
- **個別仕様・入門資料の段階的拡充**: SHIORI 別入門記事、シェル（SERIKO / MAYUNA / 32bit RGBA PNG）制作資料、主要 SAORI/PLUGIN 目録を `raw/surveys/` 経由で継続的に増補する。
- **OKF v0.3 リント適用**: ノート増加に合わせてリンク整合性・フロントマター検証・相互参照の健全性を定期的に監査する。
