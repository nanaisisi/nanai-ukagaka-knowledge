---
title: "Vault Expansion Backlog & Uncataloged Resource Queue"
type: synthesis
description: "うかどん・駄でべを筆頭に、玄関口トップ掲載の未収録基本サイト・公式リポジトリ・GitHub トピック資産・勉強会系譜（Why/How）・今後の解説ノート拡充案を段階的整理のために一元集約したバックログ。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - synthesis/planning
  - ukagaka/catalog
  - meta/backlog
status: draft
sources:
  - id: hub-audit-backlog-2026-12-29
    resource: "/raw/surveys/2026-12-29-hub-audit-and-expansion-backlog-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-29T08:12:00Z"
x-kc-complements:
  - "/wiki/synthesis/master-resource-catalog.md"
  - "/wiki/synthesis/ukaben-study-knowledge-hub.md"
  - "/wiki/sources/portals-community-and-archives-catalog.md"
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/sources/extensions-and-assets-catalog.md"
  - "/wiki/sources/dev-tools-and-ai-workflows-catalog.md"
aliases:
  - "Vault 拡充バックログ"
  - "未収録資料・コンテンツ拡充キュー"
---

# Vault Expansion Backlog & Uncataloged Resource Queue

本ノートは、2026-12-29 の一次ソース照合および棚卸しで見つかった**未収録の主要ドメイン・公式リポジトリ・コミュニティ資産・今後作成すべき解説ノート案**を一元集約した作業用バックログである。今後、優先度の高い項目から順次検証・精選し、各正式カタログ（`UKG-01`〜`UKG-08`）や `wiki/concepts/`・`wiki/entities/` へ昇格させていく。

---

## 1. 最優先の中核ドメイン 2 本（うかどん・駄でべ）

うかべん（`study.shillest.net`）と同様に、仕様書（What）を補完する実践知・議論・小ネタが集積している 2 大中核ドメイン。

### 1.1 駄でべ（駄でべろぱの小ネタWiki / SpecWiki）

- **URL**: https://emily.shillest.net/specwiki/（2026-12-29 HTTP 200 確認済）
- **現状**: 本 Vault に未収録。
- **拡充方針**:
  - まず `UKG-01` または `UKG-06` / `UKG-07` へ正式エントリ登録（`Authority: secondary` / `Status: active`）。
  - UKADOC では拾いきれない小ネタ・実装ノウハウ・仕様補完・歴史的議論の主要ページ群を、うかべんハブと同様に主題別ナビゲーション（書誌・リンク案内のみ、本文転載なし）として整理する。

### 1.2 うかどん（`ukadon.shillest.net`）

- **URL**: https://ukadon.shillest.net/（現行 `UKG-06-09` として 1 行のみ登録済み）
- **現状**: Mastodon インスタンスとしての 1 行紹介止まりで、現代の伺か開発者・制作者コミュニティの一次議論の場としての実態・活用情報が薄い。
- **拡充方針**:
  - 独立エンティティまたはハブノート化を検討し、主要ハッシュタグ（`#ukagaka` 等）、連携クライアント/PLUGIN（`ukadonyu` 等）、技術議論（例: SHIORI 実行境界や新ベースウェア公開の動向）・イベント告知の流れ・開発情報探索の導線を整理する。

---

## 2. 玄関口トップページで拾える未収録基本ドメイン群

`shillest.net`・ばぐとら研究所（`ssp.shillest.net`）・SSP 公式ヘルプのリンク集（`ukadoc-ssp/about/links.md`）に掲載されている基本サイト群（2026-12-29 一次疎通確認済み）。

