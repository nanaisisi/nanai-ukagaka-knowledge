---
title: "SHIORI Out-of-Process Helper & stdio Pipe IPC"
type: concept
description: "Windows DLL 間の CRT ヒープ不一致問題をめぐる 2 つの解法（呼び出し側アロケータ注入 C ABI と別プロセス stdio パイプ通信）の比較、レイテンシ評価、および互換ベースウェア実装時の注意点。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - concept/architecture
  - ukagaka/shiori
  - ukagaka/ipc
  - platform/windows
status: stable
sources:
  - id: nam-absorption-2026-12-29
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "2026-12-29T01:30:00Z"
x-kc-complements:
  - "/wiki/concepts/ukagaka-cross-baseware-compatibility-pitfalls.md"
  - "/wiki/sources/shiori-engines-catalog.md"
  - "/wiki/entities/cross-platform-baseware-projects.md"
  - "/wiki/synthesis/cross-baseware-spec-reference-map.md"
aliases:
  - "SHIORI Helper stdio IPC"
  - "SHIORI 別プロセス・パイプ通信設計"
---

# SHIORI Out-of-Process Helper & `stdio` Pipe IPC

## Context: Cross-Platform SHIORI ABI vs. Process Isolation

うかどん（`ukadon.shillest.net`）等のコミュニティ技術議論（2026 年 12 月、`pasta_shiori` / `SHIOLINK` / `areka` / `SHIORI4` 構想および SSP 開発観点）において、クロスプラットフォーム時代の SHIORI 実行境界をめぐる 2 つの設計アプローチが整理されている。

- **インプロセス C ABI 拡張案（`SHIORI4` 構想）**: Windows で DLL とベースウェア間の `malloc` / `free` が食い違う本質に対し、呼び出し側（ベースウェア）からメモリ確保関数を注入する設計。
- **別プロセス＋`stdio` パイプ案**: 異なる CRT・アーキテクチャ・言語で書かれた SHIORI を別プロセス（helper）へ隔離し、標準入出力パイプでやり取りする設計。

## Why Simple `malloc` Breaks on Windows

Linux（`glibc` 等）・macOS（`libSystem`）・Android（`Bionic`）では OS が標準 `libc` の `malloc` / `free` を単一提供する前提が成り立ちやすく、共有ライブラリ（`.so` / `.dylib`）を跨いだ確保・解放が一致しやすい。一方 Windows では、標準 C の `malloc` / `free` は OS 共通ではなく各バイナリが選んだ **CRT（`/MT` 静的リンク、別世代の MSVC、MinGW、Rust アロケータ等）** 側に属し、**CRT インスタンスごとに独立したヒープ**が管理される。

- **インプロセス `malloc`/`free` の問題**: DLL 側が `malloc` で確保した応答バッファをベースウェア側が `free` すると、別ヒープへの解放となりヒープ破壊・クラッシュを引き起こす。
- **従来 SHIORI/3.0 の回避策と限界**: Windows 版 SHIORI/3.0 は OS 共通ヒープである `GlobalAlloc` / `GlobalFree` を仕様で強制することで CRT 差異を回避してきた。しかし Win32 固有 API への依存が強く、Linux / macOS / Android を含むクロスプラットフォーム共通 ABI の足かせになる。

## Why Out-of-Process + `stdio` Pipe Works Well

```mermaid
flowchart LR
    Baseware["Baseware (64-bit / Rust / Cross-Platform)"]
    Helper["Out-of-Process Helper\n(e.g. areka-shiori-host / nam-shiori-host / SHIOLINK)"]
    DLL["Legacy SHIORI / SAORI DLL\n(x86 / x64 / ARM64 / Arbitrary CRT)"]

    Baseware -->|"Anonymous Pipe (stdin)\nLength-prefixed Bytes"| Helper
    Helper -->|"Anonymous Pipe (stdout)\nLength-prefixed Bytes"| Baseware
    Helper <-->|"In-Process Win32 ABI\n(GlobalAlloc / Local Heap)"| DLL
```

1. **CRT・アロケータ境界の完全解消**: メモリ確保・解放が各プロセス内で完結し、プロセス境界はバイト列のコピーのみになる。
2. **アーキテクチャ・言語非依存**: 64-bit 本体から 32-bit レガシー DLL を呼び出せるほか、C++ / Rust / Python など任意言語の SHIORI を同一プロトコルで収容できる（`SHIOLINK` と同系譜）。
3. **クラッシュ隔離**: SHIORI / SAORI 側が異常終了してもベースウェア本体を道連れにせず、再起動やフォールバックが可能。
4. **クロスプラットフォーム統一**: Windows / Linux / macOS / Android で同じパイプ通信モデルを共有しやすい。

## Two Approaches Compared

