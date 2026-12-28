---
title: "nanai-qtgaka Phase 0 Architecture & Strict-C Design Specification"
type: synthesis
description: "車両・航空機（Automotive / Avionics）級組み込み HMI を想定した「厳密 C ベース＋着脱可能な拡張ソフト」構造の nanai-qtgaka Phase 0 設計書。QM/DAL-E 非干渉境界、MISRA C / Power of 10 規約、C11 ABI 契約、有界 FSM、極薄 Qt アダプタ構成を定義する。"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - synthesis/design
  - ukagaka/baseware
  - platform/embedded
  - domain/automotive
  - domain/avionics
  - lang/c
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
  - "/wiki/concepts/nam-and-ghost-ecosystem-architecture.md"
aliases:
  - "nanai-qtgaka Phase 0 厳密設計書"
  - "nanai-qtgaka Strict-C Architecture"
---

# `nanai-qtgaka` Phase 0 Architecture & Strict-C Design Specification

[Ukagaka Baseware Expansion Plan](ukagaka-baseware-expansion-plan.md) に基づき、`nanai-qtgaka` の Phase 0（設計思想・アーキテクチャ境界・厳密 C 設計規約・C ABI 契約・検証計画）を定義する。

---

## 0. 構造原則：「ベース＋拡張ソフト」と周辺系統との位置関係

`nanai-qtgaka` は既存 SSP 互換の単純移植（[nanai-android-mascot (`nam`)](../entities/nanai-android-mascot.md) の役割）とは異なる独立した設計系譜であり、車両・航空機（Automotive / Avionics）級の組み込み流儀に基づく **「厳密なベース（Base）＋着脱可能な拡張ソフト（Extensions）」** 構造をとる。

- **ベース（Base）**: 厳密 C11 コアと極薄 Qt 6 アダプタで構成され、実行境界・メモリ／時間予算・安全縮退（QM / DAL-E 非干渉）を独立して担保する土台。
- **拡張ソフト（Extensions）**: ゴースト・有界 SHIORI・表現／ドメイン拡張など、ベースが提供する C ABI 契約と資源予算の内側でのみ動作する着脱可能な上位ソフト。
- **ベースウェアとしての独立性**: `nanai-qtgaka` はあくまでベースウェアとして完結させる。ベースウェアの機能を外部から拡張していく発想の先にある、乗り物のエージェントとしての別系統（例: `nanai-loneboth-ai`、https://github.com/nanaisisi/nanai-loneboth-ai ）とは明確に責務を分離する。

---

## 1. ドメイン境界と安全隔離（Automotive / Avionics Partitioning）

車両（ISO 26262: IVI / デジタルクラスタ・AGL / QNX / INTEGRITY）および航空機（DO-178C / ARINC 653: IFE / 補助 HMI・VxWorks / INTEGRITY）における組み込み設計原則として、**マスコット HMI は非安全系（QM / DAL-E）へ厳格隔離**する。

```mermaid
flowchart LR
    subgraph SafetyDomain["安全系ドメイン (ASIL-A..D / DAL-A..D)"]
        Ctrl["車両・航空機 制御 / 計器 / 警告"]
        Bus["CAN / SOME-IP / ARINC 429 / AFDX"]
        Ctrl --> Bus
    end

    GW["片方向・読取専用\nサニタイズ済みゲートウェイ\n(nqg_telemetry_snapshot_t)"]
    Bus -->|"一方向 Read-Only のみ"| GW

    subgraph NonSafetyDomain["非安全系 HMI パーティション (QM / DAL-E: nanai-qtgaka)"]
        subgraph BaseLayer["ベース層 (Base: 厳密 C11 + 極薄 Qt 6 アダプタ)"]
            Core["Layer 1: libnanai_qtgaka_core\n(厳密 C11 / 静的メモリ / 予算統制 / FSM)"]
            Qt["Layer 3: 極薄 Qt 6 (C++) アダプタ\n(eglfs / Wayland IVI / ホスト SIL)"]
        end
        subgraph ExtLayer["拡張ソフト層 (Extensions: 契約内ゲスト)"]
            Shiori["Layer 2: 拡張ソフト (C ABI 契約)\n(ゴースト / 有界 C SHIORI / ドメイン表現拡張)"]
        end

        GW --> Core
        Core <-->|"extern C 有界契約 + 予算制御"| Shiori
        Qt -->|"入力・周期ティック・負荷計測"| Core
        Core -->|"固定長描画コマンド列 nqg_draw_cmd_t"| Qt
    end

    Comp["ハードウェアコンポジタ / Wayland IVI /\nQt Safe Renderer 境界 (FFI 保証)"]
    Ctrl --> Comp
    Qt --> Comp
```

