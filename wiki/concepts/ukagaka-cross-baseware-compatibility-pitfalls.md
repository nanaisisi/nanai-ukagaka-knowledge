---
title: "Ukagaka Cross-Baseware Compatibility Pitfalls"
type: concept
description: "SSP を基準とした互換ベースウェア実装およびマルチベースウェア対応ゴースト制作で頻発する文字コード・透過・surfaces.txt・座標・SAORI 互換の落とし穴を整理した概念ノート。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - concept/compatibility
  - ukagaka/baseware
  - ukagaka/shell
  - ukagaka/shiori
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
  - id: gap-fill-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-gap-fill-specs-tools-and-entities-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T10:25:00Z"
x-kc-complements:
  - "/wiki/concepts/ukagaka-architecture-layers.md"
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/sources/basewares-catalog.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "伺か互換実装の落とし穴"
  - "マルチベースウェア互換注意点"
---

# Ukagaka Cross-Baseware Compatibility Pitfalls

伺かエコシステムは 20 年以上の歴史を持つため、現行の基準実装（SSP）と互換ベースウェア（`ninix-kagari` / `ninixw` / `Utatane` / `Ikagaka` / `nam`）の間、あるいは旧時代ゴーストと現代環境の間で**仕様書だけでは見落としやすい互換性の落とし穴**が存在する。

## 1. Character Encoding & Line Endings

| Area | Pitfall | Recommended Practice |
| :--- | :--- | :--- |
| **`descript.txt` / 辞書混在** | 旧ゴーストは `Shift_JIS`（CP932）、現代ゴーストは `UTF-8` が主流であり、同一ゴースト内で `charset` 指定と実ファイル文字コードが食い違うと文字化けや設定無視が起きる。 | 新規制作は `charset,UTF-8` で統一。互換ベースウェア側は `charset` 指定を優先しつつ、未指定時の `Shift_JIS` フォールバックと BOM 除去を実装する。 |
| **SHIORI/3.0 `Charset` ヘッダ** | ベースウェア要求ヘッダと SHIORI 応答ヘッダの文字コード変換を誤ると、`Reference0..N` の日本語や記号が破損する。 | プロトコル境界（`UKG-01-09`）で `Charset` を明示検証し、改行コード（CRLF / LF）の差異を吸収する。 |

## 2. Shell Image Transparency Precedence

伺かのシェル画像は歴史的に 3 つの透過方式が並存している。

1. **32bit RGBA PNG（アルファチャンネル透過）**: 現代の SSP 制作・ツールチェーンでの標準。半透明やアンチエイリアスを直接表現できる。
2. **24bit PNG + `.pna` グレースケールマスク**: 同名 `.pna` ファイルの輝度値をアルファマスクとして適用する伝統方式。
3. **左上ピクセル（0, 0）クロマキー抜き**: `.pna` が無くアルファチャンネルを持たない PNG で、左上ピクセルと同色を透過色とみなす方式。

- **実装注意点**: 互換ベースウェアは上記 3 方式すべてを処理し、特に「32bit RGBA PNG に左上抜きを誤適用しない」判定順序を厳密に保つ必要がある。
- **制作注意点**: 新規シェルは 32bit RGBA PNG を基本とし、意図しない不透明背景や不要な `.pna` 残骸を混在させない。

## 3. `surfaces.txt` Geometry, SERIKO & Collision Differences

- **接地ズレ（浮き・沈み）**: 表情やポーズでサーフェス画像サイズが変わると、基準座標指定が無い場合に足元が上下にズレる。`point.basepos`（`UKG-01-16`）を明示固定することで防げる。
- **`surfaces.txt` の記述ゆれ**: 旧バージョン記法（`surface0` の旧式アニメーション行）と現行記法（`animation*.interval` / `pattern`）、`surface.append`、`element` 重畳順序、`collision` / `collisionex`（矩形・楕円・多角形）が混在するため、パーサは寛容かつ UKADOC 準拠の優先規則を持つ必要がある。
- **アニメーション負荷**: `always` / `runonce` / `sometimes` / `rarely` / `talk` 等のインターバル合成をそのまま高頻度再描画するとモバイル・Web ベースウェアで負荷が増大するため、合成キャッシュや差分描画が有効。

## 4. Window Layout, HiDPI & Multi-Monitor Coordinates

- **タスクバー・作業領域（`work_area`）**: 物理画面全体ではなく OS の作業領域下端に接地させ、バルーンが画面外へ見切れないようクランプする必要がある。
- **HiDPI / スケーリング**: Windows・macOS・Android で論理ピクセル（dp / pt）と物理ピクセルの比率が異なるため、当たり判定座標（`collision`）とバルーン相対オフセットは一貫してシェル論理座標系で計算する。

## 5. Non-Windows Native DLL (SHIORI / SAORI / PLUGIN) Portability

- **ネイティブ Windows DLL の壁**: 多くの既存ゴーストは Windows 32bit/64bit ネイティブ DLL の SHIORI や SAORI（例: `mciaudior.dll` 等）を同梱している。
- **互換ベースウェア側の主な戦略**:
  1. **オープンソース SHIORI のネイティブ/静的/WASM 組み込み**: YAYA・里々・華和梨・Pasta・蒼空・湊等を対象 OS 向けにビルドして組み込む（`ninix` / `Ikagaka` / `nam` 等）。
  2. **定番 SAORI の互換内蔵実装**: 計算・文字列操作（`ssu`）、音声再生（`mciaudior` 等）、SSP 内蔵 `internal_*` モジュールをネイティブ互換層で肩代わりする（`Utatane` / `nam` 等）。
  3. **プロセス隔離プロキシ（Windows 環境）**: 32bit DLL を 64bit ホストや別プロセスから安全に扱うアウトオブプロセス隔離。
- **マルチベースウェア制作の原則**: プラットフォーム依存の独自 SAORI に過度依存せず、標準 SHIORI/3.0・さくらスクリプト・SERIKO で完結させることが最も移植性が高い。

## Related Notes

- [Ukagaka Architecture Layers](ukagaka-architecture-layers.md)
- [UKG-01: UKADOC & ukatech Specifications](../sources/ukadoc-and-ukatech-specifications.md)
- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
- [Cross-Platform Baseware Projects](../entities/cross-platform-baseware-projects.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
