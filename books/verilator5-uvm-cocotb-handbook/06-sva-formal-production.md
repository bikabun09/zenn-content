---
title: "第6章 Verilator 対応 SVA サブセット・実戦運用チェックリスト"
---

# 第6章 Verilator 対応 SVA サブセット・実戦運用チェックリスト

スコアボードが「データ整合性（書いた値と読んだ値が一致するか）」を守る仕組みだとすれば、**SVA（SystemVerilog Assertions）**は「サイクル単位のプロトコル規約と内部不変条件（ウェイト中にアドレスが変わっていないか、SETUP なしに ACCESS に入っていないか）」を監視する仕組みです。スコアボードだけでは見逃す一時的なプロトコル違反や、下流モジュールとの接続ミスを**発生した瞬間のクロックエッジで即座に捕獲**できるのが SVA の最大の価値です。

しかし、Verilator 5.020 の SVA サポートは IEEE 1800 の一部サブセットに留まっており、商用シミュレータ向けの SVA をそのまま持ち込むと `Unsupported` エラーやコンパイラ内部エラーに突き当たります。

最終章となる本章では、以下 4 点をすべて Verilator 5.020 の実測結果ベースで整理します。

1. **Verilator 5.020 SVA 全 29 構文の実測プローブ結果（対応 vs 非対応 境界表）**と非対応構文の書き換えレシピ
2. **`bind` による非侵襲 APB3 プロトコルチェッカ**（`ch6/` 全コード・実測違反検出ログ・`SYNCASYNCNET` 対処）
3. **`cover property` + `verilator_coverage`** による仕様カバレッジ閉塞の実測（`c_back_to_back` 0 → 8）
4. **チーム導入・商用シミュレータ併用（シフトレフト運用）実戦チェックリスト**と本書の総括

---

## 6.1 Verilator 5.020 で通る SVA vs 通らない SVA（全 29 構文実測境界表）

Verilator の SVA 対応状況はバージョンごとに変化するため、チーム導入時には「推測」ではなく**手元の固定バージョンに対して構文プローブを走らせて境界表を作る**のが鉄則です。

### プローブスクリプト（`sva_probe/run_probe.sh`）

```bash
#!/usr/bin/env bash
# 各 SVA 構文を Verilator で個別に --lint-only して可否を一覧化する
cd "$(dirname "$0")"
verilator --version
for p in P_OVERLAP P_NONOVERLAP P_SYSFUNC P_FIXED_DELAY P_RANGE_DELAY P_UNBOUNDED_DELAY \
         P_CONSEC_REP P_GOTO_REP P_NAMED_SEQ P_PROP_ARGS P_DEFAULT_CLK P_COVER \
         P_THROUGHOUT P_EVENTUALLY P_ONEHOT P_ASSUME P_NOT P_UNTIL P_CHANGED \
         P_SEQ_AND P_IMMEDIATE P_DEFERRED P_DEFAULT_CLK_ONLY P_COVER_SIMPLE P_PAST_N \
         P_NESTED_IMPL P_PROC_CONCURRENT P_SAMPLED P_IFF_IMPL; do
  out=$(verilator --lint-only --timing --assert -Wno-fatal +define+$p probe_sva.sv 2>&1)
  if echo "$out" | grep -q "%Error"; then
    msg=$(echo "$out" | grep -m1 "%Error" | sed 's/^%Error[^:]*: probe_sva.sv:[0-9:]* //')
    printf '%-18s NG  %s\n' "$p" "$msg"
  else
    printf '%-18s OK\n' "$p"
  fi
done
```

### 全 29 構文の実測結果一覧（`Verilator 5.020 2024-01-01 rev (Debian 5.020-1)`）

実際に `sva_probe/run_probe.sh` を実行して取得した `probe_result.txt` の全 29 項目を、構文例とともに分類表へまとめたものが以下です。

#### A. 実戦投入できる構文（15 構文すべて実測 OK）

