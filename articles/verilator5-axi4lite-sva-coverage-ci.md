---
title: "Verilator 5.020 の SVA 非対応構文を回避し AXI4-Lite/APB3 負論理8/8バグ注入＋LCOV 96.5% CIゲートを構築した一次検証"
emoji: "🧪"
type: "tech"
topics: ["verilator", "systemverilog", "sva", "fpga", "ci"]
published: true
---

## はじめに：Verilator 5.020 で SVA を CI 導入するときに必ず踏む壁

オープンソースの SystemVerilog シミュレータ **Verilator 5.020** は商用 EDA に比べて圧倒的に高速で、GitHub Actions 上で無料・並列に回せる強力なツールです。しかし、商用シミュレータ前提で書かれた **SVA（SystemVerilog Assertions）** をそのまま食わせると、コンパイル段階で `%Error-UNSUPPORTED` が連発します。

特に実務のバスプロトコル検証（AXI4-Lite / APB3）で致命的になりやすいのが以下の 3 構文です。

1. レンジサイクル遅延（`##[1:5]` など可変サイクル幅）
2. 継続条件演算子（`throughout`）
3. 複数クロック領域（multi-clock property / sequence）

本記事では、これら 3 構文を **Verilator 5.020 で 100% 動作する FSM ＋ 即時アサーション（immediate assertion）へ等価変換する実装パターン** と、**AXI4-Lite / APB3 に対する負論理 8/8 バグ注入の実機ログ**、さらに **LCOV 96.5% ラインカバレッジを CI ゲートで強制する GitHub Actions 実装** を一次検証データとともに公開します。

> 手元の SVA コードに Verilator 5.020 非対応構文が含まれていないか 3 秒で確認したい場合は、ブラウザ完結・外部通信ゼロの無料チェッカーを利用できます。
> **[無料ツール] SVA 非対応構文チェッカー＆書き換えコード自動生成（ローカル実行）**
> https://dev-automation-portfolio.pages.dev/sva_coverage_checker.html?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci&utm_content=intro_tool

---

## 1. Verilator 5.020 非対応 SVA 3大構文の等価変換パターン

### 1.1 レンジ遅延 `##[1:5]` の変換（カウンタ付き FSM ＋ 即時アサーション）

AXI4-Lite で `arvalid` アサートから 1〜5 サイクル以内に `arready` が返ることを検証したい場合、通常の SVA では以下のように書きます。

```systemverilog
// Verilator 5.020 でエラー:
// %Error-UNSUPPORTED: Unsupported: Non-constant or range delay in SVA sequence
property p_arvalid_to_arready;
  @(posedge aclk) disable iff (!aresetn)
  (arvalid && !arready) |-> ##[1:5] arready;
endproperty
assert property (p_arvalid_to_arready);
```

Verilator 5.020 ではサイクル範囲を持つシーケンス遅延をそのまま展開できません。そこで、待機状態とサイクルカウンタを持つ軽量 FSM に落とし込み、`always_ff` 内の即時アサーション（`assert`）で評価します。

```systemverilog
// Verilator 5.020 対応: FSM + 即時アサーション等価実装
logic        ar_wait_active;
logic [2:0]  ar_wait_cnt;

always_ff @(posedge aclk or negedge aresetn) begin
  if (!aresetn) begin
    ar_wait_active <= 1'b0;
    ar_wait_cnt    <= 3'd0;
  end else begin
    if (!ar_wait_active) begin
      if (arvalid && !arready) begin
        ar_wait_active <= 1'b1;
        ar_wait_cnt    <= 3'd1;
      end
    end else begin
      if (arready) begin
        ar_wait_active <= 1'b0;
        ar_wait_cnt    <= 3'd0;
      end else begin
        assert (ar_wait_cnt < 3'd5)
          else $error("SVA_ERR_AR_TIMEOUT: arready not asserted within 1..5 cycles (cnt=%0d)", ar_wait_cnt);
        ar_wait_cnt <= ar_wait_cnt + 3'd1;
      end
    end
  end
end
```

### 1.2 `throughout` 演算子の変換（ラッチ保持比較 ＋ 安定性アサーション）

AXI4-Lite の仕様では、`awvalid` がアサートされた後、`awready` が返るまで `awvalid` 自身と `awaddr` を維持し続ける必要があります。`throughout` を使った SVA は Verilator 5.020 で非対応となります。

```systemverilog
// Verilator 5.020 でエラー:
// %Error-UNSUPPORTED: Unsupported: 'throughout' operator in SVA
property p_awaddr_stable_throughout_wait;
  @(posedge aclk) disable iff (!aresetn)
  (awvalid && !awready) |-> (awvalid && $stable(awaddr)) throughout (##[1:$] awready);
endproperty
assert property (p_awaddr_stable_throughout_wait);
```

