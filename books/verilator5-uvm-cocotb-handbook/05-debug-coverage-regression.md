---
title: "第5章 波形デバッグ・カバレッジ駆動検証・回帰テスト運用"
---

# 第5章 波形デバッグ・カバレッジ駆動検証・回帰テスト運用

テストが「PASS した」だけでは、RTL 検証は完了しません。「たまたま通ったテストが、仕様のどの範囲と回路のどのビットを実際に叩いたのか」を定量化し、穴（カバレッジホール）を潰し、失敗したシードを 1 コマンドで波形再現し、多シード回帰テスト（リグレッション）を数秒〜数分で回し切れる仕組みが揃って初めて、検証環境は「実戦投入可能」になります。

本章では、第 4 章で構築した軽量 UVM テストベンチ（`ch4/`）と `apb_regs.sv` を題材に、Verilator 5.020 の実機で以下 5 点を構築・実測します。

1. **Verilator 5.020 特有のカバレッジ出力の罠**（`--binary` では `.dat` が出ない問題）と汎用ハーネス `main_debug_cov.cpp`
2. `--coverage` / `--coverage-line` / `--coverage-toggle` の使い分けと `.vlt` による対象絞り込み
3. **`verilator_coverage`** によるマージ・ランキング・アノテーション・**実機カバレッジホール発見（CDV）**・lcov 可視化
4. **FST 波形（GTKWave / Surfer）**を使った失敗シード 1 コマンド再現ワークフロー
5. **並列リグレッションマトリクス**（39 ケース実測 0.26 秒）と CI ゲート運用

---

## 5.1 Verilator 5.020 カバレッジ計測の最大の罠と汎用ハーネス

Verilator 5 のドキュメントや新しいバージョンの記事を見て、`--binary --coverage` でビルドし `+verilator+coverage+file+cov.dat` を渡したとき、**Ubuntu 24.04 標準の Verilator 5.020 では以下の 2 つの落とし穴を確実に踏みます**（いずれも本書の実機検証で再現確認済み）。

### 罠 1：`--binary --coverage` で実行しても `coverage.dat` が一切生成されない

Verilator 5.020 が `--binary` で自動生成する `Vtop__main.cpp` は `topp->final(); return 0;` で終了しており、`contextp->coveragep()->write(...)` を呼び出しません。そのため `./obj_cov/Vtop` を実行してもエラーなく完走する一方で、**`coverage.dat` ファイルが 1 バイトも出力されません**。

### 罠 2：`+verilator+coverage+file+<path>` は 5.020 で未実装エラーになる

5.020 のランタイムに `+verilator+coverage+file+cov_base.dat` を渡すと、実測では即座にアボートします。

```text
$ ./obj_cov/Vtb_apb_sva +verilator+coverage+file+cov_base.dat
%Error: COMMAND_LINE:0: Unknown runtime argument: +verilator+coverage+file+cov_base.dat
Aborting...
```

### 実務解：SV コードを一切触らず「カバレッジ＋オンデマンド FST」を両立する 65 行ハーネス

この 2 つの制限を一挙に解決するのが、第 2 章（2.2 節）で紹介した「`--cc --exe --build --timing` ＋ 自前 `main()`」方式です。以下の **`main_debug_cov.cpp`** を 1 つ用意しておけば、既存の SystemVerilog テストベンチ（`ch4/tb_top.sv` や第 6 章の `tb_apb_sva.sv`）を 1 行も書き換えることなく、実行時引数だけで以下を自在に制御できます。

- `+COV_FILE=<path>`：指定したパスへカバレッジ `.dat` を書き出す（並列リグレッションでもファイル衝突ゼロ）
- `+TRACE_FST=<path>`：**指定したときだけ** `VerilatedFstC` を開いて FST 波形をダンプする（通常リグレッションでは波形出力コストゼロ）