| プローブ ID | 構文例（`probe_sva.sv`） | Verilator 5.020 | 実務での活用用途 |
| :--- | :--- | :---: | :--- |
| `P_IMMEDIATE` | `always_comb assert (!(a && b && c))` | **OK** | 組合せ不変条件・FSM デフォルト分岐監視 |
| `P_DEFERRED` | `always_comb assert final (!(a && b && c))` | **OK** | デルタサイクルグリッチを避けた組合せ検査 |
| `P_OVERLAP` | `assert property (@(posedge clk) disable iff (!rst_n) a \|-> b)` | **OK** | 同一サイクルの含意（例：`penable \|-> psel`） |
| `P_NONOVERLAP` | `assert property (@(posedge clk) disable iff (!rst_n) a \|=> b)` | **OK** | 翌サイクルの含意（例：`setup \|=> psel && penable`） |
| `P_IFF_IMPL` | `(a \|\| b) \|-> (c != a)` | **OK** | 複合ブール条件の含意 |
| `P_SYSFUNC` | `$rose(a) \|-> $stable(v) && !$fell(b) && ($past(v) == v)` | **OK** | 立ち上がり/立ち下がり/安定性/1 サイクル前参照 |
| `P_PAST_N` | `$past(a, 2) \|-> b` | **OK** | 固定 $N$ サイクル前参照（`##2` の代替に使える！） |
| `P_CHANGED` | `$changed(v) \|-> a` | **OK** | 変化検知（制御信号なしのデータ変動検出） |
| `P_SAMPLED` | `$sampled(a) \|-> b` | **OK** | サンプル値の明示取得 |
| `P_ONEHOT` | `$onehot0(v) && !$isunknown(v) && ($countones(v) <= 1)` | **OK** | ワンホット状態・アービタ排他チェック |
| `P_PROP_ARGS` | `property p_hold(sig, en); ... endproperty` | **OK** | 複数信号（`paddr`/`pwrite`/`pwdata`）への共通化 |
| `P_ASSUME` | `assume property (@(posedge clk) disable iff (!rst_n) !(a && b))` | **OK** | 環境前提の明文化（フォーマル兼用） |
| `P_NOT` | `assert property (... not (a && c))` | **OK** | 禁止組合せの記述 |
| `P_COVER_SIMPLE` | `cover property (@(posedge clk) disable iff (!rst_n) a && b)` | **OK** | ブール式＋`$past` による機能カバレッジ |
| `P_DEFAULT_CLK_ONLY` | `default clocking cb @(posedge clk); endclocking`（`disable iff` は個別記述） | **OK** | クロック指定の省略（※`default disable iff` は NG） |

#### B. Verilator 5.020 で非対応の構文（14 構文すべて実測 NG）

| プローブ ID | 構文例 | Verilator 5.020 実測エラーメッセージ | 5.020 での実務的な代替書き換え |
| :--- | :--- | :--- | :--- |
| `P_FIXED_DELAY` | `a \|-> ##2 b` | `Unsupported: ## () cycle delay range expression` | **`$past(a, 2) \|-> b`** または 2 段シフトレジスタ |
| `P_RANGE_DELAY` | `a \|-> ##[1:3] b` | `Unsupported: ## range cycle delay range expression` | 補助カウンタ（`wait_cnt <= MAX_WAIT`）で状態化 |
| `P_UNBOUNDED_DELAY` | `a \|-> ##[1:$] b` | `Unsupported: ## range cycle delay range expression` | ウォッチドッグ上限付きカウンタへ置換 |
| `P_CONSEC_REP` | `a \|-> b[*3]` | `Unsupported: [*] boolean abbrev expression` | 補助カウンタまたは `always_ff` 履歴フラグ |
| `P_GOTO_REP` | `a \|-> b[->1]` | `Unsupported: [-> boolean abbrev expression` | ラッチフラグ（`pending` レジスタ）＋ `\|->` |
| `P_NAMED_SEQ` | `sequence s_req; a ##1 b; endsequence` | `Unsupported: sequence` | `wire` / 補助レジスタ＋引数付き `property` |
| `P_DEFAULT_CLK` | `default disable iff (!rst_n);` | `Unsupported: default disable iff` | 各 `property` に `disable iff (!presetn)` を明記 |
| `P_COVER` | `cover property (@(posedge clk) a ##1 b)` | `Unsupported: ## () cycle delay range expression` | **`cover property (... $past(a) && b)`** |
| `P_THROUGHOUT` | `a \|-> (c throughout b[->1])` | `Unsupported: [-> boolean abbrev expression` | `waiting` 状態フラグを作り `waiting \|=> $stable(c)` |
| `P_EVENTUALLY` | `a \|-> s_eventually b` | `Unsupported: s_eventually (in property expression)` | シミュレーション用は有限タイムアウトカウンタ化 |
| `P_UNTIL` | `a \|-> (b until c)` | `Unsupported: until (in property expression)` | 状態フラグ `in_window` を `always_ff` で生成 |
| `P_SEQ_AND` | `(b ##1 c) and (c ##1 b)` | `Unsupported: ## () cycle delay range expression` | 2 つの独立した `assert property` に分解 |
| `P_PROC_CONCURRENT` | `always @(posedge clk) if (rst_n) assert property (a \|-> b);` | `Unsupported: Procedural concurrent assertion with clocking event inside always` | モジュール直下に `assert property` を配置 |
| `P_NESTED_IMPL` | `a \|=> b \|=> c` | **`%Error: Verilator internal fault, sorry.`** | **`($past(a) && b) \|=> c`**（ネスト厳禁！） |