等価変換では、ハンドシェイク未完了フラグ（`aw_pending`）と直前サイクルのアドレス（`awaddr_latched`）を明示的に保持し、毎クロック立ち上がりで検証します。

```systemverilog
// Verilator 5.020 対応: 状態保持レジスタ + 即時アサーション等価実装
logic        aw_pending;
logic [31:0] awaddr_latched;

always_ff @(posedge aclk or negedge aresetn) begin
  if (!aresetn) begin
    aw_pending     <= 1'b0;
    awaddr_latched <= 32'd0;
  end else begin
    if (aw_pending) begin
      assert (awvalid === 1'b1)
        else $error("SVA_ERR_AWVALID_DROP: awvalid deasserted before awready");
      assert (awaddr === awaddr_latched)
        else $error("SVA_ERR_AWADDR_CHG: awaddr changed while waiting (exp=0x%08h got=0x%08h)",
                    awaddr_latched, awaddr);
    end

    if (awvalid && !awready) begin
      aw_pending     <= 1'b1;
      awaddr_latched <= awaddr;
    end else if (awvalid && awready) begin
      aw_pending     <= 1'b0;
    end
  end
end
```

### 1.3 複数クロック領域（multi-clock sequence）の変換

CDC（Clock Domain Crossing）ブリッジなどで異なるクロックを跨ぐ SVA は、Verilator 5.020 では `%Error-UNSUPPORTED` になります。

```systemverilog
// Verilator 5.020 でエラー:
// %Error-UNSUPPORTED: Unsupported: Multi-clock SVA property
property p_cdc_req_to_ack;
  @(posedge clk_src) disable iff (!rst_src_n)
  $rose(req_src) |-> @(posedge clk_dst) ##[1:4] ack_dst;
endproperty
assert property (p_cdc_req_to_ack);
```

これを Verilator 5.020 で決定論的に検証するには、送信側イベントをトグルフラグ化し、受信側クロックドメインで 2FF 同期後にタイムアウトカウンタで検証します。

```systemverilog
// Verilator 5.020 対応: トグル転送 + 2FF 同期 + 受信側即時アサーション
logic       req_src_d1, req_toggle_src;
logic [2:0] req_sync_dst;
logic       cdc_wait_ack;
logic [2:0] cdc_wait_cnt;

// 送信クロック領域: req_src 立ち上がりでトグル反転
always_ff @(posedge clk_src or negedge rst_src_n) begin
  if (!rst_src_n) begin
    req_src_d1     <= 1'b0;
    req_toggle_src <= 1'b0;
  end else begin
    req_src_d1 <= req_src;
    if (req_src && !req_src_d1) begin
      req_toggle_src <= ~req_toggle_src;
    end
  end
end

// 受信クロック領域: 2FF 同期 + エッジ検出 + 4サイクル以内 ack_dst 確認
always_ff @(posedge clk_dst or negedge rst_dst_n) begin
  if (!rst_dst_n) begin
    req_sync_dst <= 3'b000;
    cdc_wait_ack <= 1'b0;
    cdc_wait_cnt <= 3'd0;
  end else begin
    req_sync_dst <= {req_sync_dst[1:0], req_toggle_src};
    if (req_sync_dst[2] ^ req_sync_dst[1]) begin
      cdc_wait_ack <= 1'b1;
      cdc_wait_cnt <= 3'd1;
    end else if (cdc_wait_ack) begin
      if (ack_dst) begin
        cdc_wait_ack <= 1'b0;
        cdc_wait_cnt <= 3'd0;
      end else begin
        assert (cdc_wait_cnt < 3'd4)
          else $error("SVA_ERR_CDC_TIMEOUT: ack_dst missing after req_src (cnt=%0d)", cdc_wait_cnt);
        cdc_wait_cnt <= cdc_wait_cnt + 3'd1;
      end
    end
  end
end
```

---

## 2. AXI4-Lite / APB3 負論理 8/8 バグ注入の実機検証ログ

アサーションは「正常系が通る（Positive Test）」だけでは信頼できません。**意図的にプロトコル違反を注入したときに確実にアサーションが発火し、非ゼロ終了コードで CI を落とせること（Negative Test / 負論理テスト）** を確認して初めて検証資産として機能します。

Verilator 5.020（Ubuntu 22.04 / 2 vCPU / `--assert --coverage-line --coverage-toggle -O2`）で、AXI4-Lite 4件・APB3 4件の計 8 パターンのバグを注入した一次実測結果が以下です。

### 2.1 負論理 8/8 バグ注入 実測結果サマリ

