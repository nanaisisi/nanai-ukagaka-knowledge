---
title: "UKG-06 & UKG-07: Portals, Community, Distribution & Historical Archives Catalog"
type: source-summary
description: "ばぐとら研究所・ゴーストキャプターさくら・うかフィード・ghost-log・GHOST TOWN・うかろだ。2nd・Ukagaka Dream Team 等の現行コミュニティ基盤と、Disc-2・伺かwiki 等の歴史的アーカイブ目録。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - ukagaka/portal
  - ukagaka/community
  - ukagaka/archive
  - catalog/ukg-06
  - catalog/ukg-07
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: shillest-ukaben-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-shillest-and-ukaben-survey.md"
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:20:00Z"
x-kc-complements:
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/entities/ukagaka-dream-team.md"
  - "/wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md"
  - "/wiki/concepts/ukagaka-distribution-and-community-conventions.md"
aliases:
  - "UKG-06"
  - "UKG-07"
  - "ポータル・コミュニティ・アーカイブ目録"
---

# `UKG-06` & `UKG-07`: Portals, Community & Historical Archives

伺か界隈は中央集権プラットフォームではなく、個人サイト・更新フィード・データベース・アップローダー・GitHub リポジトリが緩やかに結合した分散コミュニティとして続いてきた。現行の探索ハブ（`UKG-06`）と、歴史的経緯・消失資料の保全経路（`UKG-07`）を分けて整理する。

## 1. `UKG-06`: Active Portals, Feeds, Directories & Distribution Hubs

| ID | Site / Project | Role | URL | Authority | Status | Archive | Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-06-01` | **独立伺か研究施設 ばぐとら研究所** | 公式ハブ・総合ポータル | https://ssp.shillest.net/ | `primary` | `active` | - | SSP 公式配布元であり、UKADOC・各種ベースウェア・開発資料・リンク集への起点となる総合ハブ。 |
| `UKG-06-02` | **ゴーストキャプターさくら** | 更新捕捉・一覧フィード | http://buynowforsale.shillest.net/ghosts/ | `secondary` | `active` | - | SSP 対応ゴーストのネットワーク更新情報を自動捕捉し、一覧表示・フィード配信するサービス。 |
| `UKG-06-03` | **うかフィード (`feed.ukagaka.net`)** | 投稿型ニュースフィード | https://feed.ukagaka.net/ | `secondary` | `active` | - | 自薦・他薦を問わず伺か関連の公開・更新告知やイベント情報を投稿・閲覧できるフィード。 |
| `UKG-06-04` | **ghost-log** | 更新情報まとめブログ | https://ghost-log.net/ | `secondary` | `active` | - | 新規ゴースト・SSP・`ninix-kagari` 等の更新情報を継続的に記録・紹介している情報サイト。 |
| `UKG-06-05` | **GHOST TOWN** | ゴースト検索データベース | https://ghosttown.mikage.jp/ | `secondary` | `active` | https://web.archive.org/web/*/https://ghosttown.mikage.jp/ | 登録ゴーストの属性・タグ・配布元を検索できる定番データベース（姉妹館として `BALLOON TOWN` を併設）。 |
| `UKG-06-06` | **うかろだ。2nd** | ファイルアップローダー | http://colorbox.saloon.jp/ghost_nar/ | `secondary` | `active` | https://web.archive.org/web/*/http://colorbox.saloon.jp/ghost_nar/ | ゴースト・追加シェル・フリーシェル・バルーン等の `.nar` 配布に広く利用されるアップローダー。 |
| `UKG-06-07` | **Ukagaka Dream Team** | 英語圏コミュニティ・翻訳 | https://ukagakadreamteam.com/ | `secondary` | `active` | https://github.com/Ukagaka-Dream-Team | 英語圏の伺かポータル。UKADOC 英訳・YAYA 教材・海外向け配布資源を整備。 |
| `UKG-06-08` | **Shillest Net（親ハブ）** | インフラ・サービス一覧 | https://shillest.net/ | `primary` | `active` | - | C.Ponapalt 氏運営サーバーの親ハブ。ばぐとら研究所・うかどん・うかべん・伺か開発情報検索等を束ねる。 |
| `UKG-06-09` | **うかどん（Ukadon）** | コミュニティ SNS (Mastodon) | https://ukadon.shillest.net/ | `primary` | `active` | - | 伺か向け Fediverse / Mastodon インスタンス。`#ukagaka` 交流やゴースト連携プラグインの拠点。 |
| `UKG-06-10` | **うかぼーど 伺かリンク集** | 総合リンク集・Tips ハブ | https://scrapbox.io/uka-board/ | `secondary` | `active` | - | Cosense（旧 Scrapbox）上で運用される伺か総合リンク集。SHIORI 別 Tips・制作情報・イベント情報を網羅。 |
| `UKG-06-11` | **伺か・伺的 Advent Calendar** | 年次リレー技術・創作記事企画 | https://adventar.org/calendars?query=%E4%BC%BA%E3%81%8B | `secondary` | `active` | - | 例年 12 月に Adventar 上で開催される恒例企画。最新の開発ノウハウ・仕様解説・制作記の集積源。 |

