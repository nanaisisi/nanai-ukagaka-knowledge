# Primary Hub Audit & Catalog Expansion Survey Snapshot (2026-12-29)

- **Survey Date**: `2026-12-29`
- **Purpose**: 玄関口サイト（`shillest.net` / `ssp.shillest.net` / `ukadoc-ssp/about/links.md` / `ukadoc-spec`）・公式 GitHub Org（`ukatech` / `YAYA-shiori`）・GitHub トピック（`ukagaka-shiori` / `ukagaka-saori` / `ukagaka-plugin` / `ukagaka-tool`）・うかぼーど（`scrapbox.io/uka-board`）・`ukagakadreamteam.com` を一次照合し、今後の段階的拡充バックログ（`wiki/synthesis/catalog-expansion-backlog.md`）の根拠データとして固定する。

## 1. Direct HTTP Verification Results (2026-12-29)

| Resource | URL | Observed Result | Notes |
| :--- | :--- | :--- | :--- |
| **駄でべろぱの小ネタWiki（駄でべ / SpecWiki）** | https://emily.shillest.net/specwiki/ | HTTP `200` | `FrontPage - SpecWiki`（開発メモ・仕様補完・小ネタ PukiWiki） |
| **AYAYA / YAYA マニュアル** | https://emily.shillest.net/ayaya/ | HTTP `200` | `YAYA マニュアル` |
| **エミリ公式サイト** | https://emily.shillest.net/ | HTTP `200` | `shillest.net` 配下 |
| **何か。の略歴** | http://www5f.biglobe.ne.jp/~nobml/sakura/ | HTTP `200` | `ukadoc-ssp/about/links.md` 掲載の歴史・アプリ更新年表 |
| **偽SoSiReMi** | https://nikolat.github.io/sosiremi/ | HTTP `200` | GitHub 公開 NAR 一覧 |
| **偽SiReFaSo** | https://nikolat.github.io/sirefaso/ | HTTP `200` | 関連カタログ・ミラー |
| **基本的に物置き（はじめてのゴーストの作り方）** | https://kogami.sakura.ne.jp/ghost/hajiuka/ | HTTP `200` | ばぐとらトップ掲載の定番制作講座 |
| **キャラクターなんとか機** | https://khmix.sakura.ne.jp/download.shtml | HTTP `200` | ばぐとらトップ掲載 |
| **ななろだ** | https://nanachi.sakura.ne.jp/ | HTTP `200` | `ukadoc-ssp/about/links.md` 掲載アップローダ |
| **伺的な感想やレビューのWiki** | https://ghost-info.net/dokuwiki/ | HTTP `200` | `ukadoc-ssp/about/links.md` 掲載 |
| **伺的なフォーラム** | https://ghost-info.net/fluxbb/ | HTTP `500` | 2026-12-29 時点でサーバーエラー（要再確認） |
| **伺的お絵かき・投稿集会所** | https://oekaki.shillest.net/ | HTTP `200` | `ukadoc-ssp/about/links.md` 掲載 |
| **回覧板3rd** | http://jbbs.shitaraba.net/computer/44300/ | HTTP `200` | `ukadoc-ssp/about/links.md` 掲載掲示板 |
| **バグ報告の仕方（伺かの場合）** | https://ukiya.hatenadiary.org/entries/2009/11/27 | HTTP `200` | `ukadoc-ssp/about/links.md` 掲載（浮子屋本舗） |
| **SSP BUGTRAQ サービス運用状況** | https://status.de10.moe/ | HTTP `200` | ばぐとらトップ掲載 |
| **大八洲.NET データベース** | http://www.ooyashima.net/db/ | HTTP `200` | ばぐとらトップ掲載 |
| **SAORI/1.0 原本仕様** | http://www.boreas.dti.ne.jp/~sdn/saori.html | HTTP `200` | `ukadoc-spec` 目次から直接リンク |
| **Ourin 公式サイト** | https://furinlab.com/ourin/ | HTTP `200` | `ukadoc-ssp/about/links.md` 掲載 |
| **Ukagaka Dream Team (GitHub Org)** | https://github.com/ukagakadreamteam | HTTP `200` | 旧記載 `github.com/Ukagaka-Dream-Team` は 404（要修正） |
| **Ukagaka Dream Team Wiki** | https://ukagakadreamteam.com/wiki/home | Timeout (8s) | `ukagakadreamteam.com` トップからは到達確認、Wiki 単体は要再確認 |
| **bottle.mikage.jp** | https://bottle.mikage.jp/ | DNS Error | 解決不可（Wayback 確認対象） |

## 2. Primary API Inventory Summary (2026-12-29)

- **`github.com/ukatech`**: 28 リポジトリ確認（`ghostdist`, `jsstp-lib`, `SSPBundleTool`, `shioricaller`, `ghost_terminal`, `web-ghost-terminal`, `ukagaka-mirror-md5-CI-build`, `ssp-i18n`, `ssp-sinicization`, `nar-thumbnail-provider`, `generic_ghost_installer`, `powershiori`, `uka_regexp` 等が未収録）。
- **`github.com/YAYA-shiori`**: 16 リポジトリ確認（`yaya-as-saori`, `ayalilith`, `flele_aya`, `yaya-CI-check`, `ayaya-vs-code-extension`, `shiories`, `stampcollection` 等が未収録）。
- **`ukadoc-spec` 目次**: `manual_owner_draw_menu.html` / `dev_ownerdraw.html`、`descript_shell_surfacetable.html`、`dev_shell_error.html`、`manual_directory.html`、`spec_web.html`、`memo_shiorievent.html` 等が未収録。
- **GitHub トピック (`ukagaka-shiori`, `ukagaka-saori`, `ukagaka-plugin`, `ukagaka-tool`)**: 多言語 SHIORI・Rust/C++ SAORI・音声合成/SNS 連携 PLUGIN・VS Code 拡張/Linter/Formatter・SSTP/SHIORI 検証ツール群を確認。
- **`scrapbox.io/uka-board`**: 公開 API にて計 88 ページの存在を確認。
