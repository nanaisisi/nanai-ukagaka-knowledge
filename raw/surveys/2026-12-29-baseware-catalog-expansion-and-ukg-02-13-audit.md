# Baseware Catalog Expansion & `UKG-02-13` Audit Snapshot (2026-12-29)

- **Survey Date**: `2026-12-29`
- **Purpose**: クロスプラットフォームおよび非 SSP 系互換ベースウェアの網羅性補強（`YASSP`・`Ourin`・`Sumika`・`UKA-droid`・`Nanidroid`・`areka` 等の一次確認）と、既存エントリ `UKG-02-13`（`nanai-android-mascot Scoop Bucket`）の分類妥当性検証。

## 1. Primary Verification Results (GitHub API & Web HTTP Check)

### 1.1 Active & Maintained Ukagaka-Compatible Basewares

| Project | Target Platform | Primary URL | Language / Stack | License (Observed) | Last Push / HTTP Check | Summary (Primary Source) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **YASSP** (`cronfox/YASSP`) | Linux / Windows | https://github.com/cronfox/YASSP | Zig + wxWidgets (`wxGTK` / `wxMSW`) | `BSD-3-Clause` | `2026-12-29T04:36:15Z` | *Yet Another SakuraScript Player*。SSP 互換志向の常駐ベースウェア（v0.3.0 / β）。SHIORI/3.0、NAR インストール/作成、Explorer、Taromati2 相互運用性検証等。 |
| **Ourin（桜鈴）** (`eightman999/Ourin`) | macOS (Apple Silicon / Intel) | https://github.com/eightman999/Ourin | Swift (macOS ネイティブ) | 独自ソースコードは `Apache-2.0`（`LICENSE` 適用範囲ファイルによるマルチ構成） | `2026-12-19T14:38:47Z` | ばぐとら研究所トップ「Windows以外の環境向け」掲載。Windows 向けゴーストを辞書改変なしで動かすことを目指す macOS ネイティブ互換ベースウェア。 |
| **Sumika（住処）** (`Heyuri/Sumika`) | Web Browser | https://github.com/Heyuri/Sumika | JavaScript | `MIT` | `2026-10-26T21:35:59Z` | 里々・YAYA/AYA5・華和梨ゴーストを元ファイルのまま通常のブラウザタブ上で実行・静的サイト設置できる Web ベースウェア。 |
| **UKA-droid** (`com.hiro.ukadroid`) | Android | https://play.google.com/store/apps/details?id=com.hiro.ukadroid | Android アプリ | Proprietary / Google Play 配布 | HTTP `200` (`2026-12-29`) | ばぐとら研究所トップ「Windows以外の環境向け」掲載。オーバーレイ表示・`.nar` インポート・ML Kit オンデバイス翻訳対応の Android 互換ベースウェア。 |
| **Nanidroid** (`com.cattailsw.nanidroid`) | Android | https://play.google.com/store/apps/details?id=com.cattailsw.nanidroid | Android アプリ | Proprietary / Google Play 配布 | HTTP `200` (`2026-12-29`) | ばぐとら研究所トップ「Windows以外の環境向け」掲載の老舗 Android 互換ベースウェア。 |
| **areka** (`ekicyou/areka`) | Windows 11 (x64 / arm64) | https://github.com/ekicyou/areka | Rust (Edition 2024) + Windows.UI.Composition / Direct2D / DirectWrite | `MIT` | `2026-12-29T06:50:57Z` | `pasta` 作者による Windows 向け新世代互換ベースウェア（α）。x86/x64/arm64 補助 exe で 32bit SHIORI DLL を分離実行。 |

### 1.2 Related Non-Compatible / Historical / Compatibility-Layer References

| Project / Approach | Scope | URL | Observed Facts |
| :--- | :--- | :--- | :--- |
| **SSP on Wine** | Linux / macOS 互換レイヤ | https://ssp.shillest.net/ | ばぐとら研究所トップにて「Wine互換環境 (Wine 10以外-Wine 11は検証済)」と明記。Wayland 環境のウィンドウ移動補足あり。 |
| **佇か（tatazuka）** (`AideaHandesen-dvs/tatazuka`) | 精神的後継（非互換） | https://github.com/AideaHandesen-dvs/tatazuka | Node.js 標準のみの WebSocket サーバー＋ブラウザ端末（VRM / CSS フォールバック）＋独自 `protocol v0`。既存 `.nar` / SHIORI 互換ベースウェアではないため `UKG-02` 本体表には入れず関連注記とする。 |
| **UkagakaW** (`GrayNekoBean/UkagakaW`) | 歴史的・過去再実装 | https://github.com/GrayNekoBean/UkagakaW | C++ / `GPL-3.0`、最終更新 `2020-03-28`。非公式再構築プロジェクト。 |

## 2. Audit of `UKG-02-13` (`nanai-android-mascot Scoop Bucket`)

- **対象リポジトリ**: `https://github.com/nanaisisi/nanai-android-mascot-scoop-bucket`（`Unlicense`、`pushed=2026-12-28T19:06:58Z`、中身は `bucket/`・`bin/`・`scripts/`・`Scoop-Bucket.Tests.ps1` 等を含む実在の Windows Scoop パッケージ配布バケット）。
- **問題点**:
  1. `UKG-02` の定義は「ベースウェア（実行基盤）」であり、パッケージマネージャ用配布バケットは実行基盤本体ではない。
  2. `UKG-02-06`（`nanai-android-mascot (nam)`）と同一製品の配布チャネルを独立 ID で二重計上しており、他のベースウェア（SSP 等）との粒度バランスを崩していた。
  3. `UKG-02-06` の `Archive / Mirror` 列にも Scoop Bucket URL を入れていたが、Scoop Bucket は退避アーカイブやミラーリポジトリではない。
- **是正方針**:
  - `UKG-02-13` は誤分類・重複登録の整理として目録から廃止・欠番とし、ID 再利用禁止原則に従い新規ベースウェアは `UKG-02-14`〜`UKG-02-19` を払い出す。
  - Scoop Bucket の URL は [nanai-android-mascot.md](../../wiki/entities/nanai-android-mascot.md) の `Distribution (Windows Scoop)` および `UKG-02-06` の概要記述内でのみ案内し、`UKG-02-06` の `Archive` 列は `-` に修正する。
