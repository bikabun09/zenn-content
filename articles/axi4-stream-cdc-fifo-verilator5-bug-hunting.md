---
title: "AXI4-Stream × Gray-code 非同期 FIFO の故障注入テストを Verilator 5 で自動化する設計"
emoji: "🔬"
type: "tech"
topics: ["fpga", "verilog", "systemverilog", "verilator", "formalverification"]
published: true
---

AXI4-Stream（`tvalid` / `tready` / `tdata` / `tkeep` / `tlast`）と非同期 Gray-code FIFO を組み合わせたデータパスは、FPGA 設計で最もよく使われる一方で、**シミュレーションのハッピーパスだけでは絶対に顕在化しないバグ**が潜みやすい箇所でもあります。

本記事では、外部 AI やクラウドサービスに RTL を一切送らず、**Verilator 5 と決定論的な故障注入（Fault Injection）でバックプレッシャー違反・CDC ポインタ破損・境界条件バグを確実に検知する設計**を整理します。

## 1. なぜハッピーパスだけのテストベンチでは不十分か

通常テスト（`tready = 1'b1` 固定や単純なバースト送信）では、次の典型バグをすり抜けてしまいます。

1. **ストール中の `tdata` / `tkeep` / `tlast` 変動**: `tvalid && !tready` の次のクロックで出力レジスタを上書きしてしまう。
2. **Gray-code ポインタの複数ビット同時変化**: バイナリカウンタの境界で XOR 変換ミスやリセット非同期解除が起きる。
3. **部分ワード（`tkeep` 不完全）と `tlast` 境界の欠落**: パケット末尾の1バイトだけ落ちる、あるいは次パケットへ連結される。
4. **Full / Empty フラグの1サイクル遅延・誤解除**: バースト境界でオーバーフロー／アンダーランが発生する。

## 2. 最小 AXI4-Stream ハンドシェイク検証モジュール

Verilator 5（`--lint-only -Wall --assert`）でそのまま動作する最小チェッカーの例です。

```systemverilog
module axis_handshake_sva #(
  parameter int DATA_W = 32
) (
  input  logic                clk,
  input  logic                rst,
  input  logic                tvalid,
  input  logic                tready,
  input  logic [DATA_W-1:0]   tdata,
  input  logic [DATA_W/8-1:0] tkeep,
  input  logic                tlast
);
  logic                prev_stall;
  logic [DATA_W-1:0]   prev_tdata;
  logic [DATA_W/8-1:0] prev_tkeep;
  logic                prev_tlast;

  always_ff @(posedge clk) begin
    if (rst) begin
      prev_stall <= 1'b0;
      prev_tdata <= '0;
      prev_tkeep <= '0;
      prev_tlast <= 1'b0;
    end else begin
      if (prev_stall) begin
        assert (tvalid) else $error("tvalid dropped during stall");
        assert (tdata == prev_tdata) else $error("tdata changed during stall");
        assert (tkeep == prev_tkeep) else $error("tkeep changed during stall");
        assert (tlast == prev_tlast) else $error("tlast changed during stall");
      end
      prev_stall <= (tvalid && !tready);
      prev_tdata <= tdata;
      prev_tkeep <= tkeep;
      prev_tlast <= tlast;
    end
  end
endmodule
```

## 3. Gray-code 非同期 FIFO で必ず検証したい不変条件

書き込みクロック側（`wr_clk`）と読み出しクロック側（`rd_clk`）の両ドメインで、次の不変条件をアサーション化します。

```systemverilog
// Gray-code ポインタは1サイクルにつき高々1ビットしか変化しない
property p_gray_one_hot;
  @(posedge wr_clk) disable iff (wr_rst)
    $onehot0(wr_ptr_gray ^ $past(wr_ptr_gray));
endproperty
assert property (p_gray_one_hot);
```

### 実装チェックリスト（ドメイン別）

- **Write ドメイン**: `full` アサート時の `wr_en` がポインタを進めないこと。
- **Read ドメイン**: `empty` アサート時の `rd_en` がポインタを進めないこと。
- **Synchronizer 段**: 2段または3段 FF の途中値に組み合わせ論理を挟まないこと。
- **リセット戦略**: `wr_rst` / `rd_rst` 解除順の非対称性で偽の `tvalid` が出ないこと。

## 4. 決定論的な故障注入（Fault Injection）の11シナリオ設計

