# Initial Web & Reference Survey Snapshot (2026-12-28)

- **Survey Date**: 2026-12-28
- **Purpose**: `nanai-ukagaka-knowledge` 新規構築にあたり、伺か（Ukagaka）エコシステムの一次仕様・SHIORI・ベースウェア・ツール・ポータル・歴史的アーカイブの URL・権限区分・稼働状況を収集・記録する不変スナップショット。
- **Method**: 公式仕様参照リスト（`ukagaka-developer` スキル一次リンク群）および Web 検索による URL・稼働状況・アーカイブ参照の確認。

## 1. Core Specifications & Standards (`UKG-01`)

- **UKADOC Project (SSP 公式仕様書)**
  - `https://ssp.shillest.net/ukadoc/manual/index.html` (canonical manual)
  - `https://ukatech.shillest.net/ukadoc-spec/` (ukatech spec site)
  - `https://github.com/ukatech/ukadoc-spec` (Markdown source repository)
  - 主要ページ（`ukatech.shillest.net/ukadoc-spec/`）:
    - さくらスクリプト一覧: `list_sakura_script.html`
    - SHIORI イベント一覧: `list_shiori_event.html`
    - SHIORI リソース一覧: `list_shiori_resource.html`
    - ゴースト `descript.txt`: `descript_ghost.html`
    - シェル `descript.txt`: `descript_shell.html`
    - シェル `surfaces.txt`: `descript_shell_surfaces.html`
    - バルーン `descript.txt`: `descript_balloon.html`
    - プロパティシステム: `list_propertysystem.html`
    - SHIORI/3.0 仕様: `spec_shiori3.html`
    - SAORI/1.0 & SAORI over DirectSSTP: `spec_saori_ex.html`
    - SSTP 仕様: `spec_sstp.html`
    - `install.txt` / `.narignore` / `.updateignore` / `delete.txt`: `descript_install.html`
    - ネットワーク更新: `dev_update.html`
    - PLUGIN/2.0・DLL 共通仕様・MAKOTO（トランスレータ）・MAYUNA（着せ替え）も同仕様群に収録。
- **SSP ヘルプ**
  - `https://ssp.shillest.net/ukadoc/ssphelp/`
  - `https://ukatech.shillest.net/ukadoc-ssp/`
- **ukagaka-doc MCP サーバー（オンライン仕様検索）**
  - `https://ssp.shillest.net/ukadoc/mcp` (Streamable HTTP MCP; `ukadoc`, `ssp_help`, `yaya_docs`, `satori_docs`, `kawari_docs`, `aosora_wiki`, `minato_docs`, `pasta_docs` を横断検索可能)
- **metainfo-standard (`.ukagaka/` メタ情報規格)**
  - `https://ukatech.shillest.net/metainfo-standard/`
  - `https://github.com/ukatech/metainfo-standard`

## 2. Basewares (`UKG-02`)

- **SSP（独立伺か研究施設 ばぐとら研究所）**: `https://ssp.shillest.net/` — Windows 向け現行デファクトスタンダード。
- **ninix-kagari / ninixw**: `https://github.com/Tatakinov/ninix-kagari` / `https://github.com/Tatakinov/ninixw` — Linux / クロスプラットフォーム向け `ninix-aya` 系譜および後継実装。
- **Ikagaka / Cuttlebone**: `https://github.com/Ikagaka` / `https://github.com/Ikagaka/Ikagaka.js` / `https://github.com/Ikagaka/cuttlebone` / `https://ikagaka.github.io/Ikagaka.demo/` — Web ブラウザ・Electron 向けベースウェア／描画ライブラリ群。
- **nanai-android-mascot (`nam`)**: Rust + Tauri v2 + WASM 製の Android / Windows 向け SSP 互換ベースウェア（公開仕様参照対象）。
- **MATERIA（うさださくら）**: `https://usada.sakura.vg/` / `https://usada.sakura.vg/contents/specification.html` — 原点となった本家ベースウェア（開発終了・歴史的参照）。
- **C.R.O.W. (`crow`)**: `http://crow.aqrs.jp/` / `http://crow.aqrs.jp/reference/all/` — Windows 向け軽量互換ベースウェア（開発終了・リファレンス残存）。
- **偽林檎（NiseRingo）**: `http://www.ps.sakura.ne.jp/~phonohawk/` — macOS (Mac OS X) 向け歴史的オープンソースベースウェア（Wayback 確認推奨）。

