---
title: "Android Web-Wrapper Baseware Phase 0 Design (Engawa & Ikagaka)"
type: synthesis
description: "ukagaka-irono/Engawa および Ikagaka の上流実調査・ライセンス監査に基づく、Android 向け透過 WebView オーバーレイラッパー PoC（nanai-engawa-android / nanai-ikagaka-android）の Phase 0 設計書とプロトタイプ実測比較。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - synthesis/design
  - ukagaka/baseware
  - platform/android
  - tech/kotlin
  - tech/webview
status: draft
sources:
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-29T01:35:00Z"
x-kc-complements:
  - "/wiki/synthesis/ukagaka-baseware-expansion-plan.md"
  - "/wiki/entities/nanai-android-mascot.md"
  - "/wiki/entities/nanai-ghost.md"
  - "/wiki/sources/basewares-catalog.md"
aliases:
  - "nanai-engawa-android / nanai-ikagaka-android Phase 0 設計書"
  - "Android Web-Wrapper Phase 0 Design"
---

# Android Web-Wrapper Baseware Phase 0 Design (`Engawa` & `Ikagaka`)

[Ukagaka Baseware Expansion Plan](ukagaka-baseware-expansion-plan.md) に基づき、Android 向け Web ベースウェアラッパー PoC 2 系統（`nanai-engawa-android` / `nanai-ikagaka-android`、Private プロトタイプ段階）の上流実調査結果と Phase 0 アーキテクチャ設計をまとめる。

---

## 1. 上流リポジトリ実調査＆ライセンス監査（2026-12-28〜29 実測）

| 項目 | `ukagaka-irono/Engawa` (`UKG-02-11`) | `Ikagaka` 群 (`UKG-02-04` / `UKG-02-05`) | 比較対照: `ukagaka-irono/pono-droid` (`UKG-02-12`) |
| :--- | :--- | :--- | :--- |
| **最終更新（`pushed_at`）** | `2026-11-01`（現役） | `cuttlebone`: `2016-08-18`、`ikagaka-application`: `2023-01-06`、`Ikagaka.demo`: `2018-11-29`、`ghost-urn.js`: `2025-01-17` | `2026-11-20`（現役） |
| **ライセンス実態** | `package.json` に `"license": "MIT"` 明記（ルート `LICENSE` ファイル未配置のため GitHub API 上は `null`） | `cuttlebone` / `ikagaka-application` は `package.json` に `"license": "MIT"` 明記（ルート `LICENSE` 未配置）。`Ikagaka.demo` / `ghost-urn.js` はライセンス未明記（`null`） | `Apache-2.0`（ルート `LICENSE` あり） |
| **技術スタック・ビルド** | TypeScript 7 + Vite 8 + Vitest 5、依存極小（`decimal.js`, `dialog-polyfill`, `fflate`）。`npm install && npm run build` のみで完結 | Gulp 3 / Babel 6 / Webpack 1 / CoffeeScript / Bower 等の旧世代ツールチェーン中心（直接再ビルド難のため npm パッケージの Vite 再束ねが有効） | Kotlin ネイティブ Android アプリ |
| **WASM / SHIORI 同梱** | ビルド済み WASM SHIORI・SAORI を同梱済み（Emscripten / Rust nightly 不要でビルド可能） | `kawariworker.js` / `ShioriLoader` / `BrowserFS` 等によるブラウザ実行構成 | Android ネイティブ側で実装 |
| **成果物と埋め込み適性** | 単一ファイル `dist/index.html`（IndexedDB 永続化）＋単一 IIFE `dist/engawa-embed.js`（`pointer-events: none`・Ikagaka 互換 API） | モジュール分割（`cuttlebone` / `ikagaka.shell.js` / `sakurascript` / `narloader` 等） | 既存 Android アプリ（実機比較の基準点） |
| **モバイル・タッチ対応** | 実装済み（長押しメニュー、ダブルタップ、ドラッグ移動） | デスクトップブラウザ中心の設計が多く、タッチ操作・画面サイズ追従の補完が必要 | モバイル専用設計 |

### ライセンス・公開境界ガードレール

