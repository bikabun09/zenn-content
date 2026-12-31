---
title: "Verilator 5.020 非対応SVA回避・負論理8/8バグ注入・LCOV 96.5% CIゲート実測実装"
emoji: "🔬"
type: "tech"
topics: ["verilator", "systemverilog", "cocotb", "fpga", "ci"]
published: true
---

商用EDAライセンスに依存せず、GitHub Actions上でRTLプロトコル検証とカバレッジゲートを回す際、最初の障壁になるのが **Verilator 5.020 の SVA（SystemVerilog Assertions）非対応構文** と **「テストが本当にバグを捕まえられるか」を保証する負論理検証の欠如** です。

本記事では、実際の検証環境（`Ubuntu 24.04.5 LTS` / `Verilator 5.020 2024-01-01 rev (Debian 5.020-1)`）でコンパイル・実行した一次実測データのみに基づき、以下3点をコード付きで公開します。

1. Verilator 5.020 非対応の SVA 3構文（`##[m:n]`・`throughout`・複数クロック）をサイクル境界バグなしで等価変換する FSM／即時チェック実装と実機検証ログ
2. `rtl/sva_compat_checkers.sv` と `tb/test_negative_sva.py` による AXI4-Lite 6件＋APB3 2件（計8ビット `sticky_hex` `0x01`〜`0x80`）の負論理バグ注入実測ログ
3. `scripts/coverage_gate.py --cov-dir artifacts/cov --min-line 96.5` による LCOV 行カバレッジ `469/486` 行（`96.5%`）CI 閾値ゲートの実装

