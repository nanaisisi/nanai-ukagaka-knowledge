---
title: "Ukagaka Baseware Expansion Plan (nam, nanai-qtgaka, Android Web Wrappers)"
type: synthesis
description: "現行主力 nam（nanai-android-mascot）に加え、車両・航空機（Automotive / Avionics）級組み込みを想定した厳密 C コア＋極薄 Qt アダプタ設計の nanai-qtgaka と、既存 Web ベースウェアの Android ラッパー PoC 2 系統（nanai-engawa-android / nanai-ikagaka-android）を独立並走・比較検証するための構想計画。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - synthesis/planning
  - ukagaka/baseware
  - platform/android
  - platform/embedded
  - architecture/comparison
status: draft
sources:
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-29T01:35:00Z"
x-kc-complements:
  - "/wiki/synthesis/nanai-qtgaka-phase0-design.md"
  - "/wiki/synthesis/nanai-android-web-wrappers-phase0-design.md"
  - "/wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md"
  - "/wiki/entities/nanai-android-mascot.md"
  - "/wiki/entities/nanai-ghost.md"
  - "/wiki/concepts/nam-and-ghost-ecosystem-architecture.md"
aliases:
  - "nanai-qtgaka / nanai-ikagaka-android / nanai-engawa-android 構想計画"
  - "Ukagaka Multi-Baseware PoC Plan"
---

# Ukagaka Baseware Expansion Plan (`nam` / `nanai-qtgaka` / Android Web Wrappers)

## 1. 目的と全体ポートフォリオ位置づけ

現行の主力ベースウェア [nanai-android-mascot (`nam`)](../entities/nanai-android-mascot.md)（Rust + Tauri v2 + WASM）を軸としつつ、以下の **3 つの独立検証・開発ライン**（プロトタイプ段階は Private 検証リポジトリで推進）を並走させることで、組み込み HMI・ネイティブデスクトップ描画・Android オーバーレイ実行の最適解を多角的に検証する。

1. **`nanai-qtgaka`（車両・航空機向け組み込みメイン・厳密 C ベースウェア）**: 車両（IVI / コックピット HMI・AGL / QNX 等）および航空機（IFE / 補助表示・ARINC 653 / RTOS 等）の組み込みドメイン流儀を想定し、**厳密な C11 コア（実行境界・静的メモリ・有界実行時間・安全縮退）＋着脱可能な拡張ソフト（ゴースト / SHIORI 等）**として独立設計したうえで、Qt を極薄の表示・入力アダプタとして載せるベースウェアライン（詳細設計: [nanai-qtgaka Phase 0 Architecture & Strict-C Design Specification](nanai-qtgaka-phase0-design.md)）。
2. **`nanai-ikagaka-android`（Ikagaka Android ラッパー PoC）**: Web ブラウザ向け老舗ベースウェア系譜 `Ikagaka`（`cuttlebone` 群、`UKG-02-04` / `UKG-02-05`）を Android アプリ＋画面オーバーレイとして動作させ、既存 Web 資産のモバイル適用性を検証するライン。
3. **`nanai-engawa-android`（Engawa Android ラッパー PoC）**: 伺々彩乃氏（`ukagaka-irono`、`pono-droid` 作者）によるモダンなブラウザ向けベースウェア `Engawa`（`UKG-02-11`）を Android アプリ＋画面オーバーレイとしてラップし、`nam`・`pono-droid`（`UKG-02-12`）・`Ikagaka` との比較検証を行うライン。

```mermaid
flowchart TB
    Spec["UKADOC / nanai-ukagaka-knowledge\n(UKG-01..08 共通仕様参照)"]
    Ghost["nanai-ghost\n(mock_nanai / simple2000 / Bad Apple .nar)"]
    Overlay["Android オーバーレイ知見・基盤\n(nam: tauri-plugin-android-overlay 等)"]

    NAM["nanai-android-mascot (nam)\n主力: Rust + Tauri v2 + WASM\nWindows First + Android"]
    QTG["nanai-qtgaka (独立 PoC)\n厳密 C コア (MISRA 志向) + 極薄 Qt\nEmbedded: 車両・航空機 HMI 準拠設計"]
    IKA["nanai-ikagaka-android (独立 PoC)\nIkagaka / cuttlebone\nAndroid Web ラッパー + オーバーレイ"]
    ENG["nanai-engawa-android (独立 PoC)\nukagaka-irono/Engawa\nAndroid Web ラッパー + オーバーレイ"]

    Spec --> NAM
    Spec --> QTG
    Ghost --> NAM
    Ghost --> QTG
    Ghost --> IKA
    Ghost --> ENG
    Overlay -. 知見流用・相互比較 .-> IKA
    Overlay -. 知見流用・相互比較 .-> ENG
    QTG -. 描画・座標・SHIORI 知見還流 .-> NAM
    IKA -. WebView/オーバーレイ知見還流 .-> NAM
    ENG -. WebView/オーバーレイ知見還流 .-> NAM
```

