---
free: true
title: "第2章 Verilator 5 の --timing・DPI-C・波形とビルド高速化の実務設計"
---

# 第2章 Verilator 5 の --timing・DPI-C・波形とビルド高速化の実務設計

第 1 章では Verilator 5 の全体像と 2-state シミュレーション境界を押さえました。本章では、実用的な **APB3 スレーブレジスタファイル（`apb_regs.sv`）** を共通題材として、以下の実務設計をすべて Verilator 5.020 の実測コード・実測ログ付きで解説します。

1. セルフチェック SystemVerilog テストベンチと **クロックエッジ競合（タイミング順序）の回避設計**
2. `--timing` の並行制御（`mailbox` / `semaphore` / `fork...join_any` / `wait`）と **Verilator 5.020 特有の既知バグ・回避策**
3. `--binary`・自前 C++ `main()`・従来型 C++ 駆動ハーネスの 3 方式比較
4. クラス・ランダム化（`constraint`）の制限境界（`CONSTRAINTIGN`）
5. **DPI-C 連携による C++ Golden Reference Model**（5,000 ランダム転送スコアボード）
6. **波形最適化（VCD vs FST 14.4 倍圧縮）・ビルド並列化（`-j 0` / `ccache`）・`--threads` の罠・`UNOPTFLAT` 対処**

---

## 2.1 題材 RTL（APB3 スレーブ）とセルフチェック TB の実務構成

本書全体を通して検証対象とする RTL `apb_regs.sv` は、32 bit レジスタを `NREGS` 本持ち、パラメータ `WAIT_CYCLES` で ACCESS フェーズのウェイト数を可変にでき、範囲外アドレスおよび非 4 バイトアラインアクセスで `pslverr` を返す APB3 スレーブです。

### DUT：`ch2/apb_regs.sv`

```systemverilog
`timescale 1ns/1ps

