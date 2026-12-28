---
title: "YAYA SHIORI Project (YAYA-shiori)"
type: entity
description: "文（AYA Ver.5）の系譜を継ぐ汎用 SHIORI「YAYA」本体、システム辞書、公式ドキュメント、コンソール検証ツール（Tama）、テンプレートゴースト（紺野ややめ）を保守するオープンソースプロジェクト。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - entity/organization
  - ukagaka/yaya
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
  - "/wiki/sources/shiori-engines-catalog.md"
  - "/wiki/sources/dev-tools-and-ai-workflows-catalog.md"
  - "/wiki/entities/ukatech-and-ssp-ecosystem.md"
  - "/wiki/entities/ukagaka-dream-team.md"
aliases:
  - "YAYA-shiori"
  - "YAYA 整備班"
---

# YAYA SHIORI Project (`YAYA-shiori`)

**YAYA SHIORI Project** は、歴史的汎用スクリプト SHIORI である **文（AYA Ver.5）** の互換性と設計思想を継承・拡張した **YAYA（Yet Another AYA）** エコシステム全体を管理・保守するオープンソース開発組織である。国内外（日本語圏および Ukagaka Dream Team を中心とする英語圏）双方で高い採用率を持つ。

## Key Repositories & Assets

| Asset | URL | Catalog ID | Role |
| :--- | :--- | :--- | :--- |
| **`YAYA-shiori/yaya-shiori`** | https://github.com/YAYA-shiori/yaya-shiori | `UKG-03-01` | YAYA 本体（SHIORI / SAORI 動作対応、UTF-8・正規表現・配列・ハッシュ等の拡張を継続保守）。 |
| **`YAYA-shiori/yaya-docs`** | https://yaya-shiori.github.io/yaya-docs/ | `UKG-03-01` | Markdown 管理の最新公式マニュアル（`llms.txt`・`ukagaka-doc` MCP 収録対象）。 |
| **`YAYA-shiori/yaya-dic`** | https://github.com/YAYA-shiori/yaya-dic | `UKG-03-02` | 標準システム辞書（本体と独立してイベント処理基盤を更新管理）。 |
| **`YAYA-shiori/tama`** | https://github.com/YAYA-shiori/tama | `UKG-05-08` | AYA5/YAYA 用コンソール＆CLI 検証ツール（`tamacs` / `tamac` による静的辞書チェック・リクエスト評価）。 |
| **`YAYA-shiori/konnoyayame`** | https://github.com/YAYA-shiori/konnoyayame | `UKG-05-09` | YAYA 公式代表テンプレートゴースト「紺野ややめ」。AI 検証フロー連携対応。 |

## Ecosystem Significance

- **高機能ゴーストの標準基盤**: 複雑な状態遷移・数値演算・ゲーム要素・ネットワーク/JSON 連携を伴うゴーストにおいて第一候補となる。
- **CLI / AI 開発親和性**: `yaya-docs` の Markdown / `llms.txt` 整備と `tama`（`tamacs`）によるヘッドレス検証により、`ukagaka-developer` 等の自動検証パイプラインと相性が良い。
- **国際的な学習資源**: 英語圏の [Ukagaka Dream Team](ukagaka-dream-team.md) 周辺でも YAYA 教材（`YAYA Fundamentals` / `UKG-03-09`）が充実している。

## Related Notes

- [UKG-03: SHIORI Engines Catalog](../sources/shiori-engines-catalog.md)
- [UKG-05: Dev Tools & AI Workflows Catalog](../sources/dev-tools-and-ai-workflows-catalog.md)
- [ukatech & SSP Ecosystem](ukatech-and-ssp-ecosystem.md)
- [Ukagaka Dream Team](ukagaka-dream-team.md)