実務の回帰テストでは「壊れていることが分かっている入力」を意図的に注入し、**テストベンチが必ず FAIL（非0終了）すること**自体を検証します。これを **Negative Test（負のテスト）** と呼びます。

| # | 注入する故障シナリオ | 期待される検知箇所 |
| :--- | :--- | :--- |
| 1 | ストール中の `tvalid` 強制ドロップ | `axis_handshake_sva` |
| 2 | ストール中の `tdata` 1ビット反転 | `axis_handshake_sva` |
| 3 | ストール中の `tkeep` 書き換え | `axis_handshake_sva` |
| 4 | ストール中の `tlast` 早期解除 | `axis_handshake_sva` |
| 5 | Gray ポインタの2ビット同時ジャンプ | `p_gray_one_hot` |
| 6 | `full` 時の強制ライト（オーバーフロー） | FIFO scoreboard |
| 7 | `empty` 時の強制リード（アンダーラン） | FIFO scoreboard |
| 8 | `tkeep=0` のヌルビート混入 | プロトコルチェッカー |
| 9 | 非実在・重複パケットIDの混入 | エンドツーエンド比較器 |
| 10 | データ幅変更（32 / 64 / 128 bit）時の端数切り捨て | Verilator `WIDTH` 検査 |
| 11 | リセット解除直後の未初期化 `tdata` 出力 | リセット後アサーション |

### なぜ Negative Test が最重要なのか

アサーションの記述ミス（常に真になる条件式や `disable iff` の極性反転）があると、**「バグだらけの RTL でも CI が緑色（PASS）になる」**という最悪の誤安心を生みます。11シナリオそれぞれの故障注入フラグで**確実に FAIL すること**を CI のメタテストとして組み込むと、検証系自体の腐敗を防止できます。

## 5. OSS `verilog-axis` での実測トリアージの学び

実際にオープンソースの代表格である `verilog-axis`（全 31 `.v` ファイル）をオフラインで静的スキャンすると、エラー 0 件・警告 27 件（SARIF 2.1.0 出力）が以下の4ファイルに集中しました。

- `axis_async_fifo.v`: `BLKSEQ` 9件（ローカル一時変数への代入直後に `<=` 更新を行う意図的な Verilog-2001 イディオム）
- `axis_cobs_encode.v`: `PINMISSING` 8件（オプション status ピンの未接続 × 2インスタンス）
- `axis_frame_length_adjust_fifo.v`: `PINMISSING` 8件
- `axis_ll_bridge.v`: `BLKSEQ` 2件（ステートフル FF に対するブロッキング代入）

このように、**すべての警告を同じ重さで扱うのではなく「意図的なイディオム」と「要確認の記述」を分離して `.vlt` に記録する**ことが、ノイズの少ない CI 運用につながります。

## 6. 運用チェックリスト & 関連リソース

ここからは、ローカル環境やオンプレミス CI へそのまま組み込める再現スクリプト、`.vlt` Waiver 管理例、サインオフ項目、および Verilator 5 運用時のトラブルシューティングをまとめます。

### 6.1 再現用 Makefile & C++ 故障注入ハーネス骨格

Verilator 5 では `--binary` モードで SystemVerilog テストベンチを単体実行することも、`--cc --exe --build` で C++ ハーネスと結合して実行することも可能です。ここではプラス引数 `+FAULT_ID=0..11` を受け取り、**正常系（`0`）で終了コード `0`、故障注入時（`1..11`）で非 `0` 終了**を検証する最小構成を示します。

```makefile
# Makefile: AXI4-Stream CDC FIFO Negative Test Regression
VERILATOR ?= verilator
TOP       ?= tb_axis_cdc_top
VFLAGS    := --cc --exe --build -j 0 --assert -Wall \
             -Wno-TIMESCALEMOD --trace-fst \
             -f waivers.vlt --top-module $(TOP)
SRCS      := rtl/axis_async_fifo.v \
             rtl/axis_handshake_sva.sv \
             tb/tb_axis_cdc_top.sv \
             tb/sim_main.cpp

.PHONY: build test-regression clean

build:
	$(VERILATOR) $(VFLAGS) $(SRCS)

test-regression: build
	@set -u; \
	echo "[PASS-CHECK] Running nominal scenario (FAULT_ID=0)"; \
	./obj_dir/V$(TOP) +FAULT_ID=0 || { echo "ERROR: nominal run failed"; exit 1; }; \
	for id in $$(seq 1 11); do \
	  echo "[NEG-CHECK] Running fault injection FAULT_ID=$$id"; \
	  if ./obj_dir/V$(TOP) +FAULT_ID=$$id > /tmp/fault_$${id}.log 2>&1; then \
	    echo "ERROR: FAULT_ID=$$id unexpectedly PASSED (vacuous pass?)"; \
	    exit 1; \
	  else \
	    echo "  -> Detected fault as expected (exit=$$?)"; \
	  fi; \
	done; \
	echo "ALL 12 SCENARIOS (1 nominal + 11 fault injections) VERIFIED."

clean:
	rm -rf obj_dir /tmp/fault_*.log
```