| Resource | URL | HTTP Check (2026-12-29) | Candidate Domain | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **駄でべ（SpecWiki）** | https://emily.shillest.net/specwiki/ | `200` | `UKG-01` / `UKG-06` | 駄でべろぱの小ネタ Wiki（最優先） |
| **AYAYA / YAYA マニュアル** | https://emily.shillest.net/ayaya/ | `200` | `UKG-03` | YAYA / AYA5 の定番マニュアル・実践 Tips 集積地 |
| **エミリ公式サイト** | https://emily.shillest.net/ | `200` | `UKG-06` / `UKG-07` | SSP デフォルトゴースト公式（`shillest.net` 配下） |
| **何か。の略歴** | http://www5f.biglobe.ne.jp/~nobml/sakura/ | `200` | `UKG-07` | 伺かアプリ・ツール更新史の最重要年表（`ukadoc-ssp` 掲載） |
| **基本的に物置き（ゴーストの作り方）** | https://kogami.sakura.ne.jp/ghost/hajiuka/ | `200` | `UKG-05` | ばぐとらトップ掲載。はじめてのゴーストの作り方・作例で学ぶシリーズ（`hajiuka_j.html`, `hajiuka_ao.html`） |
| **キャラクターなんとか機** | https://khmix.sakura.ne.jp/download.shtml | `200` | `UKG-04` / `UKG-05` | ばぐとらトップ掲載（フリーシェル拡張データ導線あり） |
| **偽SoSiReMi** | https://nikolat.github.io/sosiremi/ | `200` | `UKG-06` | GitHub 公開 NAR 一覧（`ukadoc-ssp` 掲載） |
| **偽SiReFaSo** | https://nikolat.github.io/sirefaso/ | `200` | `UKG-06` | 関連カタログ・ミラー（ばぐとらトップ掲載） |
| **ななろだ** | https://nanachi.sakura.ne.jp/ | `200` | `UKG-06` | NAR アップローダ（`ukadoc-ssp` 掲載） |
| **伺的な感想やレビューのWiki** | https://ghost-info.net/dokuwiki/ | `200` | `UKG-06` | ゴースト・シェル・バルーンの感想/レビュー Wiki（`ukadoc-ssp` 掲載） |
| **伺的なフォーラム** | https://ghost-info.net/fluxbb/ | `500` (要再確認) | `UKG-06` | ばぐとらトップ掲載（確認時点で 500 エラー） |
| **伺的お絵かき・投稿集会所** | https://oekaki.shillest.net/ | `200` | `UKG-06` | お絵かき掲示板（`ukadoc-ssp` 掲載） |
| **回覧板3rd** | http://jbbs.shitaraba.net/computer/44300/ | `200` | `UKG-06` | ファン雑談掲示板（`ukadoc-ssp` 掲載） |
| **伺かのDiscord** | https://discord.gg/HbmheGWNEj | 未自動検証（招待 URL） | `UKG-06` | `ukadoc-ssp` 掲載のコミュニティ Discord |
| **バグ報告の仕方（伺かの場合）** | https://ukiya.hatenadiary.org/entries/2009/11/27 | `200` | `UKG-05` / `UKG-06` | 浮子屋本舗による切り分け・報告ガイド（`ukadoc-ssp` 掲載） |
| **SSP BUGTRAQ サービス運用状況** | https://status.de10.moe/ | `200` | `UKG-06` | ばぐとら関連サービスの稼働監視ページ |
| **大八洲.NET データベース** | http://www.ooyashima.net/db/ | `200` | `UKG-07` | ばぐとらトップ掲載のデータベース |

### 既存目録の誤記・補完キュー（優先修正）

- **`UKG-06-07`（Ukagaka Dream Team）**: 現行 Archive 列の `https://github.com/Ukagaka-Dream-Team` は 404。正しくは **`https://github.com/ukagakadreamteam`**（2026-12-29 HTTP 200 確認済）。あわせて Wiki (`https://ukagakadreamteam.com/wiki/home`)・Forum (`https://forum.ukagakadreamteam.com/`)・Ukadoc 英訳 (`https://ukagakadreamteam.github.io/ukadoc/manual/index`)・AYAYA 英訳 (`https://ukagakadreamteam.github.io/ayaya/index`)・Ghost Jam / Etc. Jam を整理する。
- **`UKG-02-15`（Ourin）**: `ukadoc-ssp` 掲載の公式サイト URL **`https://furinlab.com/ourin/`**（HTTP 200 確認済）を補完する。
- **SSTP Bottle（ボトル）**: `bottle.mikage.jp` は DNS 解決不可を確認済み。Wayback Machine URL と歴史・プロトコル解説を `UKG-07` へ追加する。

---