## 3. SHIORI Engines (`UKG-03`)

- **YAYA (Yet Another AYA)**:
  - Docs: `https://yaya-shiori.github.io/yaya-docs/` (AI 向け `llms.txt` / 生 Markdown 提供)
  - Core: `https://github.com/YAYA-shiori/yaya-shiori`
  - System Dic: `https://github.com/YAYA-shiori/yaya-dic`
  - English Guide: `https://github.com/Zichqec/YAYA_Fundamentals`
- **里々 (SATORI / satoriya)**:
  - Official Docs (`ukatech`): `https://ukatech.shillest.net/satori-docs/` / `https://github.com/ukatech/satori-docs`
  - Core (`ukatech`): `https://github.com/ukatech/satoriya-shiori`
  - 里々Wiki（コミュニティ定番リファレンス・テンプレート案内）: `https://soliton.sub.jp/satori/`
- **華和梨 (KAWARI Phase 9)**:
  - Official Docs (`ukatech`): `https://ukatech.shillest.net/kawari-docs/` (`llms.txt` / 生 Markdown 提供)
  - Core (`ukatech`): `https://github.com/ukatech/kawari`
- **Pasta**:
  - Core: `https://github.com/ekicyou/pasta`
  - Docs: `https://ekicyou.github.io/pasta/` (日本語 DSL → Lua/LuaJIT、Rust ネイティブ連携対応)
- **蒼空 (aosora-shiori)**:
  - Core: `https://github.com/kanadelab/aosora-shiori` (里々風トーク記法＋JS 風関数記法)
- **湊 (minato)**:
  - Core: `https://github.com/mizuki-yura/minato` (Rust 製 SHIORI)

## 4. Dev Tools & AI Workflows (`UKG-05`)

- **さとりすと / さとりすと2**: `https://nanachi.sakura.ne.jp/satolist.html` / `https://w.atwiki.jp/satolist/` / `https://github.com/kanadelab/Satolist2` — 里々専用統合辞書エディタ。
- **ukagaka-developer**: `https://github.com/ukatech/ukagaka-developer` — YAYA / 里々 / 華和梨 Phase 9 向け AI 協調ゴースト開発スキル＆検証スクリプト群。
- **ukagaka-satori-helper**: `https://github.com/earlduant/ukagaka-satori-helper` — 里々の発展的処理向け第三者 AI 支援スキル（MIT）。
- **Ukagaka Tech Team (`ukatech`)**: `https://github.com/ukatech` — 仕様・SHIORI 保守・ツール群を管理する技術グループ。

## 5. Portals, Distribution, Community & Historical Archives (`UKG-06` / `UKG-07`)

- **独立伺か研究施設 ばぐとら研究所**: `https://ssp.shillest.net/` — SSP 配布元かつ現行ポータルハブ。
- **ゴーストキャプターさくら**: `http://buynowforsale.shillest.net/ghosts/` — ゴースト更新情報自動捕捉・一覧・フィード。
- **うかフィード (`feed.ukagaka.net`)**: `https://feed.ukagaka.net/` — 投稿型伺かニュースフィード。
- **ghost-log**: `https://ghost-log.net/` — ゴースト・ベースウェア更新情報まとめブログ。
- **GHOST TOWN / BALLOON TOWN**: `https://ghosttown.mikage.jp/` / `https://ghosttown.mikage.jp/balloontown.html` — ゴースト・バルーン登録検索データベース。
- **うかろだ。2nd**: `http://colorbox.saloon.jp/ghost_nar/` (Wayback: `https://web.archive.org/web/*/http://colorbox.saloon.jp/ghost_nar/`) — ゴースト・シェル・バルーン等の定番アップローダー。
- **Ukagaka Dream Team**: `https://ukagakadreamteam.com/` / `https://github.com/Ukagaka-Dream-Team` (英語圏コミュニティ・UKADOC 英訳等)。
- **伺かwiki (`atwiki`)**: `https://w.atwiki.jp/ukagakawiki/` — かつての総合 Wiki（現在は過去ログ・歴史的資料倉庫的性格）。
- **Disc-2（消失・アーカイブ参照）**: 旧 URL `http://disc2.s56.xrea.com/` / Wayback `https://web.archive.org/web/*/http://disc2.s56.xrea.com/` — かつての代表的ニュース投稿ポータル。
