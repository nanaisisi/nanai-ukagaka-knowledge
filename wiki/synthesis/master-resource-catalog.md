---
title: "Master Resource Catalog (Ukagaka Knowledge Directory)"
type: synthesis
description: "UKG-01〜UKG-07 に分類された全伺か資料群の横断マスター目録（ID・ドメイン・URL・Authority・Status・Archive・詳細ノートを一元管理）。"
created: "2026-12-28"
updated: "2026-12-29"
tags:
  - synthesis/catalog
  - ukagaka/master-index
  - ukagaka/reference
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: shillest-ukaben-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-shillest-and-ukaben-survey.md"
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
  - id: community-ai-tools-mcp-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-community-ai-tools-and-mcp-survey.md"
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
  - id: baseware-expansion-audit-2026-12-29
    resource: "/raw/surveys/2026-12-29-baseware-catalog-expansion-and-ukg-02-13-audit.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:55:00Z"
x-kc-complements:
  - "/wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md"
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/sources/basewares-catalog.md"
  - "/wiki/sources/shiori-engines-catalog.md"
  - "/wiki/sources/extensions-and-assets-catalog.md"
  - "/wiki/sources/dev-tools-and-ai-workflows-catalog.md"
  - "/wiki/sources/portals-community-and-archives-catalog.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "伺か資料マスター目録"
  - "全資料一覧"
---

# Master Resource Catalog (Ukagaka Knowledge Directory)

本ドキュメントは、`nanai-ukagaka-knowledge` に登録された全資料群の**横断マスター目録**である。メタデータ定義（`Authority` / `Status` / `Archive`）は [Ukagaka Taxonomy & Catalog Schema](../concepts/ukagaka-taxonomy-and-catalog-schema.md) を参照。最終確認日: **2026-12-29**。

## Summary by Domain

| Code | Domain | Registered Entries | Detail Note |
| :--- | :--- | :--- | :--- |
| `UKG-01` | コア仕様・プロトコル・設定ファイル | 27 | [ukadoc-and-ukatech-specifications.md](../sources/ukadoc-and-ukatech-specifications.md) |
| `UKG-02` | ベースウェア（実行基盤） | 18 | [basewares-catalog.md](../sources/basewares-catalog.md) |
| `UKG-03` | SHIORI（思考エンジン） | 9 | [shiori-engines-catalog.md](../sources/shiori-engines-catalog.md) |
| `UKG-04` | 拡張モジュール・表現資産 | 11 | [extensions-and-assets-catalog.md](../sources/extensions-and-assets-catalog.md) |
| `UKG-05` | 開発ツール・テンプレート・AI 支援 | 15 | [dev-tools-and-ai-workflows-catalog.md](../sources/dev-tools-and-ai-workflows-catalog.md) |
| `UKG-06` | ポータル・配布・検索・コミュニティ | 11 | [portals-community-and-archives-catalog.md](../sources/portals-community-and-archives-catalog.md) |
| `UKG-07` | 歴史・文化・消失アーカイブ | 4 | [portals-community-and-archives-catalog.md](../sources/portals-community-and-archives-catalog.md) |
| `UKG-08` | 互換実装・検証観点（`nam` & `nanai-ghost`） | Reference Map | [nam-and-nanai-ghost-spec-reference-map.md](nam-and-nanai-ghost-spec-reference-map.md) |

## Complete Cross-Domain Table