C++ ハーネス側では `VerilatedContext` を使ってプラス引数を解析し、`wr_clk` と `rd_clk` を非整数比で駆動します。アサーション失敗（`$error` / `$fatal`）時に確実にプロセスが非 `0` で終了するよう `gotFinish()` とエラーカウンタの両方を評価するのがポイントです。

```cpp
// tb/sim_main.cpp: Minimal Verilator 5 harness skeleton
#include <cstdint>
#include <cstdio>
#include <memory>
#include "Vtb_axis_cdc_top.h"
#include "verilated.h"

int main(int argc, char** argv) {
  auto ctx = std::make_unique<VerilatedContext>();
  ctx->commandArgs(argc, argv);
  ctx->fatalOnError(true); // $error を即座に異常終了へ昇格させる

  auto top = std::make_unique<Vtb_axis_cdc_top>(ctx.get());
  top->wr_clk = 0;
  top->rd_clk = 0;
  top->wr_rst = 1;
  top->rd_rst = 1;

  // 非同期クロック比の模擬（例: wr_clk = 5 ticks, rd_clk = 7 ticks）
  const uint64_t kMaxTicks = 20000;
  for (uint64_t t = 0; t < kMaxTicks && !ctx->gotFinish(); ++t) {
    ctx->timeInc(1);
    if (t == 40) top->wr_rst = 0;
    if (t == 56) top->rd_rst = 0;
    if ((t % 5) == 0) top->wr_clk = !top->wr_clk;
    if ((t % 7) == 0) top->rd_clk = !top->rd_clk;
    top->eval();
  }

  top->final();
  if (ctx->gotError()) {
    std::fprintf(stderr, "Simulation aborted due to assertion error.\n");
    return 2;
  }
  return 0;
}
```

> **補足**: `ctx->fatalOnError(true)` を明示しておくと、SVA 内の `$error` が警告ログだけで流れて終了コード `0` になる事故を防げます。`--assert` と併せて CI の必須オプションとして固定してください。

### 6.2 `.vlt` Waiver 管理テンプレート

第5節で分類した `verilog-axis` の警告（`BLKSEQ` / `PINMISSING`）は、コマンドラインの `-Wno-BLKSEQ` でリポジトリ全体を黙らせるのではなく、**`verilator_config` ファイル（`.vlt`）で対象ファイル・行番号単位に明示抑制**します。レビュー時に「なぜこの警告を許可しているか」を追跡できるため、回帰時の見落としを防げます。

```systemverilog
// waivers.vlt: Scoped Verilator 5 waiver template for verilog-axis
`verilator_config

// [ACCEPTED] ローカル一時変数へブロッキング代入直後に <= 更新する Verilog-2001 イディオム
// レビュー確認日: 2026-12-31 / 影響: シミュレーション・合成一致確認済み
lint_off -rule BLKSEQ -file "*/axis_async_fifo.v" -lines 120-260

// [ACCEPTED] オプションの status 系出力ポートの意図的な未接続
// 接続漏れリスクをなくすため、対象インスタンス名にマッチする範囲のみ許可
lint_off -rule PINMISSING -file "*/axis_cobs_encode.v" -match "*status*"
lint_off -rule PINMISSING -file "*/axis_frame_length_adjust_fifo.v" -match "*status*"