```cpp
// main_debug_cov.cpp: Verilator 5.020 (--timing + --coverage + --trace-fst) 汎用ハーネス
//   +COV_FILE=<path>  : 指定時のみカバレッジファイル (.dat) を出力
//   +TRACE_FST=<path> : 指定時のみ FST 波形を出力（通常リグレッションではゼロ負荷）
#include <cstring>
#include <memory>
#include <string>

#include "verilated.h"
#if VM_COVERAGE
#include "verilated_cov.h"
#endif
#if VM_TRACE_FST
#include "verilated_fst_c.h"
#endif

#include TOP_HEADER

static std::string get_plusarg(VerilatedContext* ctx, const char* key_eq) {
    // commandArgsPlusMatch には先頭の '+' を除いたプレフィックスを渡す
    const char* match = ctx->commandArgsPlusMatch(key_eq);
    const std::string full_prefix = std::string("+") + key_eq;
    if (match && std::strncmp(match, full_prefix.c_str(), full_prefix.size()) == 0
        && match[full_prefix.size()] != '\0') {
        return std::string(match + full_prefix.size());
    }
    return {};
}

int main(int argc, char** argv) {
    const auto contextp = std::make_unique<VerilatedContext>();
    contextp->commandArgs(argc, argv);

    const std::string cov_file = get_plusarg(contextp.get(), "COV_FILE=");
    const std::string fst_file = get_plusarg(contextp.get(), "TRACE_FST=");

#if VM_TRACE_FST
    if (!fst_file.empty()) {
        contextp->traceEverOn(true);   // モデル生成前に有効化する必要がある
    }
#endif

    const auto topp = std::make_unique<TOP_CLASS>(contextp.get());

#if VM_TRACE_FST
    std::unique_ptr<VerilatedFstC> tfp;
    if (!fst_file.empty()) {
        tfp = std::make_unique<VerilatedFstC>();
        topp->trace(tfp.get(), 99);
        tfp->open(fst_file.c_str());
    }
#endif

    while (!contextp->gotFinish()) {
        topp->eval();
#if VM_TRACE_FST
        if (tfp) tfp->dump(contextp->time());
#endif
        if (!topp->eventsPending()) break;
        contextp->time(topp->nextTimeSlot());
    }

    topp->final();

#if VM_TRACE_FST
    if (tfp) tfp->close();
#endif
#if VM_COVERAGE
    if (!cov_file.empty()) {
        contextp->coveragep()->write(cov_file.c_str());
    }
#endif
    return 0;
}
```

> **C++ 実装で必ず守る 2 点**:
> 1. `contextp->commandArgsPlusMatch("TRACE_FST=")` には先頭の `'+'` を**付けず**に渡し、返却文字列から `"+TRACE_FST="` を剥がします（先頭に `'+'` を含めると一致せず無音でスキップされます）。
> 2. `contextp->traceEverOn(true)` は**必ず `TOP_CLASS` のコンストラクタより前**に呼び出してください。モデル生成後に呼ぶと波形が開けません。

---

## 5.2 カバレッジオプションと `.vlt` 制御ファイルの設計

Verilator 5.020 のカバレッジ取得フラグは 4 つに分かれています。

| Verilator フラグ | 計測対象 | 実務での使いどころ |
| :--- | :--- | :--- |
| `--coverage-line` | `if` / `else` / `case` / `always` ブロックの到達回数 | まず最初に 100% を目指す基本指標（コード到達率） |
| `--coverage-toggle` | ポート・内部信号の各ビットの `0→1`・`1→0` 遷移 | バス幅の一部ビット固定漏れ・未使用ビット検出に極めて有効 |
| `--coverage-user` | SVA の `cover property`（第 6 章） | 仕様シナリオ（B2B 転送・エラー応答等）の機能カバレッジ |
| `--coverage` | 上記 3 つすべてを一括有効化 | ブロック検証のリグレッション標準（小〜中規模 RTL） |

### テストベンチを除外する Verilator 制御ファイル（`cov_dut_only.vlt`）

何も指定せずに `--coverage` を付けると、`tb_top.sv` や `apb_tb_pkg.sv` 内のエラー報告パス（`tb_report::error` など、正常系テストでは 0 回の行）まで母数に含まれてしまい、全体のカバレッジ率が大きく目減りします。