---

## 2. 4 ライン技術・役割比較マトリクス

| 項目 | `nam`（現行主力） | `nanai-qtgaka`（組み込みライン） | `nanai-ikagaka-android`（PoC） | `nanai-engawa-android`（PoC） |
| :--- | :--- | :--- | :--- | :--- |
| **位置づけ** | 実用主力・SSP 互換ファースト | 車両・航空機級組み込みメイン（厳密 C コア＋極薄 Qt） | 既存 Web 資産（`Ikagaka`）の Android 化比較 | モダン Web 資産（`Engawa`）の Android 化比較 |
| **対象プラットフォーム** | Windows First / Android | 車両・航空機組み込み（AGL / Yocto eLinux / QNX / RTOS 想定）＋ホスト SIL 検証 | Android（オーバーレイ＋アプリ内） | Android（オーバーレイ＋アプリ内） |
| **UI / 描画層** | Tauri v2 WebView + HTML5 Canvas 2D | 厳密 C11 コア（`extern "C"` ABI）＋極薄 Qt 6（C++）表示アダプタ（`eglfs` / Wayland IVI 等） | `Ikagaka` MIT コンポーネント（Vite 再束ね）を最小 Kotlin 透過 WebView でラップ | 上流 `Engawa`（TS/JS ブラウザ描画）を最小 Kotlin 透過 WebView でラップ |
| **SHIORI 実行方式** | 静的リンク C++ / `pasta_shiori` / DLL プロキシ / DFM | C ABI 隔離（任意 DLL 厳禁・有界ステップ実行の省リソース C エンジンまたは分離プロセス） | ブラウザ実行（WASM / JS SHIORI） | 上流同梱 WASM SHIORI / SAORI |
| **Android オーバーレイ戦略** | `tauri-plugin-android-overlay` | 対象外（車載・機載 HMI 領域へ専念） | 最小 Kotlin `WindowManager` + `WebViewAssetLoader` 外殻 | 最小 Kotlin `WindowManager` + `WebViewAssetLoader` 外殻 |
| **公開状態** | Public (`nanai-android-mascot`) | Private プロトタイプ検証中 | Private プロトタイプ検証中 | Private プロトタイプ検証中 |
| **主な検証仮説** | Rust コア＋WebView による両 OS 統一実装の限界と強み | 車両・航空機級の厳密 C 設計（決定論的メモリ・WCET・非干渉隔離）で伺か系 HMI を成立させる | 成熟した Web モジュール群を Android オーバーレイへ載せるコストと制約 | モダン Web ベースウェアを Android オーバーレイ化した際の実用性・`pono-droid` 対比 |

---

## 3. 各ラインの設計方針（要約）

- **`nanai-qtgaka`**: 非安全系（ISO 26262 QM / DO-178C DAL-E）パーティション前提の非干渉（FFI）設計、実行中動的メモリ確保禁止・再帰禁止・有界ループ（MISRA C / Power of 10 志向）、片方向読取専用テレメトリ入力、および Qt 6 LGPLv3 動的リンク境界を定義。詳細は [nanai-qtgaka Phase 0 Architecture & Strict-C Design Specification](nanai-qtgaka-phase0-design.md) を参照。
- **`nanai-engawa-android` / `nanai-ikagaka-android`**: `Engawa`（`package.json` に MIT 明記・WASM 同梱）と `Ikagaka`（MIT/Zlib パッケージ群を Vite 再束ね）の上流・ライセンス監査を踏まえ、共通の最小 Kotlin 透過 WebView 外殻（`WebViewAssetLoader`・SAF `.nar` 橋渡し・タッチ貫通制御）で比較検証。詳細は [Android Web-Wrapper Baseware Phase 0 Design](nanai-android-web-wrappers-phase0-design.md) を参照。