1. **`Engawa` 由来（`nanai-engawa-android`）**: `package.json` に `"license": "MIT"` の明記がある一方、ルート `LICENSE` が未配置のため、初期 PoC は Private リポジトリかつ上流ソース非同梱（Git サブモジュール参照・生成物は `.gitignore` 除外）で検証し、将来公開する場合は帰属表示と作者意向を確認する。
2. **`Ikagaka` 由来（`nanai-ikagaka-android`）**: npm 公開済みの MIT / Zlib パッケージ群のみを再束ねして利用し、ライセンス未明記の `Ikagaka.demo` / `ghost-urn.js` は同梱しない。

---

## 2. 外殻アーキテクチャ選定：最小 Kotlin 透過 WebView オーバーレイ

[nanai-android-mascot (`nam`)](../entities/nanai-android-mascot.md) の `tauri-plugin-android-overlay` は、Rust＋マルチウィンドウ分離（キャラクター・バルーン・メニューの独立管理）を前提としている。一方、`Engawa` も `Ikagaka` も **単一 WebView 内の DOM / Canvas 上でキャラクター・バルーン・メニュー・WASM SHIORI を自己完結して描画する** 構造である。

| 方式 | 構成 | 長所 | 短所 | 判定 |
| :--- | :--- | :--- | :--- | :--- |
| **案 A（採用）: 最小 Kotlin ネイティブ WebView 外殻** | Kotlin + `WindowManager` + 透過 `WebView` + `WebViewAssetLoader` + `ForegroundService` + SAF + `@JavascriptInterface` | Rust / Tauri ビルド鎖が不要で APK 極小・ビルド高速。単一 WebView 完結の `Engawa`/`Ikagaka` と完全整合。`WindowManager` のタッチ貫通・矩形制御を直接検証できる | `nam` の Tauri プラグインとはコード直結せず知見・Kotlin パターンのみ流用 | **採用** |
| **案 B: Tauri v2 + `nam` プラグイン流用** | Rust + Tauri v2 + `tauri-plugin-android-overlay` 改変 | `nam` と同一フレームワーク上で比較できる | Web 完結エンジンに対して Rust 層・IPC・マルチウィンドウ抽象が過剰で保守負荷が高い | 不採用（知見のみ相互還流） |

```mermaid
flowchart TB
    subgraph AndroidApp["Android アプリ (最小 Kotlin 外殻)"]
        Act["MainActivity\n権限設定 (SYSTEM_ALERT_WINDOW / 通知)\nSAF .nar インポート / 起動トグル"]
        FGS["OverlayForegroundService\nforegroundServiceType=specialUse\n通知トレイ操作 (表示/透過/停止)"]
        WM["WindowManager 透過オーバーレイ\nTYPE_APPLICATION_OVERLAY"]
        WV["透過 WebView\nWebViewAssetLoader\nhttps://appassets.androidplatform.net/"]
        Bridge["@JavascriptInterface\nNanaiOverlayBridge\n(矩形同期 / タッチ貫通 / .nar 注入)"]
    end

    subgraph WebEngine["バンドル済み Web ベースウェア (各独立リポで差し替え)"]
        Eng["Engawa (dist/index.html)\nIndexedDB + 内蔵 WASM SHIORI/SAORI"]
        Ika["Ikagaka (MIT/Zlib Vite 再束ね)\nCanvas 透過描画 + sakurascript + narloader"]
    end

    Act -->|"開始/停止/SAF URI"| FGS
    FGS --> WM
    WM --> WV
    WV <--> Bridge
    Bridge -->|"LayoutParams 更新 / タッチ透過切替"| WM
    WV --> Eng
    WV -. 別リポ .-> Ika
```

---

## 3. 核心技術課題と実装設計（Android オーバーレイ固有）

### 3.1 `WebViewAssetLoader` によるローカル配信（`file://` 回避）

- `file://` スキームでは Android WebView の IndexedDB・Worker・CORS・WASM 読み込みで端末依存の制約が発生しやすい。
- AndroidX WebKit の **`WebViewAssetLoader`** を用い、APK 内 `assets/` のビルド成果物を仮想 HTTPS オリジン `https://appassets.androidplatform.net/assets/index.html` として配信することで、完全オフラインのまま IndexedDB 永続化・Web Worker・WASM 実行を安定確保する。

