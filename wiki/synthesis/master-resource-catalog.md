---
title: "Master Resource Catalog (Ukagaka Knowledge Directory)"
type: synthesis
description: "UKG-01〜UKG-07 に分類された全伺か資料群の横断マスター目録（ID・ドメイン・URL・Authority・Status・Archive・詳細ノートを一元管理）。"
created: "2026-12-28"
updated: "2026-12-28"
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
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T08:15:00Z"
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

本ドキュメントは、`nanai-ukagaka-knowledge` に登録された全資料群の**横断マスター目録**である。メタデータ定義（`Authority` / `Status` / `Archive`）は [Ukagaka Taxonomy & Catalog Schema](../concepts/ukagaka-taxonomy-and-catalog-schema.md) を参照。最終確認日: **2026-12-28**。

## Summary by Domain

| Code | Domain | Registered Entries | Detail Note |
| :--- | :--- | :--- | :--- |
| `UKG-01` | コア仕様・プロトコル・設定ファイル | 21 | [ukadoc-and-ukatech-specifications.md](../sources/ukadoc-and-ukatech-specifications.md) |
| `UKG-02` | ベースウェア（実行基盤） | 9 | [basewares-catalog.md](../sources/basewares-catalog.md) |
| `UKG-03` | SHIORI（思考エンジン） | 9 | [shiori-engines-catalog.md](../sources/shiori-engines-catalog.md) |
| `UKG-04` | 拡張モジュール・表現資産 | 7 | [extensions-and-assets-catalog.md](../sources/extensions-and-assets-catalog.md) |
| `UKG-05` | 開発ツール・テンプレート・AI 支援 | 7 | [dev-tools-and-ai-workflows-catalog.md](../sources/dev-tools-and-ai-workflows-catalog.md) |
| `UKG-06` | ポータル・配布・検索・コミュニティ | 9 | [portals-community-and-archives-catalog.md](../sources/portals-community-and-archives-catalog.md) |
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
| `UKG-01-13` | `UKG-01` | DLL 共通仕様・MAKOTO・PLUGIN/2.0 | https://ukatech.shillest.net/ukadoc-spec/ | `primary` | `active` | https://github.com/ukatech/ukadoc-spec |
| `UKG-01-14` | `UKG-01` | ゴースト `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_ghost.html | `primary` | `active` | - |
| `UKG-01-15` | `UKG-01` | シェル `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_shell.html | `primary` | `active` | - |
| `UKG-01-16` | `UKG-01` | シェル `surfaces.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfaces.html | `primary` | `active` | - |
| `UKG-01-17` | `UKG-01` | バルーン `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_balloon.html | `primary` | `active` | - |
| `UKG-01-18` | `UKG-01` | `install.txt`・除外/削除ファイル | https://ukatech.shillest.net/ukadoc-spec/descript_install.html | `primary` | `active` | - |
| `UKG-01-19` | `UKG-01` | ネットワーク更新（`updates2.dau`） | https://ukatech.shillest.net/ukadoc-spec/dev_update.html | `primary` | `active` | - |
| `UKG-01-20` | `UKG-01` | MATERIA 仕様書（うさださくら） | https://usada.sakura.vg/contents/specification.html | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/contents/specification.html |
| `UKG-01-21` | `UKG-01` | C.R.O.W. リファレンス | http://crow.aqrs.jp/reference/all/ | `archive` | `legacy` | https://web.archive.org/web/*/http://crow.aqrs.jp/reference/all/ |
| `UKG-02-01` | `UKG-02` | SSP（ばぐとら研究所） | https://ssp.shillest.net/ | `primary` | `active` | - |
| `UKG-02-02` | `UKG-02` | ninix-kagari | https://github.com/Tatakinov/ninix-kagari | `primary` | `maintenance` | - |
| `UKG-02-03` | `UKG-02` | ninixw | https://github.com/Tatakinov/ninixw | `primary` | `active` | - |
| `UKG-02-04` | `UKG-02` | Ikagaka (`Ikagaka.js`) | https://github.com/Ikagaka | `primary` | `maintenance` | https://ikagaka.github.io/Ikagaka.demo/ |
| `UKG-02-05` | `UKG-02` | Cuttlebone | https://github.com/Ikagaka/cuttlebone | `primary` | `maintenance` | - |
| `UKG-02-06` | `UKG-02` | `nanai-android-mascot` (`nam`) | [UKG-08 Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md) | `primary` | `active` | - |
| `UKG-02-07` | `UKG-02` | MATERIA（うさださくら） | https://usada.sakura.vg/ | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/ |
| `UKG-02-08` | `UKG-02` | C.R.O.W. (`crow`) | http://crow.aqrs.jp/ | `archive` | `legacy` | https://web.archive.org/web/*/http://crow.aqrs.jp/ |
| `UKG-02-09` | `UKG-02` | 偽林檎（NiseRingo） | http://www.ps.sakura.ne.jp/~phonohawk/ | `archive` | `unverified` | https://web.archive.org/web/*/http://www.ps.sakura.ne.jp/~phonohawk/ |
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
| `UKG-04-02` | `UKG-04` | トランスレータ（MAKOTO）仕様 | https://ukatech.shillest.net/ukadoc-spec/ | `primary` | `active` | - |
| `UKG-04-03` | `UKG-04` | PLUGIN/2.0 仕様 | https://ukatech.shillest.net/ukadoc-spec/ | `primary` | `active` | - |
| `UKG-04-04` | `UKG-04` | `surfaces.txt` (SERIKO / MAYUNA) | https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfaces.html | `primary` | `active` | - |
| `UKG-04-05` | `UKG-04` | シェル `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_shell.html | `primary` | `active` | - |
| `UKG-04-06` | `UKG-04` | バルーン `descript.txt` | https://ukatech.shillest.net/ukadoc-spec/descript_balloon.html | `primary` | `active` | - |
| `UKG-04-07` | `UKG-04` | BALLOON TOWN | https://ghosttown.mikage.jp/balloontown.html | `secondary` | `active` | https://web.archive.org/web/*/https://ghosttown.mikage.jp/balloontown.html |
| `UKG-05-01` | `UKG-05` | さとりすと2 (`Satolist2`) | https://github.com/kanadelab/Satolist2 | `primary` | `active` | https://nanachi.sakura.ne.jp/satolist.html |
| `UKG-05-02` | `UKG-05` | 幸水 (`kosui`) | https://ukatech.shillest.net/kawari-docs/ | `primary` | `active` | https://github.com/ukatech/kawari |
| `UKG-05-03` | `UKG-05` | 里々内蔵 Lint (`satori.dll` Mc206-1+) | https://ukatech.shillest.net/satori-docs/ | `primary` | `active` | https://github.com/ukatech/satoriya-shiori |
| `UKG-05-04` | `UKG-05` | `ukagaka-developer` | https://github.com/ukatech/ukagaka-developer | `primary` | `active` | - |
| `UKG-05-05` | `UKG-05` | `ukagaka-satori-helper` | https://github.com/earlduant/ukagaka-satori-helper | `secondary` | `active` | - |
| `UKG-05-06` | `UKG-05` | `ukagaka-doc` MCP サーバー | https://ssp.shillest.net/ukadoc/mcp | `primary` | `active` | - |
| `UKG-05-07` | `UKG-05` | 伺か開発情報検索 | https://ukadev.shillest.net/ | `primary` | `active` | - |
| `UKG-06-01` | `UKG-06` | 独立伺か研究施設 ばぐとら研究所 | https://ssp.shillest.net/ | `primary` | `active` | - |
| `UKG-06-02` | `UKG-06` | ゴーストキャプターさくら | http://buynowforsale.shillest.net/ghosts/ | `secondary` | `active` | - |
| `UKG-06-03` | `UKG-06` | うかフィード (`feed.ukagaka.net`) | https://feed.ukagaka.net/ | `secondary` | `active` | - |
| `UKG-06-04` | `UKG-06` | ghost-log | https://ghost-log.net/ | `secondary` | `active` | - |
| `UKG-06-05` | `UKG-06` | GHOST TOWN | https://ghosttown.mikage.jp/ | `secondary` | `active` | https://web.archive.org/web/*/https://ghosttown.mikage.jp/ |
| `UKG-06-06` | `UKG-06` | うかろだ。2nd | http://colorbox.saloon.jp/ghost_nar/ | `secondary` | `active` | https://web.archive.org/web/*/http://colorbox.saloon.jp/ghost_nar/ |
| `UKG-06-07` | `UKG-06` | Ukagaka Dream Team | https://ukagakadreamteam.com/ | `secondary` | `active` | https://github.com/Ukagaka-Dream-Team |
| `UKG-06-08` | `UKG-06` | Shillest Net（親ハブ） | https://shillest.net/ | `primary` | `active` | - |
| `UKG-06-09` | `UKG-06` | うかどん（Ukadon） | https://ukadon.shillest.net/ | `primary` | `active` | - |
| `UKG-07-01` | `UKG-07` | 伺かwiki (`atwiki`) | https://w.atwiki.jp/ukagakawiki/ | `archive` | `legacy` | https://web.archive.org/web/*/https://w.atwiki.jp/ukagakawiki/ |
| `UKG-07-02` | `UKG-07` | Disc-2 | http://disc2.s56.xrea.com/ | `archive` | `dead-archived` | https://web.archive.org/web/*/http://disc2.s56.xrea.com/ |
| `UKG-07-03` | `UKG-07` | うさださくら（本家アーカイブ） | https://usada.sakura.vg/ | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/ |
| `UKG-07-04` | `UKG-07` | うかべん（伺的ソフトウェア勉強会） | https://study.shillest.net/ | `primary` | `legacy` | https://web.archive.org/web/*/https://study.shillest.net/ |

## Audit Queue (Next Maintenance Pass)

- `UKG-02-09`（偽林檎 / NiseRingo）: 本家サイトの現在疎通と Wayback 特定スナップショット確認。
- 拡張予定カテゴリ:
  - 主要 SAORI 個別目録（`ssu`・音声・OS 情報・ネットワーク系など）の増補。
  - 日本語圏の代表的ゴースト制作入門記事・アドベントカレンダー良記事の精選追加。
  - 歴史的 SHIORI（AYA / 美耳 `misaka` / 文など）のアーカイブ記録追加。

## Related Notes

- [Ukagaka Taxonomy & Catalog Schema](../concepts/ukagaka-taxonomy-and-catalog-schema.md)
- [nam & nanai-ghost Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md)
- [Ukaben (study.shillest.net) Thematic Knowledge Hub](ukaben-study-knowledge-hub.md)