// APB3 スレーブ: 32bit レジスタファイル（NREGS 本、WAIT_CYCLES ウェイト挿入可）
module apb_regs #(
  parameter int ADDR_W      = 8,
  parameter int NREGS       = 4,
  parameter int WAIT_CYCLES = 0
) (
  input  logic              pclk,
  input  logic              presetn,
  input  logic              psel,
  input  logic              penable,
  input  logic              pwrite,
  input  logic [ADDR_W-1:0] paddr,
  input  logic [31:0]       pwdata,
  output logic [31:0]       prdata,
  output logic              pready,
  output logic              pslverr
);
  localparam int IDX_W = $clog2(NREGS);

  logic [31:0]      regs [NREGS];
  logic [IDX_W-1:0] idx;
  logic             addr_ok;
  logic             access;
  logic [3:0]       wcnt;

  assign idx     = paddr[IDX_W+1:2];
  assign addr_ok = (paddr[1:0] == 2'b00) && (paddr[ADDR_W-1:2] < (ADDR_W-2)'(NREGS));
  assign access  = psel && penable;

  // ウェイト制御: ACCESS フェーズで WAIT_CYCLES サイクル待ってから PREADY
  always_ff @(posedge pclk or negedge presetn) begin
    if (!presetn)               wcnt <= '0;
    else if (access && !pready) wcnt <= wcnt + 4'd1;
    else                        wcnt <= '0;
  end
  assign pready  = (wcnt == 4'(WAIT_CYCLES));
  assign pslverr = access && pready && !addr_ok;

  always_ff @(posedge pclk or negedge presetn) begin
    if (!presetn) begin
      for (int i = 0; i < NREGS; i++) regs[i] <= '0;
    end else if (access && pready && pwrite && addr_ok) begin
      regs[idx] <= pwdata;
    end
  end

  always_comb begin
    prdata = '0;
    if (access && pready && !pwrite && addr_ok) prdata = regs[idx];
  end
endmodule
```

### タイミング順序（Active / NBA 競合）を避けるテストベンチ設計：`ch2/tb_apb_regs.sv`

`--timing` テストベンチで最も頻発するバグは、**DUT の `always_ff @(posedge pclk)` と同じ `posedge pclk` でテストベンチ側も信号をブロッキング代入（`=`）してしまい、Active 領域の実行順序依存（レース条件）を起こすこと**です。

これを根本解決する標準パターンが「**駆動は `negedge pclk`、サンプリングは `posedge pclk`（NBA 更新前）**」の分離です。`apb_write` / `apb_read` の実装を確認してください。

```systemverilog
`timescale 1ns/1ps

module tb_apb_regs;
  localparam int ADDR_W = 8;
  localparam int NREGS  = 4;
`ifdef WAIT
  localparam int WAIT_CYCLES = `WAIT;
`else
  localparam int WAIT_CYCLES = 0;
`endif

  logic              pclk = 1'b0;
  logic              presetn;
  logic              psel, penable, pwrite;
  logic [ADDR_W-1:0] paddr;
  logic [31:0]       pwdata, prdata;
  logic              pready, pslverr;

  int errors = 0;
  int checks = 0;

  apb_regs #(.ADDR_W(ADDR_W), .NREGS(NREGS), .WAIT_CYCLES(WAIT_CYCLES)) dut (.*);

  initial forever #5 pclk = ~pclk;

  // ---- APB3 マスタ BFM ----
  // 駆動は立ち下がりエッジで行い、DUT の posedge と競合させない
  task automatic apb_write(input logic [ADDR_W-1:0] addr, input logic [31:0] data,
                           output logic err);
    @(negedge pclk);                       // SETUP フェーズ
    psel = 1'b1; penable = 1'b0; pwrite = 1'b1; paddr = addr; pwdata = data;
    @(negedge pclk);                       // ACCESS フェーズ
    penable = 1'b1;
    @(posedge pclk);                       // posedge では NBA 更新前の値が見える
    while (!pready) @(posedge pclk);       // ウェイト中は信号を保持
    err = pslverr;                         // この posedge で転送完了
    @(negedge pclk);
    psel = 1'b0; penable = 1'b0;
  endtask

  task automatic apb_read(input logic [ADDR_W-1:0] addr, output logic [31:0] data,
                          output logic err);
    @(negedge pclk);
    psel = 1'b1; penable = 1'b0; pwrite = 1'b0; paddr = addr;
    @(negedge pclk);
    penable = 1'b1;
    @(posedge pclk);
    while (!pready) @(posedge pclk);
    data = prdata;
    err  = pslverr;
    @(negedge pclk);
    psel = 1'b0; penable = 1'b0;
  endtask

  task automatic check(input string what, input logic [31:0] got, input logic [31:0] exp);
    checks++;
    if (got !== exp) begin
      errors++;
      $display("[FAIL] %s: got=0x%08h exp=0x%08h", what, got, exp);
    end
  endtask

  // ---- ウォッチドッグ（デッドロック時のハング防止） ----
  initial begin
    #100us;
    $fatal(1, "[TIMEOUT] simulation did not finish");
  end

  // ---- テストシーケンス ----
  initial begin
    logic [31:0] rd;
    logic        err;

    if ($test$plusargs("trace")) begin
      $dumpfile("wave.vcd");
      $dumpvars(0, tb_apb_regs);
    end

    psel = 0; penable = 0; pwrite = 0; paddr = '0; pwdata = '0;
    presetn = 1'b0;
    repeat (3) @(posedge pclk);
    @(negedge pclk);
    presetn = 1'b1;

    // 1) リセット値
    for (int i = 0; i < NREGS; i++) begin
      apb_read(ADDR_W'(i * 4), rd, err);
      check($sformatf("reset value reg%0d", i), rd, 32'h0);
    end

    // 2) 書き込み → 読み戻し
    for (int i = 0; i < NREGS; i++) begin
      apb_write(ADDR_W'(i * 4), 32'hA5A5_0000 | 32'(i), err);
      check($sformatf("write err reg%0d", i), 32'(err), 32'h0);
    end
    for (int i = 0; i < NREGS; i++) begin
      apb_read(ADDR_W'(i * 4), rd, err);
      check($sformatf("readback reg%0d", i), rd, 32'hA5A5_0000 | 32'(i));
    end

    // 3) 範囲外アドレス / 非アラインアドレスは PSLVERR
    apb_write(8'h40, 32'hDEAD_BEEF, err);
    check("out-of-range write -> PSLVERR", 32'(err), 32'h1);
    apb_read(8'h05, rd, err);
    check("unaligned read -> PSLVERR", 32'(err), 32'h1);

    // 4) エラー書き込みでレジスタが壊れていないこと
    apb_read(8'h00, rd, err);
    check("reg0 unchanged", rd, 32'hA5A5_0000);

    if (errors == 0) $display("[PASS] %0d checks passed (WAIT_CYCLES=%0d)", checks, WAIT_CYCLES);
    else             $fatal(1, "[FAIL] %0d / %0d checks failed", errors, checks);
    $finish;
  end
endmodule
```

### Makefile（`ch2/Makefile`）と実測ログ

```makefile
VERILATOR ?= verilator
WAIT      ?= 0
OBJ_DIR   := obj_dir_w$(WAIT)
RTL       := apb_regs.sv
TB        := tb_apb_regs.sv
VFLAGS    := -Wall -Wno-DECLFILENAME --assert --x-initial unique --x-assign unique --trace

.PHONY: all lint sim wave clean
all: lint sim

lint:
	$(VERILATOR) --lint-only -Wall --top-module apb_regs $(RTL)

sim:
	$(VERILATOR) --binary --timing $(VFLAGS) +define+WAIT=$(WAIT) \
	  --top-module tb_apb_regs -Mdir $(OBJ_DIR) $(RTL) $(TB)
	./$(OBJ_DIR)/Vtb_apb_regs

wave: sim
	./$(OBJ_DIR)/Vtb_apb_regs +trace

clean:
	rm -rf obj_dir_w* wave.vcd
```

**実測結果（Verilator 5.020 / `make lint`, `make sim WAIT=0`, `make sim WAIT=2`, `make wave WAIT=0`）**:

```text
$ make lint
verilator --lint-only -Wall --top-module apb_regs apb_regs.sv
real=0.04s user=0.03s sys=0.00s

$ make sim WAIT=0
./obj_dir_w0/Vtb_apb_regs
[PASS] 15 checks passed (WAIT_CYCLES=0)
- tb_apb_regs.sv:113: Verilog $finish
real=5.46s user=5.12s sys=0.33s

$ make sim WAIT=2
./obj_dir_w2/Vtb_apb_regs
[PASS] 15 checks passed (WAIT_CYCLES=2)
- tb_apb_regs.sv:113: Verilog $finish
real=5.42s user=5.10s sys=0.32s

$ make wave WAIT=0 && ls -lh wave.vcd
./obj_dir_w0/Vtb_apb_regs +trace
[PASS] 15 checks passed (WAIT_CYCLES=0)
-rw-rw-r-- 1 hiro hiro 6.0K wave.vcd
```

ここで注目すべき設計上の工夫が 2 つあります。

1. **`-Mdir obj_dir_w$(WAIT)`**: パラメータ（`WAIT`）ごとにビルドディレクトリを分離しているため、`WAIT=0` と `WAIT=2` を交互に回しても再コンパイルが発生しません。
2. **`$test$plusargs("trace")`**: `--trace` 有効バイナリでも通常実行時は波形ダンプせず、デバッグ時だけ `+trace` を渡して `wave.vcd` を吐きます。

---

## 2.2 `--timing` の並行制御と Verilator 5.020 の実機ハマりどころ

実用的な検証環境（複数マスタの同時アクセス、タイムアウト監視、プロデューサ／コンシューマ分離）では、`fork...join` / `join_none` / `join_any`、`disable fork`、`mailbox`、`semaphore`、`wait()` を使います。

ところが、**Verilator 5.020 には実務で即踏む固有の癖とバグが存在します**。以下は実際に Verilator 5.020 上で動作確認・回避検証した `ch3/timing_features.sv` です。

```systemverilog
`timescale 1ns/1ps

// --timing で使える並行制御構文の動作確認（Verilator 5 系）
// ※ コメントを「// Verilator ...」で始めるとメタコメント扱いになりエラーになる
module timing_features;
  logic clk = 1'b0;
  initial forever #5 clk = ~clk;

  event              data_ready;
  mailbox #(int)     mbx = new(4);   // 容量4の有界メールボックス
  semaphore          bus_lock = new(1);
  int                shared_counter = 0;
  int                received[$];

  // ---- 1) mailbox: プロデューサ / コンシューマ ----
  task automatic producer(int n);
    for (int i = 0; i < n; i++) begin
      @(posedge clk);
      mbx.put(i * 10);               // 満杯なら自動でブロック
    end
    -> data_ready;
  endtask

  task automatic consumer(int n);
    int v;
    for (int i = 0; i < n; i++) begin
      mbx.get(v);
      received.push_back(v);
    end
  endtask

  // ---- 2) semaphore: 共有資源の排他 ----
  int owners = 0;       // 同時にバスを握っているプロセス数
  int max_owners = 0;   // その最大値（排他できていれば 1）

  task automatic bus_user(int id, int hold_cycles, bit use_poll);
    if (use_poll) begin
      // 回避策: try_get() をクロック単位でポーリング
      while (bus_lock.try_get(1) == 0) @(posedge clk);
    end else begin
      bus_lock.get(1);
    end
    owners++;
    if (owners > max_owners) max_owners = owners;
    $display("[%0t] user%0d acquired bus (owners=%0d)", $time, id, owners);
    repeat (hold_cycles) @(posedge clk);
    shared_counter++;
    owners--;
    bus_lock.put(1);
  endtask

  task automatic wait_cycles(int n);
    repeat (n) @(posedge clk);
  endtask

  initial begin
    bit timed_out;

    // fork...join: すべての子プロセス完了を待つ
    fork
      producer(8);
      consumer(8);
    join
    $display("[%0t] mailbox received %0d items, last=%0d", $time, received.size(), received[$]);

    // fork...join_none + wait fork: 排他制御の挙動比較
    for (int mode = 0; mode < 2; mode++) begin
      max_owners = 0;
      for (int i = 0; i < 3; i++) begin
        automatic int id = i;
        automatic bit poll = (mode == 1);
        fork
          bus_user(id, 2, poll);
        join_none
      end
      wait fork;
      $display("[%0t] semaphore(%0s): max_owners=%0d", $time,
               (mode == 1) ? "try_get poll" : "get()", max_owners);
      if (mode == 1 && max_owners != 1) $fatal(1, "[FAIL] mutual exclusion broken");
    end
    shared_counter = 0;

    // fork...join_any + disable fork: タイムアウト付き待ち合わせ
    timed_out = 1'b0;
    fork
      begin
        @(data_ready);               // 二度と来ないイベントを待つ
      end
      begin
        wait_cycles(20);             // fork 内で直接 repeat を書くと 5.020 では LIFETIME エラー
        timed_out = 1'b1;
      end
    join_any
    disable fork;
    $display("[%0t] join_any timeout path taken=%0b", $time, timed_out);

    // wait(): レベル条件での待機
    fork
      begin
        wait (shared_counter == 4);
        $display("[%0t] wait() released at shared_counter=%0d", $time, shared_counter);
      end
      begin
        #33 shared_counter = 4;
      end
    join

    if (received.size() == 8 && received[7] == 70 && shared_counter == 4 && timed_out)
      $display("[PASS] timing features OK");
    else
      $fatal(1, "[FAIL] unexpected result");
    $finish;
  end
endmodule
```

### 実測ログ（`verilator --binary --timing -Wall -Mdir obj_bin timing_features.sv`）

```text
[75000] mailbox received 8 items, last=70
[75000] user0 acquired bus (owners=1)
[95000] user1 acquired bus (owners=1)
[95000] user2 acquired bus (owners=2)
[115000] semaphore(get()): max_owners=2
[115000] user0 acquired bus (owners=1)
[135000] user1 acquired bus (owners=1)
[155000] user2 acquired bus (owners=1)
[175000] semaphore(try_get poll): max_owners=1
[375000] join_any timeout path taken=1
[408000] wait() released at shared_counter=4
[PASS] timing features OK
- timing_features.sv:112: Verilog $finish
real=4.42s user=4.14s sys=0.27s
```

この実測ログに、**知っているだけで数日のデバッグを救う Verilator 5.020 の 3 大ハマりどころ**が凝縮されています。

1. **`semaphore::get(1)` の多重起床バグ（超重要）**:
   ログの時刻 `[95000]` を見てください。`user0` が `put(1)` した瞬間、待機中だった **`user1` と `user2` の両方が同時に起床し、`owners=2`（排他崩壊！）** になっています。Verilator 5.020 で共有バスの排他制御を行う場合は、必ず `while (bus_lock.try_get(1) == 0) @(posedge clk);` のポーリング回避策を使ってください（ログでは `max_owners=1` が厳密に維持されています）。
2. **`fork` 内の直接 `repeat (N)` で `LIFETIME` エラー**:
   5.020 では `fork` ブロック直下にループカウンタを伴う `repeat (20)` を書くと `LIFETIME` エラーで落ちるため、上記コードの `wait_cycles(20)` のように `task automatic` へ切り出します。
3. **`// Verilator ...` コメント地雷**:
   Verilator は先頭が `// verilator`（大文字小文字無視）のコメントをプラグマ（メタコメント）として解釈します。日本語コメントでも先頭に `// Verilator 5 では...` と書くと構文エラーになるため、必ず `// --timing ... (Verilator 5)` のように先頭語をずらしてください。

### 3 つの駆動方式の使い分け（`--binary` vs 自前 `main()` vs C++ ハーネス）

`--binary` が自動生成する `main()` と同等のイベントループを自前で書くと、次の `ch3/main_timing.cpp`（23 行）になります。終了時にカスタム統計を出力したり、外部プロセスとソケット通信したりする場合に使います。

```cpp
// ch3/main_timing.cpp: --timing 付きモデルを自前 C++ main から駆動
#include <memory>
#include "Vtiming_features.h"
#include "verilated.h"

int main(int argc, char** argv) {
    const auto contextp = std::make_unique<VerilatedContext>();
    contextp->commandArgs(argc, argv);
    const auto topp = std::make_unique<Vtiming_features>(contextp.get());

    while (!contextp->gotFinish()) {
        topp->eval();                          // 現在時刻のイベントをすべて評価
        if (!topp->eventsPending()) break;     // 待ちイベントが無ければ終了
        contextp->time(topp->nextTimeSlot());  // 次のイベント時刻へジャンプ
    }
    if (!contextp->gotFinish()) {
        VL_PRINTF("%%Warning: simulation ended without $finish\n");
    }
    topp->final();
    VL_PRINTF("sim end time = %lu\n", static_cast<unsigned long>(contextp->time()));
    return 0;
}
```

| 駆動方式 | コマンド例（`ch3/Makefile`） | 実測ビルド+実行時間 | 出力例 | 推奨ユースケース |
| :--- | :--- | :--- | :--- | :--- |
| (A) `--binary --timing` | `verilator --binary --timing -Wall timing_features.sv` | `real=4.42s` | `[PASS] timing features OK` | 通常の SV テストベンチ・最短構築 |
| (B) 自前 `main()` + `--timing` | `verilator --cc --exe --build --timing timing_features.sv main_timing.cpp` | `real=4.94s` | `sim end time = 410000` | SV TB を活かしつつ C++ 側で初期化・終了処理を追加 |
| (C) C++ ハーネス（`--timing` なし） | `verilator --cc --exe --build --trace ../ch2/apb_regs.sv tb_apb_cpp.cpp` | `real=5.04s` | `[PASS] C++ harness: all checks passed` (`wave_cpp.vcd` 3.0K) | コルーチン負荷を排除した超高速サイクル実行・ファームウェア協調 |

---

## 2.3 クラスとランダム化（`constraint`）の制限境界

SystemVerilog クラス（`class` / 継承 / ポリモーフィズム）自体は Verilator 5.020 でも実用に足るレベルで動作します（第 4 章で軽量 UVM 環境を構築します）。**しかし、制約ソルバ（`constraint` ブロック）は 5.020 では未サポートです。**

実際に `constraint` を含む `probe_rand.sv` を Verilator 5.020 へ通した実測結果が以下です。

```systemverilog
class item;
  rand bit [7:0]  addr;
  rand bit [31:0] data;
  rand bit        write;
  constraint c_addr { addr inside {[0:15]}; addr[1:0] == 2'b00; }
  constraint c_dist { write dist {1 := 7, 0 := 3}; }
endclass
```

```text
%Warning-CONSTRAINTIGN: probe_rand.sv:7:16: Constraint ignored (unsupported)
    7 |     constraint c_addr { addr inside {[0:15]}; addr[1:0] == 2'b00; }
      |                ^~~~~~
%Warning-CONSTRAINTIGN: probe_rand.sv:8:16: Constraint ignored (unsupported)
    8 |     constraint c_dist { write dist {1 := 7, 0 := 3}; }
      |                ^~~~~~
%Error: Exiting due to 2 warning(s)
```

`-Wno-CONSTRAINTIGN` で警告を消しても、**制約そのものが無視されて生のランダム値が返る**ため、意図しない範囲外刺激が大量に飛んでテストが破綻します。

実務上の回避ルートは明確に 2 択です。

1. **SystemVerilog 完結派（第 4 章）**: `rand` 変数を生成した後、`post_randomize()` メソッド内でビットマスク・範囲丸め・重み付け分岐を明示的に書いて合法化する。
2. **Python / C++ 外部生成派（第 3 章・次節 DPI-C）**: 複雑な制約（パケット長とペイロード整合、レジスタ依存関係など）は Python の `random.Random` や C++ で生成し、cocotb または DPI-C 経由で DUT へ流し込む。

---

## 2.4 DPI-C 連携による C++ Golden Reference Model 構築

暗号演算・画像処理・DSP・複雑なレジスタ仕様など、期待値モデル（Golden Reference Model）がすでに C/C++ で存在する現場では、**DPI-C（Direct Programming Interface）** が最も高速かつ確実なスコアボード実装手段になります。

Verilator は DPI-C をネイティブ C++ 関数呼び出しへ直接展開するため、VPI のような実行時オーバーヘッドがほぼゼロです。`--binary` に `.cpp` ファイルをそのまま並べて渡すだけでリンクまで自動完了します。

### C++ 側 Golden Reference Model（`apb_ref_dpi.cpp`）

```cpp
#include <cstdint>
#include <array>
#include "svdpi.h"

namespace {
constexpr uint32_t kNRegs = 4;
std::array<uint32_t, kNRegs> g_regs{};
}

extern "C" {

void dpi_ref_reset() {
    g_regs.fill(0u);
}

// 戻り値: 1 = PSLVERR 期待, 0 = OK
int dpi_ref_step(int pwrite, int paddr, int pwdata, int* exp_prdata) {
    const uint32_t addr = static_cast<uint32_t>(paddr) & 0xFFu;
    const bool aligned  = (addr & 0x3u) == 0u;
    const uint32_t idx  = addr >> 2;
    const bool addr_ok  = aligned && (idx < kNRegs);

    if (!addr_ok) {
        *exp_prdata = 0;
        return 1; // PSLVERR
    }
    if (pwrite) {
        g_regs[idx] = static_cast<uint32_t>(pwdata);
        *exp_prdata = 0;
    } else {
        *exp_prdata = static_cast<int>(g_regs[idx]);
    }
    return 0;
}

} // extern "C"
```

### SystemVerilog 側 5,000 ランダム転送スコアボード（`tb_apb_dpi.sv`）

```systemverilog
`timescale 1ns/1ps
module tb_apb_dpi;
  import "DPI-C" function void dpi_ref_reset();
  import "DPI-C" function int  dpi_ref_step(
    input  int pwrite,
    input  int paddr,
    input  int pwdata,
    output int exp_prdata
  );

  localparam int ADDR_W = 8;
  localparam int NREGS  = 4;
  localparam int NTXNS  = 5000;

  logic              pclk = 1'b0;
  logic              presetn;
  logic              psel, penable, pwrite;
  logic [ADDR_W-1:0] paddr;
  logic [31:0]       pwdata, prdata;
  logic              pready, pslverr;

  apb_regs #(.ADDR_W(ADDR_W), .NREGS(NREGS), .WAIT_CYCLES(1)) dut (.*);

  initial forever #5 pclk = ~pclk;

  task automatic apb_xfer(input bit wr, input logic [7:0] addr, input logic [31:0] wdata,
                          output logic [31:0] rdata, output logic err);
    @(negedge pclk);
    psel = 1'b1; penable = 1'b0; pwrite = wr; paddr = addr; pwdata = wdata;
    @(negedge pclk);
    penable = 1'b1;
    @(posedge pclk);
    while (!pready) @(posedge pclk);
    rdata = prdata;
    err   = pslverr;
    @(negedge pclk);
    psel = 1'b0; penable = 1'b0;
  endtask

  initial begin
    int errors = 0;
    int exp_rdata, exp_err;
    logic [31:0] got_rdata;
    logic        got_err;
    bit          wr;
    logic [7:0]  addr;
    logic [31:0] wdata;

    if ($test$plusargs("trace_vcd")) begin
      $dumpfile("bench.vcd");
      $dumpvars(0, tb_apb_dpi);
    end else if ($test$plusargs("trace_fst")) begin
      $dumpfile("bench.fst");
      $dumpvars(0, tb_apb_dpi);
    end

    psel = 0; penable = 0; pwrite = 0; paddr = '0; pwdata = '0;
    presetn = 1'b0;
    dpi_ref_reset();
    repeat (3) @(posedge pclk);
    @(negedge pclk);
    presetn = 1'b1;

    for (int i = 0; i < NTXNS; i++) begin
      wr = 1'($urandom());
      if (($urandom() & 7) == 0) addr = 8'($urandom());
      else                       addr = {4'h0, 2'($urandom()), 2'b00};
      wdata = $urandom();

      apb_xfer(wr, addr, wdata, got_rdata, got_err);
      exp_err = dpi_ref_step(int'(wr), int'(addr), int'(wdata), exp_rdata);

      // 注意: 32bit int に対して !exp_err と書くと -Wall で WIDTHTRUNC 警告になる
      if (int'(got_err) !== exp_err || (!wr && (exp_err == 0) && got_rdata !== 32'(exp_rdata))) begin
        errors++;
        $display("[FAIL] txn=%0d wr=%0b addr=0x%02h got_err=%0b(exp=%0d) got_rd=0x%08h(exp=0x%08h)",
                 i, wr, addr, got_err, exp_err, got_rdata, 32'(exp_rdata));
      end
    end

    if (errors == 0) $display("[PASS] DPI-C scoreboard: %0d random APB txns matched", NTXNS);
    else             $fatal(1, "[FAIL] DPI-C scoreboard: %0d mismatches", errors);
    $finish;
  end
endmodule
```

> **実機で遭遇した `-Wall` 警告（`WIDTHTRUNC`）**:
> C 言語感覚で `!exp_err`（`exp_err` は 32 bit `int`）と書くと、Verilator 5.020 `-Wall` では `%Warning-WIDTHTRUNC: Logical operator LOGNOT expects 1 bit on the LHS, but LHS's VARREF 'exp_err' generates 32 bits.` でビルドが止まります。DPI 戻り値の `int` は常に `(exp_err == 0)` のように明示比較してください。

---

## 2.5 波形（VCD vs FST）・ビルド高速化・`--threads`・`UNOPTFLAT` 対処

DPI-C 5,000 ランダム APB 転送（`WAIT_CYCLES=1`）を使い、16 コア Linux 環境（Verilator 5.020 / g++ 13.3.0）でビルド時間・実行時間・波形サイズを実測比較した結果が以下です。

| 構成 | Verilator フラグ | 実測ビルド時間（real） | 実測実行時間（real） | 波形ファイルサイズ | 備考 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| 単一コアビルド・波形なし | `--binary --timing -j 1` | **5.63 s** | `0.00 s` | — | デフォルト相当の直列コンパイル |
| 全コア並列ビルド・波形なし | `--binary --timing -j 0` | **2.27 s** | `0.00 s` | — | **`-j 1` 比 2.48 倍高速**（`nproc=16` 自動活用） |
| VCD 波形有効 | `--binary --timing -j 0 --trace` | `2.47 s` | `0.01 s` | **1,928,831 B（1.9 MB）** | テキスト形式で肥大化しやすい |
| FST 波形有効 | `--binary --timing -j 0 --trace-fst` | `2.52 s` | `0.01 s` | **133,687 B（131 KB）** | **VCD 比 14.4 倍圧縮（93.1% 削減）**・GTKWave 対応 |
| マルチスレッド実行（2 スレッド） | `--binary --timing -j 0 --threads 2` | `2.59 s` | `0.02 s`（user `0.05 s`） | — | 小規模 DUT では同期オーバーヘッドで逆に低速化 |

この実測データから、現場でそのまま使える 4 つの最適化ルールが導けます。

### ルール 1：波形は迷わず `--trace-fst` を標準にする

わずか 5,000 トランザクションでも VCD は 1.9 MB まで膨らみますが、FST（Fast Signal Trace）は同じ信号・同じサイクルで **131 KB（約 1/14.4）**、しかも実行時間は `0.01 s` と差がありません。大規模 SoC の長期ランや GitHub Actions の失敗時アーティファクト回収では、FST 採用が事実上の必須条件です（`--trace-depth 3` で階層深度を絞ればさらに削減可能）。

### ルール 2：ビルド高速化は `-j 0` ＋ `ccache`（`OBJCACHE`）の二段構え

- Verilator 5 の `-j 0` は、内部で呼び出す C++ コンパイル（`make`）に論理コア数分の並列度を自動付与し、クリーンビルドを 5.63 s → 2.27 s へ短縮します。
- さらに `ccache` を導入した環境では、Verilator が生成したランタイム共通ファイル（`verilated.o`, `verilated_timing.o`, `verilated_fst_c.o` 等）の再コンパイルをスキップできます。Makefile 側で以下のように自動判定すると、開発機でも CI でも破綻しません。

```makefile
CCACHE := $(shell command -v ccache 2>/dev/null)
ifneq ($(CCACHE),)
  export OBJCACHE := ccache
endif
```

### ルール 3：`--threads` は小規模 RTL に付けてはいけない

実測表の通り、`apb_regs` 規模のブロック検証に `--threads 2` を付けると、シングルスレッドの `0.00 s` に対して `0.02 s`（CPU 時間 `0.05 s`）と**逆に遅くなります**。`--threads` はスレッド間バリア同期コストを上回るほど 1 サイクルあたりの評価グラフが大きい中〜大規模サブシステム（目安として生成 C++ の eval 時間が支配的な SoC 規模）でのみ、プロファイル（`--prof-exec`）を取った上で有効化してください。

### ルール 4：`UNOPTFLAT` 警告は放置せず `split_var` か RTL 分割で潰す

Verilator 導入時に実務で最もよく遭遇する性能キラー警告が **`%Warning-UNOPTFLAT`** です。同一の packed ベクトル内でビット間に組合せ依存連鎖があると、Verilator はベクトル全体を 1 変数として扱うため「見かけ上の組合せループ」と判定し、評価ループを複数回回してシミュレーション速度を大幅に落とします。

**再現コード（`unoptflat_demo.sv`）と実測警告ログ**:

```systemverilog
module unoptflat_demo (
  input  logic       in0,
  output logic [3:0] chain
);
  // 同一 packed ベクトル内でビット依存連鎖 -> UNOPTFLAT
  assign chain[0] = in0;
  assign chain[1] = ~chain[0];
  assign chain[2] = ~chain[1];
  assign chain[3] = ~chain[2];
endmodule
```

```text
$ verilator --lint-only -Wall unoptflat_demo.sv
%Warning-UNOPTFLAT: unoptflat_demo.sv:3:22: Signal unoptimizable: Circular combinational logic: 'chain'
    3 |   output logic [3:0] chain
      |                      ^~~~~
                    unoptflat_demo.sv:3:22:      Example path: chain
                    unoptflat_demo.sv:2:22:      Example path: ASSIGNW
                    unoptflat_demo.sv:3:22:      Example path: chain
%Error: Exiting due to 1 warning(s)
```

**解決策（`unoptflat_fixed.sv`）**: 内部信号へ **`/* verilator split_var */`** を付与して Verilator にビット単位分割を許可する（あるいは RTL の信号自体を配列・個別ワイヤへ分割する）ことで、警告と評価ループの双方を解消できます。

```systemverilog
module unoptflat_fixed (
  input  logic       in0,
  output logic [3:0] chain
);
  logic [3:0] chain_s /* verilator split_var */;
  assign chain_s[0] = in0;
  assign chain_s[1] = ~chain_s[0];
  assign chain_s[2] = ~chain_s[1];
  assign chain_s[3] = ~chain_s[2];
  assign chain      = chain_s;
endmodule
```

```text
$ verilator --lint-only -Wall unoptflat_fixed.sv && echo "unoptflat_fixed: LINT PASS"
unoptflat_fixed: LINT PASS
```

`-Wno-UNOPTFLAT` で警告を握り潰すと、実行時性能が数分の 1 に落ちるだけでなく、本当に危険な組合せループ（合成不能・収束しない回路）まで見逃す原因になります。必ず `split_var` または構造分離で根本対処してください。

次章では、Verilator 5 の高速シミュレーションエンジンを **cocotb + pytest** で Python 駆動し、制約ランダム検証・Golden Scoreboard・GitHub Actions CI 自動化まで一気に組み上げます。


## 法人一括導入・稟議テンプレート（任意）
閉域網で全スイート・CI構成を一括導入したい法人向けに、[事前稟議・見積テンプレート](https://dev-automation-portfolio.pages.dev/corporate_justification_ja) および [国内法人一括スイート（BOOTH 9579943）](https://booth.pm/ja/items/9579943) を公開しています。