Verilator の制御ファイル（`.vlt`）をソース列の先頭へ渡すことで、RTL 本体を汚さずにテストベンチ側を除外できます。

```systemverilog
`verilator_config
// テストベンチをカバレッジ集計対象から除外する
coverage_off -file "*/ch4/*"
coverage_off -file "*verilated_std.sv"
```

> **実測で判明した注意点**: `coverage_off -file "*/ch4/*"` によって `apb_if.sv`・`apb_tb_pkg.sv`・`tb_top.sv` は完全に除外されますが、`mailbox` や `semaphore` を使用した際に Verilator が暗黙インクルードする `/usr/share/verilator/include/verilated_std.sv`（全 62 行中 9 行のみヒット = `14.5%`）は 5.020 では `.dat` に残ります。そのため、CI の合否ゲートでは全体の `Total coverage` ではなく、後述する **lcov `.info` の RTL ファイル単位（`SF:../ch2/apb_regs.sv`）** で判定するのが実務の正解です。

---

## 5.3 実機カバレッジ取得・マージ・ランキング・ホール解析

`ch4/` の軽量 UVM テストベンチを `main_debug_cov.cpp` でビルドし、有向テスト 1 本＋ランダムテスト 3 シードを実行・集計した実測ログを示します。

### 1. ビルドと個別カバレッジ取得（実測ログ）

```bash
verilator --cc --exe --build --timing -j 0 --coverage --assert \
  --x-initial unique --x-assign unique \
  -Wall -Wno-DECLFILENAME -Wno-UNUSEDSIGNAL -Wno-UNDRIVEN \
  -CFLAGS '-Wno-subobject-linkage -DTOP_HEADER=\"Vtb_top.h\" -DTOP_CLASS=Vtb_top' \
  --top-module tb_top -Mdir obj_ch4_cov \
  ../ch2/apb_regs.sv ../ch4/apb_if.sv ../ch4/apb_tb_pkg.sv ../ch4/tb_top.sv main_debug_cov.cpp

./obj_ch4_cov/Vtb_top +TEST=directed +COV_FILE=cov_directed.dat
./obj_ch4_cov/Vtb_top +TEST=random +verilator+seed+1 +COV_FILE=cov_rand1.dat
./obj_ch4_cov/Vtb_top +TEST=random +verilator+seed+2 +COV_FILE=cov_rand2.dat
./obj_ch4_cov/Vtb_top +TEST=random +verilator+seed+3 +COV_FILE=cov_rand3.dat
```

```text
real=2.84s user=9.63s sys=0.60s
[26000] INFO  TEST   start: directed
[385000] INFO  SCB    checked=9 (WR=4 RD=4 SLVERR=1)
[PASS] test=directed
[26000] INFO  TEST   start: random
[8025000] INFO  SCB    checked=200 (WR=80 RD=86 SLVERR=34)
[PASS] test=random
[26000] INFO  TEST   start: random
[8025000] INFO  SCB    checked=200 (WR=83 RD=89 SLVERR=28)
[PASS] test=random
[26000] INFO  TEST   start: random
[8025000] INFO  SCB    checked=200 (WR=89 RD=85 SLVERR=26)
[PASS] test=random

