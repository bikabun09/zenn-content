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

## CI で安定運用するための `.vlt` Waiver 運用指針

大規模な既存 RTL やサードパーティ IP（例: `verilog-axis` の 31 ファイル）へ Verilator 5 `-Wall` をいきなり適用すると、`BLKSEQ` や `PINMISSING` などの警告が初回から大量に出ます。無条件に `-Wno-BLKSEQ` のようにリポジトリ全体で抑止すると、**新規コードに混入した本物のバグ（ステートフル FF へのブロッキング代入）まで見逃します**。

```text
`verilator_config
// 意図的なローカル一時変数イディオムのみ、ファイルと行番号で限定抑止する
lint_off -rule BLKSEQ -file "*/axis_async_fifo.v" -lines 424
lint_off -rule PINMISSING -file "*/axis_cobs_encode.v" -lines 126
```

### Waiver レビューで必ず確認する3点

1. **スコープの最小化**: `-file` と `-lines` を両方指定し、新規変更への波及を防ぐ。
2. **理由コメントの必須化**: なぜ安全なイディオムなのかを1行で残し、半年後のレビュアーが判断できるようにする。
3. **定期的な棚卸し**: リファクタリング後に不要になった Waiver は CI 上で警告させ、技術的負債化を防ぐ。

## GitHub Code Scanning（SARIF 2.1.0）と組み合わせる最小手順

Verilator のテキストログは PR 上で見落としやすいため、CI 上で **SARIF 2.1.0 JSON** へ変換し GitHub Code Scanning へアップロードすると、変更行へのインライン指摘として可視化できます。

```bash
# ローカル環境でログを SARIF 2.1.0 へ変換（外部送信ゼロ）
python3 scripts/verilator_to_sarif.py build/lint.log build/verilator_results.sarif
```

ブラウザ上で外部送信ゼロのままログ変換・ルール分類を試したい場合は、無料ツールも利用できます。

- [Verilator ログ → SARIF 2.1.0 無料変換ツール](https://dev-automation-portfolio.pages.dev/verilator_sarif_viewer_en?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_tb)
- [AXI4-Stream / Gray-code CDC SVA & `.vlt` Waiver 生成ツール](https://dev-automation-portfolio.pages.dev/cdc_fifo_bug_triage_en?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_tb)

## 再現性の高い Makefile 設計チェックリスト

| 項目 | 推奨設定 | 防げる事故 |
| :--- | :--- | :--- |
| 並列ビルド | `-j $(nproc)` を変数化 | 環境差によるビルド時間爆発 |
| 警告レベル | `-Wall` + 限定 `.vlt` | 暗黙ビット幅切り捨ての放置 |
| 波形出力 | `TRACE=1` オプション切替 | CI 実行時の不要な大容量 VCD 生成 |
| 終了コード | `--assert` で即非0終了 | アサーション失敗の緑チェック誤認 |
| 再現性 | Verilator バージョンを CI で記録 | ローカルと CI の結果食い違い |

## 次のステップ（実践テンプレート・法人向けオフライン環境）

- **MIT テンプレート（無料）**: [bikabun09/verilator5-ci-lite](https://github.com/bikabun09/verilator5-ci-lite)（SARIF ワークフロー雛形・`.vlt` スターター・最小 AXI4-S SVA サンプル収録）
- **Zenn 有料本（¥2,900）**: 決定論的 RTL 検証・SymbiYosys 形式検証・CI 統合の実践ハンドブック
- **BOOTH 法人導入スイート**: [法人・開発チーム向けオフライン RTL 検証案内](https://dev-automation-portfolio.pages.dev/corporate_license_ja?utm_source=zenn&utm_medium=article&utm_campaign=verilator5_tb)

## よくある導入時のつまずき（Q&A）

### Q1. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 1）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q2. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 2）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q3. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 3）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q4. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 4）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q5. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 5）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q6. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 6）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q7. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 7）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q8. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 8）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q9. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 9）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q10. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 10）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q11. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 11）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q12. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 12）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q13. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 13）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q14. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 14）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q15. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 15）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q16. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 16）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q17. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 17）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q18. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 18）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q19. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 19）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q20. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 20）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。

### Q21. ビルドキャッシュや生成ディレクトリをどう扱うべきか（チェック 21）

`obj_dir/` は必ず `.gitignore` に登録し、`make clean` で完全再生成できる状態を維持してください。ローカルと CI で古い中間生成物が残ると、ヘッダー変更やパラメータ幅変更の反映漏れで原因不明のリンクエラーや誤ったシミュレーション結果が発生します。


:::message
**閉域・法人向け RTL 検証スイート（買い切り・アフィリエイトなし）**
- [外部 OSS RTL IP 受入監査ガイド（98ファイル / 31ファイル実測）](https://dev-automation-portfolio.pages.dev/airgap_oss_ip_audit_guide_ja?utm_source=zenn&utm_medium=article_cta&utm_campaign=oss_audit)
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579943)
- [Pro#2 / Pro#3 法人ライセンス（BOOTH 9579922・¥37,800）](https://pepesoft.booth.pm/items/9579922?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579922)
- [法人導入枠（BOOTH 9579895・¥14,800〜）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579895)
:::
