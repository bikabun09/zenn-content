---
title: "Verilator 5.020実機検証：軽量UVM風構成とSVAプローブで始めるOSS論理検証"
emoji: "🛠️"
type: "tech"
topics: ["verilator", "systemverilog", "uvm", "sva", "fpga"]
published: true
---

商用の SystemVerilog シミュレータとフル UVM 環境が手元にない状況でも、OSS の **Verilator** を使えば実用的な RTL 検証ループをローカル Linux 環境だけで構築できます。一方で、Ubuntu 24.04 の標準パッケージなどで広く使われている **Verilator 5.020** には、最新版や商用シミュレータと同じ感覚で書くと即座にビルドエラーや未サポート構文へ突き当たる固有の制約があります。

本記事では、ローカル環境で段階的な検証コード群（`ch1`〜`ch4`、`ch6`、および `sva_probe`）を **Verilator 5.020 実機でビルド・再実行して得られた一次ログ** をもとに、以下を体系化します。

- Verilator 5.020 での最小実行から段階的テストベンチ構築までの実測ビルド・実行ログ
- 5.020 特有のハマりどころ（Lint 警告、`semaphore.get()` 挙動、`constraint`・SVA 構文制約、ランタイム引数差分）と具体的な回避策
- フル UVM に固執せず、5.020 で安定動作する「軽量 UVM 風構成」と「SVA プローブ（`bind` 接続）」の設計パターン

検証環境の立ち上げ時に「どの構文が 5.020 で通って、どこで切り替えるべきか」を最短で判断できるリファレンスとして活用してください。

## 1. 実機検証環境と検証スイートの全体像

今回、一次データの採取に使用した実機環境は以下の通りです（`verilator --version` および `ch1/check_env.sh` の実測出力）。

```text
OS        : Ubuntu 24.04.5 LTS
verilator : Verilator 5.020 2024-01-01 rev (Debian 5.020-1)
g++       : g++ (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0
make      : GNU Make 4.3
python3   : Python 3.12.3
gtkwave   : GTKWave Analyzer v3.3.116 (w)1999-2023 BSI
```

Ubuntu 24.04 の標準 APT リポジトリから導入すると Verilator 5.020 が入るため、GitHub Actions 等の標準ランナーでも同じ世代に遭遇します。「5.020 で警告ゼロ・エラーゼロで通る書き方」を基準にしておくと、環境依存のビルド崩れを大幅に減らせます。

### 検証対象スイート（`ch1`〜`ch4`、`ch6`、`sva_probe`）の構成

段階的に検証レイヤを積み上げ、それぞれのビルド・実行挙動を実機確認した結果は以下の通りです。

| ディレクトリ | 検証テーマ・主要ファイル | 5.020 実機検証ステータス |
| :--- | :--- | :--- |
| `ch1` | 最小 `--binary --timing` 疎通（`check_env.sh`, `hello_tb.sv`） | `-Wall` 単体は `BLKSEQ` 警告終了。`-Wno-BLKSEQ` 付与で PASS（`cycles=4`） |
| `ch2` | APB3 レジスタ DUT＋基本 TB（`apb_regs.sv`, `tb_apb_regs.sv`, `Makefile`） | lint・sim ともに PASS（`15 checks passed, WAIT_CYCLES=0`） |
| `ch3` | タイミング機能・自前 `main`・C++ ハーネス比較（`timing_features.sv`, `main_timing.cpp`, `tb_apb_cpp.cpp`） | 3ターゲット全 PASS（`semaphore.get()` の 5.020 固有挙動も実測） |
| `ch4` | 軽量 UVM 風 APB 検証環境（`apb_if.sv`, `apb_tb_pkg.sv`, `tb_top.sv`） | `directed`（9件）・`random`（200件）ともに PASS |
| `ch6` | `bind` 接続 SVA プロトコルチェッカ（`apb_protocol_checker.sv`, `apb_bind.sv`, `tb_apb_sva.sv`） | 標準は `SYNCASYNCNET` 警告。`-Wno-SYNCASYNCNET` で正常系 PASS・`+BUG=1/2` 検出 |
| `sva_probe` | SVA 29構文の 5.020 サポート可否プローブ（`probe_sva.sv`, `run_probe.sh`） | 29構文を一括 `--lint-only` 検証（14 OK / 15 NG） |