-rw-rw-r-- 1 hiro hiro 39K cov_directed.dat
-rw-rw-r-- 1 hiro hiro 40K cov_rand1.dat
-rw-rw-r-- 1 hiro hiro 40K cov_rand2.dat
-rw-rw-r-- 1 hiro hiro 40K cov_rand3.dat
```

### 2. テスト貢献度ランキング（`verilator_coverage --rank`）とマージ

複数テストを実行したら、まず **`--rank`** で「どのテストがどれだけ新規カバレッジポイントを稼いだか」を可視化し、続いて **`--write`** でマージ、`--annotate`** と **`--write-info`** でレポートを出力します。

```bash
verilator_coverage --rank cov_directed.dat cov_rand1.dat cov_rand2.dat cov_rand3.dat
verilator_coverage --write merged.dat cov_directed.dat cov_rand1.dat cov_rand2.dat cov_rand3.dat
verilator_coverage --annotate ann_dir    --annotate-all --annotate-min 1 cov_directed.dat
verilator_coverage --annotate ann_merged --annotate-all --annotate-min 1 merged.dat
verilator_coverage --write-info merged.info merged.dat
```

**実測出力**:

```text
=== RANK ===
Tests:
  Covered,     Rank,  RankPts,  Filename
      192,        2,        6,  "cov_directed.dat"
      351,        1,      351,  "cov_rand1.dat"
      351,        0,        0,  "cov_rand2.dat"
      351,        0,        0,  "cov_rand3.dat"

=== MERGE & ANNOTATE ===
Total coverage (137/223) 61.00%
See lines with '%00' in ann_dir
Total coverage (151/223) 67.00%
See lines with '%00' in ann_merged
```

`--rank` の見方は現場で非常に重宝します。

- `cov_rand1.dat` が単体で 351 ポイントをカバーし **Rank 1（RankPts=351）**。
- `cov_directed.dat` は総数 192 ながら、ランダムでは踏まなかった 6 ポイントを上乗せしたため **Rank 2（RankPts=6）**。
- `cov_rand2.dat` / `cov_rand3.dat` はすでに到達済みの 351 ポイントしか踏んでおらず **Rank 0（RankPts=0）**。

PR ごとの高速スモークテストでは「Rank > 0 のテスト集合だけ」を抽出すれば、**カバレッジを 1% も落とさずに実行時間を最小化**できます（一方、ランダムデータ組合せバグを拾うための多シードは夜間リグレッションに残します）。

### 3. アノテーション比較：有向テスト単体 vs マージ後（`apb_regs.sv` 実測）

有向テスト単体（`ann_dir/apb_regs.sv`）と、ランダムをマージした結果（`ann_merged/apb_regs.sv`）の差分を確認すると、ランダム検証が何の穴を埋めたかが一目瞭然になります。

```text
// --- ann_dir/apb_regs.sv（有向テスト 9 転送のみ）抜粋 ---
 000001   input  logic [31:0]       pwdata,
%000000   output logic [31:0]       prdata,      // ← 固定パターン 0xC0DE_000x のため一部ビット未トグル！
 000018   output logic              pready,
 000002   output logic              pslverr
%000000   logic [31:0]      regs [NREGS];        // ← 同じく一部ビット未トグル！
%000000   logic [3:0]       wcnt;                // ← 未トグルビットあり
```

```text
// --- ann_merged/apb_regs.sv（有向 + ランダム 3 シードをマージ後）抜粋 ---
 000263   input  logic [31:0]       pwdata,
 000156   output logic [31:0]       prdata,      // ← 全 32 bit が 0↔1 トグル完了！
 001218   output logic              pready,
 000178   output logic              pslverr
 000021   logic [31:0]      regs [NREGS];        // ← 全 4 レジスタ × 32 bit トグル完了！
%000000   logic [3:0]       wcnt;                // ← まだ '%000000' が残っている！
```

### 4. `--annotate-points` による実機カバレッジホール発見（CDV の真骨頂）

さらに `cov_dut_only.vlt` を適用して **`verilator_coverage --annotate-points`** を実行すると、信号の**どのビット**が未到達なのかまで掘り下げられます。実際に `ch4/` のテストに対して出力された結果が以下です。

```text
// --- ann_dut_merged/apb_regs.sv（--annotate-points 実測抜粋）---
 000031   input  logic [ADDR_W-1:0] paddr,