### 3.2 透過背景とタッチ貫通

Android の `WindowManager` オーバーレイはウィンドウ単位でタッチ受取／貫通（`FLAG_NOT_TOUCHABLE`）が決まるため、2 モードで段階検証する。

1. **Mode 1（コンパクト追従ウィンドウ方式）**: WebView オーバーレイを全画面にせず、キャラクター＋バルーンの外接矩形に合わせて `WindowManager.LayoutParams` を動的リサイズ・移動し、それ以外の領域を OS レベルで背面アプリへ貫通させる。
2. **Mode 2（ロック／完全貫通トグル・通知バー連携）**: 通知トレイのクイックアクションから `FLAG_NOT_TOUCHABLE` をワンタップ切替し、動画視聴やゲーム中の誤タップを防ぐ（`nam` の `updateClickThrough` 知見を流用）。
3. **透過ブリッジ注入**: `android-bridge.js` によりタスクバーや背景 UI を非表示にしつつ、キャラクター／バルーン要素の `ResizeObserver` / `MutationObserver` から矩形をネイティブ側へ通知する。

### 3.3 `.nar` インポートと永続化（SAF 橋渡し）

- Scoped Storage 準拠のため **SAF（`ACTION_OPEN_DOCUMENT`）** でユーザーに `.nar` / `.zip` を選択させ、アプリ専用キャッシュへコピー後、`WebViewAssetLoader` の `InternalStoragePathHandler` 経由で Web 側へ渡す（Base64 文字列によるメモリ倍増を回避）。

### 3.4 `nam` との知見還流ポイント

- **`nam` → PoC へ流用**: `SYSTEM_ALERT_WINDOW` 権限遷移、Android 14/15 `foregroundServiceType="specialUse"` 宣言、通知チャンネル、画面回転・DPI スケーリング、`onTrimMemory` 時の退避知見。
- **PoC → `nam` へ還流**: 単一 WebView における外接矩形動的リサイズ vs マルチウィンドウ分離のメモリ・FPS・安定性比較、`WebViewAssetLoader` 経由の `.nar` / WASM 配信効率。

---

## 4. プロトタイプ実測比較（2026-12-28 Debug APK 検証）

最小 Kotlin 透過 WebView 外殻（AGP 9.3.1 / Gradle 9.6.1 / `compileSdk = 37` / `minSdk = 26`）を用い、両系統で Debug APK ビルドおよび Android 実機への導入を確認した。

| 実測比較（Debug APK） | `nanai-engawa-android`（Private PoC） | `nanai-ikagaka-android`（Private PoC） |
| :--- | :--- | :--- |
| **Web バンドル内容** | 上流 `Engawa` 単一 `dist/index.html`（WASM SHIORI/SAORI・サンプルゴースト同梱、約 15.79 MB、ビルド時配置・`.gitignore` 除外） | npm 公開 MIT/Zlib コンポーネント（`ikagaka.shell.js` / `ikagaka.balloon.js` / `ikagaka.namedmanager.js` / `surfaces_txt2yaml` / `sakurascript` / `sakurascript-executer` / `narloader` / `jszip`）を Vite 6 + TypeScript で再束ね（Web バンドル約 187.3 KB） |
| **Debug APK サイズ** | 約 16.57 MB | 約 5.61 MB |
| **確認済み到達点** | Android 実機での雛形動作確認済み | 警告ゼロビルドおよび Android 実機への導入完了 |
| **次段階（Step 2 以降）** | 外接矩形の動的リサイズによる背面貫通高度化、`mock_nanai` `.nar` の SAF インポート・IndexedDB 永続化 | 同一の動的リサイズ・SAF 導入対応および `nam`・`pono-droid` を含めた 4 者横断ベンチマーク |

---

## Related Notes

- [Ukagaka Baseware Expansion Plan](ukagaka-baseware-expansion-plan.md)
- [nanai-android-mascot (nam)](../entities/nanai-android-mascot.md)
- [nanai-ghost](../entities/nanai-ghost.md)
- [UKG-02: Basewares Catalog](../sources/basewares-catalog.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md)