## 2. 最小構成からのビルド・実行ログ（`ch1`〜`ch3` 一次データ）

Verilator 5 系では `--binary` オプションと `--timing` サポートにより、C++ ラッパ（`main.cpp`）を手書きしなくても SystemVerilog テストベンチ単体でシミュレーションバイナリを生成できます。まずは基礎ステップ（`ch1`〜`ch3`）で、クロック駆動・APB3 基本検証・タイミング機能（`mailbox` / `semaphore` / `fork..join_any` / `wait`）の動作を確認します。

### 実機検証コード抜粋（`ch1/hello_tb.sv` および `ch2/Makefile`）

```systemverilog
// ch1/hello_tb.sv
`timescale 1ns/1ps
module hello_tb;
  logic clk = 1'b0;
  int   cycles = 0;
  always #5 clk = ~clk;          // --timing により遅延制御がそのまま使える
  always @(posedge clk) cycles <= cycles + 1;
  initial begin
    repeat (4) @(posedge clk);
    #1;
    $display("[%0t ps] Hello, Verilator 5 (--binary --timing) cycles=%0d", $time, cycles);
    $finish;
  end
endmodule
```

```makefile
# ch2/Makefile（抜粋）
VFLAGS := -Wall -Wno-DECLFILENAME --assert --x-initial unique --x-assign unique --trace
lint:
	$(VERILATOR) --lint-only -Wall --top-module apb_regs apb_regs.sv
sim:
	$(VERILATOR) --binary --timing $(VFLAGS) +define+WAIT=$(WAIT) \
	  --top-module tb_apb_regs -Mdir obj_dir_w$(WAIT) apb_regs.sv tb_apb_regs.sv
	./obj_dir_w$(WAIT)/Vtb_apb_regs
```

### Verilator 5.020 実測ビルド・実行ログ（`ch1`〜`ch3`）

```text
# ch1（-Wno-BLKSEQ 付与後）
$ verilator --binary --timing -Wall -Wno-BLKSEQ -Mdir obj_dir_ok hello_tb.sv && ./obj_dir_ok/Vhello_tb
[36000 ps] Hello, Verilator 5 (--binary --timing) cycles=4
- hello_tb.sv:15: Verilog $finish

# ch2（lint + APB3 基本チェック）
$ make
verilator --lint-only -Wall --top-module apb_regs apb_regs.sv
./obj_dir_w0/Vtb_apb_regs
[PASS] 15 checks passed (WAIT_CYCLES=0)

# ch3（binary / custom_main / cpp_tb の3ターゲット）
./obj_bin/Vtiming_features
[75000] mailbox received 8 items, last=70
[115000] semaphore(get()): max_owners=2
[175000] semaphore(try_get poll): max_owners=1
[375000] join_any timeout path taken=1
[408000] wait() released at shared_counter=4
[PASS] timing features OK
./obj_cpp/Vapb_regs +trace
[PASS] C++ harness: all checks passed
```

`ch2` では `--x-initial unique --x-assign unique` を指定し、不定値（`X`）依存のバグを早期に顕在化しています。また波形ダンプは `+trace` ランタイム引数で切り替える設計にしておくと、通常回帰の高速性とデバッグ時の可視性を両立できます。

## 3. Verilator 5.020 特有のハマりどころと実測に基づく対処

商用シミュレータや Icarus Verilog の感覚で Verilator 5.020 を動かすと、複数の固有制約に直面します。ここでは今回の実機検証で実際に観測した警告・エラーログと、再現性のある対処法を整理します。

### ハマりどころ①：`-Wall` の厳格な Lint 警告によるビルド中断

Verilator は警告をエラー扱い（`-Werror` 相当）で終了します。今回の実機再検証でも、`ch1` のクロック生成と `ch6` の `disable iff (!presetn)` で即座にビルドが停止しました。

```text
# ch1/hello_tb.sv（-Wall のみでビルドした場合）
%Warning-BLKSEQ: hello_tb.sv:7:17: Blocking assignment '=' in sequential logic process
    7 |   always #5 clk = ~clk;
      |                 ^
