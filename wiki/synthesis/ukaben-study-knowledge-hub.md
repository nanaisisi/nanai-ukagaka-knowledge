---
title: "Ukaben (study.shillest.net) Thematic Knowledge Hub"
type: synthesis
description: "うかべん（伺的ソフトウェア勉強会 / study.shillest.net）を UKADOC（What）に対する設計思想・実践知・歴史文脈（Why / How）の一次ハブとして再編成したテーマ別索引。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - synthesis/hub
  - ukagaka/ukaben
  - ukagaka/archive
  - ukagaka/design
status: stable
sources:
  - id: shillest-ukaben-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-shillest-and-ukaben-survey.md"
  - id: study-shillest-hub-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-study-shillest-hub-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T08:46:00Z"
x-kc-complements:
  - "/wiki/sources/portals-community-and-archives-catalog.md"
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/synthesis/master-resource-catalog.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "うかべん知識ハブ"
  - "study.shillest.net テーマ別索引"
---

# Ukaben (`study.shillest.net`) Thematic Knowledge Hub

**うかべん（伺的ソフトウェア勉強会）**（https://study.shillest.net/ / `UKG-07-04`）は、2007 年〜2017 年にかけて大阪（#1〜#9）および横浜/川崎（#1〜#9）で継続開催された伺か開発者向け勉強会の公式アーカイブである。

本ノートでは、開催回ごとの時系列リストとして置かれている同サイトを、**UKADOC（仕様＝What）に対して「設計理由・表現ノウハウ・文化史（Why / How）」を補完する知識ハブ**として 6 つのテーマクラスタへ再編し、本 Vault の `UKG-01`〜`UKG-08` へ逆引き接続する。

## Hub Topology

```mermaid
flowchart LR
    Study["study.shillest.net\nうかべん (2007–2017)"] --> C1["1. SSP・ベースウェア設計思想"]
    Study --> C2["2. SHIORI 言語論・外部連携"]
    Study --> C3["3. シェル・バルーン・UI/UX"]
    Study --> C4["4. 創作・設定・トーク構築"]
    Study --> C5["5. 開発プロセス・共同作業・安全"]
    Study --> C6["6. 歴史・法務・コミュニティ生態系"]
    C1 --> U128["UKG-01 / UKG-02 / UKG-08"]
    C2 --> U34["UKG-03 / UKG-04"]
    C3 --> U4["UKG-04"]
    C4 --> U5["UKG-05"]
    C5 --> U5
    C6 --> U67["UKG-06 / UKG-07"]
```

## 1. Six Thematic Clusters & Representative Sessions

### Cluster 1: SSP・ベースウェア設計思想＆拡張実験（→ `UKG-01` / `UKG-02` / `UKG-08`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| SSP in a Nutshell #1 〜SERIKO編〜 | ぽな@ばぐとら | 大阪 #2 (2007-11-24) | SERIKO 設計思想と描画モデルの背景理解 |
| The Design and Evolution of "Ghost" | ぽな@ばぐとら | 横浜 #5 (2010-05-04) | ゴースト構造の進化とベースウェア設計観点 |
| 眼鏡を実装する108(÷36)の方法 | ぽな@ばぐとら | 横浜 #6 (2010-11-27) | 着せ替え・サーフェス合成実装パターンの比較 |
| SSPの次期メジャーバージョンアップ版プレビュー | ぽな | 横浜 #9 (2017-09-17) | SSP 2.x 系の近代化・機能拡張の変遷 |
| 林檎の伺か事情 / Web・クラウド・3D (`Uka3D`) 系発表 | しお / 芝やん / notona ほか | 大阪 #2, #5, #9 / 横浜 #9 | 非 Windows・Web・3D シェルへの移植・拡張実験の系譜 |

### Cluster 2: SHIORI 言語論・実装・外部連携（→ `UKG-03` / `UKG-04`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| プログラミング言語としてのSHIORI | さとー | 大阪 #6 (2010-09-18) | SHIORI を計算モデル・DSL として捉える視点 |
| 華和梨ブートキャンプElite わんもあせっ！ | さとー | 大阪 #3 (2008-05-05) | 華和梨の設計思想と辞書構築アプローチ |
| 里々プログラミング / 例の検索システムを里々で作ってみた | あーるでぃー / yamagashi@ちびすけ | 横浜 #9 / 横浜 #5 | 里々による応用ロジック・構造化パターン |
| ゴースト製作支援ライブラリ『あやりりす』の紹介 | C.Ponapalt | 大阪 #8 (2012-11-04) | YAYA 向け共通ライブラリ・支援設計の知見 |
| CSaori の概略 / 伺か with なでしこ / .NET・SVN 連携 | 浮子屋 / しらたま / 駅長 / ぽな | 大阪 #1, #3, #6 / 横浜 #2 | SAORI 設計と外部ツール・他言語連携の考え方 |