## 3. 一次仕様・公式 Org（`ukadoc-spec` / `ukatech` / `YAYA-shiori`）未収録リスト

### 3.1 `ukadoc-spec` 未収録重要ページ（`UKG-01`）

- オーナードローメニュー（`manual_owner_draw_menu.html` / `dev_ownerdraw.html`）
- `surfacetable.txt`（`descript_shell_surfacetable.html`）
- エラーメッセージの解消（`dev_shell_error.html`）
- 全体のディレクトリ構成（`manual_directory.html`）
- Web 関連仕様（`spec_web.html`）および SHIORI Event 補足（`memo_shiorievent.html`）
- SAORI/1.0 原本仕様（http://www.boreas.dti.ne.jp/~sdn/saori.html 、HTTP 200 確認済）
- `ukadoc-ssp` 側の応用機能（`SSPH (SSP Helper)`・開発者向けヘルプ・WebSocket・SSTP・設定メニュー等）

### 3.2 `github.com/ukatech` 未収録リポジトリ群

| Repository | Role | Candidate Domain |
| :--- | :--- | :--- |
| `ukatech/jsstp-lib` | Web / Node.js から SSTP 通信を行う公式 JS ライブラリ | `UKG-05` |
| `ukatech/ghostdist` | ゴースト配布系自動化システム改 | `UKG-05` |
| `ukatech/SSPBundleTool` | SSP 同梱版作成ツール | `UKG-05` |
| `ukatech/shioricaller` | SHIORI 呼び出し検証ツール | `UKG-05` |
| `ukatech/ghost_terminal` / `web-ghost-terminal` | ゴースト用ターミナル | `UKG-05` |
| `ukatech/ukagaka-mirror-md5-CI-build` | MD5 / CI 自動ビルド | `UKG-05` |
| `ukatech/nar-thumbnail-provider` | Windows Explorer 用 `.nar` サムネイル拡張 | `UKG-05` |
| `ukatech/generic_ghost_installer` | 汎用小型ゴーストインストーラ | `UKG-05` |
| `ukatech/ssp-i18n` / `ukatech/ssp-sinicization` | SSP 多言語リソース・中国語化プロジェクト | `UKG-06` / `UKG-02` |
| `ukatech/powershiori` | PowerShell ベース SHIORI | `UKG-03` |
| `ukatech/uka_regexp` | 伺かモジュール向け C++ 正規表現エンジン | `UKG-04` |

### 3.3 `github.com/YAYA-shiori` 未収録リポジトリ群

| Repository | Role | Candidate Domain |
| :--- | :--- | :--- |
| `YAYA-shiori/yaya-as-saori` | YAYA を SAORI / PLUGIN として動かす定番基盤 | `UKG-04` |
| `YAYA-shiori/ayalilith` | 紺野りりす（あやりりす / EX サンプルゴースト） | `UKG-05` |
| `YAYA-shiori/flele_aya` | 音楽プレイヤー型ゴースト FLELE の YAYA 実装 | `UKG-03` / `UKG-05` |
| `YAYA-shiori/yaya-CI-check` | CI での YAYA 辞書構文チェック＆NAR ビルドガード | `UKG-05` |
| `YAYA-shiori/ayaya-vs-code-extension` | 公式 YAYA / AYA VS Code 拡張 | `UKG-05` |
| `YAYA-shiori/shiories` / `stampcollection` | SHIORIES・プラグイン「スタンプ帳」 | `UKG-03` / `UKG-04` |

---

## 4. GitHub トピック一次確認済み 拡張・SHIORI・ツール候補群

2026-12-29 の GitHub API 検索（`topic:ukagaka-shiori`, `ukagaka-saori`, `ukagaka-plugin`, `ukagaka-tool` 等）で実在確認した候補一覧。

- **SHIORI / 多言語ブリッジ（`UKG-03`）**:
  - `Tatakinov/kagari_shiori`、`nikolat/dnproxy` (.NET)、`cronfox/quickshiori` (QuickJS)、`Narazaka/miyojs`、`Narazaka/cshiori`、`Narazaka/shiori_proxy-nim` (SHIOLINK / SHIORI-BASIC)、`ponapalt/aya5-shiori`（AYA5 歴史アーカイブ）、`Tatakinov/kotori` (Lua)