| Axis | Approach A: 呼び出し側 `malloc` 注入 C ABI（`SHIORI4` 案） | Approach B: 別プロセス＋`stdio` パイプ（helper / out-of-process host） |
| :--- | :--- | :--- |
| CRT 不一致対策 | ベースウェア側が確保関数ポインタを渡し、確保・解放のヒープを一致させる | プロセス境界で完全分離（各自のヒープで完結） |
| レイテンシ | 関数呼び出しのみ（ナノ秒〜サブマイクロ秒）で最速 | 常駐パイプで往復数十マイクロ秒オーダー（通常会話・`OnSecondChange` ではほぼ無視可） |
| 32/64-bit 混在 | 不可（本体と同一アーキテクチャ必須） | 可（64-bit 本体から 32-bit レガシー DLL を隔離実行可） |
| クラッシュ隔離 | 不可（DLL の異常終了で本体も落ちる） | 可（helper のみ再起動・フォールバック可） |
| 多言語・OS 展開 | C ABI を呼べる言語・動的ライブラリ対応環境が必要 | 任意の言語・実行形式でパイプを喋るだけで動作（`SHIOLINK` 同系譜） |

### `stdio` パイプのレイテンシ評価

- **通常イベント（会話・`OnSecondChange` 等）**: helper を 1 リクエストごとに起動せず **常駐プロセス＋永続パイプ** とすれば、パイプ I/O 往復は数十マイクロ秒程度であり、描画やスクリプト評価に比べて体感差はほぼ出ない。
- **高頻度呼び出し（`Bad Apple!!` の 30fps+ 制御・高頻度 SAORI 等）**: 毎フレーム複数回の同期 IPC を挟むとコンテキストスイッチとシリアライズが効いてくるため、インプロセス実行（静的リンク等）が有利になる。

## Hybrid Execution Patterns in Modern Basewares

現代の 64-bit / クロスプラットフォーム互換ベースウェアでは、上記 2 アプローチの長所を使い分けるハイブリッド構成が実務解として採用されている。

- **性能・クロスプラットフォーム重視の主要オープンソース SHIORI**（`yaya` / `satoriya` / `kawari` / `pasta` 等）: ネイティブ静的リンクや WASM 組み込みにより CRT 不一致と IPC オーバーヘッドの双方を回避する。
- **互換性・安全隔離が必要な Windows レガシー 32-bit DLL**: `areka`（x86/x64/arm64 補助 exe `areka-shiori-host`）や `nam`（`nam-shiori-host`）のようにアウトオブプロセスプロキシで別プロセス隔離する（`nam` 固有のアーキテクチャ詳細は [nanai-ukagaka-dev-knowledge](https://github.com/nanaisisi/nanai-ukagaka-dev-knowledge) を参照）。

## Implementation Pitfalls & Hardening Checklist

`stdio` パイプ方式を実装・保守する際の実務上の注意点は以下の通り。

| Pitfall | Risk | Mitigation |
| :--- | :--- | :--- |
| DLL による `stdout` 汚染 | レガシー DLL の `printf` / `std::cout` が通信ストリームに混入しフレーミングが壊れる | helper 起動直後に元の `stdout` ハンドルを複製退避し、標準 `stdout` を `stderr` や `NUL` へ逃がしてから DLL をロードする（または専用パイプハンドルを渡す） |
| 非 UTF-8 バイト列・改行衝突 | SHIORI/3.0 は Shift_JIS 等の生バイト列や任意改行を含む | 行単位パースを避け、`u32` 長さプレフィックス＋生バイト列（バイナリ透過）でフレーミングする |
| Windows CRT テキストモード変換 | C/C++ 製 helper で `\n` と `\r\n` の自動変換や `0x1A` による早期 EOF が起きる | C/C++ 実装では `_setmode(..., _O_BINARY)` を必須化（Rust の `std::io` は Win32 API 直接呼び出しのため通常回避可） |
| 親終了時のゾンビプロセス化 | 本体クラッシュ後に helper が残留する | パイプ EOF 検知で即終了しつつ、Windows では Job Object（`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`）に紐づける |
| 都度起動によるレイテンシ | `OnSecondChange` や高頻度フレーム更新でプロセス生成コストが支配的になる | 1 リクエスト 1 起動ではなく、常駐 helper プロセス＋永続パイプで再利用する |

## Related Notes

- [Ukagaka Cross-Baseware Compatibility Pitfalls](ukagaka-cross-baseware-compatibility-pitfalls.md)
- [UKG-03: SHIORI Engines Catalog](../sources/shiori-engines-catalog.md)
- [Cross-Platform & Alternative Baseware Projects](../entities/cross-platform-baseware-projects.md)
- [UKG-08: Cross-Baseware Spec Reference Map](../synthesis/cross-baseware-spec-reference-map.md)
