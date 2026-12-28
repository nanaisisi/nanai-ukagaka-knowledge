---
title: "UKG-04: Extensions & Visual Assets Catalog"
type: source-summary
description: "SAORI・MAKOTO・PLUGIN/2.0 の拡張仕様と、シェル（SERIKO / MAYUNA / 32bit RGBA PNG）・バルーン制作に関わる一次・二次資料目録。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - ukagaka/saori
  - ukagaka/makoto
  - ukagaka/plugin
  - ukagaka/shell
  - ukagaka/balloon
  - catalog/ukg-04
status: stable
sources:
  - id: initial-survey-2026-12-28
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-28T08:15:00Z"
x-kc-complements:
  - "/wiki/sources/ukadoc-and-ukatech-specifications.md"
  - "/wiki/concepts/ukagaka-architecture-layers.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
aliases:
  - "UKG-04"
  - "拡張モジュール・表現資産目録"
---

# `UKG-04`: Extensions (SAORI / MAKOTO / PLUGIN) & Assets (Shell / Balloon)

伺かの拡張性と表現力を支える外部モジュール規格（SAORI / MAKOTO / PLUGIN）および視覚資産（シェル・バルーン）の一次仕様・検索ハブを整理する。

## 1. Extension Module Specifications

| ID | Category | Resource | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-04-01` | SAORI | SAORI/1.0 & SAORI over DirectSSTP（UKADOC） | https://ukatech.shillest.net/ukadoc-spec/spec_saori_ex.html | `primary` | `active` | - | Universal/Basic 仕様、SSP 内蔵モジュール（`internal_*`）、セキュリティ・外部実行上の注意点。 |
| `UKG-04-02` | MAKOTO | トランスレータ（MAKOTO）仕様（UKADOC） | https://ukatech.shillest.net/ukadoc-spec/ | `primary` | `active` | - | SHIORI 出力スクリプトに対するフィルタ変換（口調変換・フィルタリング等）の配置・呼出仕様。 |
| `UKG-04-03` | PLUGIN | PLUGIN/2.0 仕様（UKADOC） | https://ukatech.shillest.net/ukadoc-spec/ | `primary` | `active` | - | ベースウェア常駐拡張規格。全ゴースト横断イベントの購読や共通機能提供を規定。 |

## 2. Shell & Balloon Design References

| ID | Category | Resource | URL | Authority | Status | Archive | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UKG-04-04` | Shell | `surfaces.txt`（SERIKO / MAYUNA / 当たり判定） | https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfaces.html | `primary` | `active` | - | `element` 合成、SERIKO アニメーション（`animation*.interval` / `pattern`）、`collision` / `collisionex`、`point.basepos`、着せ替え（`bindgroup`）。 |
| `UKG-04-05` | Shell | シェル `descript.txt`（UKADOC） | https://ukatech.shillest.net/ukadoc-spec/descript_shell.html | `primary` | `active` | - | シェル固有メタ情報、バルーン表示位置オフセット、着せ替えメニュー定義。 |
| `UKG-04-06` | Balloon | バルーン `descript.txt`（UKADOC） | https://ukatech.shillest.net/ukadoc-spec/descript_balloon.html | `primary` | `active` | - | 吹き出し画像構成（`balloons*.png` / `balloonk*.png`）、テキスト領域、選択肢ハイライト、フォント指定。 |
| `UKG-04-07` | Balloon Directory | BALLOON TOWN | https://ghosttown.mikage.jp/balloontown.html | `secondary` | `active` | https://web.archive.org/web/*/https://ghosttown.mikage.jp/balloontown.html | 公開バルーンの登録・検索データベース。デザイン様式や配布規約の参照先。 |

## 3. Key Implementation & Authoring Invariants

- **画像透過と現代的制作**: 従来の 24bit PNG + `.pna` マスク／左上ピクセルクロマキーに加え、現代の SSP 制作・ツールチェーンでは **32bit RGBA PNG** の扱いが基本となっている。互換ベースウェア側は双方（RGBA 透過＋PNA/クロマキー）をサポートする必要がある。
- **接地座標の安定化**: サイズの異なるイベント用サーフェスを混在させる場合、`point.basepos` を明示固定することでタスクバー接地ズレ（浮き・沈み）を防げる。
- **SAORI の実行安全性**: SAORI は任意ネイティブコード（DLL）を実行しうるため、自動検証や AI 支援フローでは中身を確認せずに無条件実行しない運用が推奨される。また、Android や非 Windows ベースウェアではネイティブ Windows SAORI DLL がそのまま動かないため、互換内蔵モジュールや代替実装の考慮が必要になる。

## Related Notes

- [UKG-01: UKADOC & ukatech Specifications](ukadoc-and-ukatech-specifications.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](dev-tools-and-ai-workflows-catalog.md)
- [Master Resource Catalog](../synthesis/master-resource-catalog.md)
- [nam & nanai-ghost Spec Reference Map](../synthesis/nam-and-nanai-ghost-spec-reference-map.md)
