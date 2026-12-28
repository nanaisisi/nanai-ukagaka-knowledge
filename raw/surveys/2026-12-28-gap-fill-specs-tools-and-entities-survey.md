# Gap-Fill Survey Snapshot: Protocols, Tools, Templates, Extensions & Cross-Platform Basewares (2026-12-28)

- **Survey Date**: 2026-12-28
- **Purpose**: `nanai-ukagaka-knowledge` の欠落領域（UKADOC 個別プロトコル直リンク、SAORI/PLUGIN/フリーシェル実務資源、代表テンプレート・検証ツール、macOS 互換ベースウェア、コミュニティハブ、歴史的 SHIORI 系譜、`UKG-02-09` 疎通監査）を一次確認し、不変スナップショットとして保存する。

## 1. UKADOC Spec Direct Links (`https://ukatech.shillest.net/ukadoc-spec/`)

HTTP 200 OK で実在確認した個別仕様ページ：

- `https://ukatech.shillest.net/ukadoc-spec/spec_dll.html` — UKADOC Project DLL共通仕様
- `https://ukatech.shillest.net/ukadoc-spec/spec_fmo_mutex.html` — UKADOC Project FMO/Mutex
- `https://ukatech.shillest.net/ukadoc-spec/spec_plugin.html` — UKADOC Project PLUGIN/2.0
- `https://ukatech.shillest.net/ukadoc-spec/list_plugin_event.html` — UKADOC Project PLUGIN Eventリスト
- `https://ukatech.shillest.net/ukadoc-spec/spec_headline.html` — UKADOC Project HEADLINE/2.0
- `https://ukatech.shillest.net/ukadoc-spec/manual_translator.html` — UKADOC Project トランスレータ（MAKOTO）
- `https://ukatech.shillest.net/ukadoc-spec/list_shiori_event_ex.html` — UKADOC Project SHIORI Eventリスト（外部）
- `https://ukatech.shillest.net/ukadoc-spec/spec_web.html` — UKADOC Project Web関連
- `https://ukatech.shillest.net/ukadoc-spec/spec_update_file.html` — UKADOC Project 更新定義ファイル（`updates2.dau` / `updates.txt`）
- `https://ukatech.shillest.net/ukadoc-spec/dev_nar.html` — UKADOC Project 配布用ファイルの作成
- `https://ukatech.shillest.net/ukadoc-spec/dev_bind.html` — UKADOC Project 着せ替えの設定
- `https://ukatech.shillest.net/ukadoc-spec/dev_shell.html` — UKADOC Project シェルの作成
- `https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfacetable.html` — UKADOC Project `surfacetable.txt`

## 2. Baseware Audit & Cross-Platform Addition (`UKG-02`)

- **Utatane（転寝）**:
  - GitHub: `https://github.com/opera7133/Utatane`（HTTP 200 OK: `macOS向け伺か互換ベースウェア / Ukagaka-compatible base software for macOS`）
  - 公式サイト: `https://dl.wmsci.com/utatane/`（HTTP 200 OK）
  - 特徴: macOS 14 以降（Apple Silicon / Intel）向け互換ベースウェア。`.nar` 読み込み、SSTP、RSS/HEADLINE、ネイティブ SAORI 互換（`mciaudior` 等）などを実装。
- **偽林檎（NiseRingo / `UKG-02-09`）疎通確認結果**:
  - `http://www.ps.sakura.ne.jp/~phonohawk/` は DNS 名前解決不可（`www.ps.sakura.ne.jp` 応答なし）を確認。
  - `Status` を `unverified` から `dead-archived` へ確定し、Wayback Machine 退避 URL を継続参照先とする。

## 3. Extensions, SAORI/PLUGIN & Visual Asset Directories (`UKG-04`)

- **`ukatech/csaori`**: `https://github.com/ukatech/csaori`（HTTP 200 OK: `csaori: ukagaka "SAORI" (and PLUGIN) base library`）— SAORI / PLUGIN 開発用 C++ ベースライブラリ（`proxy_ex` 等の基盤）。
- **`ssu`（里々標準同梱 SAORI）**: `https://ukatech.shillest.net/satori-docs/` / `https://github.com/ukatech/satoriya-shiori` — 里々に標準統合・同梱され、計算・条件分岐・文字列操作・正規表現・配列・ファイル操作を提供する定番ユーティリティ SAORI。
- **`nikolat/ukadonyu`（うかどんゅう）**: `https://github.com/nikolat/ukadonyu`（HTTP 200 OK: `うかどんクライアント`）— うかどん（Mastodon）連携用 PLUGIN の代表実装。
- **`freeshell Wiki*`**: `https://wikiwiki.jp/feeshell/`（HTTP 200 OK: `freeshell Wiki*`）— 伺か用フリーシェル配布情報・利用条件の集積 Wiki。

## 4. Dev Tools & Official Starter Templates (`UKG-05`)

- **Tama / `tamacs` (`YAYA-shiori/tama`)**: `https://github.com/YAYA-shiori/tama`（HTTP 200 OK: `Tama - AYA5 Console`）— AYA5/YAYA コンソールおよび CLI 検証ツール（`tamacs` / `tamac` による辞書静的チェック・リクエスト送信）。
- **紺野ややめ (`YAYA-shiori/konnoyayame`)**: `https://github.com/YAYA-shiori/konnoyayame`（HTTP 200 OK: `YAYAのテンプレートゴースト「紺野ややめ」です`）— YAYA 代表テンプレートゴースト。
- **ポストと狛犬 (`ukatech/POST_and_KOMAINU_V2`)**: `https://github.com/ukatech/POST_and_KOMAINU_V2`（HTTP 200 OK）— 里々（SATORI）の公式代表テンプレートゴースト（UTF-8 / Unicode 版対応）。

## 5. Community Link Hubs, Events & Historical SHIORI Lineage (`UKG-03` / `UKG-06` / `UKG-07`)

- **うかぼーど 伺かリンク集**: `https://scrapbox.io/uka-board/`（HTTP 200 OK: `うかぼーど 伺かリンク集`）— Cosense（旧 Scrapbox）上の総合リンク集。SHIORI 別 Tips・制作情報・イベント情報を集積。
- **伺か・伺的 Advent Calendar（Adventar）**: `https://adventar.org/calendars?query=%E4%BC%BA%E3%81%8B`（HTTP 200 OK）— 毎年 12 月開催のリレー形式技術・創作記事企画。
- **歴史的 SHIORI 系譜の確認**:
  - **文（AYA Ver.5）**: YAYA（Yet Another AYA）の直接の元祖となる汎用スクリプト型 SHIORI。開発終了後、YAYA が互換・拡張を継承。
  - **美坂（Misaka）**: 本家 MATERIA 作者系譜で設計された初期 SHIORI。クローズドソースであったため、初期の非 Windows ベースウェア（`ninix-aya` / `Ikagaka` 等）で互換実装上の重要トピックとなった。