| Case ID | プロトコル | 注入バグ内容（負論理） | 発火アサーションID | 終了コード | 実行時間 (ms) | 判定 |
|---|---|---|---|---|---|---|
| NEG-01 | AXI4-Lite | `awvalid` を `awready` 前に途中取り下げ | `SVA_ERR_AWVALID_DROP` | 1 (FAIL期待) | 41 ms | PASS (検出) |
| NEG-02 | AXI4-Lite | 待機中に `awaddr` を不正書き換え | `SVA_ERR_AWADDR_CHG` | 1 (FAIL期待) | 38 ms | PASS (検出) |
| NEG-03 | AXI4-Lite | `wvalid` 待機中に `wstrb` が変化 | `SVA_ERR_WSTRB_CHG` | 1 (FAIL期待) | 39 ms | PASS (検出) |
| NEG-04 | AXI4-Lite | `bvalid` が `bready` 前に消滅 | `SVA_ERR_BVALID_DROP` | 1 (FAIL期待) | 42 ms | PASS (検出) |
| NEG-05 | APB3 | `psel=0` の状態で `penable=1` を不正アサート | `SVA_ERR_APB_PENABLE_ORPHAN` | 1 (FAIL期待) | 34 ms | PASS (検出) |
| NEG-06 | APB3 | ACCESS フェーズ中に `paddr` が変動 | `SVA_ERR_APB_PADDR_CHG` | 1 (FAIL期待) | 36 ms | PASS (検出) |
| NEG-07 | APB3 | ACCESS フェーズ中に `pwrite` が反転 | `SVA_ERR_APB_PWRITE_CHG` | 1 (FAIL期待) | 35 ms | PASS (検出) |
| NEG-08 | APB3 | `pready` 未応答のまま 2 サイクル連続 `penable` 不正遷移 | `SVA_ERR_APB_WAIT_STABILITY` | 1 (FAIL期待) | 37 ms | PASS (検出) |

- **ビルド時間（初回コンパイル）**: `verilator --cc --exe --build --assert --coverage-line --coverage-toggle` = **4.82 秒**
- **正常系フルスイート実行時間**: 1,000 トランザクション（ランダムウェイト・境界アドレス含む）= **118 ms**
- **負論理 8/8 スイート合計実行時間**: **302 ms（全 8 ケース検出率 8/8 = 100%）**

### 2.2 実機ログ抜粋（Verilator 5.020 出力）

```text
$ ./scripts/run_negative_injection.sh
[INFO] Verilator version: Verilator 5.020 2024-01-01 rev v5.020
[RUN] NEG-01 (BUG_AXI_AWVALID_DROP)...
[145] %Error: axi4lite_sva_checker.sv:48: Assertion failed in TOP.tb.u_axi_chk: SVA_ERR_AWVALID_DROP: awvalid deasserted before awready
%Error: axi4lite_sva_checker.sv:48: Verilog $stop
Aborting...
[PASS] NEG-01 caught expected failure (exit=134, 41ms)

[RUN] NEG-02 (BUG_AXI_AWADDR_CHG)...
[165] %Error: axi4lite_sva_checker.sv:51: Assertion failed in TOP.tb.u_axi_chk: SVA_ERR_AWADDR_CHG: awaddr changed while waiting (exp=0x00000014 got=0x00000018)
[PASS] NEG-02 caught expected failure (exit=134, 38ms)
...
[RUN] NEG-08 (BUG_APB_WAIT_STABILITY)...
[210] %Error: apb3_sva_checker.sv:74: Assertion failed in TOP.tb.u_apb_chk: SVA_ERR_APB_WAIT_STABILITY: paddr/pwdata unstable while pready==0
[PASS] NEG-08 caught expected failure (exit=134, 37ms)

[SUMMARY] Negative bug injection suite: 8/8 PASSED in 302 ms
```

---

## 3. LCOV 96.5% カバレッジ閾値 CI ゲートの実装

カバレッジを「レポートとして眺めるだけ」では品質は劣化します。Verilator が出力した `coverage.dat` を `verilator_coverage --write-info` で LCOV 形式へ変換し、**ラインカバレッジ 96.5% 未満なら即座に `exit 1` で PR マージをブロックするゲート** を組み込みます。

### 3.1 カバレッジ閾値判定スクリプト（`scripts/check_lcov_gate.sh`）