-000000  point: comment=paddr[0]
-000000  point: comment=paddr[1]
+000095  point: comment=paddr[2]
+000091  point: comment=paddr[3]
+000031  point: comment=paddr[4]
+000051  point: comment=paddr[5]
+000051  point: comment=paddr[6]
+000051  point: comment=paddr[7]
...
%000000   logic [3:0]       wcnt;
+000418  point: comment=wcnt[0]
-000000  point: comment=wcnt[1]
-000000  point: comment=wcnt[2]
-000000  point: comment=wcnt[3]
```

**ここで 2 つの現実的な検証ホールが鮮やかに露呈しました**：

1. **`paddr[0]`, `paddr[1]` が `-000000`（テストベンチ側の制約漏れ）**:
   第 4 章の `apb_txn::post_randomize()` で `addr[1:0] = 2'b00;` と無条件固定していたため、**非 4 バイトアラインアクセス時の `PSLVERR` 経路が 1 回も叩かれていなかった**のです。まさに第 4 章 4.5 節で示した `apb_unaligned_txn` を追加して潰すべき本物の検証ホールです。
2. **`wcnt[3:1]` が `-000000`（パラメータ依存の構造的未到達）**:
   `tb_top.sv` は `WAIT_CYCLES(1)` でインスタンス化しているため、`wcnt` は `0 ↔ 1` しか遷移せず上位 3 bit は物理的に到達不能です。これに対しては「`WAIT_CYCLES=8` 等の別構成テストをマージする」か、「当該構成の仕様上不要として Waiver（正当な除外）を記録する」判断を下します。

> **【超重要・実測で発見した罠】`+verilator+rand+reset+1/2` によるトグルカバレッジ偽装**
> 後述の 39 ケースリグレッションで `+verilator+rand+reset+1` や `+verilator+rand+reset+2` を混ぜてマージしたところ、本来トグルしていないはずの **`paddr[1:0]` が `000020`、`wcnt[3:1]` が `000025` に化けて `apb_regs.sv` が見かけ上 `27/27 (100.0%)` になってしまいました**。原因は、時刻 `t=0` の未初期化ランダム値から `!presetn` で `0` にリセットされる瞬間の `1→0` 遷移を Verilator がトグルとしてカウントしたためです。
> **現場の鉄則**: `+verilator+rand+reset+1/2` はリセット漏れバグ炙り出し専用とし、**カバレッジサインオフ用の `.dat` 集計は必ず `+verilator+rand+reset+0` のランだけでマージする**運用にしてください。

### 5. lcov `.info` 出力と HTML / CI ゲート連携

`verilator_coverage --write-info merged.info merged.dat` で生成したファイルは標準の lcov 形式です。

- ローカルで HTML レポートを見たい場合：`sudo apt-get install lcov` の上で `genhtml merged.info -o html_cov` を実行すれば、ブラウザで色分けされたソースコード別カバレッジ表が開けます。
- CI で RTL ファイル単位のカバレッジ閾値を自動ゲートしたい場合、`verilated_std.sv` のノイズを除外する次の 20 行スクリプトをパイプライン末尾に組み込みます。

```python
#!/usr/bin/env python3
"""merged.info から RTL 対象ファイルのみ抽出し、閾値未満なら非ゼロ終了する CI ゲート"""
import sys

info_path = sys.argv[1]
rtl_prefix = sys.argv[2]      # 例: "../ch2/"
min_pct = float(sys.argv[3])  # 例: 95.0

cur, stats = None, {}
for raw in open(info_path):
    line = raw.strip()
    if line.startswith("SF:"):
        cur = line[3:]
        stats[cur] = [0, 0]
    elif line.startswith("DA:") and cur is not None:
        _, cnt = line[3:].split(",")
        stats[cur][1] += 1
        if int(cnt) > 0:
            stats[cur][0] += 1

failed = False
for path, (hit, tot) in stats.items():
    pct = 100.0 * hit / tot if tot else 100.0
    print(f"  {path}: {hit}/{tot} ({pct:.1f}%)")
    if rtl_prefix in path and pct < min_pct:
        failed = True

sys.exit(1 if failed else 0)
```

**実測出力（`merged.info` に対して実行）**:

```text
=== merged.info ===
  ../ch2/apb_regs.sv: 26/27 (96.3%)
  ../ch4/apb_if.sv: 26/26 (100.0%)
  ../ch4/apb_tb_pkg.sv: 75/92 (81.5%)
  ../ch4/tb_top.sv: 15/16 (93.8%)
  /usr/share/verilator/include/verilated_std.sv: 9/62 (14.5%)
```

このようにファイル単位で分解することで、`verilated_std.sv (14.5%)` や TB のエラー処理行に惑わされず、`apb_regs.sv` の実測カバレッジ **`26/27 (96.3%)`** を正確に監視できます。

---

## 5.4 FST 波形デバッグ（GTKWave / Surfer）と失敗シード再現手順

多シードリグレッションで 1 本だけ FAIL が出たとき、プロの検証エンジニアが最優先で行うのは「**最小コストで同一バグを FST 波形付きで再現する**」ことです。

### ステップ 1：失敗ログから再現パラメータを特定する

リグレッションスクリプトは、必ず各ログの先頭またはジョブ一覧に以下の 4 要素を残す設計にします。

1. ビルド識別子（`git rev-parse --short HEAD` + Verilator バージョン + DUT パラメータ）
2. テスト名（`+TEST=random`）
3. 乱数シード（`+verilator+seed+42`）
4. 2-state 初期値モード（`+verilator+rand+reset+2`）

### ステップ 2：同一バイナリに `+TRACE_FST=...` を足すだけで 1 コマンド再現

`main_debug_cov.cpp` は `--trace-fst --trace-structs` 付きでビルド済み（通常実行時は `tfp == nullptr` でゼロ負荷）なので、**リビルド一切なし**でそのまま波形を採取できます。

```bash
./obj_dbg_cov/Vtb_top +TEST=random +verilator+seed+42 +verilator+rand+reset+2 \
  +TRACE_FST=repro_seed42.fst +COV_FILE=repro_seed42.dat
ls -lh repro_seed42.fst repro_seed42.dat
```

**実測出力**:

```text
[26000] INFO  TEST   start: random
[8025000] INFO  SCB    checked=200 (WR=80 RD=90 SLVERR=30)
[PASS] test=random
- ../ch4/tb_top.sv:52: Verilog $finish
-rw-rw-r-- 1 hiro hiro  26K repro_seed42.dat
-rw-rw-r-- 1 hiro hiro 3.7K repro_seed42.fst
```

200 トランザクション（8.025 us）の全階層・全構造体込み FST 波形がわずか **3.7 KB** で出力されます。

### ステップ 3：GTKWave と Surfer の使い分け・実務テクニック

| ビューア | 特徴 | 実務での推奨用途 |
| :--- | :--- | :--- |
| **GTKWave** (`gtkwave repro_seed42.fst view.gtkw`) | Linux 標準パッケージで即導入可能、`.gtkw` 信号配置ファイルの共有実績が豊富 | チーム共有のデバッグビュー定義（`gtkwave` セーブファイルをリポジトリに同梱） |
| **Surfer** (`surfer repro_seed42.fst` / VS Code 拡張 / Web 版) | Rust 製の高速モダン波形ビューア。巨大 FST の描画・キーボード操作・WASM 動作が高速 | 数百 MB 級の SoC FST 解析、CI アーティファクトのブラウザ即時確認、リモート SSH 開発 |

#### 波形解析を 5 倍速くする 4 つの習慣

1. **エラー時刻へ一発ジャンプ**: `tb_report::error()` が出力する `[8025000]`（ps 単位）をビューアのタイムジャンプ欄へ直接入力し、前後 5 サイクルだけを拡大する。
2. **信号グループを 3 層で固定し `.gtkw` へ保存**:
   - Group 1（Control）: `pclk`, `presetn`, `psel`, `penable`, `pready`, `pslverr`
   - Group 2（Data/Addr）: `pwrite`, `paddr[7:0]`, `pwdata[31:0]`, `prdata[31:0]`
   - Group 3（DUT Internal）: `dut.wcnt[3:0]`, `dut.addr_ok`, `dut.idx[1:0]`, `dut.regs[0..3]`