> **最重要の学び**: 一見すると「`##N` や `sequence` が使えないなら実用にならないのでは？」と感じるかもしれませんが、**「`|->` / `|=>` / `$rose` / `$fell` / `$stable` / `$past(sig, N)` / 引数付き `property` ＋ 補助 `always_ff` カウンタ」の組み合わせだけで、APB / AXI-Lite / Valid-Ready ハンドシェイク等の実務プロトコル規約の 9 割以上が簡潔に記述できます**。しかも、このサブセットは商用シミュレータや OSS フォーマルツール（SymbiYosys）でもそのまま通る最大公約数になっています。

---

## 6.2 `bind` による非侵襲 APB3 プロトコルチェッカ実装（`ch6/` 完全収録）

実務で絶対に守るべき原則は、**「合成対象 RTL（`apb_regs.sv`）にテスト用アサーションをベタ書きせず、別モジュール（`apb_protocol_checker.sv`）として切り出し、`bind` で外から差し込む」**ことです。こうすれば合成ツールへ余計な記述を渡さずに済み、同じチェッカを複数インスタンスや他プロジェクトの APB3 スレーブへ丸ごと再利用できます。

### 1. APB3 プロトコルチェッカ：`ch6/apb_protocol_checker.sv`

```systemverilog
`timescale 1ns/1ps

