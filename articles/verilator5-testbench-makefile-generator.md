---
title: "Verilator 5の--binaryとMakefileを自動生成する無料ツールと最小テストベンチ構成"
emoji: "⚡"
type: "tech"
topics: ["verilator", "systemverilog", "fpga", "rtl", "makefile"]
published: true
---

## はじめに

SystemVerilog で RTL モジュールを書き始めたとき、ちょっとした単体動作確認をするだけでも毎回以下のような定型作業が発生します。

- ポート接続の記述とクロック／リセット生成
- 波形ダンプ（`$dumpfile` / `$dumpvars`）と無限ループ防止のウォッチドッグ
- `-Wall` や `--x-initial unique` を組み合わせた `Makefile` の整備

Verilator 5 系では `--binary --timing` オプションにより、C++ の `main()` ハーネスを別途書かなくても SystemVerilog のテストベンチをそのままコンパイル・実行できるようになりました。

この立ち上げ作業を毎回手書きする手間を省くため、**ブラウザ完結・外部通信ゼロ**で動作する無料ツールを作成・公開しました。

- **無料ツール**: [SystemVerilog / Verilator 5 テストベンチ＆Makefile ジェネレータ](https://dev-automation-portfolio.pages.dev/verilator_tb_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=verilator_tb_gen)

本記事では、ツールの特徴と、実機（`Verilator 5.020`）でビルド・実行を確認した Verilator 5 向けの最小テストベンチ＆Makefile 構成を解説します。

---

## 無料ジェネレータの特徴（外部通信ゼロ）

RTL のポート宣言は開発中の設計情報を含むため、外部サーバーへ送信する Web ツールには貼り付けづらいという課題があります。公開したジェネレータは以下の前提で設計しています。

1. **完全ローカル処理（外部通信ゼロ）**: 単一 HTML ファイル内の JavaScript のみでパースとコード生成を完結させており、入力テキストは外部へ送信されません。
2. **2つのテストベンチ形式に対応**:
   - **SV ネイティブ形式（`--binary --timing`）**: Verilator 5 で素早く単体検証したい向け
   - **C++ ハーネス形式（`--cc --exe --build`）**: `VerilatedContext` を使って C++ 側から細かい制御を入れたい向け
3. **Verilator 5 実務向けオプションのトグル生成**: `-Wall`、`--assert`、`--x-initial unique --x-assign unique`、`--trace` / `--trace-fst`、`-j 0` をチェックボックスで切り替えられます。

モジュール宣言（`module ... (...);`）を貼り付けるだけで、テストベンチと `Makefile` をワンクリックでコピー・ダウンロードできます。

---

## 実機検証済みの最小構成（Verilator 5 `--binary --timing`）

ツールが生成する構成をベースに、8bit 同期カウンタ（`counter_sync.sv`）を検証する最小ファイル一式を示します。

### 1. DUT（`counter_sync.sv`）

```systemverilog
`timescale 1ns/1ps

module counter_sync #(
  parameter int WIDTH = 8
) (
  input  logic             clk,
  input  logic             rst_n,
  input  logic             en,
  output logic [WIDTH-1:0] count,
  output logic             overflow
);
  always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
      count    <= '0;
      overflow <= 1'b0;
    end else if (en) begin
      {overflow, count} <= {1'b0, count} + {{WIDTH{1'b0}}, 1'b1};
    end else begin
      overflow <= 1'b0;
    end
  end
endmodule
```

### 2. テストベンチ（`tb_counter_sync.sv`）

```systemverilog
`timescale 1ns/1ps

module tb_counter_sync;
  logic       clk;
  logic       rst_n;
  logic       en;
  logic [7:0] count;
  logic       overflow;

  counter_sync #(.WIDTH(8)) dut (
    .clk     (clk),
    .rst_n   (rst_n),
    .en      (en),
    .count   (count),
    .overflow(overflow)
  );

  initial begin
    clk = 1'b0;
    forever #5 clk = ~clk;
  end

  initial begin
    $dumpfile("wave.vcd");
    $dumpvars(0, tb_counter_sync);
  end

  initial begin
    #10000;
    $display("[TIMEOUT] Simulation exceeded watchdog limit.");
    $finish;
  end

  initial begin
    en    = 1'b0;
    rst_n = 1'b0;
    repeat (3) @(posedge clk);
    @(negedge clk);
    rst_n = 1'b1;

    en = 1'b1;
    repeat (5) @(posedge clk);
    #1;
    if (count !== 8'd5) begin
      $fatal(1, "[FAIL] Expected count=5, got %0d", count);
    end
    $display("[PASS] count=%0d overflow=%0b", count, overflow);
    $finish;
  end
endmodule
```

### 3. `Makefile`