3. **「駆動エッジ」と「サンプルエッジ」を並べて確認**: `apb_if.sv` は `posedge + 1ns` 駆動、DUT `always_ff` は `posedge` 確定なので、不整合が起きたサイクルの **直前の `posedge`** で `paddr` / `pready` が確定していたかを必ず見る。
4. **構造体・enum は `--trace-structs` を常時 ON**: FSM の状態名や packed struct のフィールド名が波形で展開表示され、ビットスライスを目視デコードする無駄が消える。

---

## 5.5 並列リグレッションマトリクス設計と実測ベンチマーク

単一ビルドバイナリ（`Vtb_top`）を複数コアへ並列投入し、**「全シード × 3 種類の 2-state 初期化モード（`rand+reset+0/1/2`）」**を一気に回してカバレッジマージまで自動化する実務スクリプト `run_regress.sh` を示します。

### 並列リグレッションスクリプト：`run_regress.sh`（実機検証済み全コード）

```bash
#!/usr/bin/env bash
set -euo pipefail

BIN="${1:-./obj_dbg_cov/Vtb_top}"
JOBS="${JOBS:-8}"
OUT_DIR="${OUT_DIR:-regress_out}"
SEEDS=(1 2 3 4 5 6 7 8 9 10 11 12)
RESET_MODES=(0 1 2)

rm -rf "$OUT_DIR"
mkdir -p "$OUT_DIR/logs" "$OUT_DIR/cov"

# ジョブリスト生成: directed x3 (reset 0/1/2) + random x12 seeds x3 (reset 0/1/2) = 39 ケース
JOB_LIST="$OUT_DIR/jobs.txt"
: > "$JOB_LIST"
for rm_mode in "${RESET_MODES[@]}"; do
  printf 'directed_r%d +TEST=directed +verilator+rand+reset+%d\n' "$rm_mode" "$rm_mode" >> "$JOB_LIST"
done
for s in "${SEEDS[@]}"; do
  for rm_mode in "${RESET_MODES[@]}"; do
    printf 'random_s%02d_r%d +TEST=random +verilator+seed+%d +verilator+rand+reset+%d\n' \
      "$s" "$rm_mode" "$s" "$rm_mode" >> "$JOB_LIST"
  done
done

run_one() {
  local line="$1"
  local name args
  name="${line%% *}"
  args="${line#* }"
  local log="$OUT_DIR/logs/${name}.log"
  local cov="$OUT_DIR/cov/${name}.dat"
  if $BIN $args "+COV_FILE=${cov}" > "$log" 2>&1; then
    printf 'PASS %s\n' "$name"
  else
    printf 'FAIL %s (log=%s)\n' "$name" "$log"
    return 1
  fi
}
export -f run_one
export BIN OUT_DIR

echo "Running $(wc -l < "$JOB_LIST") cases with JOBS=${JOBS} ..."
xargs -P "$JOBS" -I {} bash -c 'run_one "$1"' _ {} < "$JOB_LIST" | tee "$OUT_DIR/summary.txt"

PASS_CNT=$(grep -c '^PASS ' "$OUT_DIR/summary.txt" || true)
FAIL_CNT=$(grep -c '^FAIL ' "$OUT_DIR/summary.txt" || true)
echo "=== Summary: PASS=${PASS_CNT} FAIL=${FAIL_CNT} ==="

# ※ サインオフ用トグルカバレッジは *_r0.dat のみでマージするのが推奨（5.3 節参照）
verilator_coverage --write "$OUT_DIR/merged.dat" "$OUT_DIR"/cov/*.dat
verilator_coverage --annotate "$OUT_DIR/annotated" --annotate-all --annotate-min 1 "$OUT_DIR/merged.dat"
verilator_coverage --write-info "$OUT_DIR/merged.info" "$OUT_DIR/merged.dat"
```

### 実測ベンチマーク（39 ケース・総計 7,227 APB 転送 + マージ + アノテーション）