%Error: Exiting due to 1 warning(s)

# ch6（apb_regs.sv の非同期リセットと SVA の disable iff が交差した場合）
%Warning-SYNCASYNCNET: tb_apb_sva.sv:5:15: Signal flopped as both synchronous and async: 'tb_apb_sva.presetn'
                       ../ch2/apb_regs.sv:34:10: ... Location of async usage
                       apb_protocol_checker.sv:31:69: ... Location of sync usage
%Error: Exiting due to 1 warning(s)
```

- **`BLKSEQ`**：RTL 側のブロッキング代入混在はバグ要因なので修正すべきですが、テストベンチのクロック生成（`always #5 clk = ~clk;`）に対しては TB 側限定で `-Wno-BLKSEQ` または `/* verilator lint_off BLKSEQ */` を使います。
- **`SYNCASYNCNET`**：DUT が非同期リセット（`always_ff @(posedge pclk or negedge presetn)`）を持ち、チェッカ側で `assert property (@(posedge pclk) disable iff (!presetn) ...)` と書くと 5.020 では同期・非同期混在と判定されます。DUT 単体の `--lint-only -Wall` を別ターゲットで通した上で、SVA 結合ビルド時のみ `-Wno-SYNCASYNCNET` を付与するのが安全です。

### ハマりどころ②：テストベンチ頻出警告・C++13 コンパイルオプションの整理

| 観測事象・警告 | 起きやすい場面（実機確認箇所） | 推奨対処 |
| :--- | :--- | :--- |
| `DECLFILENAME` / `UNUSEDSIGNAL` / `UNDRIVEN` | パッケージ・IF 併用 TB（`ch4`, `ch6`） | DUT は単体 `--lint-only -Wall` で厳格検査し、TB ビルド側のみ該当 `-Wno-*` を限定付与 |
| GCC 13 `subobject-linkage` 警告 | SV クラスを多用する `ch4` ビルド | `ch4/Makefile` の通り `-CFLAGS -Wno-subobject-linkage` を明示付与 |
| `semaphore.get()` の同時取得 | `ch3/timing_features.sv` で `max_owners=2` を実測 | 排他制御には `try_get()` ポーリング（実測 `max_owners=1`）または容量1の `mailbox` を使用 |
| `constraint` ブロックの無視 | 5.020 の `randomize()`（`ch4/apb_tb_pkg.sv`） | `post_randomize()` 内でアドレス整列・範囲外割合を明示的に合法化する |
| `+verilator+coverage+file+...` 拒否 | `ch6` の `make cov` 実機実行 | 5.020 では未対応（`Unknown runtime argument`）。標準の `logs/coverage.dat` 出力か C++ 側 `VerilatedCov::write()` を使う |

### 実機で観測した 5.020 固有ランタイム挙動ログ

```text
# ch3: semaphore(get()) では 2 プロセス同時取得が起きるが、try_get ポーリングなら排他成立
[95000] user1 acquired bus (owners=1)
[95000] user2 acquired bus (owners=2)
[115000] semaphore(get()): max_owners=2
[175000] semaphore(try_get poll): max_owners=1

# ch6: 5.020 では +verilator+coverage+file+ 引数が未実装
$ ./obj_cov/Vtb_apb_sva +verilator+coverage+file+cov_base.dat
%Error: COMMAND_LINE:0: Unknown runtime argument: +verilator+coverage+file+cov_base.dat
```

このように Verilator 5.020 では「フル UVM パッケージを無理に持ち込んで未対応構文のパッチ当てに時間を溶かす」よりも、**5.020 で確実に動くサブセットに絞った軽量 UVM 風構成＋SVA プローブ** へ切り分ける方が、検証環境としての安定性と保守性が格段に高くなります。