```makefile
VERILATOR ?= verilator
TOP       := counter_sync
RTL_SRCS  := counter_sync.sv
TB_SRC    := tb_counter_sync.sv
OBJ_DIR   := obj_dir
VFLAGS    := -Wall --assert --x-initial unique --x-assign unique --trace -j 0

.PHONY: all sim lint clean
all: sim

sim:
	$(VERILATOR) --binary --timing $(VFLAGS) --top-module tb_$(TOP) -Mdir $(OBJ_DIR) $(RTL_SRCS) $(TB_SRC)
	./$(OBJ_DIR)/Vtb_$(TOP)

lint:
	$(VERILATOR) --lint-only -Wall --top-module $(TOP) $(RTL_SRCS)

clean:
	rm -rf $(OBJ_DIR) wave.vcd
```

### 4. 実機での実行確認

`Verilator 5.020` 環境にて、Lint とシミュレーションが通過し `wave.vcd` が生成されることを確認しています。

```bash
$ make lint
verilator --lint-only -Wall --top-module counter_sync counter_sync.sv

$ make sim
verilator --binary --timing -Wall --assert --x-initial unique --x-assign unique --trace -j 0 --top-module tb_counter_sync -Mdir obj_dir counter_sync.sv tb_counter_sync.sv
./obj_dir/Vtb_counter_sync
[PASS] count=5 overflow=0
- tb_counter_sync.sv:48: Verilog $finish
```

---

## Verilator 5 で入れておくと効くオプション設計

### 1. `--x-initial unique --x-assign unique` で初期化漏れを炙り出す

Verilator は 2 値シミュレータであるため、デフォルト設定のままだと未初期化レジスタが `0` になり、リセット漏れを見落とすことがあります。`--x-initial unique --x-assign unique` を付けておくと疑似乱数的に初期値が割り当てられるため、リセット忘れによる挙動異常を早期に検知しやすくなります。

### 2. `--binary --timing` の前提コンパイラ

`--timing` は C++20 コルーチンを使用するため、g++ 10 以降または clang++ 14 以降が必要です。古いコンパイラ環境で実行する場合は、ジェネレータ側で「C++ハーネス（`--cc --exe --build`）」を選択すると、C++ テストベンチ付き構成をそのまま出力できます。

### 3. VCD（`--trace`）と FST（`--trace-fst`）の使い分け

小規模な単体モジュール確認では汎用性の高い VCD（`--trace`）が扱いやすく、長時間のシミュレーションでファイルサイズを抑えたい場合は圧縮形式の FST（`--trace-fst` + `$dumpfile("wave.fst")`）が有効です。

---

## さらに本格的な検証環境を構築したい場合

本記事で紹介した無料ジェネレータは、単体モジュールの立ち上げ・簡易チェックを高速化するためのものです。

より実践的なプロジェクトに向けて、Verilator + UVM ベースの再利用可能な検証環境テンプレート・ディレクトリ構成・実行スクリプトを一式で導入したい場合は、BOOTH にて検証キットを公開しています。また、開発背景や検証自動化の試行錯誤は note にもまとめています。

- **無料ツール**: [SystemVerilog / Verilator 5 テストベンチ＆Makefile ジェネレータ](https://dev-automation-portfolio.pages.dev/verilator_tb_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=verilator_tb_gen)
- **BOOTH（有料キット）**: [Verilator + UVM 検証キット](https://pepesoft.booth.pm/items/9356855?utm_source=zenn&utm_medium=article&utm_campaign=verilator_tb_gen)
- **note（関連記事）**: [RTL検証環境構築・自動化の記録](https://note.com/real_alpaca3176/n/nb2a446b9ba4b?utm_source=zenn&utm_medium=article&utm_campaign=verilator_tb_gen)

※本記事のコードおよび生成ツールの出力は、検証立ち上げ支援を目的とした参考例です。ご利用の Verilator バージョン・コンパイラ環境に合わせて適宜調整のうえご活用ください。

---
### 関連コンテンツ・すぐ試せる実行キット
- **体系的に学ぶ（Zenn 有料本 ¥2,900）**: [Verilator 5 × UVM × cocotb 実務ハンドブック](https://zenn.dev/bikabun06/books/verilator5-uvm-cocotb-handbook?utm_source=zenn&utm_medium=article&utm_campaign=verilator_backlink)
- **CI 検証キットをそのまま使う（BOOTH）**: [Verilator CI Framework Pro #1（Solo ¥14,800 / Corp ≤10名 ¥37,800）](https://pepesoft.booth.pm/items/9551182?utm_source=zenn&utm_medium=article&utm_campaign=verilator_backlink)
- **英語版 / 海外購入（Gumroad）**: [Verilator CI Framework Pro #1（$99 / $249）](https://bikabun.gumroad.com/l/vorwzn?utm_source=zenn&utm_medium=article&utm_campaign=verilator_backlink)
