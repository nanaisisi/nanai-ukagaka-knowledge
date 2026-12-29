---
title: "Vault Teleology & Strategic Anchors"
type: meta
created: "2026-12-28"
updated: "2026-12-29"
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
4. **実装と制作の実用ハブ**: 汎用的な公開目録として、SSP 互換ベースウェア実装およびマルチベースウェア対応ゴースト制作で共通に必要となる仕様参照・検証観点（`UKG-08`）を構造化する。メンテナ自身の個別プロジェクト設計（`nam` / `nanai-ghost` / 派生検証ライン）は姉妹リポジトリ [nanai-ukagaka-dev-knowledge](https://github.com/nanaisisi/nanai-ukagaka-dev-knowledge) へ分離して管理する。

## Scope & Boundaries

| Axis | Included | Excluded |
| :--- | :--- | :--- |
| Public Technical Specs & Tools | UKADOC、SSP、各種 SHIORI、ベースウェア、SAORI/MAKOTO/PLUGIN、開発ツール、MCP/スキル、`llms.txt` | プライベート環境固有のローカルパス・認証情報・非公開メモ |
| Community & Historical Records | ポータル、検索・更新フィード、英語圏コミュニティ、歴史的ベースウェア・過去ログ・Wayback 案内 | 個別ゴーストの台詞・画像・辞書の無断転載や網羅的レビュー |
| Implementation Reference (`UKG-08`) | 互換ベースウェア実装・マルチベースウェアゴースト制作に共通する公開仕様参照マトリクスと検証観点 | 特定プロジェクト固有の設計書・内部運用・個人端末インベントリ |

## Positioning vs. Community AI Tools

一般のゴースト制作者（SSP 上で YAYA / 里々 / 華和梨のゴーストを制作する層）の実制作は、コミュニティ提供の AI ツール群（`ukagaka-developer`・`ukagaka-satori-helper`・`ukagaka-doc` MCP・SSP 内蔵 MCP・各公式 `llms.txt`）と公式テンプレートで完結する。本 Vault はそれらと競合するのではなく、以下のように役割を分担する。

- **コミュニティ製 AI ツール群（Action / Live Lookup 層）**: SSP 前提の辞書執筆・静的検査・実機検証・最新仕様の逐次検索・稼働中 SSP 操作を担う。
- **本 Vault（Map / Synthesis / Preservation 層）**: 伺かエコシステム全体地図・仕様境界と互換罠・汎用 IPC 設計・歴史的背景（うかべん等）・リンク死活とアーカイブ保全を維持する汎用知識基盤に軸足を置く。

## Known Biases & Coverage Caveats

- **ベースウェア実装・最新技術観点への比重**: メンテナ自身の互換ベースウェア開発関心から整理を始めた経緯により、一次仕様・クロスプラットフォーム互換ベースウェア・SHIORI 実行境界に関する記述比率が比較的高い（自作プロジェクト固有の設計・計画は `nanai-ukagaka-dev-knowledge` へ分離済み）。これはエコシステム内での優先度・優劣を意味するものではない。
- **時代・調査時期の偏り**: 現行の `ukatech`・SSP・近年の AI/MCP 連携および「うかべん（2006–2017）」の資料比重が高く、2000 年代〜2010 年代の個人解説サイト・各種 SAORI/PLUGIN・中間世代の資料群は継続調査・補完対象である。

## Open Maintenance Theses

- **定期リンク死活確認とアーカイブ補完**: 個人運営の解説サイト・アップローダー・旧 Wiki の死活を定期点検し、消失時は `Status` を `dead-archived` へ更新して Wayback Machine の特定スナップショット URL を補完する。
- **個別仕様・入門資料の段階的拡充**: SHIORI 別入門記事、シェル（SERIKO / MAYUNA / 32bit RGBA PNG）制作資料、主要 SAORI/PLUGIN 目録を `raw/surveys/` 経由で継続的に増補する。
- **OKF v0.3 リント適用**: ノート増加に合わせてリンク整合性・フロントマター検証・相互参照の健全性を定期的に監査する。