// APB3 プロトコルチェッカ（Verilator 5.020 でサポートされる SVA サブセットのみ使用）
//  - 使用: |-> |=> $rose $stable $past disable iff、引数付き property、cover property
//  - 不使用: ##N / ##[m:n] / [*N] / [->N] / sequence 宣言（5.020 では Unsupported）
module apb_protocol_checker #(
  parameter int ADDR_W   = 8,
  parameter int MAX_WAIT = 8
) (
  input logic              pclk,
  input logic              presetn,
  input logic              psel,
  input logic              penable,
  input logic              pwrite,
  input logic [ADDR_W-1:0] paddr,
  input logic [31:0]       pwdata,
  input logic [31:0]       prdata,
  input logic              pready,
  input logic              pslverr
);
  wire setup   = psel && !penable;
  wire waiting = psel &&  penable && !pready;
  wire done    = psel &&  penable &&  pready;

  // ---- 引数付き property: ウェイト中に信号が変化しないこと ----
  property p_hold_while_wait(sig);
    @(posedge pclk) disable iff (!presetn) waiting |=> $stable(sig);
  endproperty

  // R1: SETUP の次サイクルは必ず ACCESS
  a_setup_to_access: assert property (@(posedge pclk) disable iff (!presetn)
    setup |=> (psel && penable))
    else $error("[APB-R1] SETUP was not followed by ACCESS");

  // R2: PENABLE は PSEL なしで立たない
  a_penable_needs_psel: assert property (@(posedge pclk) disable iff (!presetn)
    penable |-> psel)
    else $error("[APB-R2] PENABLE asserted without PSEL");

  // R3: PSEL 立ち上がりサイクルは SETUP（PENABLE=0）
  a_first_cycle_is_setup: assert property (@(posedge pclk) disable iff (!presetn)
    $rose(psel) |-> !penable)
    else $error("[APB-R3] PSEL rose together with PENABLE");

  // R4: ウェイト中はアドレス・方向・書き込みデータを保持
  a_hold_paddr:  assert property (p_hold_while_wait(paddr))
    else $error("[APB-R4] PADDR changed during wait state");
  a_hold_pwrite: assert property (p_hold_while_wait(pwrite))
    else $error("[APB-R4] PWRITE changed during wait state");
  a_hold_pwdata: assert property (p_hold_while_wait(pwdata))
    else $error("[APB-R4] PWDATA changed during wait state");

  // R5: ウェイト中に転送を放棄しない（PSEL/PENABLE を保持）
  a_no_abort: assert property (@(posedge pclk) disable iff (!presetn)
    waiting |=> (psel && penable))
    else $error("[APB-R5] transfer aborted during wait state");

  // R6: 転送完了の次サイクルで PENABLE は下がる
  a_penable_falls: assert property (@(posedge pclk) disable iff (!presetn)
    done |=> !penable)
    else $error("[APB-R6] PENABLE stayed high after transfer");

  // R7: PSLVERR は転送完了サイクル以外で立てない
  a_slverr_only_on_done: assert property (@(posedge pclk) disable iff (!presetn)
    pslverr |-> done)
    else $error("[APB-R7] PSLVERR outside of transfer completion");

  // R8: 最大ウェイト数（##[1:MAX_WAIT] の代わりに補助カウンタでモデル化）
  logic [7:0] wait_cnt;
  always_ff @(posedge pclk or negedge presetn) begin
    if (!presetn)     wait_cnt <= '0;
    else if (waiting) wait_cnt <= wait_cnt + 8'd1;
    else              wait_cnt <= '0;
  end
  a_max_wait: assert property (@(posedge pclk) disable iff (!presetn)
    wait_cnt <= 8'(MAX_WAIT))
    else $error("[APB-R8] PREADY did not arrive within %0d cycles", MAX_WAIT);

  // R9: 読み出し完了の翌サイクルの PRDATA を $past で参照する例（ここでは 0 戻りを確認）
  a_prdata_idle_zero: assert property (@(posedge pclk) disable iff (!presetn)
    ($past(done) && !psel) |-> (prdata == '0))
    else $error("[APB-R9] PRDATA not cleared in idle");

  // ---- 機能カバレッジ（cover property はブール式 + $past で表現） ----
  c_write_ok:     cover property (@(posedge pclk) disable iff (!presetn) done &&  pwrite && !pslverr);
  c_read_ok:      cover property (@(posedge pclk) disable iff (!presetn) done && !pwrite && !pslverr);
  c_write_err:    cover property (@(posedge pclk) disable iff (!presetn) done &&  pwrite &&  pslverr);
  c_read_err:     cover property (@(posedge pclk) disable iff (!presetn) done && !pwrite &&  pslverr);
  c_wait_state:   cover property (@(posedge pclk) disable iff (!presetn) waiting);
  c_back_to_back: cover property (@(posedge pclk) disable iff (!presetn) $past(done) && setup);
endmodule
```

### 2. 非侵襲バインド定義：`ch6/apb_bind.sv`

```systemverilog
`timescale 1ns/1ps

// DUT の RTL を一切変更せず、全インスタンスにチェッカを差し込む
bind apb_regs apb_protocol_checker #(
  .ADDR_W  (ADDR_W),
  .MAX_WAIT(8)
) u_apb_chk (.*);
```

たった 7 行の `bind` ファイルをコンパイルリストへ追加するだけで、`apb_regs` のパラメータ `ADDR_W` を引き継いだまま全インスタンス内部に `u_apb_chk` が自動接続されます。

### 3. 違反注入＋B2B シナリオテストベンチ：`ch6/tb_apb_sva.sv`

チェッカを書いたら、必ず**「意図的なプロトコル違反を注入してアサーションが確実に発火すること（ミューテーションテスト）」**まで検証します。条件を書き間違えて永遠に発火しない死んだアサーション（vacuous assertion）を防ぐためです。

```systemverilog
`timescale 1ns/1ps

module tb_apb_sva;
  logic       pclk = 1'b0;
  logic       presetn;
  logic       psel, penable, pwrite;
  logic [7:0] paddr;
  logic [31:0] pwdata, prdata;
  logic       pready, pslverr;

  int bug = 0;      // +BUG=1: ウェイト中に PADDR 変更 / +BUG=2: PSEL と PENABLE を同時に立てる
  bit b2b = 1'b0;   // +B2B  : バックツーバック転送を発生させる
  int errors = 0;

  apb_regs #(.ADDR_W(8), .NREGS(4), .WAIT_CYCLES(2)) dut (.*);

  initial forever #5 pclk = ~pclk;

  // posedge+1ns で呼び出され、posedge+1ns で戻る APB マスタ
  task automatic xfer(input bit wr, input logic [7:0] addr, input logic [31:0] data,
                      output logic [31:0] rdata, output logic err, input bit keep_sel);
    psel = 1'b1; pwrite = wr; paddr = addr; pwdata = data;
    penable = (bug == 2);                       // BUG2: SETUP を飛ばす
    @(posedge pclk); #1;
    penable = 1'b1;                             // ACCESS
    forever begin
      @(posedge pclk);
      if (pready) break;
      #1;
      if (bug == 1) paddr = paddr ^ 8'h04;      // BUG1: ウェイト中にアドレスを変える
    end
    rdata = prdata;                             // 完了エッジ（NBA 前）の値
    err   = pslverr;
    #1;
    penable = 1'b0;
    if (!keep_sel) begin
      psel = 1'b0;
      @(posedge pclk); #1;                      // アイドル 1 サイクル
    end
  endtask

  task automatic expect_rd(input logic [7:0] addr, input logic [31:0] exp, input bit keep_sel);
    logic [31:0] rd; logic err;
    xfer(1'b0, addr, '0, rd, err, keep_sel);
    if (err || rd !== exp) begin
      errors++;
      $display("[FAIL] read 0x%02h: got=0x%08h err=%0b exp=0x%08h", addr, rd, err, exp);
    end
  endtask

  initial begin
    logic [31:0] rd; logic err;
    void'($value$plusargs("BUG=%d", bug));
    b2b = $test$plusargs("B2B");
    if ($test$plusargs("trace")) begin
      $dumpfile("wave_sva.vcd");
      $dumpvars(0, tb_apb_sva);
    end

    psel = 0; penable = 0; pwrite = 0; paddr = '0; pwdata = '0;
    presetn = 1'b0;
    repeat (3) @(posedge pclk);
    #1 presetn = 1'b1;
    @(posedge pclk); #1;

    for (int i = 0; i < 4; i++) xfer(1'b1, 8'(i * 4), 32'h5000_0000 + 32'(i), rd, err, b2b);
    for (int i = 0; i < 4; i++) expect_rd(8'(i * 4), 32'h5000_0000 + 32'(i), b2b);
    xfer(1'b1, 8'h80, 32'hFFFF_FFFF, rd, err, 1'b0);   // PSLVERR 書き込み
    xfer(1'b0, 8'h02, '0, rd, err, 1'b0);              // PSLVERR 読み出し（非アライン）
    psel = 1'b0;
    repeat (2) @(posedge pclk);

    if (errors == 0) $display("[PASS] tb_apb_sva bug=%0d b2b=%0b", bug, b2b);
    else             $fatal(1, "[FAIL] %0d errors", errors);
    $finish;
  end
endmodule
```

### 4. 実機で遭遇する `SYNCASYNCNET` 警告と Makefile

非同期リセットを持つ RTL（`always_ff @(posedge pclk or negedge presetn)`）に、SVA の `disable iff (!presetn)` を持つチェッカを `bind` して `-Wall` でビルドすると、Verilator 5.020 では次の警告でビルドが止まります（実測ログ）。

```text
%Warning-SYNCASYNCNET: tb_apb_sva.sv:5:15: Signal flopped as both synchronous and async: 'tb_apb_sva.presetn'
                       ../ch2/apb_regs.sv:34:10: ... Location of async usage
   34 |     if (!presetn)              wcnt <= '0;
      |          ^~~~~~~
                       apb_protocol_checker.sv:31:69: ... Location of sync usage
   31 |   a_setup_to_access: assert property (@(posedge pclk) disable iff (!presetn)
      |                                                                     ^~~~~~~
%Error: Exiting due to 1 warning(s)
```

これは Verilator 5.020 が SVA の `disable iff (!presetn)` を `@(posedge pclk)` 内の同期条件へ展開するために発生する既知の警告です。DUT 側の Lint（`verilator --lint-only -Wall apb_regs.sv`）は厳格なまま維持しつつ、SVA バインド付きシミュレーションビルドにのみ **`-Wno-SYNCASYNCNET`** を付与して回避します。

以下が `ch6/Makefile` の全体構成です（なお、カバレッジ取得時は第 5 章 5.1 節で解説した通り Verilator 5.020 では `+verilator+coverage+file+` が未実装のため、5.020 実機では次節の `main_cov.cpp` / `main_debug_cov.cpp` を組み合わせて取得します）。

```makefile
VERILATOR ?= verilator
SRCS      := ../ch2/apb_regs.sv apb_protocol_checker.sv apb_bind.sv tb_apb_sva.sv
VFLAGS    := --binary --timing --assert -Wall -Wno-DECLFILENAME -Wno-UNUSEDSIGNAL -Wno-SYNCASYNCNET
COV_FLAGS := --coverage-line --coverage-user

.PHONY: all build pass bug1 bug2 cov clean
all: pass bug1 bug2

build:
	$(VERILATOR) $(VFLAGS) --top-module tb_apb_sva -Mdir obj_dir $(SRCS)

pass: build
	./obj_dir/Vtb_apb_sva

# 意図的なプロトコル違反（失敗することを確認するため終了コードは無視）
bug1: build
	-./obj_dir/Vtb_apb_sva +BUG=1
bug2: build
	-./obj_dir/Vtb_apb_sva +BUG=2

# Verilator 5.020 カバレッジ計測（第 5 章の main_cov.cpp 経由で .dat を出力）
cov:
	$(VERILATOR) --cc --exe --build --timing -j 0 --assert $(COV_FLAGS) \
	  -Wall -Wno-DECLFILENAME -Wno-UNUSEDSIGNAL -Wno-SYNCASYNCNET \
	  -CFLAGS '-DTOP_HEADER=\"Vtb_apb_sva.h\" -DTOP_CLASS=Vtb_apb_sva' \
	  --top-module tb_apb_sva -Mdir obj_cov $(SRCS) main_cov.cpp
	./obj_cov/Vtb_apb_sva +COV_FILE=ch6_base.dat
	./obj_cov/Vtb_apb_sva +B2B +COV_FILE=ch6_b2b.dat
	verilator_coverage --write ch6_merged.dat ch6_base.dat ch6_b2b.dat
	verilator_coverage --annotate ann_ch6_merged --annotate-min 1 ch6_merged.dat

clean:
	rm -rf obj_dir obj_cov *.dat ann_ch6_* wave_sva.vcd
```

---

## 6.3 実機実行ログ：正常 PASS・違反即死・`cover property` カバレッジ閉塞

### 1. 正常系 PASS と 2 種の違反注入（実測ログ）

```text
# 正常実行（プロトコル違反 0 件）
$ ./obj_dir/Vtb_apb_sva
[PASS] tb_apb_sva bug=0 b2b=0
- tb_apb_sva.sv:75: Verilog $finish

# 違反注入 1（+BUG=1: ウェイト中に PADDR をビット反転）
$ ./obj_dir/Vtb_apb_sva +BUG=1
[65000] %Error: apb_protocol_checker.sv:47: Assertion failed in TOP.tb_apb_sva.dut.u_apb_chk.a_hold_paddr: [APB-R4] PADDR changed during wait state
%Error: apb_protocol_checker.sv:47: Verilog $stop
Aborting...

# 違反注入 2（+BUG=2: SETUP を飛ばして PSEL と PENABLE を同時アサート）
$ ./obj_dir/Vtb_apb_sva +BUG=2
[45000] %Error: apb_protocol_checker.sv:43: Assertion failed in TOP.tb_apb_sva.dut.u_apb_chk.a_first_cycle_is_setup: [APB-R3] PSEL rose together with PENABLE
%Error: apb_protocol_checker.sv:43: Verilog $stop
Aborting...
```

インスタンスパスが **`TOP.tb_apb_sva.dut.u_apb_chk.a_hold_paddr`** と出ている点を確認してください。DUT（`apb_regs.sv`）を 1 文字も変更していないにもかかわらず、`bind` されたチェッカが `dut` 階層の下に組み込まれ、違反した正確な時刻（`65000 ps` / `45000 ps`）とルール ID（`[APB-R4]` / `[APB-R3]`）をピンポイントで報告して停止しています。

### 2. `cover property` による機能カバレッジ計測と穴の閉塞（実測ログ）

次に `--coverage-line --coverage-user` でビルドし、通常転送のみ（`ch6_base.dat`）とバックツーバック転送あり（`+B2B` → `ch6_b2b.dat`）をマージした実測結果が以下です。

```text
[PASS] tb_apb_sva bug=0 b2b=0
[PASS] tb_apb_sva bug=0 b2b=1

=== CH6 RANK ===
Tests:
  Covered,     Rank,  RankPts,  Filename
       42,        1,       42,  "ch6_b2b.dat"
       40,        0,        0,  "ch6_base.dat"

# 通常転送のみ（ch6_base.dat）
Total coverage (61/70) 87.00%
See lines with '%00' in ann_ch6_base

# マージ後（ch6_merged.dat = ch6_base.dat + ch6_b2b.dat）
Total coverage (63/70) 90.00%
See lines with '%00' in ann_ch6_merged
```

**`apb_protocol_checker.sv` 末尾の `cover property` アノテーション比較（実測）**:

```text
// --- 通常転送のみ（ann_ch6_base/apb_protocol_checker.sv）---
 000004   c_write_ok:     cover property (@(posedge pclk) disable iff (!presetn) done &&  pwrite && !pslverr);
 000004   c_read_ok:      cover property (@(posedge pclk) disable iff (!presetn) done && !pwrite && !pslverr);
 000001   c_write_err:    cover property (@(posedge pclk) disable iff (!presetn) done &&  pwrite &&  pslverr);
 000001   c_read_err:     cover property (@(posedge pclk) disable iff (!presetn) done && !pwrite &&  pslverr);
 000020   c_wait_state:   cover property (@(posedge pclk) disable iff (!presetn) waiting);
%000000   c_back_to_back: cover property (@(posedge pclk) disable iff (!presetn) $past(done) && setup);

// --- +B2B をマージ後（ann_ch6_merged/apb_protocol_checker.sv）---
 000008   c_write_ok:     cover property (@(posedge pclk) disable iff (!presetn) done &&  pwrite && !pslverr);
 000008   c_read_ok:      cover property (@(posedge pclk) disable iff (!presetn) done && !pwrite && !pslverr);
 000002   c_write_err:    cover property (@(posedge pclk) disable iff (!presetn) done &&  pwrite &&  pslverr);
 000002   c_read_err:     cover property (@(posedge pclk) disable iff (!presetn) done && !pwrite &&  pslverr);
 000040   c_wait_state:   cover property (@(posedge pclk) disable iff (!presetn) waiting);
 000008   c_back_to_back: cover property (@(posedge pclk) disable iff (!presetn) $past(done) && setup);
```

通常転送だけでは **`c_back_to_back` が `%000000`（未テストのコーナーケース）**として即座に炙り出され、`+B2B` シナリオを追加マージすることで **`000008`** へ閉塞しました。このように、Verilator 5.020 でも `cover property`（ブール式＋`$past`）を使えば、商用ツールと変わらないカバレッジ駆動検証（CDV）サイクルをゼロライセンスで回せます。

---

## 6.4 チーム導入・商用シミュレータ併用（シフトレフト運用）チェックリスト

最後に、本書第 1 章〜第 6 章の全知見を、半導体・FPGA 開発チームへ Verilator 5 を実戦導入する際の**確認チェックリスト**として凝縮します。新規プロジェクト立ち上げ時や、既存フローへの段階導入時にそのままレビュー項目として活用してください。

### Phase 1：環境・ツールチェーン標準化
- [ ] Verilator・g++・Python・cocotb・pytest のバージョンをコンテナまたは `requirements.txt` で厳密に固定した（例：Verilator 5.020 / cocotb 1.9.2 / pytest 9.2.0）
- [ ] 環境チェックコマンド（第 1 章 `check_env.sh`）を README と CI の先頭ステップへ組み込んだ
- [ ] `ccache`（`OBJCACHE=ccache`）と `-j 0` を標準 `Makefile` へ設定した
- [ ] RTL 単体の `verilator --lint-only -Wall` を **全 PR 必須ゲート** に設定し、`-Wno-UNOPTFLAT` などの安易な無効化を禁止した

### Phase 2：2-state 防衛とテストベンチ実装規約
- [ ] 全シミュレーションビルドに `--x-initial unique --x-assign unique --assert` を標準付与した
- [ ] リセット漏れバグ検出のため、CI で同一バイナリに対し `+verilator+rand+reset+0` / `+1` / `+2` の 3 モードを実行している
- [ ] テストベンチのクロック生成は `always #5` ではなく `initial forever #5` で統一し、`-Wall` の `BLKSEQ` を踏まないようにした
- [ ] Verilator 5.020 固有地雷をチーム規約で禁止した：
  - `semaphore::get()`（代わりに `while (!try_get(1)) @(posedge clk);`）
  - `constraint` ブロック依存（代わりに Python 側生成または `post_randomize()`）
  - `virtual interface` 経由の `clocking block` 参照（代わりに `interface` 内 BFM タスク）
  - ネスト含意 `a |=> b |=> c`（内部エラー回避のため `($past(a) && b) |=> c`）
  - コメント先頭の `// Verilator ...`（メタコメント誤認防止）
- [ ] cocotb 採用時は「`FallingEdge` 駆動 → `ReadOnly()` サンプル → `RisingEdge` ラッチ」を守り、`WAIT_CYCLES=0, 1, 2` 等のパラメータ掃引でオフバイワンバグを封じた

### Phase 3：カバレッジ・SVA・並列リグレッション運用
- [ ] Verilator 5.020 向けに `main_debug_cov.cpp`（`+COV_FILE=` / `+TRACE_FST=` 対応）を共通ハーネス化し、通常ランでは波形オフ・失敗時のみ FST 回収する仕組みを整えた
- [ ] `.vlt` 制御ファイルと lcov `.info` の RTL ファイル単位フィルタで、`verilated_std.sv` や TB コードを除外した純粋な RTL カバレッジを計測している
- [ ] カバレッジサインオフ用の `.dat` マージは `+verilator+rand+reset+0` のランのみで行い、`rand+reset+1/2` による時刻 0 のトグル偽装を防いでいる
- [ ] プロトコルチェッカは RTL と分離し `bind` で非侵襲挿入した上で、意図的違反注入テスト（`+BUG=1/2` 相当）で全アサーションが発火することを確認した
- [ ] 並列リグレッション（`xargs -P` / `pytest` / GitHub Actions マトリクス）のログに「git rev・テスト名・シード・リセットモード」を必ず記録し、失敗シードを 1 コマンドで FST 再現できる

### Phase 4：商用シミュレータ・フォーマル検証とのハイブリッド分担（シフトレフト）
- [ ] 日常検証の 90%（Lint・単体/ブロック機能検証・多シードランダム・PR CI・プロトコル SVA）を Verilator 5 へシフトレフトし、ライセンス待ちゼロを実現した
- [ ] 以下のサインオフ必須領域は商用ツール／専門ツールへ明確に切り分けた：
  - 4-state X 伝播・トライステート（`inout` / `1'bz`）・ゲートレベル SDF タイミング検証 → 商用 4-state シミュレータ（VCS / Xcelium / Questa）
  - 複雑な時相プロパティ（`##[m:n]` / `s_eventually` / `until`）・網羅的安全性証明 → 商用フォーマルツールまたは SymbiYosys（本書第 6 章の SVA サブセットはそのまま流用可能）
  - クロックドメイン乗換（CDC）の準安定性・リセットシーケンス検証 → 専用 CDC 静的解析ツール

---

## 6.5 本書のまとめと次のアクション

本書では、**APB3 スレーブレジスタファイル（`apb_regs.sv`）**という共通 RTL を軸に、Verilator 5（5.020 実機検証済み）を用いた実務検証基盤をゼロから実戦レベルまで積み上げてきました。

- **第 1 章**：商用ツールとの現実的な棲み分け、2-state 境界と `+verilator+rand+reset+<0|1|2>` 防衛策、環境構築と `-Wall` の基礎
- **第 2 章**：`--timing` 並行制御と `semaphore::get()` 実機バグ回避、DPI-C による C++ Golden Model（5,000 転送）、VCD vs FST 14.4 倍圧縮とビルド高速化・`UNOPTFLAT` 対処
- **第 3 章**：cocotb + pytest による Python 駆動検証、`RisingEdge` + `ReadOnly()` の post-NBA バグ解析、`cocotb.runner` キャッシュ（1.02 秒）と GitHub Actions CI テンプレート
- **第 4 章**：`uvm_pkg` 非依存の軽量 UVM クラス階層（Interface-Encapsulated BFM・`post_randomize()` 合法化・コンストラクタ DI・軽量ファクトリ拡張）
- **第 5 章**：Verilator 5.020 カバレッジ出力の罠を解消する汎用ハーネス `main_debug_cov.cpp`、`verilator_coverage` によるランキング・ホール検出（`--annotate-points`）・39 ケース並列リグレッション（0.26 秒）と FST 波形再現
- **第 6 章**：全 29 構文実測に基づく Verilator 5.020 SVA 境界表、`bind` による非侵襲 APB3 プロトコルチェッカ、機能カバレッジ閉塞とシフトレフト運用チェックリスト

まずは今手元にある自分の RTL モジュール 1 つを選び、**「1. `verilator --lint-only -Wall` を通す → 2. `--x-initial unique` 付きで最小スモークテストを回す → 3. PR CI に組み込む」**の 3 ステップから始めてみてください。ライセンス待ちのない数秒サイクルの検証ループを一度体感すると、RTL 設計とデバッグの生産性が根本から変わります。

### 実務導入をさらに短縮するリソース

本書の設計思想とディレクトリ構成・Makefile・SV/cocotb/CI テンプレートを、新規 RTL プロジェクトへそのままコピーして立ち上げられるスターターキットと補助ツールを公開しています。チーム導入のベースラインとしてご活用ください。

- **Verilator 5 + cocotb 実務スターターキット（BOOTH）**:
  - https://pepesoft.booth.pm/items/9356855
- **無料 Web ツール（Verilator 5 テストベンチ雛形ジェネレータ）**:
  - https://dev-automation-portfolio.pages.dev/verilator_tb_generator.html

本書が、日々の RTL 検証のボトルネックを解き放ち、より高速で確かなハードウェア開発を実現する一助となれば幸いです。


:::message
**法人・開発チーム向けオフライン検証スイート（買い切り・アフィリエイトなし）**
個人向けの本書に加え、5万円未満の部門決裁に収まる即納パッケージと1枚稟議キットを用意しています。
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=book1&utm_campaign=booth_9579943)
- [Pro#2 / Pro#3 法人ライセンス（BOOTH 9579922・¥37,800）](https://pepesoft.booth.pm/items/9579922?utm_source=zenn&utm_medium=book1&utm_campaign=booth_9579922)
- [法人導入枠（BOOTH 9579895・¥14,800〜）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=book1&utm_campaign=booth_9579895)
- [1枚稟議・導入効果説明キット（無料）](https://dev-automation-portfolio.pages.dev/corporate_justification_ja?utm_source=zenn&utm_medium=book1&utm_campaign=corp_sheet)
:::