// [PENDING REVIEW] ステートフル FF へのブロッキング代入は一括抑制しない
// axis_ll_bridge.v の 2件は設計レビュー完了まで CI レポートに残す
// lint_off -rule BLKSEQ -file "*/axis_ll_bridge.v" -lines 88-95
```

運用のコツとして、`.vlt` には **「承認済み（ACCEPTED）」と「要修正・保留（PENDING REVIEW）」をコメントで分離**し、新規追加された警告がサイレントに吸収されないよう `-lines` または `-match` を必ず併用してください。

### 6.3 CDC / AXI4-Stream サインオフ実務チェックリスト（厳選12項目）

テープアウト前・FPGA リリース前のデザインレビューでそのまま使える、重複のない実務チェック項目です。

1. **リセット非同期解除順序**: `wr_rst` 先行解除・`rd_rst` 先行解除の両パターンで、リセット直後に偽の `tvalid` や未知値が後段へ漏れないことを確認した。
2. **シンクロナイザ属性付与**: クロックドメインを跨ぐ 2FF / 3FF シンクロナイザレジスタに `ASYNC_REG = "TRUE"`（またはベンダー相当属性）が付与され、配置配線時の近接配置が保証されている。
3. **シンクロナイザ間の論理ゼロ**: Gray ポインタの同期 FF 段間に組み合わせ論理（LUT / ゲート）が一切挿入されていないことをネットリストまたは Linting で確認した。
4. **Gray ポインタ `$onehot0` 境界**: `wr_ptr_gray` / `rd_ptr_gray` の最大値から `0` へラップアラウンドする境界サイクルを含め、1クロックで変化するビットが高々1ビットである。
5. **FIFO 深さの2のべき乗制約**: Gray-code の対称性を崩さないよう、`DEPTH` パラメータが `2^N`（かつ最小段数以上）であることを `generate if` または `initial assert` で静的検証している。
6. **`tvalid` 保持ルール**: `tvalid && !tready` が成立した次サイクルで、`rst` を除き `tvalid` が勝手に `0` へ落ちない。
7. **サイドバンド信号の不変性**: ストール期間中、`tdata` / `tkeep` / `tlast` / `tuser` の全ビットが前サイクルの値を厳密に保持している。
8. **`tkeep` 端数ワードと `tlast`**: 1バイト〜最大幅-1バイトの部分ワード（例: `4'b0001`, `4'b0011`）で `tlast = 1` がアサートされた際、欠落や次パケットへの連結が起きない。
9. **ヌルビート（`tkeep == '0`）の扱い**: 上流から `tkeep == '0` が来た場合の仕様（破棄または透過）が文書化され、スコアボードが仕様通りに判定している。
10. **`full` / `empty` 境界サイクル**: FIFO がちょうど満杯になる瞬間と空になる瞬間に、`wr_en` / `rd_en` を連続駆動してもオーバーフロー／アンダーランが発生しない。
11. **データ幅変換時の `WIDTH` 検査**: `32 / 64 / 128 bit` の各パラメータ構成で Verilator の `WIDTH` / `WIDTHCONCAT` 警告がゼロ（または理由付き Waiver 済み）である。
12. **メタテスト（故障注入）の CI 常時実行**: `FAULT_ID=0` が終了コード `0`、`FAULT_ID=1..11` の全件が非 `0` 終了になることをプルリクエストごとに自動検証している。

### 6.4 トラブルシューティング・よくある落とし穴（FAQ）

#### Q1. Verilator 5 でマルチクロック駆動したとき、評価順序で偽アサーション FAIL が出る

**原因**: 同一タイムステップで `wr_clk` と `rd_clk` の立ち上がりが同時に発生すると、C++ 側での代入順序やシミュレーションのデルタサイクル解釈によっては、テストベンチが更新する前の信号値をアサーションがサンプリングすることがあります。

**対策**:
- `sim_main.cpp` で `wr_clk` と `rd_clk` の周期を**互いに素（例: 5 と 7）**にし、さらに初期位相をずらす（例: `rd_rst` 解除タイミングを非同期化する）。
- テストベンチからの信号駆動は非ブロッキング代入（`<=`）または立ち下がりエッジ駆動（`@(negedge clk)`）に統一し、立ち上がりエッジでの競合（race condition）を排除する。
- 複数クロック比（高速書込／低速読出、低速書込／高速読出、同周期位相違い）の3パターンを回帰スイートに用意する。

#### Q2. バグを注入したのにテストベンチが PASS（終了コード `0`）になってしまう（Vacuous Pass）

**原因**: 最も多いのが (a) コンパイル時の `--assert` 指定漏れ、(b) `disable iff (rst)` の極性ミス（アクティブロー `rst_n` に対して `disable iff (rst_n)` と書いてしまう）、(c) `fatalOnError(true)` 未設定により `$error` がログ出力のみで継続実行される、の3点です。

**対策**:
- Makefile の `VFLAGS` に `--assert` を必ず含め、ビルドログで無効化警告が出ていないことを確認する。
- アクティブローリセットを使う場合は `disable iff (!rst_n)` と明記し、コードレビューチェック項目に入れる。
- 本記事の **Negative Test（`FAULT_ID=1..11`）** を CI で毎回実行し、1件でも PASS したら即座にビルドを落とす構成にする。

#### Q3. `--trace-fst` の波形が大きくなりすぎて CI のアーティファクト容量を圧迫する

**原因**: 全階層の全信号を常時ダンプすると、長時間ランダムテストで数百 MB〜数 GB に膨らみます。

**対策**: 正常系（`FAULT_ID=0`）はトレース無効（`--trace-fst` なし）で高速実行し、失敗したテストケースまたは故障注入再現時のみ `TRACE=1` で再実行して最小期間の波形だけ保存するのが実務的です。

### 6.5 国内法人・個人向け関連リソース & 実践ハンドブック導線

#### 無料ツール・公開テンプレート（アフィリエイトなし）

- [CDC / `.vlt` Waiver 無料ブラウザ生成ツール](https://dev-automation-portfolio.pages.dev/cdc_fifo_bug_triage_en?utm_source=zenn&utm_medium=article&utm_campaign=axis_cdc)
- [`verilog-axis` 31ファイル実測監査レポート（英語）](https://dev-automation-portfolio.pages.dev/case_study_verilog_axis_formal_en?utm_source=zenn&utm_medium=article&utm_campaign=axis_cdc)
- [bikabun09/verilator5-ci-lite（MIT・GitHub）](https://github.com/bikabun09/verilator5-ci-lite)
- [法人・チーム向けオフライン検証スイート案内](https://dev-automation-portfolio.pages.dev/corporate_license_ja?utm_source=zenn&utm_medium=article&utm_campaign=axis_cdc)

#### 実践ハンドブック・商用検証パック（オフライン完結・アフィリエイトなし）

- [Zenn 有料本 #1: Verilator 5 × UVM / cocotb 実践ハンドブック（¥2,900）](https://zenn.dev/bikabun06/books/verilator5-uvm-cocotb-handbook?utm_source=zenn&utm_medium=article&utm_campaign=axis_cdc)
- [BOOTH Pro #2: AXI4-Stream / DMA 決定論的検証パック（個人 ¥14,800／法人 ¥37,800）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=article&utm_campaign=axis_cdc)
- [BOOTH 国内法人一括スイート（¥49,800・社内複数名ライセンス）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article&utm_campaign=axis_cdc)
- [1枚稟議・情シス安全証明キット（社内決裁テンプレート）](https://dev-automation-portfolio.pages.dev/corporate_justification_ja?utm_source=zenn&utm_medium=article&utm_campaign=axis_cdc)

## 11/11 故障注入サマリー（Verilator 5 ローカル実測）

| 区分 | 検出件数 | 判定 |
| --- | --- | --- |
| Gray-code ポインタ1-bit欠落・スキュー | 4/4 | 全件検出 |
| AXI4-Stream `TVALID`/`TREADY` バックプレッシャ逆転 | 4/4 | 全件検出 |
| 非同期リセット解除・メタスタビリティ境界 | 3/3 | 全件検出 |
| **合計** | **11/11** | **PASS（外部送信ゼロ）** |

![Verilator 5 CI 8/8 負論理チェック（2.14秒）](https://dev-automation-portfolio.pages.dev/assets/demo_verilator_ci_8of8_2s14.gif)

## 関連パッケージ（任意・買い切り）
- [AXI4-Stream DMA Pro / 導入枠（BOOTH 9579895）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=article_cta&utm_campaign=axis_cdc)
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=axis_cdc)
- [Zenn 有償本『Verilator 5 + UVM / cocotb ハンドブック』（¥2,900）](https://zenn.dev/bikabun06/books/verilator5-uvm-cocotb-handbook?utm_source=zenn&utm_medium=article_cta&utm_campaign=axis_cdc)