## 4. フルUVMに依存しない「軽量UVM風」テストベンチ設計パターン

検証コードが破綻する最大の原因は、`initial` ブロックに「信号駆動」「期待値計算」「プロトコルチェック」「結果集計」をすべて混ぜてしまうことです。`ch4` では Accellera の `uvm_pkg` に一切依存せず、`apb_tb_pkg.sv` 内の軽量クラス群だけで UVM の責務分離を再現しています。

### `ch4/apb_tb_pkg.sv` における軽量UVM風アーキテクチャ

| レイヤ | UVM 相当コンポーネント | `ch4/apb_tb_pkg.sv` の実在クラスと役割 |
| :--- | :--- | :--- |
| **Report** | `uvm_report_*` | `tb_report`：`info` / `error` の統一フォーマット出力とエラー件数（`n_error`）集計 |
| **Transaction** | `uvm_sequence_item` | `apb_txn`：`write`/`addr`/`data`/`slverr` を保持し、`post_randomize()` で合法化 |
| **Sequence** | `uvm_sequence` | `apb_base_seq` / `apb_directed_seq` / `apb_random_seq`：容量1の `seq_mbx` へ刺激を投入 |
| **Driver** | `uvm_driver` | `apb_driver`：`virtual apb_if` 経由でインターフェース側の `drive()` BFM を呼び出し |
| **Monitor** | `uvm_monitor` | `apb_monitor`：`vif.wait_transfer()` で受動観測し、`mon_mbx`（analysis port 代替）へ送出 |
| **Scoreboard** | `uvm_scoreboard` | `apb_scoreboard`：4ワードの参照モデル `model[4]` と `addr_ok()` でリード値・`PSLVERR` を突合 |
| **Env** | `uvm_env` | `apb_env`：`fork ... join_none` で並列起動し、`wait (scb.n_checked == seq.n_items)` で終了同期 |

### 設計時に守るべき3つのルール

1. **Driver は期待値を計算しない**：ピン駆動（BFM 呼び出し）に専念させ、判定ロジックを Scoreboard 側へ集約します。
2. **Monitor は DUT を駆動しない**：観測専用に保つことで、別のシーケンスや SVA プローブ追加時も影響を受けません。
3. **終了同期を件数一致で担保する**：`uvm_objection` の代わりに `wait (scb.n_checked == seq.n_items)` を用いることで、未完了トランザクションの取りこぼしを防ぎます。

### 実機検証コード抜粋（`ch4/apb_tb_pkg.sv`）

Verilator 5.020 で実際にビルド・動作確認した `apb_txn`（`post_randomize` による合法化）と `apb_env` の中核コードです。

```systemverilog
// ch4/apb_tb_pkg.sv（抜粋）
class apb_txn;
  rand bit        write;
  rand bit [7:0]  addr;
  rand bit [31:0] data;
  bit             slverr;

  // constraint は Verilator 5.020 では無視されるため、post_randomize で合法化する
  function void post_randomize();
    if (addr[7:5] != 3'b111) addr[7:4] = 4'h0;   // 約 1/8 は範囲外アドレス
    addr[1:0] = 2'b00;
  endfunction
endclass

class apb_env;
  mailbox #(apb_txn) seq_mbx = new(1);   // 容量1 → シーケンスは駆動に同期
  mailbox #(apb_txn) mon_mbx = new();
  apb_driver drv; apb_monitor mon; apb_scoreboard scb;

  task run(apb_base_seq seq);
    fork drv.run(); mon.run(); scb.run(); join_none
    seq.body(seq_mbx);
    wait (scb.n_checked == seq.n_items); // objection の代わり
    scb.report();
  endtask
endclass
```

### `ch4` 実機ビルド・実行ログ（`directed` / `random`）