### 不変条件（Non-Negotiable Safety Invariants）

1. **非干渉性（Freedom from Interference: FFI）**: `nanai-qtgaka` の異常・ハング・描画崩れが、安全系の計器表示・警告灯・CPU 時間枠・メモリ領域に一切波及しないパーティション配置を前提とする。
2. **制御バスへの書込み経路ゼロ**: 車両・航空機テレメトリをトーク契機へ使う場合も、片方向・読取専用の抽象構造体（`nqg_telemetry_snapshot_t`）のみを入力し、制御系への逆流経路を設計上存在させない。
3. **任意ネイティブ DLL ロード禁止**: Windows 流の未知 SHIORI/SAORI DLL の動的ロードは一切行わず、静的検証・境界検証を通過した C ABI 契約モジュールのみ接続する。

---

## 2. 厳密 C 設計規約（MISRA C:2012/2023 & Power of 10 志向）

`libnanai_qtgaka_core` は **C11（最小ヘッダ・freestanding 寄り）** で記述し、以下の規約を CI ゲートとして強制する。

| 規約 ID | 規約内容 | 目的 | 機械検証手段 |
| :--- | :--- | :--- | :--- |
| **`NQG-C01`** | **実行中動的メモリ確保禁止**: ループ中の `malloc`/`calloc`/`realloc`/`free` 禁止。起動時に呼び出し側から渡す固定サイズバッファ（静的確保または固定プール）のみ使用。 | ヒープ断片化・OOM による非決定的失敗の根絶 | リンク禁止シンボル検査 / `clang-tidy` / コード規約監査 |
| **`NQG-C02`** | **再帰禁止＆全ループ有界**: 直接・間接再帰を禁止し、全ループにコンパイル時または設定上限（`NQG_MAX_*`）を明示。 | スタック溢れ防止・最悪実行時間（WCET）の有界化 | `-Wstack-usage=` / 静的解析コールグラフ検査 |
| **`NQG-C03`** | **NUL 終端依存排除**: 文字列・バイナリはすべて長さ付きスライス（`nqg_slice_t { ptr, len }`）で扱い、`strcpy`/`sprintf`/`strcat` 等の危険関数を禁止。 | バッファオーバーラン・不正入力クラッシュ防止 | 禁止関数リスト検査 / `ASan` / ファジング |
| **`NQG-C04`** | **厳格な型・整数安全性**: 固定幅整数（`uint8_t`, `uint32_t`, `int32_t` 等）を徹底し、暗黙の符号変換・縮小変換・符号付きオーバーフローを排除。 | プラットフォーム依存 UB・整数折返しバグ防止 | `-Wall -Wextra -Werror -Wpedantic -Wconversion -Wsign-conversion -Wshadow` + `UBSan` |
| **`NQG-C05`** | **可変グローバル状態禁止**: すべての内部状態は `nqg_ctx_t` へ集約し、関数は明示的コンテキストポインタ経由で操作（再入可能）。 | 決定性・SIL 複数インスタンス並列試験・状態リセット容易化 | シンボル検査（`.bss`/`.data` 監査） |
| **`NQG-C06`** | **全戻り値検査と安全縮退**: 全公開・内部 API は `nqg_status_t` を返し、未処理エラーを禁止。回復不能エラー時は `NQG_STATE_DEGRADED_SAFE` へ遷移。 | サイレント異常の根絶・安全なフェイルセーフ動作 | `[[nodiscard]]` 相当属性（`__attribute__((warn_unused_result))`） |
| **`NQG-C07`** | **外部資産の無信用検証**: `.nar`・`surfaces.txt`・画像・辞書は上限サイズ・ヘッダ整合性・文字数制限を厳格検証し、逸脱時は即棄却。 | 破損データ・悪意ある入力に対する堅牢性 | ホスト側破損入力テスト・境界値ユニットテスト |