| ID | Domain | Name | Primary URL | Authority | Status | Archive / Mirror |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-01-01` | `UKG-01` | UKADOC Project（SSP 公式仕様書） | https://ssp.shillest.net/ukadoc/manual/index.html | `primary` | `active` | - |
| `UKG-01-02` | `UKG-01` | UKADOC Spec (`ukatech` 版) | https://ukatech.shillest.net/ukadoc-spec/ | `primary` | `active` | https://github.com/ukatech/ukadoc-spec |
| `UKG-01-03` | `UKG-01` | SSP ヘルプ | https://ssp.shillest.net/ukadoc/ssphelp/ | `primary` | `active` | https://ukatech.shillest.net/ukadoc-ssp/ |
| `UKG-01-04` | `UKG-01` | `ukagaka-doc` MCP サーバー | https://ssp.shillest.net/ukadoc/mcp | `primary` | `active` | - |
| `UKG-01-05` | `UKG-01` | `metainfo-standard` (`.ukagaka/`) | https://ukatech.shillest.net/metainfo-standard/ | `primary` | `active` | https://github.com/ukatech/metainfo-standard |
| `UKG-01-06` | `UKG-01` | さくらスクリプト一覧 | https://ukatech.shillest.net/ukadoc-spec/list_sakura_script.html | `primary` | `active` | - |
| `UKG-01-07` | `UKG-01` | SHIORI イベント一覧 | https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html | `primary` | `active` | - |
| `UKG-01-08` | `UKG-01` | SHIORI リソース一覧 | https://ukatech.shillest.net/ukadoc-spec/list_shiori_resource.html | `primary` | `active` | - |
| `UKG-01-09` | `UKG-01` | SHIORI/3.0 プロトコル仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_shiori3.html | `primary` | `active` | - |
| `UKG-01-10` | `UKG-01` | SAORI/1.0 & SAORI over DirectSSTP | https://ukatech.shillest.net/ukadoc-spec/spec_saori_ex.html | `primary` | `active` | - |
| `UKG-01-11` | `UKG-01` | SSTP / DirectSSTP 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_sstp.html | `primary` | `active` | - |
| `UKG-01-12` | `UKG-01` | プロパティシステム | https://ukatech.shillest.net/ukadoc-spec/list_propertysystem.html | `primary` | `active` | - |
| `UKG-01-13` | `UKG-01` | DLL 共通仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_dll.html | `primary` | `active` | - |
| `UKG-01-14` | `UKG-01` | ゴースト `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_ghost.html | `primary` | `active` | - |
| `UKG-01-15` | `UKG-01` | シェル `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_shell.html | `primary` | `active` | - |
| `UKG-01-16` | `UKG-01` | シェル `surfaces.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfaces.html | `primary` | `active` | - |
| `UKG-01-17` | `UKG-01` | バルーン `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_balloon.html | `primary` | `active` | - |
| `UKG-01-18` | `UKG-01` | `install.txt`・除外/削除ファイル | https://ukatech.shillest.net/ukadoc-spec/descript_install.html | `primary` | `active` | - |
| `UKG-01-19` | `UKG-01` | ネットワーク更新（`updates2.dau`） | https://ukatech.shillest.net/ukadoc-spec/dev_update.html | `primary` | `active` | - |
| `UKG-01-20` | `UKG-01` | MATERIA 仕様書（うさださくら） | https://usada.sakura.vg/contents/specification.html | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/contents/specification.html |
| `UKG-01-21` | `UKG-01` | C.R.O.W. リファレンス | http://crow.aqrs.jp/reference/all/ | `archive` | `legacy` | https://web.archive.org/web/*/http://crow.aqrs.jp/reference/all/ |
| `UKG-01-22` | `UKG-01` | FMO / Mutex 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_fmo_mutex.html | `primary` | `active` | - |
| `UKG-01-23` | `UKG-01` | PLUGIN/2.0 & PLUGIN Event 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_plugin.html | `primary` | `active` | - |
| `UKG-01-24` | `UKG-01` | HEADLINE/2.0 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_headline.html | `primary` | `active` | - |
| `UKG-01-25` | `UKG-01` | トランスレータ（MAKOTO）仕様 | https://ukatech.shillest.net/ukadoc-spec/manual_translator.html | `primary` | `active` | - |
| `UKG-01-26` | `UKG-01` | SHIORI Event（外部）& Web 関連仕様 | https://ukatech.shillest.net/ukadoc-spec/list_shiori_event_ex.html | `primary` | `active` | - |
| `UKG-01-27` | `UKG-01` | 配布パッケージ・シェル・着せ替え制作ガイド | https://ukatech.shillest.net/ukadoc-spec/dev_nar.html | `primary` | `active` | - |
| `UKG-02-01` | `UKG-02` | SSP（ばぐとら研究所） | https://ssp.shillest.net/ | `primary` | `active` | - |
| `UKG-02-02` | `UKG-02` | ninix-kagari | https://github.com/Tatakinov/ninix-kagari | `primary` | `maintenance` | - |
| `UKG-02-03` | `UKG-02` | ninixw | https://github.com/Tatakinov/ninixw | `primary` | `active` | - |
| `UKG-02-04` | `UKG-02` | Ikagaka (`Ikagaka.js`) | https://github.com/Ikagaka | `primary` | `maintenance` | https://ikagaka.github.io/Ikagaka.demo/ |
| `UKG-02-05` | `UKG-02` | Cuttlebone | https://github.com/Ikagaka/cuttlebone | `primary` | `maintenance` | - |
| `UKG-02-06` | `UKG-02` | `nanai-android-mascot` (`nam`) | https://github.com/nanaisisi/nanai-android-mascot | `primary` | `active` | - |
| `UKG-02-07` | `UKG-02` | MATERIA（うさださくら） | https://usada.sakura.vg/ | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/ |
| `UKG-02-08` | `UKG-02` | C.R.O.W. (`crow`) | http://crow.aqrs.jp/ | `archive` | `legacy` | https://web.archive.org/web/*/http://crow.aqrs.jp/ |
| `UKG-02-09` | `UKG-02` | 偽林檎（NiseRingo） | http://www.ps.sakura.ne.jp/~phonohawk/ | `archive` | `dead-archived` | https://web.archive.org/web/*/http://www.ps.sakura.ne.jp/~phonohawk/ |
| `UKG-02-10` | `UKG-02` | Utatane（転寝） | https://github.com/opera7133/Utatane | `primary` | `active` | https://dl.wmsci.com/utatane/ |
| `UKG-02-11` | `UKG-02` | Engawa (`ukagaka-irono/Engawa`) | https://github.com/ukagaka-irono/Engawa | `primary` | `active` | - |
| `UKG-02-12` | `UKG-02` | pono-droid (`ukagaka-irono/pono-droid`) | https://github.com/ukagaka-irono/pono-droid | `primary` | `active` | - |
| `UKG-02-14` | `UKG-02` | YASSP (`cronfox/YASSP`) | https://github.com/cronfox/YASSP | `primary` | `active` | - |
| `UKG-02-15` | `UKG-02` | Ourin（桜鈴） (`eightman999/Ourin`) | https://github.com/eightman999/Ourin | `primary` | `active` | - |
| `UKG-02-16` | `UKG-02` | Sumika（住処） (`Heyuri/Sumika`) | https://github.com/Heyuri/Sumika | `primary` | `active` | - |
| `UKG-02-17` | `UKG-02` | UKA-droid | https://play.google.com/store/apps/details?id=com.hiro.ukadroid | `primary` | `active` | - |
| `UKG-02-18` | `UKG-02` | Nanidroid | https://play.google.com/store/apps/details?id=com.cattailsw.nanidroid | `primary` | `maintenance` | - |
| `UKG-02-19` | `UKG-02` | areka (`ekicyou/areka`) | https://github.com/ekicyou/areka | `primary` | `active` | - |
| `UKG-03-01` | `UKG-03` | YAYA (`yaya-shiori` / `yaya-docs`) | https://yaya-shiori.github.io/yaya-docs/ | `primary` | `active` | https://github.com/YAYA-shiori/yaya-shiori |
| `UKG-03-02` | `UKG-03` | YAYA システム辞書 (`yaya-dic`) | https://github.com/YAYA-shiori/yaya-dic | `primary` | `active` | - |
| `UKG-03-03` | `UKG-03` | 里々 (`satoriya-shiori` / `satori-docs`) | https://ukatech.shillest.net/satori-docs/ | `primary` | `active` | https://github.com/ukatech/satoriya-shiori |
| `UKG-03-04` | `UKG-03` | 里々Wiki | https://soliton.sub.jp/satori/ | `secondary` | `active` | https://web.archive.org/web/*/https://soliton.sub.jp/satori/ |
| `UKG-03-05` | `UKG-03` | 華和梨 (`kawari` Phase 9 / `kawari-docs`) | https://ukatech.shillest.net/kawari-docs/ | `primary` | `active` | https://github.com/ukatech/kawari |
| `UKG-03-06` | `UKG-03` | Pasta (`ekicyou/pasta`) | https://ekicyou.github.io/pasta/ | `primary` | `active` | https://github.com/ekicyou/pasta |
| `UKG-03-07` | `UKG-03` | 蒼空 (`aosora-shiori`) | https://github.com/kanadelab/aosora-shiori | `primary` | `active` | - |
| `UKG-03-08` | `UKG-03` | 湊 (`minato`) | https://github.com/mizuki-yura/minato | `primary` | `active` | - |
| `UKG-03-09` | `UKG-03` | YAYA Fundamentals (English) | https://github.com/Zichqec/YAYA_Fundamentals | `secondary` | `active` | - |
| `UKG-04-01` | `UKG-04` | SAORI/1.0 & SAORI over DirectSSTP | https://ukatech.shillest.net/ukadoc-spec/spec_saori_ex.html | `primary` | `active` | - |
| `UKG-04-02` | `UKG-04` | トランスレータ（MAKOTO）仕様 | https://ukatech.shillest.net/ukadoc-spec/manual_translator.html | `primary` | `active` | - |
| `UKG-04-03` | `UKG-04` | PLUGIN/2.0 仕様 | https://ukatech.shillest.net/ukadoc-spec/spec_plugin.html | `primary` | `active` | - |
| `UKG-04-04` | `UKG-04` | `surfaces.txt` (SERIKO / MAYUNA) | https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfaces.html | `primary` | `active` | - |
| `UKG-04-05` | `UKG-04` | シェル `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_shell.html | `primary` | `active` | - |
| `UKG-04-06` | `UKG-04` | バルーン `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_balloon.html | `primary` | `active` | - |
| `UKG-04-07` | `UKG-04` | BALLOON TOWN | https://ghosttown.mikage.jp/balloontown.html | `secondary` | `active` | https://web.archive.org/web/*/https://ghosttown.mikage.jp/balloontown.html |
| `UKG-04-08` | `UKG-04` | `csaori` (`ukatech/csaori`) | https://github.com/ukatech/csaori | `primary` | `active` | - |
| `UKG-04-09` | `UKG-04` | `ssu`（里々標準同梱 SAORI） | https://ukatech.shillest.net/satori-docs/ | `primary` | `active` | https://github.com/ukatech/satoriya-shiori |
| `UKG-04-10` | `UKG-04` | `ukadonyu`（うかどんゅう） | https://github.com/nikolat/ukadonyu | `primary` | `active` | - |
| `UKG-04-11` | `UKG-04` | `freeshell Wiki*` | https://wikiwiki.jp/feeshell/ | `secondary` | `active` | https://web.archive.org/web/*/https://wikiwiki.jp/feeshell/ |
| `UKG-05-01` | `UKG-05` | さとりすと2 (`Satolist2`) | https://github.com/kanadelab/Satolist2 | `primary` | `active` | https://nanachi.sakura.ne.jp/satolist.html |
| `UKG-05-02` | `UKG-05` | 幸水 (`kosui`) | https://ukatech.shillest.net/kawari-docs/ | `primary` | `active` | https://github.com/ukatech/kawari |
| `UKG-05-03` | `UKG-05` | 里々内蔵 Lint (`satori.dll` Mc206-1+) | https://ukatech.shillest.net/satori-docs/ | `primary` | `active` | https://github.com/ukatech/satoriya-shiori |
| `UKG-05-04` | `UKG-05` | `ukagaka-developer` | https://github.com/ukatech/ukagaka-developer | `primary` | `active` | - |
| `UKG-05-05` | `UKG-05` | `ukagaka-satori-helper` | https://github.com/earlduant/ukagaka-satori-helper | `secondary` | `active` | - |
| `UKG-05-06` | `UKG-05` | `ukagaka-doc` MCP サーバー | https://ssp.shillest.net/ukadoc/mcp | `primary` | `active` | - |
| `UKG-05-07` | `UKG-05` | 伺か開発情報検索 | https://ukadev.shillest.net/ | `primary` | `active` | - |
| `UKG-05-08` | `UKG-05` | Tama / `tamacs` (`YAYA-shiori/tama`) | https://github.com/YAYA-shiori/tama | `primary` | `active` | - |
| `UKG-05-09` | `UKG-05` | 紺野ややめ (`YAYA-shiori/konnoyayame`) | https://github.com/YAYA-shiori/konnoyayame | `primary` | `active` | - |
| `UKG-05-10` | `UKG-05` | ポストと狛犬 (`ukatech/POST_and_KOMAINU_V2`) | https://github.com/ukatech/POST_and_KOMAINU_V2 | `primary` | `active` | - |
| `UKG-05-11` | `UKG-05` | SSP 内蔵 MCP サーバー (`mcp.exe`) | https://ssp.shillest.net/ukadoc/ssphelp/other.html#ssp%E5%86%85%E8%94%B5%E3%81%AEmcp%E3%82%B5%E3%83%BC%E3%83%90 | `primary` | `active` | https://ssp.shillest.net/ukadoc/ssphelp/about-mcp-exe.html |
| `UKG-05-12` | `UKG-05` | ゴースト検索用リモート MCP | https://buynowforsale.shillest.net/ghosts/mcp | `secondary` | `active` | - |
| `UKG-05-13` | `UKG-05` | `ukagaka-doc-mcp`（ローカル/セルフホスト版） | https://github.com/finelagusaz/ukagaka-doc-mcp | `secondary` | `active` | - |
| `UKG-05-14` | `UKG-05` | 公式ドキュメント群 `llms.txt` インデックス | https://ukatech.shillest.net/ukadoc-spec/llms.txt | `primary` | `active` | - |
| `UKG-05-15` | `UKG-05` | `nanai-ghost`（互換検証リファレンス群） | https://github.com/nanaisisi/nanai-ghost | `secondary` | `active` | - |
| `UKG-06-01` | `UKG-06` | 独立伺か研究施設 ばぐとら研究所 | https://ssp.shillest.net/ | `primary` | `active` | - |
| `UKG-06-02` | `UKG-06` | ゴーストキャプターさくら | http://buynowforsale.shillest.net/ghosts/ | `secondary` | `active` | - |
| `UKG-06-03` | `UKG-06` | うかフィード (`feed.ukagaka.net`) | https://feed.ukagaka.net/ | `secondary` | `active` | - |
| `UKG-06-04` | `UKG-06` | ghost-log | https://ghost-log.net/ | `secondary` | `active` | - |
| `UKG-06-05` | `UKG-06` | GHOST TOWN | https://ghosttown.mikage.jp/ | `secondary` | `active` | https://web.archive.org/web/*/https://ghosttown.mikage.jp/ |
| `UKG-06-06` | `UKG-06` | うかろだ。2nd | http://colorbox.saloon.jp/ghost_nar/ | `secondary` | `active` | https://web.archive.org/web/*/http://colorbox.saloon.jp/ghost_nar/ |
| `UKG-06-07` | `UKG-06` | Ukagaka Dream Team | https://ukagakadreamteam.com/ | `secondary` | `active` | https://github.com/Ukagaka-Dream-Team |
| `UKG-06-08` | `UKG-06` | Shillest Net（親ハブ） | https://shillest.net/ | `primary` | `active` | - |
| `UKG-06-09` | `UKG-06` | うかどん（Ukadon） | https://ukadon.shillest.net/ | `primary` | `active` | - |
| `UKG-06-10` | `UKG-06` | うかぼーど 伺かリンク集 | https://scrapbox.io/uka-board/ | `secondary` | `active` | - |
| `UKG-06-11` | `UKG-06` | 伺か・伺的 Advent Calendar | https://adventar.org/calendars?query=%E4%BC%BA%E3%81%8B | `secondary` | `active` | - |
| `UKG-07-01` | `UKG-07` | 伺かwiki (`atwiki`) | https://w.atwiki.jp/ukagakawiki/ | `archive` | `legacy` | https://web.archive.org/web/*/https://w.atwiki.jp/ukagakawiki/ |
| `UKG-07-02` | `UKG-07` | Disc-2 | http://disc2.s56.xrea.com/ | `archive` | `dead-archived` | https://web.archive.org/web/*/http://disc2.s56.xrea.com/ |
| `UKG-07-03` | `UKG-07` | うさださくら（本家アーカイブ） | https://usada.sakura.vg/ | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/ |
| `UKG-07-04` | `UKG-07` | うかべん（伺的ソフトウェア勉強会） | https://study.shillest.net/ | `primary` | `legacy` | https://web.archive.org/web/*/https://study.shillest.net/ |

## Audit Queue (Next Maintenance Pass)

- 完了済み（2026-12-29）: `UKG-02` のクロスプラットフォーム・非 SSP 互換ベースウェア拡充（`UKG-02-14` YASSP、`UKG-02-15` Ourin、`UKG-02-16` Sumika、`UKG-02-17` UKA-droid、`UKG-02-18` Nanidroid、`UKG-02-19` areka を追加）および `UKG-02-13`（`nanai-android-mascot Scoop Bucket`）の誤分類・重複登録廃止（欠番化・`UKG-02-06` 側配布情報へ統合）。
- 完了済み（2026-12-28）: `UKG-02-09`（偽林檎 / NiseRingo）の DNS 消失確認と `dead-archived` 確定、UKADOC 個別プロトコル URL 補完（FMO / PLUGIN / HEADLINE / MAKOTO / DLL）、`Utatane`・`csaori`・`ssu`・`ukadonyu`・`freeshell Wiki*`・`Tama/tamacs`・代表テンプレート（紺野ややめ / ポストと狛犬）・うかぼーど・伺かアドベントカレンダー・コミュニティ AI 連携資産（SSP 内蔵 MCP / ゴースト検索 MCP / ローカル版 `ukagaka-doc-mcp` / 公式 docs `llms.txt` 群）の登録。
- 今後の拡張予定カテゴリ:
  - 音声・OS 連携など追加の定番個別 SAORI（配布元の一次疎通確認付き）の増補。
  - 華和梨・新世代 SHIORI（Pasta / 蒼空 / 湊）のテンプレートゴーストおよび日本語チュートリアルの精選追加。
  - シェル座標確認・当たり判定補助・`.nar` パッケージング系 GUI ツールの一次確認と目録化。

## Related Notes

- [Ukagaka Taxonomy & Catalog Schema](../concepts/ukagaka-taxonomy-and-catalog-schema.md)
- [nam & nanai-ghost Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md)
- [Ukagaka Baseware Expansion Plan](ukagaka-baseware-expansion-plan.md)
- [Ukaben (study.shillest.net) Thematic Knowledge Hub](ukaben-study-knowledge-hub.md)
