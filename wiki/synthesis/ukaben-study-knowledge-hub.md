---
title: "Ukaben (study.shillest.net) Thematic Knowledge Hub"
type: synthesis
description: "うかべん（伺的ソフトウェア勉強会 / study.shillest.net）全 19 回（2006–2017）を UKADOC（What）に対する設計思想・実践知・歴史文脈（Why / How）の一次ハブとして再編成したテーマ別索引。"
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
  - id: study-shillest-full-catalog-2026-12-28
    resource: "/raw/surveys/2026-12-28-study-shillest-full-catalog-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T09:50:00Z"
x-kc-complements:
  - "/wiki/sources/ukaben-complete-session-catalog.md"
  - "/wiki/sources/portals-community-and-archives-catalog.md"
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/synthesis/master-resource-catalog.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "うかべん知識ハブ"
  - "study.shillest.net テーマ別索引"
---

# Ukaben (`study.shillest.net`) Thematic Knowledge Hub

**うかべん（伺的ソフトウェア勉強会）**（https://study.shillest.net/ / `UKG-07-04`）は、2006 年の「伺か2.0キックオフミーティング（大阪 #0）」から 2017 年の横浜 #9 まで、大阪（#0〜#9）および横浜/川崎（#1〜#9）の**全 19 回**にわたって開催された伺か開発者向け勉強会の公式アーカイブである。

本ノートは、時系列の全回セッション一覧（[Ukaben Complete Session Catalog](../sources/ukaben-complete-session-catalog.md)）を **UKADOC（仕様＝What）に対して「設計理由・表現ノウハウ・文化史（Why / How）」を補完する 6 クラスタの知識ハブ**として再編し、本 Vault の `UKG-01`〜`UKG-08` へ逆引き接続する。

## Hub Topology

```mermaid
flowchart LR
    Study["study.shillest.net\nうかべん 全19回 (2006–2017) + other/"] --> C1["1. 仕様・SSP・ベースウェア設計＆実験"]
    Study --> C2["2. SHIORI 言語論・SAORI・外部連携"]
    Study --> C3["3. シェル・バルーン・UI/UX・移動演出"]
    Study --> C4["4. 創作・設定・トーク構築・交流"]
    Study --> C5["5. ツール・共同作業・開発運用・安全"]
    Study --> C6["6. 歴史・法務・コミュニティ生態系"]
    C1 --> U128["UKG-01 / UKG-02 / UKG-08"]
    C2 --> U34["UKG-03 / UKG-04"]
    C3 --> U4["UKG-04"]
    C4 --> U5["UKG-05"]
    C5 --> U5
    C6 --> U67["UKG-06 / UKG-07"]
```

## 1. Six Thematic Clusters & Key Sessions

### Cluster 1: 仕様・SSP・ベースウェア設計思想＆拡張実験（→ `UKG-01` / `UKG-02` / `UKG-08`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| よろしくUKADOC -実写版- | もっしょくし | 大阪 #9 (2015-05-03) | UKADOC 成立の目的・編集体制・使い方の一次解説 |
| いまさらSSTPについて語ってみる | TravelerJoe | 横浜 #6 (2010-11-27) | SSTP の設計思想と「伺かとは何か」の原点理解 |
| SSP in a Nutshell #1 〜SERIKO編〜 | ぽな@ばぐとら | 大阪 #2 (2007-11-24) | SERIKO 描画モデル・仕様意図の一次解説 |
| The Design and Evolution of "Ghost" | ぽな@ばぐとら | 横浜 #5 (2010-05-04) | `hwnd`・FMO・実行環境アーキテクチャの深掘り |
| 実例に見る、軽いけど凄い？伺かゴーストの作り方 | ぽな@ばぐとら | 大阪 #7 (2011-05-03) | ベースウェア内部視点での実行効率・データ設計原則 |
| 眼鏡を実装する108(÷36)の方法 | ぽな@ばぐとら | 横浜 #6 (2010-11-27) | 着せ替え・サーフェス合成実装パターンの体系比較 |
| SSPの次期メジャーバージョンアップ版プレビュー | ぽな@ばぐとら | 横浜 #9 (2017-09-17) | SSP 2.x 系の近代化・音声認識等の機能変遷 |
| 【ゴーストプレイヤー フロムウエブブラウザア】（如何か） | duxca | 大阪 #9 (2015-05-03) | Web ベースウェア「Ikagaka」誕生とブラウザ再現の系譜 |
| 3Dで行こう！（Uka3D） / 林檎の伺か事情 / HIMAGINE / クラウドゴースト | yasi / しお / なる / 芝やん / notana | 大阪 #2, #5, #6, #9 / 横浜 #9 | 非 Windows・Web・3D・モバイル展開の実験系譜 |
| THE OLD NEW UKAGAKA (`other/`) | 運営資料 | `other/` | 伺かの新旧仕様・構造を俯瞰する補足資料（PDF/ODP） |

