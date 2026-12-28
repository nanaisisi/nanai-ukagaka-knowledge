---
title: "UKG-01: UKADOC & ukatech Specifications Catalog"
type: source-summary
description: "UKADOC Project、SSP ヘルプ、プロトコル仕様（SHIORI/SAORI/MAKOTO/PLUGIN/SSTP）、設定ファイル、metainfo-standard、MCP サーバーの一次仕様目録。"
created: "2026-12-28"
updated: "2026-12-29"
tags:
  - ukagaka/spec
  - ukagaka/ukadoc
  - ukagaka/protocol
  - catalog/ukg-01
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:20:00Z"
x-kc-complements:
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/concepts/ukagaka-architecture-layers.md"
  - "/wiki/concepts/ukagaka-cross-baseware-compatibility-pitfalls.md"
  - "/wiki/concepts/ukagaka-distribution-and-community-conventions.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "UKG-01"
  - "UKADOC 仕様目録"
---

# `UKG-01`: Core Specifications, Protocols & File Formats

伺かの仕様確認において最優先で参照すべき**一次仕様書群（SSOT）**。現代のデファクト標準は **UKADOC Project** および **Ukagaka Tech Team (`ukatech`)** により整備されている。

## 1. Master Specification Portals & Machine-Readable Access

| ID | Resource | URL | Authority | Status | Archive | Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-01-01` | UKADOC Project（SSP 公式仕様書） | https://ssp.shillest.net/ukadoc/manual/index.html | `primary` | `active` | - | SSP 公式仕様書の正本トップ。プロトコル・タグ・イベント・設定ファイル全般を網羅。 |
| `UKG-01-02` | UKADOC Spec (`ukatech` 版) | https://ukatech.shillest.net/ukadoc-spec/ | `primary` | `active` | https://github.com/ukatech/ukadoc-spec | `ukatech` が運用する UKADOC 仕様書サイトおよび Markdown ソースリポジトリ。 |
| `UKG-01-03` | SSP ヘルプ（`ukadoc-ssp`） | https://ssp.shillest.net/ukadoc/ssphelp/ | `primary` | `active` | https://ukatech.shillest.net/ukadoc-ssp/ | SSP 本体の使い方・設定・機能・基本情報等を解説する公式ヘルプ（[ukatech/ukadoc-ssp](https://github.com/ukatech/ukadoc-ssp)）。 |
| `UKG-01-04` | `ukagaka-doc` MCP サーバー | https://ssp.shillest.net/ukadoc/mcp | `primary` | `active` | - | UKADOC・SSP ヘルプ・YAYA/里々/華和梨/蒼空/湊/Pasta 各公式 docs を横断検索できる Streamable HTTP MCP。 |
| `UKG-01-05` | `metainfo-standard` (`.ukagaka/`) | https://ukatech.shillest.net/metainfo-standard/ | `primary` | `active` | https://github.com/ukatech/metainfo-standard | Web アプリ・カタログ連携用にゴーストの基本情報やプレビューを `.ukagaka/` に記述する標準規格。 |

## 2. Core Protocol & Script Specifications (`ukadoc-spec`)

| ID | Topic | Direct Spec URL | Authority | Status | Scope |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-01-06` | さくらスクリプト一覧 | https://ukatech.shillest.net/ukadoc-spec/list_sakura_script.html | `primary` | `active` | `\0`・`\s`・`\q`・`\![...]`・音声・選択・待機等の全制御タグ仕様。 |
| `UKG-01-07` | SHIORI イベント一覧 | https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html | `primary` | `active` | `OnBoot`・`OnSecondChange`・`OnMouseMove`・`OnSurfaceRestore` 等の全イベントと Reference。 |
| `UKG-01-08` | SHIORI リソース一覧 | https://ukatech.shillest.net/ukadoc-spec/list_shiori_resource.html | `primary` | `active` | `homeurl`・`sakura.recommendsites`・`username` 等の GET リソース仕様。 |
| `UKG-01-09` | SHIORI/3.0 プロトコル仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_shiori3.html | `primary` | `active` | ベースウェアと SHIORI 間の要求/応答ヘッダ・文字コード・ステータスコード規約。 |
| `UKG-01-10` | SAORI/1.0 & SAORI over DirectSSTP | https://ukatech.shillest.net/ukadoc-spec/spec_saori_ex.html | `primary` | `active` | SAORI プロトコル、Universal/Basic 区分、SSP 内蔵モジュール（`internal_*`）仕様。 |
| `UKG-01-11` | SSTP / DirectSSTP 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_sstp.html | `primary` | `active` | 外部アプリ連携用のソケット/DirectSSTP プロトコル仕様（既定ポート 9801 等）。 |
| `UKG-01-12` | プロパティシステム | https://ukatech.shillest.net/ukadoc-spec/list_propertysystem.html | `primary` | `active` | `%property[...]`、`uuid`、ベースウェア状態参照のためのプロパティ一覧。 |
| `UKG-01-13` | DLL 共通仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_dll.html | `primary` | `active` | SHIORI/SAORI/PLUGIN 等 DLL の `load`/`unload`/`request` 共通メモリ契約（GlobalAlloc / HGLOBAL）。 |
| `UKG-01-22` | FMO / Mutex 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_fmo_mutex.html | `primary` | `active` | File Mapping Object による起動中ゴースト公開と SSTP/外部ツール連携、排他制御（Mutex）規約。 |
| `UKG-01-23` | PLUGIN/2.0 & PLUGIN Event | https://ukatech.shillest.net/ukadoc-spec/spec_plugin.html | `primary` | `active` | ベースウェア常駐拡張規格とイベント一覧（`list_plugin_event.html` / `descript_plugin.html` 併設）。 |
| `UKG-01-24` | HEADLINE/2.0 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_headline.html | `primary` | `active` | RSS・ヘッドラインセンサの取得/解析モジュール仕様と `descript.txt` 規約。 |
| `UKG-01-25` | トランスレータ（MAKOTO）仕様 | https://ukatech.shillest.net/ukadoc-spec/manual_translator.html | `primary` | `active` | SHIORI 応答スクリプトや文字列を直前変換するフィルタモジュール（`makoto.dll`）の配置と挙動。 |
| `UKG-01-26` | SHIORI Event（外部）& Web 関連仕様 | https://ukatech.shillest.net/ukadoc-spec/list_shiori_event_ex.html | `primary` | `active` | 外部連携・通信イベントおよび Web 関連仕様（`spec_web.html`）。 |

