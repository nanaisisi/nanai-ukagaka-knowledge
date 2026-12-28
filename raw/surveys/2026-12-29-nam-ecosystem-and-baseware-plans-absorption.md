# `nam` Ecosystem Repositories & Baseware Plans Absorption Snapshot (2026-12-29)

- **Survey Date**: 2026-12-29
- **Purpose**: `nam`（`nanai-android-mascot`）関連の公開リポジトリ群およびクロスプラットフォーム・組み込み・Android Web ラッパー拡張計画・Phase 0 設計知見を、公開リポジトリ境界（ローカル絶対パス・個人端末識別子・非公開 URL・非公開内部運用メモの完全除外）に適合させて `nanai-ukagaka-knowledge` へ統合するための不変スナップショット。

## 1. Verified Public Repositories (2026-12-29 via GitHub API)

| Repository | URL | Visibility | GitHub License Field | Last Pushed | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `nanaisisi/nanai-android-mascot` | https://github.com/nanaisisi/nanai-android-mascot | `public` | Dual (`MIT` / `Apache-2.0`; API `NOASSERTION`) | `2026-12-28` | Rust + Tauri v2 + WASM の Windows First / Android 伺か互換ベースウェア (`nam`) |
| `nanaisisi/nanai-ghost` | https://github.com/nanaisisi/nanai-ghost | `public` | `null` | `2026-12-16` | SSP / `nam` 互換リファレンスゴースト (`mock_nanai`)・`simple2000` モジュラーシェル・ベンチマーク計画 |
| `nanaisisi/nanai-android-mascot-scoop-bucket` | https://github.com/nanaisisi/nanai-android-mascot-scoop-bucket | `public` | `Unlicense` | `2026-12-04` | `nam` および関連ツール向け Windows Scoop 配布バケット |
| `ukagaka-irono/Engawa` | https://github.com/ukagaka-irono/Engawa | `public` | `null`（`package.json` に `"license": "MIT"` 明記） | `2026-11-01` | モダンブラウザ向け伺かベースウェア（TypeScript + Vite + WASM SHIORI/SAORI 同梱） |
| `ukagaka-irono/pono-droid` | https://github.com/ukagaka-irono/pono-droid | `public` | `Apache-2.0` | `2026-11-20` | Kotlin ネイティブ Android 向け伺かベースウェア |

## 2. Absorbed Technical Knowledge & Planning Scope

1. **Architecture & IPC Concepts (`wiki/concepts/`)**:
   - `nam-and-ghost-ecosystem-architecture.md`: `nam` × `nanai-ghost` の 2 リポジトリ連携、SHIORI 3 経路統合、3 層仕様ガバナンス、視覚・座標不変条件。
   - `shiori-out-of-process-stdio-ipc.md`: Windows DLL 間の CRT ヒープ不一致問題、呼び出し側アロケータ注入 C ABI（`SHIORI4` 案）vs 別プロセス `stdio` パイプ通信の比較、実装チェックリスト。
2. **Ecosystem Entities (`wiki/entities/`)**:
   - `nanai-android-mascot.md`: `nam` 本体および Scoop 配布バケット（`nanai-android-mascot-scoop-bucket`）の構成・設計不変条件。
   - `nanai-ghost.md`: `mock_nanai`・`ai_desktop`・`simple2000` 5 種・`point.basepos` 0px 固定規約・`Bad Apple!!` 性能比較計画。
3. **Multi-Baseware Expansion Plans & Phase 0 Designs (`wiki/synthesis/`)**:
   - `ukagaka-baseware-expansion-plan.md`: 現行主力 `nam` に加え、組み込み厳密 C ライン（`nanai-qtgaka`）および Android Web ラッパー PoC 2 系統（`nanai-engawa-android` / `nanai-ikagaka-android`）を比較検証する 4 ライン計画。
   - `nanai-qtgaka-phase0-design.md`: Automotive / Avionics 級 QM/DAL-E 非干渉設計、MISRA C / Power of 10 規約（`NQG-C01`〜`NQG-C07`）、有界 FSM、C11 ABI ヘッダ骨格（`core.h`）、極薄 Qt 6 アダプタ＆LGPLv3 境界。
   - `nanai-android-web-wrappers-phase0-design.md`: `Engawa` / `Ikagaka` / `pono-droid` の上流技術・ライセンス監査、最小 Kotlin 透過 WebView オーバーレイ外殻（`WebViewAssetLoader`・タッチ貫通・SAF 橋渡し）、プロトタイプ APK 比較。

## 3. Public Boundary Sanitization Notes

- 個人環境ローカルパス、実機テスト端末の個別ニックネーム、非公開リポジトリの URL・内部バックログ参照はすべて除外し、公開可能な一般技術設計・検証知見・公開リポジトリ URL のみを収録した。
- 現在 Private 開発中のプロトタイプライン（`nanai-qtgaka` / `nanai-engawa-android` / `nanai-ikagaka-android`）は、URL 非公開の設計・検証トラックとして明示して記載している。