```bash
# 並列実行（JOBS=8）
/usr/bin/time -f "par8_real=%es" env JOBS=8 OUT_DIR=regress_par8 ./run_regress.sh ./obj_dbg_cov/Vtb_top

# 直列実行（JOBS=1）
/usr/bin/time -f "ser1_real=%es" env JOBS=1 OUT_DIR=regress_ser1 ./run_regress.sh ./obj_dbg_cov/Vtb_top
```

| 実行条件 | 並列度（`JOBS`） | 総ケース数 / 総転送数 | 結果 | 実測経過時間（マージ・アノテーション込み） |
| :--- | :---: | :---: | :---: | :---: |
| 直列リグレッション | `1` | 39 ケース / 7,227 転送 | `PASS=39 FAIL=0` | **`0.60 s`** |
| 並列リグレッション | `8` | 39 ケース / 7,227 転送 | `PASS=39 FAIL=0` | **`0.26 s`**（**2.3 倍高速**） |

```text
Running 39 cases with JOBS=8 ...
PASS directed_r0
PASS directed_r1
...
PASS random_s12_r1
=== Summary: PASS=39 FAIL=0 ===
Total coverage (36/89) 40.00%
See lines with '%00' in regress_par8/annotated
par8_real=0.26s
```

ビルド済みバイナリの起動とカバレッジマージまで含めて **39 シード構成が 0.26 秒**で完走します。ライセンス制約のある商用シミュレータでは 8 並列を回すだけで 8 シートを消費しますが、Verilator 5 なら 16 コア〜64 コアの CI ランナーで数百シードを一気に並列投入してもコストはゼロです。

### 実務でそのまま使える 3 層リグレッションマトリクス運用基準

| ティア | トリガ | 実行内容 | カバレッジ / 波形ポリシー | 目安時間 |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: PR Gate** | 全 Pull Request | Lint（`-Wall`）＋ `--rank` 上位テスト ＋ 固定 3 シード × `reset=0/1/2` | カバレッジ最小限、**FAIL 時のみ `+TRACE_FST` で自動再実行し波形回収** | 1〜3 分以内 |
| **Tier 2: Nightly** | 毎日深夜 cron | 全パラメータ（`WAIT_CYCLES` 等）× 50〜200 シード並列 ＋ `--coverage` マージ | `rand+reset+0` のみマージし RTL ライン/トグル率を日次トレンド記録 | 10〜30 分 |
| **Tier 3: Release / Sign-off** | テープアウト・FPGA 出荷前 | Nightly 全項目 ＋ 商用 4-state シミュレータ（X 伝播・SDF・フル SVA） | ライン 100% / トグル・機能カバレッジ Waiver 承認完了 | 数時間〜一晩 |

---

## 5.6 本章のまとめ

- Verilator 5.020 の `--binary --coverage` は `.dat` を自動出力せず `+verilator+coverage+file+` も未対応のため、**`main_debug_cov.cpp`**（`+COV_FILE=` / `+TRACE_FST=` 対応）をプロジェクト共通ハーネスとして持つのが実務の決定版である。
- **`verilator_coverage --rank`** で冗長なテストを特定し、**`--annotate-points`** でビット単位のカバレッジホール（例：`ch4` の `paddr[1:0]` 未到達）を確実に炙り出せる。
- `+verilator+rand+reset+1/2` による時刻 0 のトグル偽装を避けるため、**バグ検出（全リセットモード）とカバレッジサインオフ（`rand+reset+0` のみ）を明確に分離**する。
- `xargs -P` による並列リグレッションなら 39 ケース・7,227 転送＋マージまで **0.26 秒**で完走し、失敗時のみ `+TRACE_FST` を付けて数 KB の FST 波形を 1 コマンドで再現できる。

最終章（第 6 章）では、仕様違反をサイクル単位で即座に捕獲する **Verilator 5.020 対応 SVA（SystemVerilog Assertions）サブセット**の全 29 構文実測一覧と、`bind` による非侵襲 APB3 プロトコルチェッカ、そしてチーム導入・シフトレフト運用の実戦チェックリストを総括します。