## 2. `UKG-07`: Historical Sites, Past Logs & Disappeared Archives

| ID | Site / Archive | Historical Role | Original URL | Authority | Status | Archive | Preservation Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-07-01` | **伺かwiki (`atwiki`)** | 旧総合 Wiki・過去ログ倉庫 | https://w.atwiki.jp/ukagakawiki/ | `archive` | `legacy` | https://web.archive.org/web/*/https://w.atwiki.jp/ukagakawiki/ | かつての導入解説・用語集・栞一覧・開発メモの集積地。現行仕様は UKADOC を正とし、歴史的背景や旧資料探索に使用。 |
| `UKG-07-02` | **Disc-2** | 旧代表ニュース投稿ポータル | http://disc2.s56.xrea.com/ | `archive` | `dead-archived` | https://web.archive.org/web/*/http://disc2.s56.xrea.com/ | 2000 年代〜2010 年代に広く利用された告知ポータル。本体サイトは停止・消失済みのため Wayback Machine で参照。 |
| `UKG-07-03` | **うさださくら（本家アーカイブ）** | 原初文化・MATERIA 記録 | https://usada.sakura.vg/ | `archive` | `legacy` | https://web.archive.org/web/*/https://usada.sakura.vg/ | 「任意」〜「伺か」黎明期の公式拠点および原初仕様書の記録。 |
| `UKG-07-04` | **うかべん（伺的ソフトウェア勉強会）** | 開発者向け勉強会・発表資料アーカイブ | https://study.shillest.net/ | `primary` | `legacy` | https://web.archive.org/web/*/https://study.shillest.net/ | 横浜・大阪等で複数回開催された勉強会の公式サイト。タイムテーブル・スライド・音声・ホワイトボード記録等を公開。 |

### Notable External References for Ukaben (`UKG-07-04`)

- 全 19 回（大阪 #0〜#9・横浜 #1〜#9）書誌完全目録: [Ukaben Complete Session Catalog (2006–2017)](ukaben-complete-session-catalog.md)
- テーマ別知識ハブ索引（6 クラスタ × `UKG-01`〜`UKG-08` 逆引き）: [Ukaben (study.shillest.net) Thematic Knowledge Hub](../synthesis/ukaben-study-knowledge-hub.md)
- 親ハブ・公式導線: `https://shillest.net/`、`https://ssp.shillest.net/`、`https://study.shillest.net/next.html`、`https://study.shillest.net/other/`
- 参加レポート例: Kongmu Web Station（大阪 #4: https://komugi.air-nifty.com/report/2008/11/ukaben-osaka4-023a.html ）、酢ろぐ！（大阪 #5: https://suzulog.air-nifty.com/blog/2009/07/post-8326.html ）、181号 じゆうちょう（横浜/川崎 #7: https://d.hatena.ne.jp/id181/20111012/p1 ）
- その他、はてなアンテナ（UKAGAKA Aggregator）、Togetter、開発系 Wiki、`ghost-log` 等から参照されている。

## 3. Archive & Link-Rot Maintenance Protocol

1. **リンク切れ検知時の扱い**: 外部 URL が 404/DNS 消失/ドメイン売却等になった場合、エントリを削除せず `Status` を `dead-archived` へ変更し、`Archive` 列へ Wayback Machine の閲覧可能なスナップショット URL を記録する。
2. **ドメイン乗っ取り・リダイレクト警戒**: 古い個人ドメインは第三者へ再取得されるリスクがあるため、特に `legacy` / `unverified` の URL は直接開く前に Wayback Machine 履歴を確認する運用を推奨する。
3. **一次/二次の混同防止**: `伺かwiki` や過去ブログの記述は旧版 SSP・MATERIA 時代の前提を含むことがあるため、現在の仕様判断には必ず `UKG-01`（UKADOC / `ukadoc-spec`）を用いる。

## Related Notes

- [Ukagaka Taxonomy & Catalog Schema](../concepts/ukagaka-taxonomy-and-catalog-schema.md)
- [Distribution & Community Conventions](../concepts/ukagaka-distribution-and-community-conventions.md)
- [ukatech & SSP Ecosystem](../entities/ukatech-and-ssp-ecosystem.md)
- [Ukagaka Dream Team](../entities/ukagaka-dream-team.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