---

## 3. 状態機械（FSM）と有界ティック実行モデル

1 ティック（例: 60Hz = 16.6ms / 30Hz = 33.3ms）内で処理が完了するよう、すべての重い処理（パース・SHIORI 応答・さくらスクリプト展開・SERIKO 更新）は **有界イテレーション（1 ティックあたりの最大ステップ数固定）** で進める。

```mermaid
stateDiagram-v2
    [*] --> UNINIT
    UNINIT --> IDLE : nqg_init() 成功 (固定プール検証済)
    UNINIT --> FAULT_SAFE : メモリ不足 / 引数不正
    IDLE --> RUNNING : ゴースト設定検証 & ロード完了
    IDLE --> DEGRADED_SAFE : 資産検証失敗
    RUNNING --> RUNNING : nqg_step_tick() 正常 (有界ステップ)
    RUNNING --> DEGRADED_SAFE : SHIORI 超過 / パース異常 / 描画上限超過
    DEGRADED_SAFE --> RUNNING : 明示的リカバリ成功
    DEGRADED_SAFE --> SHUTDOWN : nqg_shutdown()
    RUNNING --> SHUTDOWN : nqg_shutdown()
    IDLE --> SHUTDOWN : nqg_shutdown()
    FAULT_SAFE --> SHUTDOWN : nqg_shutdown()
    SHUTDOWN --> [*]
```

### 1 ティック内の決定論的パイプライン

1. **ベース健全性・資源予算チェック**: 前ティック処理時間・フレームジッタ・入力キュー滞留率・拡張ソフト連続エラー数から、今ティックで拡張ソフトへ配分するステップ予算（通常／抑制／遮断）を決定論的に判定する。
2. **入力取り込み（Bounded Queue）**: Qt アダプタから固定長リングバッファへ積まれたタッチ／クリック／リサイズイベントを上限件数（例: `NQG_MAX_EVENTS_PER_TICK = 16`）まで消化。
3. **テレメトリ差分判定（Read-Only）**: `nqg_telemetry_snapshot_t` の変化・閾値・周期タイマーから発火すべき拡張ソフトイベントを決定（レートリミット内蔵）。
4. **拡張ソフト（SHIORI 等）有界ステップ**: ベースが決定した予算内で `on_event()` を実行し、返却されたさくらスクリプトを固定サイズリングへ格納。予算超過・異常時は即座に拡張ソフト出力を棄却してベース側が縮退判断を行う。
5. **さくらスクリプト＆SERIKO 更新**: 1 ティックあたり最大トークン数（例: `NQG_MAX_TOKENS_PER_TICK = 32`）まで解析・バルーン行更新・サーフェス切替・SERIKO 経過時間更新を実行。
6. **描画コマンド確定**: `nqg_draw_list_t`（固定配列 `NQG_MAX_DRAW_CMDS = 64`）へ不変スナップショットとして出力。Qt アダプタはこのコマンド列を読むだけで描画を完了する。

---

## 4. C ABI ヘッダ骨格（`include/nanai_qtgaka/core.h`）

Qt の型を一切含まない純粋な C11 公開ヘッダ境界の設計仕様を示す。