### Cluster 2: SHIORI 言語論・SAORI・外部連携（→ `UKG-03` / `UKG-04`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| プログラミング言語としてのSHIORI | さとー | 大阪 #6 (2010-09-18) | SHIORI を計算モデル・DSL として捉える理論枠組み |
| やめといた方が良い栞の作り方 | どっとステーション駅長 | 大阪 #4 (2008-11-03) | 新規 SHIORI 実装時の設計課題とルールエンジン考察 |
| 華和梨ブートキャンプElite / 梨の季節 | さとー | 大阪 #3 / 大阪 #4 | 華和梨・KIS の設計思想とデバッグ実践 |
| 里々プログラミング / 里々とLispとリーダマクロ / 例の検索システムを里々で | あーるでぃー / zick / yamagashi | 横浜 #9 / 大阪 #4 / 横浜 #5 | 里々の構文特性・応用プログラミングパターン |
| ゴースト製作支援ライブラリ『あやりりす』の紹介 / AYAでクイズを作ろう | ぽな@ばぐとら / ヒノハル | 大阪 #8 / 横浜 #3 | YAYA/AYA におけるデータ分離・支援ライブラリ設計 |
| CSaori の概略 / SAORIの紹介〜call_func.dll / 自作saoriの紹介 | 浮子屋 / しらたま | 横浜 #2 / 大阪 #7 / 横浜 #3 | SAORI 実装テンプレートと外部モジュール活用法 |
| まじかる・ふぃじかる・うかがかがー / Google Calendar / なでしこ / .NET | さとー / kam / しらたま / 駅長 | 大阪 #1, #3, #5 / 横浜 #4, #7 | センサー・Web API・他言語連携による拡張事例 |

### Cluster 3: シェル・バルーン・UI/UX・移動演出（→ `UKG-04`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| バルーンというインターフェース 〜 トークを表現するためのTips | NOB | 大阪 #8 (2012-11-04) | 吹き出し UI と会話テンポ・可読性の設計原則 |
| ゴーストにおけるユーザインターフェース | あーるでぃー | 横浜 #9 (2017-09-17) | 操作性の共通性とキャラクター性のトレードオフ設計 |
| ゴーストレシピ#4（バルーン） / #5（マウスジェスチャー） | ぽな@ばぐとら | 横浜 #3 / 大阪 #5 | バルーン・マウスジェスチャー仕様の応用手法 |
| moveであそぼう！ / 伺かのための三角関数講座 | buynowforsale / ミラヤギコ | 大阪 #8 / 大阪 #9 | `\![move,...]` と数式を用いた画面座標・移動演出 |
| シェル@SVGのはなし / サーフェイスの作り方 / シェルの作り方ライブ / 見栄えを良くする五つの方法 | しお / 秋山名和 / 黒羽龍矢 / Wiz★ | 大阪 #4, #6 / 横浜 #1, #7 | ベクタ/ラスタ両面のシェル制作と視認性向上ノウハウ |

### Cluster 4: 創作・設定・トーク構築・ゴースト間交流（→ `UKG-05`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| 知識系ゴースト作成における資料運用 | 畝傍 | 大阪 #2 (2007-11-24) | 調査資料をゴーストのトーク資産へ変換する運用論 |
| かんたんトークの作り方 / 資料を使って設定やトークを考える | 畝傍 / りすな | 大阪 #6 / 横浜 #9 | 継続制作しやすいトーク設計・設定資料活用 |
| 物語創作における"二人"の必要性 / うにゅうとツンデレ / 順路のない物語 | りすな / ウエ紙 | 横浜 #5 / 大阪 #7 / 横浜 #3 | 伺か特有の掛け合い構造・非線形会話設計論 |
| ゴースト間の交流について ～暦にしき宣伝添え～ | もっしょくし | 横浜 #8 (2013-11-03) | コミュニケート・切り替え反応を超える連携手法 |
| デスクトップマスコット30分クッキング（ガチ） | ぽな / FA-X / 畝傍 | 大阪 #7 (2011-05-03) | シェル・シナリオ・構成を一貫組み上げする実演記録 |