### Cluster 3: シェル・バルーン・UI/UX 演出（→ `UKG-04`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| バルーンというインターフェース 〜 トークを表現するためのTips | NOB | 大阪 #8 (2012-11-04) | 吹き出し UI と会話テンポ・可読性の設計原則 |
| ゴーストにおけるユーザインターフェース | あーるでぃー | 横浜 #9 (2017-09-17) | デスクトップ常駐 UI 固有の操作性・導線設計 |
| ゴーストレシピ#4 Lv.2バグ（バルーンネタ） | ぽな@ばぐとら | 横浜 #3 (2009-03-15) | バルーン仕様の活用テクニック |
| サーフェイスの作り方 / シェルの作り方ライブ / 見栄えを良くする五つの方法 | 秋山名和 / 黒羽龍矢 / Wiz☆ | 横浜 #7 / 大阪 #6 / 横浜 #1 | 立ち絵・差分・シルエット・視認性の実践知 |
| moveであそぼう！〜デスクトップを動きまわるゴーストを考える〜 | buynowforsale | 大阪 #8 (2012-11-04) | 画面座標移動と空間演出の設計観点 |

### Cluster 4: 創作・設定・トーク構築ノウハウ（→ `UKG-05`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| 知識系ゴースト作成における資料運用 | 畝傍 | 大阪 #2 (2007-11-24) | 調査資料をゴーストのトーク資産へ変換する運用論 |
| かんたんトークの作り方 | 畝傍 | 大阪 #6 (2010-09-18) | 継続制作しやすいトーク設計・量産技法 |
| キャラクターの作り方 / 資料を使って設定やトークを考える | りすな | 横浜 #6 / 横浜 #9 | キャラクター造形と設定資料の構造化手法 |
| トーク数を水増しするゴーストの作り方 | りすな | 横浜 #8 (2013-11-03) | 組み合わせ展開・バリエーション設計の実践 |

### Cluster 5: 開発プロセス・共同作業・セキュリティ（→ `UKG-05`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| システム開発から見たゴースト開発 | フィーネ・ラグサズ | 横浜 #5 (2010-05-04) | ソフトウェア工学とゴースト制作プロセスの接続 |
| バージョン管理システム適当解説 / インターネットを活用して、共同作業を進めよう | ぽな@ばぐとら / 高見知英 | 横浜 #4 / 横浜 #9 | 構成管理・リモート共同制作ワークフローの変遷 |
| ゴースト制作初心者のための簡単Windowsセキュリティ術 | ミヤノ | 大阪 #8 (2012-11-04) | 配布物・外部実行・ユーザー信頼を守る安全配慮 |

### Cluster 6: 歴史・法務（ライセンス）・コミュニティ生態系（→ `UKG-06` / `UKG-07`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| 我々はどこから来たのか 我々は何者か 我々はどこに行くのか | さとー | 横浜 #1 (2007-08-05) | 伺か文化・コミュニティの起源と変遷を辿る歴史資料 |
| ライセンスのすすめ：ゴーストと著作権あれこれ | さとー | 大阪 #1 (2007-05-04) | ゴースト・シェル・辞書の権利関係と配布条件の基礎 |
| ユーザーさんをどうやって見つけましょう？ / 情報サイトを作ろう | 講演者全員 / Fine Lagusaz | 大阪 #3 / 横浜 #9 | 分散コミュニティにおける発見性・発信基盤の課題 |

## 2. Confirmed Edition URL Index (Partial Anchor List)

| Edition | Date | Direct URL | Archive Status |
| :--- | :--- | :--- | :--- |
| トップ / 過去一覧 | 2007–2017 | https://study.shillest.net/ | `legacy` (公開維持) |
| 大阪 #2 | 2007-11-24 | https://study.shillest.net/2007/1124/ | `legacy` |
| 大阪 #3 | 2008-05-05 | https://study.shillest.net/2008/0505/ | `legacy` |
| 大阪 #5 | 2009-07-20 | https://study.shillest.net/2009/0720/ | `legacy` |
| 大阪 #6 | 2010-09-18 | https://study.shillest.net/2010/0918/ | `legacy` |
| 大阪 #8 | 2012-11-04 | https://study.shillest.net/2012/1104/ | `legacy` |
| 大阪 #9 | 2015-05-03 | https://study.shillest.net/2015/0503/ | `legacy` |
| 横浜 #1–#9 | 2007–2017 | https://study.shillest.net/（過去回一覧 `past.html` / `history.html` 経由） | `legacy` |

## 3. Reading Guidelines (Handling the 2007–2017 Era Gap)

1. **仕様の正本は必ず現行 `UKG-01` で裏取りする**: 本アーカイブは 2007〜2017 年時点の SSP・SHIORI・OS 環境を前提とするため、具体的なタグ・設定項目・文字コード・配布手順は [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md) を正とする。
2. **時代依存ツールは現代スタックへ読み替える**: SVN → Git/GitHub、PNA 手動合成 → 32bit RGBA PNG、旧手動チェック → `satori.dll` Lint / `kosui --check` / `ukagaka-developer` へ置き換えて原則のみを抽出する。
3. **普遍価値の高い領域を優先参照する**: UI/UX（バルーン・サーフェス視認性）、トーク・資料運用、SHIORI 言語論、著作権・ライセンス、歴史的経緯は現代の制作や互換ベースウェア設計（[UKG-08](nam-and-nanai-ghost-spec-reference-map.md)）でも直接活きる。

## Related Notes

- [UKG-06 & UKG-07: Portals, Community & Historical Archives](../sources/portals-community-and-archives-catalog.md)
- [Ukagaka Tech Team (ukatech) & SSP Ecosystem](../entities/ukatech-and-ssp-ecosystem.md)
- [Master Resource Catalog](master-resource-catalog.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md)