---

## 4. `nam` との知見共有・分離境界

### 共有・流用する資産

- **共通テストゴースト**: [nanai-ghost](../entities/nanai-ghost.md) の `mock_nanai`（最小機能疎通）・`simple2000`（実用表示）・`Bad Apple!!` `.nar`（高フレーム負荷比較）を全 4 ライン共通のベンチマーク・回帰テスト資産として使う。
- **仕様・落とし穴リファレンス**: 本 Vault の `UKG-01`〜`UKG-08` および [Cross-Baseware Compatibility Pitfalls](../concepts/ukagaka-cross-baseware-compatibility-pitfalls.md) を共通参照する。
- **Android オーバーレイ知見**: `nam` で蓄積した `SYSTEM_ALERT_WINDOW`・フォアグラウンドサービス通知・タッチ座標変換・DPI 追従の知見を Web ラッパー PoC へ展開し、逆に PoC 側で見つかった軽量化や安定化手法を `nam` へ還流する。

### 厳格に分離する境界

- **`nam` 本体への汚染防止**: 3 ラインはそれぞれ独立リポジトリとし、`nam` 本体のリリースサイクルや品質ゲート（`cargo-coupling` 等）へ実験コード・上流 JS 依存を混ぜない。
- **ライセンス・権利境界の厳守**: 上流 Web ベースウェアのライセンス条件（ルート `LICENSE` 未配置や無ライセンスデモの扱い）を厳格に監査し、無ライセンス資産の再配布を行わない。

---

## 5. 段階的ロードマップ

| Phase | 対象 | 実施内容 | 完了条件（Exit Criteria） |
| :--- | :--- | :--- | :--- |
| **Phase 0** | 全 3 ライン | `nanai-qtgaka` の車両・航空機流儀 C 規約・C ABI 境界・Qt LGPL 方針確定、上流ライセンス・ビルド再現確認（`Ikagaka` / `Engawa`）、Android ラッパー外殻方式決定 | 3 ラインの技術選定・設計規約・安全境界・権利境界が確定（達成） |
| **Phase 1** | `nanai-engawa-android` / `nanai-ikagaka-android` | 最小 Kotlin 透過 WebView オーバーレイ外殻を構築し、独立リポで各 Web ベースウェアをローカル配信・起動、`.nar`（`mock_nanai`）読込と外接矩形追従を検証 | Android 実機上で `mock_nanai` の表示・クリック反応・透過オーバーレイ動作を確認（Debug APK 実機導入まで到達・Step 2 進行中） |
| **Phase 2** | `nanai-qtgaka` | OS 非依存の厳密 C11 コア（静的/固定プール・再帰禁止・有界ループ・FSM・C ABI SHIORI 契約・ホスト SIL 検証）を構築し、極薄 Qt 6 アダプタを載せて組み込みターゲット（AGL / eLinux / SBC 等）およびホストで最小起動 | 警告ゼロ・静的解析通過の C11 コア（Milestone 0.1 完了）＋極薄 Qt アダプタで有界フレーム時間内に `mock_nanai` 表示・入力反応が動作 |
| **Phase 3** | 全 4 ライン＋SSP | 起動時間・メモリ常駐量・フレーム描画負荷（`Bad Apple!!` 等）・透過クリック貫通・互換性を横断計測し、有効知見を `nam` および本 Vault へ還流 | 比較レポート作成、`nam` 改善タスク抽出、各 PoC の継続・公開・アーカイブ判断 |

---

## Related Notes

- [nanai-qtgaka Phase 0 Architecture & Strict-C Design Specification](nanai-qtgaka-phase0-design.md)
- [Android Web-Wrapper Baseware Phase 0 Design](nanai-android-web-wrappers-phase0-design.md)
- [nanai-android-mascot (nam)](../entities/nanai-android-mascot.md)
- [nanai-ghost](../entities/nanai-ghost.md)
- [nam & nanai-ghost Ecosystem Architecture](../concepts/nam-and-ghost-ecosystem-architecture.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md)
- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