## 3. Configuration, Shell, Balloon & Distribution Formats (`ukadoc-spec`)

| ID | File / Format | Direct Spec URL | Authority | Status | Scope |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-01-14` | ゴースト `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_ghost.html | `primary` | `active` | `name`・`sakura.name`・`kero.name`・`shiori`・`charset` 等のゴースト定義。 |
| `UKG-01-15` | シェル `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_shell.html | `primary` | `active` | シェル名、バルーンオフセット、着せ替え（`sakura.bindgroup*`）等の定義。 |
| `UKG-01-16` | シェル `surfaces.txt` (SERIKO / MAYUNA) | https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfaces.html | `primary` | `active` | サーフェス合成（`element`）、SERIKO アニメーション、当たり判定（`collision` / `collisionex`）、`point.basepos`、着せ替え。 |
| `UKG-01-17` | バルーン `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_balloon.html | `primary` | `active` | テキスト描画矩形、フォント、文字色、選択肢マーカ、アンカー描画等の定義。 |
| `UKG-01-18` | `install.txt`・除外/削除ファイル | https://ukatech.shillest.net/ukadoc-spec/descript_install.html | `primary` | `active` | `.nar` インストール設定、`install.txt`、`.narignore`、`.updateignore`、`delete.txt`。 |
| `UKG-01-19` | ネットワーク更新（`updates2.dau`） | https://ukatech.shillest.net/ukadoc-spec/dev_update.html | `primary` | `active` | `homeurl`、更新定義ファイル（`spec_update_file.html`）、MD5/ファイル差分更新の手順と制約。 |
| `UKG-01-27` | 配布パッケージ・シェル・着せ替え制作ガイド | https://ukatech.shillest.net/ukadoc-spec/dev_nar.html | `primary` | `active` | `.nar` 配布作成（`dev_nar.html`）、シェル制作（`dev_shell.html` / `descript_shell_surfacetable.html`）、着せ替え（`dev_bind.html`）。 |

## 4. Historical Baseline Specification Reference

| ID | Resource | URL | Authority | Status | Archive | Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-01-20` | MATERIA 仕様書（うさださくら） | https://usada.sakura.vg/contents/specification.html | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/contents/specification.html | 初期本家ベースウェア MATERIA 時代の原初仕様。歴史的経緯と初期互換性の背景理解に有用。 |
| `UKG-01-21` | C.R.O.W. リファレンス | http://crow.aqrs.jp/reference/all/ | `archive` | `legacy` | https://web.archive.org/web/*/http://crow.aqrs.jp/reference/all/ | 旧世代互換ベースウェア C.R.O.W. のリファレンス。過去ゴースト解析時の差分把握に有用。 |

## 5. License & Attribution Notes

- **`ukadoc-spec` / `ukadoc-ssp`**: [クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)（文書および `scripts/` 内のプログラムを含む）。利用時は原著作者のクレジットとして **UKADOC project** の名前またはサイトへのリンク（https://ukatech.shillest.net/ukadoc-spec/ / https://ukatech.shillest.net/ukadoc-ssp/）を示すこと。
- **SSP 本体**: 著作権は **C.Ponapalt** および元開発者 **DOIchan!** に帰属する**フリーウェア**（詳細: [SSP の基本情報](https://github.com/ukatech/ukadoc-ssp/blob/main/about/ssp.md)）。二次配布（雑誌収録等）時は事前連絡推奨。
- **SSP ヘルプ図版（エミリとテディ / シェル FA-X）**: 著作権は **Emily/Phase4.5 Project** に帰属し、[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja) のもとで利用されている（本文の CC BY 4.0 とは別条件）。

## Related Notes

- [Ukagaka Architecture Layers](../concepts/ukagaka-architecture-layers.md)
- [Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md)
- [Distribution & Community Conventions](../concepts/ukagaka-distribution-and-community-conventions.md)
- [ukatech & SSP Ecosystem](../entities/ukatech-and-ssp-ecosystem.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
- [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