### Cluster 5: 開発ツール・共同作業・持続的運用・セキュリティ（→ `UKG-05`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| 「さとりすと」里々ゴーストの統合開発環境をつくったよ | ななっち | 大阪 #9 (2015-05-03) | 定番 IDE「さとりすと」の設計背景（現行 `UKG-05-01`） |
| システム開発から見たゴースト開発 / 2007年のゴースト開発環境 | フィーネ・ラグサズ / NOB | 横浜 #5 / 大阪 #2 | ソフトウェア工学とツール環境の変遷 |
| バージョン管理システム適当解説 / 共同作業・オンラインストレージ・グループ制作 | ぽな / 高見知英 / 八神 翔太 | 横浜 #4, #8, #9 | 構成管理と複数人共同制作ワークフロー |
| ゴーストの作成とその後のこと 〜持続可能な開発の実現を目指して〜 | 壬柚 | 横浜 #8 (2013-11-03) | 継続更新・燃え尽き防止の運用ノウハウ |
| ユーザーに愛されるデベロッパーになるために（簡単Windowsセキュリティ術） | ミヤノ | 大阪 #8 (2012-11-04) | 配布物・外部実行・ユーザー信頼を守る安全配慮 |

### Cluster 6: 歴史・法務（ライセンス）・コミュニティ生態系（→ `UKG-06` / `UKG-07`）

| Session Title | Speaker | Edition (Date) | Value Today |
| :--- | :--- | :--- | :--- |
| 我々はどこから来たのか 我々は何者か 我々はどこに行くのか | さとー | 横浜 #1 (2007-08-05) | 伺か文化・コミュニティの起源と変遷を辿る歴史資料 |
| ライセンスのすすめ：ゴーストと著作権あれこれ | さとー | 大阪 #1 (2007-05-04) | ゴースト・シェル・辞書の著作権と無ライセンス問題の基礎 |
| 伺か2.0キックオフ（大阪 #0）→ 伺か2.0が半分実現してしまった？座談会（大阪 #9） | 参加者全員 | 大阪 #0 / 大阪 #9 | 2006→2015 年の 9 年間で実現した構想の対比記録 |
| ユーザーさんをどうやって見つけましょう？ / 情報サイトの作り方 | 講演者全員 / Fine Lagusaz | 大阪 #3 / 横浜 #9 | 分散コミュニティにおける発見性・情報拠点の構築論 |

## 2. Canonical Navigation & Complete Index

- **全 19 回一覧ページ（公式）**: https://study.shillest.net/next.html
- **補足資料ページ（公式）**: https://study.shillest.net/other/
- **全 19 回・全セッション書誌目録（本 Vault）**: [Ukaben Complete Session Catalog](../sources/ukaben-complete-session-catalog.md)

## 3. Reading Guidelines (Handling the 2006–2017 Era Gap)

1. **仕様の正本は必ず現行 `UKG-01` で裏取りする**: 本アーカイブは 2006〜2017 年時点の SSP・SHIORI・OS 環境を前提とするため、具体的なタグ・設定項目・文字コード・配布手順は [UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md) を正とする。
2. **時代依存ツールは現代スタックへ読み替える**: SVN → Git/GitHub、PNA 手動合成 → 32bit RGBA PNG、旧手動チェック → `satori.dll` Lint / `kosui --check` / `ukagaka-developer` へ置き換えて原則のみを抽出する。
3. **普遍価値の高い領域を優先参照する**: UI/UX（バルーン・サーフェス視認性）、トーク・資料運用、SHIORI 言語論、著作権・無ライセンス問題、歴史的経緯は現代の制作や互換ベースウェア設計（[UKG-08](nam-and-nanai-ghost-spec-reference-map.md)）でも直接活きる。

## Related Notes

- [Ukaben Complete Session Catalog (2006–2017)](../sources/ukaben-complete-session-catalog.md)
- [UKG-06 & UKG-07: Portals, Community & Historical Archives](../sources/portals-community-and-archives-catalog.md)
- [Ukagaka Tech Team (ukatech) & SSP Ecosystem](../entities/ukatech-and-ssp-ecosystem.md)
- [Master Resource Catalog](master-resource-catalog.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md)