- **SAORI モジュール（`UKG-04`）**:
  - `nikolat/akari-as-saori`、`Tatakinov/ninix-saori`、`Tatakinov/saori_budoux`、`nikolat/saori-qrcode`、`nikolat/MahjongUtil`、`tukinami/saori-resized-png` / `saori-pie-chart` / `saori-calcs` / `saori-japanese-gengou`（Rust 製モダン SAORI 群）
  - （要別途一次確認）`mciaudior`, `proxy_ex`, `httpc`, `window_info`, `textcopy`, `saori_cpuid` 等の定番レガシー/現行 SAORI 配布元
- **PLUGIN（`UKG-04`）**:
  - 音声読み上げ連携：`apxxxxxxe/Bouyomi`（棒読みちゃん、Go）、`opera7133/SSP-AIVOICE`（A.I.VOICE）、`ambergon/ukagakaPlugin_CeVIO-Talker` / `CeVIO-TalkerV2`（CeVIO AI）
  - SNS / ユーティリティ：`nikolat/nostryu`（Nostr）、`nikolat/balloonselector`、`nikolat/ukaten`、`nikolat/wallet_of_unyu`、`ambergon/ukagakaPlugin_getWindowTitle`、`ambergon/UkagakaPlugin_DBdiary`、`lost-nd-xxx/UkagakaGhostMessenger`、`Tatakinov/kagari_as_plugin`
- **エディタ拡張・Linter・検証・アセット支援ツール（`UKG-05`）**:
  - IDE / Lint / Formatter：`kanadelab/vscode-surfaces`、`Tatakinov/yayalint` & `Tatakinov/yayalint_for_vscode`、`tukinami/ayayatter`
  - SSTP / SHIORI / デバッグ：`nikolat/DirectSSTPTester`、`Narazaka/shioricaller`、`nikolat/recv_net`（里々ログビューア）、`nikolat/angolmois`（Nostr → SSTP）、`syobocat/ukadll_zig` & `syobocat/shiori_zig`（Zig 開発向け）、`ambergon/VimUkagakaSSTP`
  - アセット / 配布：`lost-nd-xxx/something-like-balloon-editor`（Rust）、`ambergon/ukagakaTool-CreateAnimationPng`（透過＋`surfaces.txt` 生成）、`finelagusaz/ghost_launcher`、`yanashi-interface/nashi-shiori-studio`
- **国際エコシステム（`UKG-06` / `UKG-07`）**:
  - 中国語圏：`Taromati2/Taromati2`、`ukatech/ssp-sinicization`、`huiyadanli/DesktopPet`
  - 英語圏：`Ukagaka Dream Team` 傘下の Wiki・Forum・Ukadoc/AYAYA 英訳・Ghost Jam / Etc. Jam

---

## 5. 勉強会系譜（Why / How）と既存 1 行ハブの深掘り候補

うかべん（2006–2017）が担っていた「設計思想・表現論・実践知（Why / How）」の現代的継承先として、トップ URL 1 行止まりから主題別に展開していく候補群。

1. **うかぼーど（`scrapbox.io/uka-board` / 全 88 ページ確認済）**:
   - リンク集系（デベロッパー向け・ベースウェア/SHIORI 製作者向け・シェル/バルーン製作者向け・YAYA/里々/華和梨/蒼空関連）と、創作・表現論系（トーク執筆・ランダムトーク・キャラクター設計・目パチの頻度・オーナードローメニュー・`insert`/`reduce` 着せ替え等）の主題別索引。
2. **伺か・伺的 Advent Calendar（`adventar.org`）**:
   - 2010 年代〜2026 年の年次アーカイブおよび技術・創作テーマ別の良質記事（Zenn / note / はてなブログ / GitHub Gist 等）の書誌キュレーション。
3. **勉強会・LT・技術同人誌・イベント企画史**:
   - うかべん（`UKG-07-04`）以降のオンライン勉強会・イベント（ゴーストフェス・Ghost Jam・Etc. Jam・アドベントカレンダー等）の記録整理。

---

## 6. 今後の概念・実践ノート拡充アイデア集（分類・昇格待ち）