```c
#ifndef NANAI_QTGAKA_CORE_H
#define NANAI_QTGAKA_CORE_H

#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

#define NQG_MAX_DRAW_CMDS        (64U)
#define NQG_MAX_BALLOON_BYTES    (512U)
#define NQG_MAX_EVENTS_PER_TICK  (16U)
#define NQG_MAX_TOKENS_PER_TICK  (32U)

typedef enum {
    NQG_OK = 0,
    NQG_ERR_INVALID_ARG = 1,
    NQG_ERR_OUT_OF_MEMORY = 2,
    NQG_ERR_INVALID_STATE = 3,
    NQG_ERR_PARSE_LIMIT = 4,
    NQG_ERR_SHIORI_BUDGET = 5,
    NQG_ERR_BAD_ASSET = 6
} nqg_status_t;

typedef enum {
    NQG_STATE_UNINIT = 0,
    NQG_STATE_IDLE = 1,
    NQG_STATE_RUNNING = 2,
    NQG_STATE_DEGRADED_SAFE = 3,
    NQG_STATE_FAULT_SAFE = 4,
    NQG_STATE_SHUTDOWN = 5
} nqg_fsm_state_t;

typedef struct {
    const uint8_t *ptr;
    size_t len;
} nqg_slice_t;

/* 片方向・読取専用の車両/航空機テレメトリ抽象スナップショット */
typedef struct {
    uint64_t monotonic_ms;
    int32_t speed_mm_per_s;      /* 任意: 車速・対地速度など（未使用時 0 + valid=false） */
    int32_t altitude_mm;         /* 任意: 高度 */
    int16_t ambient_temp_deci_c; /* 任意: 外気温 (0.1 degC 単位) */
    uint32_t valid_mask;         /* 有効フィールドのビットマスク */
} nqg_telemetry_snapshot_t;

typedef enum {
    NQG_INPUT_NONE = 0,
    NQG_INPUT_TAP = 1,
    NQG_INPUT_DOUBLE_TAP = 2,
    NQG_INPUT_VIEWPORT_RESIZE = 3
} nqg_input_kind_t;

typedef struct {
    nqg_input_kind_t kind;
    int32_t x;
    int32_t y;
    uint16_t scope_id; /* 0: sakura, 1: kero */
} nqg_input_event_t;

typedef enum {
    NQG_DRAW_CLEAR_SAFE = 0,
    NQG_DRAW_SURFACE = 1,
    NQG_DRAW_BALLOON_TEXT = 2
} nqg_draw_kind_t;

typedef struct {
    nqg_draw_kind_t kind;
    uint16_t scope_id;
    int32_t surface_id;
    int32_t x;
    int32_t y;
    uint16_t text_offset;
    uint16_t text_len;
} nqg_draw_cmd_t;

typedef struct {
    nqg_draw_cmd_t cmds[NQG_MAX_DRAW_CMDS];
    uint32_t cmd_count;
    uint8_t text_pool[NQG_MAX_BALLOON_BYTES];
    uint32_t text_used;
} nqg_draw_list_t;

/* 組み込み向け有界 SHIORI C ABI 契約（任意 DLL ロード禁止） */
typedef struct {
    void *user_ctx;
    nqg_status_t (*on_event)(
        void *user_ctx,
        nqg_slice_t event_id,
        const nqg_telemetry_snapshot_t *telemetry,
        uint8_t *out_script_buf,
        size_t out_script_cap,
        size_t *out_script_len);
} nqg_shiori_vtable_t;

typedef struct nqg_ctx nqg_ctx_t;

size_t nqg_ctx_required_bytes(void);
nqg_status_t nqg_init(
    void *mem_block,
    size_t mem_bytes,
    const nqg_shiori_vtable_t *shiori,
    nqg_ctx_t **out_ctx);
nqg_status_t nqg_push_input(nqg_ctx_t *ctx, const nqg_input_event_t *ev);
nqg_status_t nqg_step_tick(
    nqg_ctx_t *ctx,
    const nqg_telemetry_snapshot_t *telemetry);
nqg_status_t nqg_get_draw_list(
    const nqg_ctx_t *ctx,
    const nqg_draw_list_t **out_list);
nqg_fsm_state_t nqg_get_state(const nqg_ctx_t *ctx);
nqg_status_t nqg_shutdown(nqg_ctx_t *ctx);

#ifdef __cplusplus
}
#endif

#endif /* NANAI_QTGAKA_CORE_H */
```

---

## 5. 極薄 Qt アダプタ層とライセンス・ビルド方針

### 5.1 極薄 Qt 6（C++）アダプタの責務限定

- **責務**:
  1. 起動時に固定サイズメモリブロックを確保して `nqg_init()` へ注入。
  2. 周期タイマー（`QTimer` / VSync）ごとに `nqg_step_tick()` を呼び、`nqg_get_draw_list()` の内容をサーフェス画像キャッシュとバルーンテキストとして描画するのみ。
  3. 画面タッチ・ウィンドウリサイズを `nqg_input_event_t` に変換して `nqg_push_input()` へ渡すのみ。