```text
$ verilator --binary --timing -Wall -Wno-DECLFILENAME -Wno-UNUSEDSIGNAL -Wno-UNDRIVEN \
  --assert -CFLAGS -Wno-subobject-linkage --top-module tb_top -Mdir obj_dir \
  ../ch2/apb_regs.sv apb_if.sv apb_tb_pkg.sv tb_top.sv

$ ./obj_dir/Vtb_top +TEST=directed
[26000] INFO  TEST   start: directed
[385000] INFO  SCB    checked=9 (WR=4 RD=4 SLVERR=1)
[PASS] test=directed
- tb_top.sv:52: Verilog $finish

$ ./obj_dir/Vtb_top +TEST=random +verilator+seed+1
[26000] INFO  TEST   start: random
[8025000] INFO  SCB    checked=200 (WR=80 RD=86 SLVERR=34)
[PASS] test=random
- tb_top.sv:52: Verilog $finish
```

この構成では、新しいシナリオを追加する際に Driver / Monitor / Scoreboard の本体を触る必要がありません。`apb_base_seq` を継承した新しいシーケンスを追加するだけで、既存のスコアボードと後述の SVA プロトコルチェッカが自動で網羅検査してくれます。

## 5. SVAプローブ（`sva_probe`）によるVerilator 5.020対応アサーション設計

Scoreboard が「エンドツーエンドのデータ整合性」を検証するのに対し、**SVA チェッカ** は「サイクル単位のプロトコル規約（SETUP→ACCESS 遷移、ウェイト中の信号保持、最大ウェイト上限など）」を常時監視します。

### `sva_probe` による 29構文の実機サポート可否プローブ（5.020 一次結果）

`sva_probe/run_probe.sh` で 29 種類の SVA 構文を個別に `--lint-only --timing --assert` 検証したところ、**14 構文が OK、15 構文が NG** という明確な境界が得られました。

```text
Verilator 5.020 2024-01-01 rev (Debian 5.020-1)
# --- OK（5.020 で安定動作する主要サブセット：14構文）---
P_OVERLAP / P_NONOVERLAP  OK  (|->, |=>)
P_SYSFUNC / P_PAST_N      OK  ($rose, $fell, $stable, $past, $changed, $onehot0, $isunknown)
P_PROP_ARGS               OK  (引数付き property 宣言)
P_IMMEDIATE / P_DEFERRED  OK  (assert / assert final)
P_COVER_SIMPLE / P_ASSUME OK  (ブール式ベースの cover / assume property)

# --- NG（5.020 で Unsupported または内部エラー：15構文の代表例）---
P_FIXED_DELAY      NG  Unsupported: ## () cycle delay range expression
P_RANGE_DELAY      NG  Unsupported: ## range cycle delay range expression
P_CONSEC_REP       NG  Unsupported: [*] boolean abbrev expression
P_GOTO_REP         NG  Unsupported: [-> boolean abbrev expression
P_NAMED_SEQ        NG  Unsupported: sequence
P_DEFAULT_CLK      NG  Unsupported: default disable iff
P_EVENTUALLY       NG  Unsupported: s_eventually (in property expression)
P_NESTED_IMPL      NG  %Error: Verilator internal fault, sorry. Suggest trying --debug --gdbbt
P_PROC_CONCURRENT  NG  Unsupported: Procedural concurrent assertion with clocking event inside always
```

### `ch6` での実装例：5.020 対応サブセット＋補助カウンタ＋`bind` 分離

`##[1:MAX_WAIT]` や `sequence` 宣言が使えない制約に対し、`ch6/apb_protocol_checker.sv` では `|->` / `|=>` / `$rose` / `$stable` / `$past` に加え、複数サイクル計測を `always_ff` 補助カウンタ（`wait_cnt`）で代替しています。さらに `ch6/apb_bind.sv` で `bind apb_regs apb_protocol_checker u_apb_chk (.*);` と分離接続することで、DUT の RTL を一切汚さずに全インスタンスへ差し込めます。