現時点の `wiki/concepts/`（5 本）や `wiki/entities/`（4 本）に対し、今後おいおい切り出して作成していくノート候補をジャンル別に控えておく。

### A. 基礎・入門レイヤー（用語・ファイル構造・仕様チートシート）
- **伺か基本用語集（Glossary）と最小ファイル構造**: `\0`/`\1`/`\p[n]`、ゴースト/シェル/バルーン/ベースウェア/SHIORI/SAORI/MAKOTO/PLUGIN/SSTP/Headline/Calendar Skin、`.nar` の公式 6 種別と最小ディレクトリツリー。
- **主要仕様の要約・チートシート**: さくらスクリプト基本・高度制御、SHIORI/3.0 リクエスト/応答と代表イベント、`surfaces.txt`（SERIKO / MAYUNA / `bindgroup` / `collisionex` / `point.basepos`）、バルーン座標系（`validrect` / `wordwrappoint` / `sstpmarker` / 4K HiDPI）、`updates2.dau` ネットワーク更新。

### B. SHIORI 個別深掘り・比較（`wiki/entities/` または `wiki/concepts/`）
- 現在独立ノートがあるのは `YAYA` のみ。**里々（SATORI）**・**華和梨（KAWARI Phase 9）**・**新世代 SHIORI（Pasta / 蒼空 / 湊）**・**多言語ブリッジ（SHIOLINK 等）**の仕組み・システム辞書構造・デバッグ手法・選定比較。

### C. 創作・表現・UI/UX 論（勉強会由来の Why / How）
- **ゴースト創作・会話設計論**: 「二人掛け合い」「順路のない物語（非線形会話）」、ランダムトークのテンポ・間（ま）、状態管理・好感度・記憶・資料運用、ゴースト間通信（Communicate）、持続的開発と燃え尽き防止。
- **シェル・バルーン表現論**: 標準サーフェス番号体系（`0`〜`9`・`10` 慣習）、フリーシェル規約・互換設計、着せ替え設計論（排他・レイヤー・`insert`/`reduce`）、バルーンの可読性と UI/UX トレードオフ。

### D. 実装レシピ・トラブルシューティング・外部連携
- **実装パターン・トラブル解決集**: よくあるエラー解決（文字化け・Shift_JIS ダメ文字・透過崩れ・接地ズレ・ネットワーク更新失敗・ウイルス対策ソフト誤検知 FP・SSP エラーログ読解・Wine/macOS/Linux 切り分け）。
- **外部世界との接続（フロントエンドとしての伺か）**: 音声合成連携（VOICEVOX / CeVIO / A.I.VOICE / 棒読みちゃん）、WebSocket / DirectSSTP / FMO / Nostr / うかどん連携、LLM / MCP 連携ゴースト設計、**VRChat（OSC 連携・アバター/キャラクター表現の接点）**・AI・デスクトップマスコットを跨ぐ外界接続アーキテクチャ。
- **ベースウェア横断機能対応マトリクス**: SSP・`ninix` 系・`YASSP`・`areka`・`Utatane`・`Ourin`・`Ikagaka`・`Engawa`・`Sumika`・`UKA-droid`・`Nanidroid`・`pono-droid`・`nam` の対応機能比較表。
- **歴史タイムライン & 隣接マスコット・アバター系譜比較**: 偽春菜〜2026 年ベースウェア多様化までの年表、および他デスクトップマスコット・アバター文化（しめじ / Desktop Mate / VMagicMirror / Liplis / AI・VRM マスコット / VRChat アバター文化）との比較整理。

---

## Related Notes

- [Master Resource Catalog](master-resource-catalog.md)
- [Ukaben (study.shillest.net) Thematic Knowledge Hub](ukaben-study-knowledge-hub.md)
- [UKG-01: UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md)
- [UKG-03: SHIORI Engines Catalog](../sources/shiori-engines-catalog.md)
- [UKG-04: Extensions & Visual Assets Catalog](../sources/extensions-and-assets-catalog.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](../sources/dev-tools-and-ai-workflows-catalog.md)
- [UKG-06 & UKG-07: Portals, Community & Historical Archives](../sources/portals-community-and-archives-catalog.md)