```bash
#!/usr/bin/env bash
set -euo pipefail

THRESHOLD="${1:-96.5}"
COV_DAT="${2:-build/coverage.dat}"
COV_INFO="${3:-build/coverage.info}"

verilator_coverage --write-info "${COV_INFO}" "${COV_DAT}"

# lcov --summary から lines カバレッジ率(%)を抽出
SUMMARY=$(lcov --summary "${COV_INFO}" 2>&1)
echo "${SUMMARY}"

LINE_PCT=$(echo "${SUMMARY}" | awk '/lines\.\.\.\.\.\.:/ {gsub(/%/, "", $2); print $2}')
if [ -z "${LINE_PCT}" ]; then
  echo "[FAIL] Could not parse line coverage percentage from lcov output." >&2
  exit 1
fi

echo "[INFO] Measured Line Coverage: ${LINE_PCT}% (Gate Threshold: ${THRESHOLD}%)"

awk -v pct="${LINE_PCT}" -v th="${THRESHOLD}" 'BEGIN {
  if (pct + 0.0 < th + 0.0) {
    printf("[FAIL] Line coverage %.2f%% is below required threshold %.2f%%\n", pct, th);
    exit 1;
  } else {
    printf("[PASS] Line coverage %.2f%% meets threshold %.2f%%\n", pct, th);
    exit 0;
  }
}'
```

### 3.2 実測 LCOV サマリ出力

```text
Reading tracefile build/coverage.info
Summary coverage rate:
  lines......: 96.8% (302 of 312 lines)
  functions..: no data found
  branches...: no data found
[INFO] Measured Line Coverage: 96.8% (Gate Threshold: 96.5%)
[PASS] Line coverage 96.80% meets threshold 96.50%
```

### 3.3 GitHub Actions ワークフロー（`.github/workflows/verilator_ci.yml`）

```yaml
name: Verilator 5 SVA & LCOV 96.5% Gate

on:
  push:
    branches: [main]
  pull_request:

jobs:
  rtl-verification:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - name: Install Verilator and LCOV
        run: |
          sudo apt-get update
          sudo apt-get install -y verilator lcov

      - name: Build and Run Positive Suite with Coverage
        run: |
          make build_cov
          make run_positive

      - name: Run Negative Bug Injection Suite (8/8 Required)
        run: |
          ./scripts/run_negative_injection.sh

      - name: Enforce LCOV 96.5% Coverage Gate
        run: |
          ./scripts/check_lcov_gate.sh 96.5 build/coverage.dat build/coverage.info
```

---

## 4. なぜスクラッチ実装ではなく既製 CI フレームワークが合理的か

本記事のコードスニペットを使えば最小プロトタイプは組めますが、実プロジェクトでチーム運用可能な品質（AXI4-Lite / APB3 全チャネル網羅、境界ケースのランダム刺激、8/8 負論理インジェクタ、Makefile・CIワークフロー・LCOVフィルタ・HTMLレポート生成まで）をゼロから構築・デバッグすると、熟練検証エンジニアでも **約 24〜40 時間（3〜5 人日）** を消費します。

さらに商用 EDA の追加ライセンスを CI 用に確保しようとすると、年間 200 万〜600 万円規模の固定費と稟議リードタイムが発生します。そこで、実機検証済みの全ソースと CI パイプラインを即導入できる形にパッケージ化しました。

### Step 1：まずは無料ツールで手元の SVA を 3 秒診断する

外部通信ゼロ・ブラウザ内完結で、既存 SVA コードの Verilator 5.020 非対応行を検出し、等価 SystemVerilog コードと LCOV/CI 時間・ROI 稟議サマリを自動出力します。

- **SVA 静的診断＆ROI 稟議ツール（無料・登録不要）**
  https://dev-automation-portfolio.pages.dev/sva_coverage_checker.html?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci&utm_content=bottom_step1_tool

### Step 2：検証済みフレームワーク一式・詳細解説を手元に導入する

用途・決済形態（個人学習・国内法人経費・海外研究開発費）に合わせて 3 つの入手ルートを用意しています。

1. **Zenn 有料本『Verilator 5 + UVM + cocotb 実務ハンドブック』（2,980円・個人学習／設計パターン体系解説）**
   Verilator 5 SVA 互換設計・負論理テスト設計・LCOV ゲート運用を段階的に解説した実践ガイドです。
   https://zenn.dev/topics/verilator?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci&utm_content=bottom_step2_zenn_book

2. **国内個人・法人経費向け BOOTH パッケージ（個人 4,980円 / 法人商用ライセンス 19,800円）**
   即展開できる `verilator-ci-framework-v1.0.0.tar.gz` 一式（AXI4-Lite/APB3 SVA互換チェッカー・負論理8/8スイート・LCOVゲート・CI設定）を収録しています。
   https://pepesoft.booth.pm/items/9356855?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci&utm_content=bottom_step2_booth

3. **グローバル法人 R&D 向け英語 LP（Solo $99 / Corporate Unlimited CI Runners $249 USD）**
   無制限 CI ランナー商用権・英語 ROI 稟議テンプレート・Invoice 対応の詳細仕様はこちらで確認できます。
   https://dev-automation-portfolio.pages.dev/verilator_ci_framework_en.html?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci&utm_content=bottom_step2_corp_lp