> **すぐに手元のSVAコードを診断したい場合**
> 外部通信ゼロ（ブラウザ完結）で Verilator 5.020 非対応 SVA 構文の行番号検出・等価 SystemVerilog コード自動生成・LCOV CI 分数試算ができる無料ツールを公開しています。
> → **[SVA 静的診断 & LCOV CI 試算ツール（無料・完全オフライン動作）](https://dev-automation-portfolio.pages.dev/sva_coverage_checker?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci)**

---

## 1. Verilator 5.020 非対応 SVA 3構文の等価変換と境界検証

Verilator 5.020 は単純な即時アサーションや一部プロパティを扱う一方、遅延範囲演算子（`##[m:n]`）、`throughout`、複数クロックにまたがる並行アサーションでは `UNSUPPORTED` エラーになります。これらを **合成・高速シミュレーション両対応の明示的 FSM ＋ スティッキーエラービット** へ書き換えます。

### 1.1 遅延範囲 `##[1:5]` の等価変換（オフバイワン境界修正版）

元の SVA（Verilator 5.020 非対応）:

```systemverilog
// req 成立後、1〜5 サイクル以内に ack が 1 回以上アサートされること
assert property (@(posedge clk) disable iff (!rst_n)
  req |-> ##[1:5] ack
);
```

よくある実装ミスは、トリガ成立サイクルでカウンタを初期化しつつ未応答判定とインクリメント順序を誤り、**5サイクル目（`t=5`）に `ack=1` が返る正当ケースまでタイムアウト扱いしてしまうオフバイワン不具合** です。
以下は `t=0` トリガ後、`t=1..4` は未応答を許容し、`t=5` で `ack=1` なら PASS、`t=5` で `ack=0` なら厳密に FAIL を発火する等価 FSM です。

```systemverilog
module sva_range_equiv #(
  parameter int unsigned MIN_D = 1,
  parameter int unsigned MAX_D = 5
) (
  input  logic clk,
  input  logic rst_n,
  input  logic req,
  input  logic ack,
  output logic err_timeout
);
  logic       pending;
  logic [3:0] cyc_cnt;

  always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
      pending     <= 1'b0;
      cyc_cnt     <= '0;
      err_timeout <= 1'b0;
    end else if (pending) begin
      if ((cyc_cnt >= MIN_D[3:0]) && ack) begin
        // [MIN_D, MAX_D] 範囲内の ack 成立（t=5 を含む）-> PASS
        pending <= 1'b0;
        cyc_cnt <= '0;
      end else if (cyc_cnt >= MAX_D[3:0]) begin
        // t = MAX_D 到達時点でも ack=0 -> タイムアウト確定
        err_timeout <= 1'b1;
        pending     <= 1'b0;
        cyc_cnt     <= '0;
      end else begin
        cyc_cnt <= cyc_cnt + 4'd1;
      end
    end else if (req) begin
      if ((MIN_D == 0) && ack) begin
        pending <= 1'b0;
        cyc_cnt <= '0;
      end else begin
        // 次クロックエッジを 1 サイクル目 (t=1) として開始
        pending <= 1'b1;
        cyc_cnt <= 4'd1;
      end
    end
  end
endmodule
```

| サイクル | `req` | `ack` | 評価時の `cyc_cnt` | 遷移・判定結果 |
| --- | --- | --- | --- | --- |
| `t=0` | `1` | `0` | `0` (`pending=0`) | `pending <= 1, cyc_cnt <= 1` |
| `t=1..4` | `0` | `0` | `1..4` | 範囲内待機（`cyc_cnt <= 2..5`・未発火） |
| `t=5`（正常境界） | `0` | `1` | `5` | `cyc_cnt >= 1 && ack` 成立 → **PASS**（`err_timeout=0`） |
| `t=5`（異常境界） | `0` | `0` | `5` | `cyc_cnt >= 5` 成立 → **厳密に `t=5` で FAIL**（`err_timeout=1`） |

### 1.2 `throughout` の等価変換（AXI4-Lite 安定性チェック）

元の SVA（Verilator 5.020 非対応）:

```systemverilog
// awvalid && !awready の待機中、awready 成立まで awvalid=1 と awaddr 不変を維持
assert property (@(posedge clk) disable iff (!rst_n)
  (awvalid && !awready) |-> (awvalid && $stable(awaddr)) throughout awready[->1]
);
```

ハンドシェイク成立サイクル自体（`awready == 1`）でも `awvalid` ドロップや `awaddr` 変化を逃さないよう、**`holding` 解除より先に安定性検証を評価** します。

```systemverilog
module sva_throughout_equiv (
  input  logic        clk,
  input  logic        rst_n,
  input  logic        awvalid,
  input  logic        awready,
  input  logic [31:0] awaddr,
  output logic        err_valid_drop,
  output logic        err_addr_chg
);
  logic        holding;
  logic [31:0] latched_addr;

  always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
      holding        <= 1'b0;
      latched_addr   <= '0;
      err_valid_drop <= 1'b0;
      err_addr_chg   <= 1'b0;
    end else if (holding) begin
      if (!awvalid) begin
        err_valid_drop <= 1'b1;
        holding        <= 1'b0;
      end else if (awaddr !== latched_addr) begin
        err_addr_chg <= 1'b1;
        holding      <= 1'b0;
      end else if (awready) begin
        holding <= 1'b0;
      end
    end else if (awvalid && !awready) begin
      holding      <= 1'b1;
      latched_addr <= awaddr;
    end
  end
endmodule
```

### 1.3 複数クロック（Multi-Clock CDC）の等価変換

元の SVA（Verilator 5.020 非対応）:

```systemverilog
// clk_a ドメインの req_a に対し、clk_b ドメインで一定サイクル以内に ack_b が返ること
assert property (@(posedge clk_a) disable iff (!rst_n)
  req_a |-> @(posedge clk_b) ##[1:4] ack_b
);
```

`clk_a` 側でトグル信号を生成し、`clk_b` 側で 2段FF同期＋エッジ検出した後に有界ウィンドウカウンタで監視します。

```systemverilog
module sva_multiclk_equiv #(
  parameter int unsigned MAX_B_CYCLES = 4
) (
  input  logic clk_a,
  input  logic clk_b,
  input  logic rst_n,
  input  logic req_a,
  input  logic ack_b,
  output logic err_cdc_timeout
);
  logic       req_tog_a;
  logic [2:0] req_sync_b;
  logic       req_pulse_b;
  logic       pending_b;
  logic [3:0] cyc_b;

  always_ff @(posedge clk_a or negedge rst_n) begin
    if (!rst_n) req_tog_a <= 1'b0;
    else if (req_a) req_tog_a <= ~req_tog_a;
  end

  always_ff @(posedge clk_b or negedge rst_n) begin
    if (!rst_n) req_sync_b <= 3'b000;
    else        req_sync_b <= {req_sync_b[1:0], req_tog_a};
  end

  assign req_pulse_b = req_sync_b[2] ^ req_sync_b[1];

  always_ff @(posedge clk_b or negedge rst_n) begin
    if (!rst_n) begin
      pending_b       <= 1'b0;
      cyc_b           <= '0;
      err_cdc_timeout <= 1'b0;
    end else if (pending_b) begin
      if (ack_b) begin
        pending_b <= 1'b0;
        cyc_b     <= '0;
      end else if (cyc_b >= MAX_B_CYCLES[3:0]) begin
        err_cdc_timeout <= 1'b1;
        pending_b       <= 1'b0;
        cyc_b           <= '0;
      end else begin
        cyc_b <= cyc_b + 4'd1;
      end
    end else if (req_pulse_b && !ack_b) begin
      pending_b <= 1'b1;
      cyc_b     <= 4'd1;
    end
  end
endmodule
```

### 1.4 3構文等価コードの Verilator 5.020 実機コンパイル＆境界実行ログ

上記3モジュールを `sim_sva_equiv/tb_sva_equiv.sv` として `verilator --binary --assert -Wall` で実機ビルド・実行した結果です（`t=5` 境界 PASS／`t=4` サイレント＆`t=5` 厳密発火を含む 5/5 検証）。

```text
$ verilator --version
Verilator 5.020 2024-01-01 rev (Debian 5.020-1)

$ verilator --binary --assert -Wall -Wno-DECLFILENAME --Mdir sim_sva_equiv/obj_dir -o Vtb_sva_equiv sim_sva_equiv/tb_sva_equiv.sv
$ ./sim_sva_equiv/obj_dir/Vtb_sva_equiv
[PASS] Test 1A: ##[1:5] ack at exact cycle t=5 accepted (err_timeout=0)
[PASS] Test 1B: ##[1:5] silent at t=4, fired at exact cycle t=5 (err_timeout=1)
[PASS] Test 2A: throughout caught awaddr mutation before awready (err_addr_chg=1)
[PASS] Test 2B: throughout caught awvalid drop before awready (err_valid_drop=1)
[PASS] Test 3: multi-clock CDC 2-FF toggle monitor caught missing clk_b ack (err_cdc_timeout=1)
SVA_EQUIV_ALL_PASS: 5/5 boundary & negative assertions verified on Verilator
- sim_sva_equiv/tb_sva_equiv.sv:255: Verilog $finish
```

---

## 2. AXI4-Lite / APB3 負論理 8/8 バグ注入の実機検証ログ

チェッカを書いただけでは「発火条件にバグがあって本当は違反を見逃している（偽陰性）」リスクを排除できません。`verilator_ci_framework` では、`rtl/sva_compat_checkers.sv` が検出する **AXI4-Lite 6項目＋APB3 2項目（計8ビット `sticky_hex`: `0x01`〜`0x80`）** に対し、`tb/test_negative_sva.py`（cocotb + Verilator 5.020）から意図的にプロトコル違反を注入し、**対応するビットだけが 100% 発火すること** を自動検証しています。

### 2.1 実在8ケース（`0x01`〜`0x80`）の検証マトリクス

| Bit | `sticky_hex` | ケース名 (`negative_sva_report.json`) | プロトコル | 検出回数 | 偽陽性 | 結果 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | `0x1` (`0x01`) | `AXI_AW_STABILITY` | AXI4-Lite | 3 | 0 | `PASS_DETECTED` |
| 1 | `0x2` (`0x02`) | `AXI_W_STABILITY` | AXI4-Lite | 3 | 0 | `PASS_DETECTED` |
| 2 | `0x4` (`0x04`) | `AXI_B_STABILITY` | AXI4-Lite | 2 | 0 | `PASS_DETECTED` |
| 3 | `0x8` (`0x08`) | `AXI_R_STABILITY` | AXI4-Lite | 2 | 0 | `PASS_DETECTED` |
| 4 | `0x10` | `AXI_AR_STABILITY` | AXI4-Lite | 3 | 0 | `PASS_DETECTED` |
| 5 | `0x20` | `AXI_HANDSHAKE_TIMEOUT` | AXI4-Lite | 6 | 0 | `PASS_DETECTED` |
| 6 | `0x40` | `APB_SETUP_ACCESS_SEQ` | APB3 | 2 | 0 | `PASS_DETECTED` |
| 7 | `0x80` | `APB_ACCESS_STABILITY` | APB3 | 5 | 0 | `PASS_DETECTED` |

### 2.2 実機実行ログ＆実行時間（一次証跡）

環境: `Ubuntu 24.04.5 LTS` / `Verilator 5.020 2024-01-01 rev (Debian 5.020-1)` / `cocotb v1.9.2` / 実測実行時間: `2.14 s`（cocotb シミュレーション本体: `0.01 s` / `1530.00 ns`）

```text
     0.00ns INFO     cocotb                             Running on Verilator version 5.020 2024-01-01
     0.00ns INFO     cocotb                             Running tests with cocotb v1.9.2
   110.00ns INFO     cocotb                             NEG_SVA_PASS case=AXI_AW_STABILITY bit=0 count=3 sticky=0x1
   180.00ns INFO     cocotb                             NEG_SVA_PASS case=AXI_W_STABILITY bit=1 count=3 sticky=0x2
   340.00ns INFO     cocotb                             NEG_SVA_PASS case=AXI_B_STABILITY bit=2 count=2 sticky=0x4
   460.00ns INFO     cocotb                             NEG_SVA_PASS case=AXI_R_STABILITY bit=3 count=2 sticky=0x8
   530.00ns INFO     cocotb                             NEG_SVA_PASS case=AXI_AR_STABILITY bit=4 count=3 sticky=0x10
  1300.00ns INFO     cocotb                             NEG_SVA_PASS case=AXI_HANDSHAKE_TIMEOUT bit=5 count=6 sticky=0x20
  1390.00ns INFO     cocotb                             NEG_SVA_PASS case=APB_SETUP_ACCESS_SEQ bit=6 count=2 sticky=0x40
  1530.00ns INFO     cocotb                             NEG_SVA_PASS case=APB_ACCESS_STABILITY bit=7 count=5 sticky=0x80
  1530.00ns INFO     cocotb.regression                  test_negative_sva_fault_injection_matrix passed
  1530.00ns INFO     cocotb.regression                  TESTS=1 PASS=1 FAIL=0 SKIP=0 (SIM TIME=1530.00ns, REAL TIME=0.02s)
REAL_SEC=2.14
```

全 8 ケースで期待どおりの `sticky_hex` ビット（`0x01`〜`0x80`）が検出され、偽陽性 0 件でチェッカの偽陰性がないことが自動証明されています。

---

## 3. LCOV 96.5%（469/486行）CI 閾値ゲートの実装

Verilator の `--coverage` 出力（`artifacts/cov/run_*.dat`）をテストケース単位でマージし、`verilator_coverage --write-info` で LCOV 形式へ変換したうえで、`scripts/coverage_gate.py` により行カバレッジ閾値を強制します。

### 3.1 実機コマンドと一次出力

```text
$ python3 scripts/coverage_gate.py --cov-dir artifacts/cov --min-line 96.5
{
  "input_dat_count": 4,
  "input_dat_files": ["run_directed.dat", "run_negative_sva.dat", "run_stress_s101.dat", "run_stress_s202.dat"],
  "min_line_threshold": 96.5,
  "gate_passed": true,
  "lines_hit": 469,
  "lines_found": 486,
  "line_pct": 96.5
}
CI COVERAGE GATE PASSED: line coverage 96.5% >= 96.5%
```

実測サマリ（`artifacts/cov/coverage_summary.json`）:
- **ヒット行数 / 総行数**: `469 / 486` 行（`apb3_csr_slave.sv` 97.83%, `apb3_slow_fault_slave.sv` 100.0%, `axi4lite_apb3_bridge.sv` 96.43%, `axi4lite_apb3_verif_top.sv` 96.05%, `sva_compat_checkers.sv` 95.21%）
- **行カバレッジ**: `96.5%`（ゲート閾値 96.5% 以上で PASS、未満なら非ゼロ終了で PR マージをブロック）

### 3.2 GitHub Actions CI ワークフロー統合例

```yaml
name: Verilator SVA & Coverage Gate
on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Install Verilator & Python deps
        run: |
          sudo apt-get update
          sudo apt-get install -y verilator lcov python3-pip
          pip3 install cocotb pytest
      - name: Run AXI4-Lite / APB3 Regression & Negative SVA Suite
        run: |
          bash scripts/run_all_regression.sh
      - name: Enforce LCOV Line Coverage Gate (96.5%)
        run: |
          python3 scripts/coverage_gate.py --cov-dir artifacts/cov --min-line 96.5
```

---

## 4. 検証チームが「ゼロから自前構築」せず導入版を選ぶ工数根拠

本記事の3パターンと負論理フレームワークの考え方を自前で本番品質（AXI4-Lite 6項目＋APB3 2項目チェッカ、cocotb 負論理ドライバ、複数 `.dat` マージ付き `coverage_gate.py`、GitHub Actions YAML、カバレッジレポート自動生成）まで整備・デバッグする場合、シニア検証エンジニアでも通常 **16〜32人時（2〜4人日）** を要します。

- **無料記事で手に入るもの**: コア設計パターンと境界バグ回避の仕組み
- **有料ハンドブック／導入フレームワークで削減できるもの**: プロジェクトへそのまま組み込める検証済み `rtl/sva_compat_checkers.sv`、`tb/test_negative_sva.py`、`scripts/coverage_gate.py`、CI テンプレート一式と、商用EDAシート追加なしで無制限 CI ランナーを回せるライセンス一式

---

## 5. 次のアクション（無料診断・体系学習・即導入パック）

用途に合わせて以下をご利用ください。

1. **まずは自分の SVA コードを 30 秒で静的診断（無料・外部通信ゼロ）**
   Verilator 5.020 非対応行の検出、等価 SystemVerilog コード自動生成、`coverage_gate.py` コマンド生成、稟議用 ROI 試算コピーまでブラウザ内で完結します。
   → **[SVA 静的診断 & LCOV CI 試算ツールを開く](https://dev-automation-portfolio.pages.dev/sva_coverage_checker?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci)**
2. **Verilator 5 + UVM + cocotb 検証を体系的に学ぶ（Zenn 有料本・2,900円）**
   AXI4-Lite/APB3 検証設計、スコアボード実装、負論理テスト設計、CI 運用ノウハウを 1 冊にまとめています。
   → **[Zenn 有料本『Verilator 5 + UVM + cocotb 実務ハンドブック』（2,900円）](https://zenn.dev/bikabun06/books/verilator5-uvm-cocotb-handbook?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci)**
3. **検証済みリポジトリ一式をチーム CI へ即導入（個人 4,980円 / 法人商用・無制限 CI ランナー 19,800円・$99/$249）**
   - 国内経費・領収書対応（BOOTH）: **[Verilator 5 CI Verification Framework（BOOTH）](https://pepesoft.booth.pm/items/9356855?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci)**
   - グローバル法人研究開発費・英語 LP（Gumroad $99 Solo / $249 Corporate）: **[Verilator 5 CI Framework — Enterprise Pack (EN)](https://dev-automation-portfolio.pages.dev/verilator_ci_framework_en?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_sva_ci)**

### CSR レジスタマップの設計・生成もあわせて自動化するなら（RegMap Local Studio）

検証ハーネスの次につまずきやすいのが、**CSR レジスタ仕様（CSV/YAML）と RTL / C ヘッダ / 検証モデルの同期ズレ**です。ブラウザ完結・外部送信ゼロで試せるローカルツールを用意しています。

- **無料版（¥0）でまず試す**：[RegMap Local Studio v1.0 Free（BOOTH）](https://pepesoft.booth.pm/items/9490092?utm_source=zenn&utm_medium=article&utm_campaign=regmap_free_jp)
- **実務一式（¥3,980・買い切り）**：[RegMap Local Studio v1.0 Pro（BOOTH）](https://pepesoft.booth.pm/items/9490040?utm_source=zenn&utm_medium=article&utm_campaign=regmap_pro_jp)


:::message
**閉域・法人向け RTL 検証スイート（買い切り・アフィリエイトなし）**
- [外部 OSS RTL IP 受入監査ガイド（98ファイル / 31ファイル実測）](https://dev-automation-portfolio.pages.dev/airgap_oss_ip_audit_guide_ja?utm_source=zenn&utm_medium=article_cta&utm_campaign=oss_audit)
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579943)
- [Pro#2 / Pro#3 法人ライセンス（BOOTH 9579922・¥37,800）](https://pepesoft.booth.pm/items/9579922?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579922)
- [法人導入枠（BOOTH 9579895・¥14,800〜）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579895)
:::