- **禁止事項**: Qt C++ 側へさくらスクリプト解釈・SERIKO 状態計算・SHIORI 呼び出しロジックを持ち込まない。
- **バックエンド段階検証**:
  1. **Stage A（ホスト SIL）**: Windows / Linux デスクトップ Qt 6 でコア＋アダプタの挙動・カバレッジ・サニタイザを検証。
  2. **Stage B（Embedded Linux 実機）**: Raspberry Pi / Yocto 系 `eglfs` または Wayland IVI Shell 上で RAM・フレーム時間（ジッタ含む）を実測。
  3. **Stage C（車載・機載 RTOS 展開余地）**: C コア無改変のまま QNX / INTEGRITY / VxWorks 向け Qt 構成へ乗せ替え可能な抽象度を維持。

### 5.2 ライセンス境界（Qt LGPLv3）

- オープンソース版 Qt 6（LGPLv3）を使う間は **動的リンク必須** とし、組み込み配布・テストイメージでも利用者による Qt 共有ライブラリ差し替え要件（relink 要件・LGPLv3 条文同梱）を守る。
- 厳密 C11 コア（`libnanai_qtgaka_core`）自体は Qt へ一切依存しないため、`nam` と揃えたパーミッシブライセンス（MIT OR Apache-2.0 等）で独立保守できる。

---

## 6. 初期構成と Milestone 0.1 検証状況

### リポジトリモジュール構成

```text
nanai-qtgaka/
├── CMakeLists.txt                # 純 C11 コア + オプション Qt 6 アダプタ + テスト
├── docs/
│   ├── requirements.md           # REQ-NQG-* 要件一覧・トレーサビリティ表
│   └── safety-and-coding.md      # MISRA C / Power of 10 逸脱管理・禁止ルール
├── include/nanai_qtgaka/
│   └── core.h                    # 公開 C ABI ヘッダ
├── src/
│   ├── core/                     # 厳密 C11 コア (fsm.c, slice.c, sakurascript.c, surface_plan.c)
│   ├── shiori_min/               # 検証用・組み込み用 極小有界 C SHIORI
│   └── qt_adapter/               # 極薄 Qt 6 (C++) 描画・入力アダプタ
└── tests/
    ├── test_fsm.c                # FSM 正常・縮退遷移テスト
    ├── test_sakurascript.c       # 有界トークナイザ・破損入力・境界テスト
    └── test_wcet_budget.c        # 1 ティック上限・ゼロ動的確保確認
```

### Milestone 0.1 検証結果（2026-12-28 確認、Private プロトタイプ段階）

- **厳密 C11 コア単体先行（完了）**: `libnanai_qtgaka_core` + `nanai_qtgaka_shiori_min` を `<stdlib.h>`・`<string.h>`・`<stdio.h>` 非依存の完全フリースタンディング C11（容量検証付きコピー／ゼロ化）として実装。
- **機械検証ゲート通過**:
  - Clang C11 厳格フラグ（`-std=c11 -Wall -Wextra -Werror -Wpedantic -Wconversion -Wsign-conversion -Wshadow -Wstrict-prototypes -Wmissing-prototypes -Wcast-qual -Wundef -Wswitch-enum`）で警告ゼロ・ビルド成功。
  - ホスト SIL 単体試験（CTest: `test_fsm`, `test_sakurascript`, `test_wcet_budget`）3/3 全通過。
  - `clang-tidy`（`WarningsAsErrors: '*'`）警告ゼロ・エラーゼロ通過。
- **次段階（Milestone 0.2 以降）**:
  1. Qt 6 環境で `-DNANAI_QTGAKA_BUILD_QT_ADAPTER=ON` により極薄 Qt アダプタの実画面動作を確認。
  2. Embedded Linux（`eglfs` / Wayland）上で常駐メモリ・ティック処理時間の最大値（Max / p99）を計測しベースラインを記録。

---

## Related Notes

- [Ukagaka Baseware Expansion Plan](ukagaka-baseware-expansion-plan.md)
- [nanai-android-mascot (nam)](../entities/nanai-android-mascot.md)
- [nanai-ghost](../entities/nanai-ghost.md)
- [nam & nanai-ghost Ecosystem Architecture](../concepts/nam-and-ghost-ecosystem-architecture.md)
- [UKG-08: nam & nanai-ghost Spec Reference Map](nam-and-nanai-ghost-spec-reference-map.md)