```systemverilog
// ch6/apb_protocol_checker.sv（抜粋）
property p_hold_while_wait(sig);
  @(posedge pclk) disable iff (!presetn) waiting |=> $stable(sig);
endproperty
a_first_cycle_is_setup: assert property (@(posedge pclk) disable iff (!presetn)
  $rose(psel) |-> !penable) else $error("[APB-R3] PSEL rose together with PENABLE");
a_hold_paddr: assert property (p_hold_while_wait(paddr))
  else $error("[APB-R4] PADDR changed during wait state");

// R8: ##[1:MAX_WAIT] の代わりに補助カウンタで最大ウェイト数を検査
always_ff @(posedge pclk or negedge presetn) begin
  if (!presetn)     wait_cnt <= '0;
  else if (waiting) wait_cnt <= wait_cnt + 8'd1;
  else              wait_cnt <= '0;
end
a_max_wait: assert property (@(posedge pclk) disable iff (!presetn)
  wait_cnt <= 8'(MAX_WAIT)) else $error("[APB-R8] PREADY did not arrive within %0d cycles", MAX_WAIT);
```

### 正常系と失敗注入（`+BUG=1` / `+BUG=2`）の実測ログ

```text
$ ./obj_dir/Vtb_apb_sva
[PASS] tb_apb_sva bug=0 b2b=0
$ ./obj_dir/Vtb_apb_sva +BUG=1
[65000] %Error: apb_protocol_checker.sv:47: Assertion failed in TOP.tb_apb_sva.dut.u_apb_chk.a_hold_paddr: [APB-R4] PADDR changed during wait state
$ ./obj_dir/Vtb_apb_sva +BUG=2
[45000] %Error: apb_protocol_checker.sv:43: Assertion failed in TOP.tb_apb_sva.dut.u_apb_chk.a_first_cycle_is_setup: [APB-R3] PSEL rose together with PENABLE
```

新しいアサーションを追加したら、`+BUG=1` / `+BUG=2` のように意図的な異常系（ネガティブテスト）を一度流し、狙ったサイクルで非ゼロ終了することを確認してから正常系へ戻す習慣が「死んだアサーション」を防ぎます。

## 6. 実務・個人開発で回すための Makefile・CI 運用チェックリスト

個別のテストが通った後に重要なのが「毎回同じコマンドで回帰テストを回せる状態」を固定することです。Verilator 5.020 ベースの OSS 検証プロジェクトで最初に整えておきたい最小チェックリストをまとめます。

### Makefile 設計の標準項目

- **DUT Lint と TB ビルドの分離**：DUT 単体は `--lint-only -Wall` で警告ゼロを強制し、TB 側だけ `-Wno-DECLFILENAME` / `-Wno-UNUSEDSIGNAL` / `-Wno-SYNCASYNCNET` を必要最小限で付与する。
- **ビルドフラグの固定**：`--binary --timing --assert` に加え、クラス多用時は GCC 13 対策の `-CFLAGS -Wno-subobject-linkage`、初期化バグ検出に `--x-initial unique --x-assign unique` を組み込む。
- **出力ディレクトリの分離**：`-Mdir obj_dir_w$(WAIT)` のようにパラメータ・ターゲットごとにビルド成果物を分け、複数構成の衝突を防ぐ。
- **トレースとシードの外部指定**：波形は `+trace` 指定時のみ出力し、ランダム回帰は `+verilator+seed+$(SEED)` で再現性を確保する。

### 回帰運用の最小ルール

1. **Lint とテスト実行を 1 コマンド化**：`make` 一発で DUT Lint から全シナリオ（directed / random / SVA 正常系＋失敗注入）まで完結させる。
2. **失敗時ログの標準化**：`tb_report` のように時刻（`$time`）、コンポーネント名（`SCB` / `TEST`）、期待値・実測値を 1 行に集約し、終了時にエラー件数で非ゼロ終了させる。
3. **Verilator バージョンとプローブ結果の記録**：`sva_probe/run_probe.sh` のような環境診断スクリプトをリポジトリに同梱し、バージョン移行時のサポート差分を即座に可視化できるようにする。

## 7. まとめ：5.020 の制約を前提に「回る検証環境」を最短で作る

Verilator 5.020 は商用シミュレータの完全互換ではありませんが、今回の実機検証で明らかになった以下の3点を押さえれば、ローカル Linux 環境だけで十分に実戦的な RTL 検証サイクルを構築できます。

- `--binary --timing --assert` を起点に、5.020 固有の警告（`BLKSEQ` / `SYNCASYNCNET`）・GCC 13 警告・`semaphore.get()` や `constraint` の制約を前提にビルドとコードを整える
- フル UVM に固執せず、`apb_tb_pkg` のような **Transaction / Sequence / Driver / Monitor / Scoreboard / Env** の軽量クラス分離＋`post_randomize()` 合法化で保守性を確保する
- `sva_probe` で確認した 5.020 対応サブセット（`|->` / `|=>` / `$rose` / `$stable` / `$past`＋補助カウンタ）を `bind` で分離配置し、`+BUG` 失敗注入で検知能力を検証する

### 検証環境をすぐ試す・さらに体系的に深掘りするためのリソース

本記事で紹介した Verilator 5 系のテストベンチ構成や Makefile を手元ですぐ試したい方、より実践的なテンプレートや背景設計までまとめて確認したい方向けに、関連ツールと解説を用意しています。

- **無料ジェネレータツール（ブラウザ完結）**：SystemVerilog テストベンチ雛形と Verilator 5 用 Makefile をその場で生成できます。まずは最小構成の立ち上げにお試しください。
  - [Verilator 5 テストベンチ＆Makefile ジェネレータ](https://dev-automation-portfolio.pages.dev/verilator_tb_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=verilator_starter)
- **実践テンプレート・コード集（BOOTH）**：本記事の設計方針をベースに、軽量検証ハーネス・チェック構成をまとめたダウンロード版教材・資材を公開しています。
  - [BOOTH 配布ページはこちら](https://pepesoft.booth.pm/items/9356855?utm_source=zenn&utm_medium=article&utm_campaign=verilator_starter)
- **設計背景・解説記事（note）**：OSS 検証環境を実務・個人開発でどう位置づけ、どのような手順で整備したかの詳細解説をまとめています。
  - [note 解説記事を読む](https://note.com/real_alpaca3176/n/nb2a446b9ba4b?utm_source=zenn&utm_medium=article&utm_campaign=verilator_starter)

---
### 関連コンテンツ・すぐ試せる実行キット
- **体系的に学ぶ（Zenn 有料本 ¥2,900）**: [Verilator 5 × UVM × cocotb 実務ハンドブック](https://zenn.dev/bikabun06/books/verilator5-uvm-cocotb-handbook?utm_source=zenn&utm_medium=article&utm_campaign=verilator_backlink)
- **CI 検証キットをそのまま使う（BOOTH）**: [Verilator CI Framework Pro #1（Solo ¥14,800 / Corp ≤10名 ¥37,800）](https://pepesoft.booth.pm/items/9551182?utm_source=zenn&utm_medium=article&utm_campaign=verilator_backlink)
- **英語版 / 海外購入（Gumroad）**: [Verilator CI Framework Pro #1（$99 / $249）](https://bikabun.gumroad.com/l/vorwzn?utm_source=zenn&utm_medium=article&utm_campaign=verilator_backlink)


:::message
**閉域・法人向け RTL 検証スイート（買い切り・アフィリエイトなし）**
- [外部 OSS RTL IP 受入監査ガイド（98ファイル / 31ファイル実測）](https://dev-automation-portfolio.pages.dev/airgap_oss_ip_audit_guide_ja?utm_source=zenn&utm_medium=article_cta&utm_campaign=oss_audit)
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579943)
- [Pro#2 / Pro#3 法人ライセンス（BOOTH 9579922・¥37,800）](https://pepesoft.booth.pm/items/9579922?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579922)
- [法人導入枠（BOOTH 9579895・¥14,800〜）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579895)
:::
