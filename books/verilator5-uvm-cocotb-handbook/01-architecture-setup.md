---
title: "第1章 Verilator 5 の現在地と検証アーキテクチャ設計・環境構築"
free: true
---

# 第1章 Verilator 5 の現在地と検証アーキテクチャ設計・環境構築

半導体・FPGA 開発の現場で RTL 検証を回すとき、エンジニアが最初にぶつかる壁は「回路の複雑さ」ではなく**商用シミュレータのライセンス本数と実行スループット**です。PR（Pull Request）ごとに 10 シードのランダムリグレッションを回したいのに、フローティングライセンスが 2 シートしかなく CI キューが詰まる、あるいはローカルでの小さな修正確認のたびにライセンス待ちが発生する――こうしたボトルネックは、設計品質だけでなく開発速度を直接削ります。

本書は、**Verilator 5（本書の全コードは Ubuntu 24.04 + Verilator 5.020 + cocotb 1.9.2 + pytest 9.2.0 で実機検証済み）**を核に、SystemVerilog テストベンチ・DPI-C・Python（cocotb / pytest）・軽量 UVM 設計・SVA／カバレッジを組み合わせて、**現場でそのまま運用できる高速・ゼロライセンス検証基盤**を構築するための実務ハンドブックです。

本章（無料公開パート）では、Verilator 5 を実務投入する前に必ず押さえるべき以下 4 点を、実機コマンドと実測ログ付きで整理します。

1. 商用シミュレータとの現実的な役割分担（置き換えられる領域・残すべき領域）
2. Verilator 5 の `--timing` と `--binary` の内部動作
3. **2-state シミュレーション境界**（X 伝播・4-state の罠と再現可能な回避策）
4. 環境構築・一括チェックスクリプト・最小スモークテスト（`-Wall` の落とし穴含む）

---

## 1.1 商用シミュレータのライセンス課題と OSS 検証の現実解

Verilator 導入で失敗する典型パターンは、「商用シミュレータ（VCS / Xcelium / Questa）を 100% 置き換える」と宣言してしまい、後半で 4-state X 伝播やフル UVM・複雑な SVA シーケンスの非対応に突き当たって頓挫するケースです。

実務で成果を出すチームは、**「日常の 90% の検証ループ（Lint・単体/ブロック機能検証・PR ごとの CI・多シードランダム・ファームウェア協調検証）を Verilator 5 に移し、商用ツールはサインオフ専用に温存する」**ハイブリッド構成を採ります。

| 検証フェーズ / 要求事項 | Verilator 5（5.020 実測ベース） | 商用シミュレータ（VCS / Xcelium / Questa） | 実務での推奨担当 |
| :--- | :--- | :--- | :--- |
| RTL 静的解析（Lint） | `--lint-only -Wall` が数十 ms で完了 | 高機能だがライセンス消費 | **Verilator（全コミット）** |
| ブロック単体・有向/ランダム機能検証 | C++ コンパイル実行で超高速・並列 CI し放題 | ライセンス上限が並列数の壁になる | **Verilator + cocotb / SV TB** |
| SoC・ファームウェア協調検証 | サイクル高速実行・DPI-C 連携が容易 | 実行速度・コスト面で不利 | **Verilator（--cc / DPI-C）** |
| 制約ランダム（SV `constraint` ソルバ） | 5.020 は `constraint` 非対応（`CONSTRAINTIGN`） | 完全対応 | **Python（cocotb）または `post_randomize()`** |
| アサーション（SVA） | `\|->` / `\|=>` / `$past` / `cover` 等は動作、`##N` 等は非対応 | IEEE 1800 フル対応 | **Verilator（基本プロトコル）+ 商用（複雑時相）** |
| 4-state X 伝播 / ゲートレベル SDF | **2-state 専用（X/Z 伝播なし・SDF 非対応）** | 完全対応 | **商用シミュレータ（サインオフ必須）** |

この線引きを最初にプロジェクト方針として明文化しておけば、「Verilator でできること」を最大限に活かしつつ、テープアウトや FPGA リリース前のリスクをゼロにできます。

---

## 1.2 Verilator 5 の `--timing` と `--binary` で何が変わったか

Verilator 4 までは、クロック生成（`always #5 clk = ~clk;`）や遅延制御（`#10`, `@(posedge clk)`）を SystemVerilog 側に書けず、すべてのテストベンチに C++ の `main()` とクロック駆動ループを手書きする必要がありました。

Verilator 5 では C++20 コルーチン（コンパイル時に `-fcoroutines` が自動付与される）を用いたイベントスケジューラ（`verilated_timing.cpp`）が導入され、**`--timing` と `--binary`** を指定するだけで、SystemVerilog で書いたテストベンチをそのまま実行バイナリへビルドできます。

```mermaid
flowchart LR
    SV["RTL + SV Testbench\n(apb_regs.sv / tb.sv)"] --> V["verilator --binary --timing"]
    V --> CPP["C++20 生成コード\n+ verilated_timing.cpp\n+ 自動生成 main()"]
    CPP --> CXX["g++ -fcoroutines -Os\n(make -j で並列ビルド)"]
    CXX --> BIN["実行バイナリ\n./obj_dir/Vtop"]
    BIN --> OUT["PASS/FAIL 判定\n+ VCD/FST 波形出力"]
```

実務上、Verilator 5 の起動モードは次の 3 つを使い分けます（詳細は第 2 章・第 3 章で実測比較します）。

1. **`--binary --timing`（SV 主導）**: `main()` を自動生成。クロック生成・`task`・`fork...join` を SV で完結させたいブロック検証に最適。
2. **`--cc --exe --build`（C++ 主導、`--timing` あり/なし）**: 自前 `main()` からサイクル単位に制御したい場合や、既存 C++ モデル／シミュレータへ組み込む場合に使用。
3. **cocotb + VPI 連携（Python 主導）**: `verilator --cc --exe --vpi --public-flat-rw` を cocotb が内部呼び出しし、Python 非同期コルーチンから DUT を駆動。

---

## 1.3 2-state シミュレーション境界：X 伝播・4-state の罠と実務回避策

Verilator を使う上で**最も危険で、かつ見落とされやすい仕様**が「内部的には完全な 2-state（`0` と `1` のみ）シミュレータである」という点です。SystemVerilog で `logic` 型（4-state 型）を宣言しても、Verilator は X や Z の状態を保持しません。

### 罠 1：`=== 1'bx` チェックは絶対に発火しない

4-state シミュレータのテストベンチから移行するとき、`if (dout === 1'bx) $fatal(...);` のような X 検出ロジックを残しがちですが、Verilator では `dout` が常に 0 か 1 に丸められるため、この条件は**常に偽**になります。

### 罠 2：リセット漏れバグがデフォルト設定（0 初期化）に隠れる

さらに深刻なのが「リセット条件にレジスタ初期化を入れ忘れたバグ」です。Verilator のデフォルト（`--x-initial 0` 相当）では未初期化レジスタが `0` で立ち上がるため、仕様上のリセット値が `0` のレジスタだと**リセット漏れバグが 100% 見逃されます**。

これを実機（Verilator 5.020）で再現したテストコードが以下です。

```systemverilog
`timescale 1ns/1ps
module x_trap;
  logic clk = 1'b0;
  logic rst_n = 1'b0;
  logic uninit_reg;        // リセット漏れレジスタ
  logic [7:0] uninit_bus;

  initial forever #5 clk = ~clk;

  // リセット条件に uninit_reg / uninit_bus の初期化を入れ忘れたバグを模擬
  always_ff @(posedge clk) begin
    if (!rst_n) begin
      uninit_bus <= uninit_bus; // 自己保持（リセット値未設定）
    end else begin
      uninit_reg <= uninit_reg;
      uninit_bus <= uninit_bus + 8'd1;
    end
  end

  initial begin
    repeat (2) @(posedge clk);
    rst_n = 1'b1;
    @(posedge clk);
    #1;
    $display("uninit_reg=%0b uninit_bus=0x%02h (x_eq=%0b)",
             uninit_reg, uninit_bus, (uninit_reg === 1'bx));
    $finish;
  end
endmodule
```

ここで重要な落とし穴がもう一つあります。**ビルド時に `--x-initial unique --x-assign unique` を付けただけでは、実行時の初期値はまだ `0` のまま**です。実行時に **`+verilator+rand+reset+<0|1|2>`** を渡して初めて、オール 0／オール 1／シード依存ランダム初期化が切り替わります。

実際に Verilator 5.020 でビルドし、引数を変えて実行した実測ログが以下です。

```bash
# 0 固定初期化ビルド
verilator --binary --timing -j 0 -Mdir obj_x0 --x-initial 0 --x-assign 0 x_trap.sv
# 実行時ランダム初期化対応ビルド
verilator --binary --timing -j 0 -Mdir obj_xu --x-initial unique --x-assign unique x_trap.sv
```

```text
-- x-initial 0:
uninit_reg=0 uninit_bus=0x02 (x_eq=0)
- x_trap.sv:28: Verilog $finish

-- x-initial unique (引数なし = rand+reset+0 と同等):
uninit_reg=0 uninit_bus=0x02 (x_eq=0)
- x_trap.sv:28: Verilog $finish

-- x-initial unique (+verilator+rand+reset+1):
uninit_reg=1 uninit_bus=0x01 (x_eq=0)
- x_trap.sv:28: Verilog $finish

-- x-initial unique (+verilator+rand+reset+2 +verilator+seed+1):
uninit_reg=1 uninit_bus=0x41 (x_eq=0)
- x_trap.sv:28: Verilog $finish

-- x-initial unique (+verilator+rand+reset+2 +verilator+seed+2):
uninit_reg=1 uninit_bus=0x62 (x_eq=0)
- x_trap.sv:28: Verilog $finish

-- x-initial unique (+verilator+rand+reset+2 +verilator+seed+3):
uninit_reg=1 uninit_bus=0x82 (x_eq=0)
- x_trap.sv:28: Verilog $finish
```

注目すべき実測ポイントが 3 つあります。

1. すべてのパターンで `x_eq=0` であり、Verilator では `=== 1'bx` による検出は一切機能しない。
2. `--x-initial unique` だけでは引数なしで `uninit_reg=0` のまま隠蔽される。
3. **`+verilator+rand+reset+1`（全 1 初期化）や `+verilator+rand+reset+2 +verilator+seed+<N>`（ランダム初期化）** を回すことで、`uninit_reg=1` や `uninit_bus=0x41 / 0x62 / 0x82` とシードごとに値が暴れ、リセット漏れバグを確実に FAIL へ叩き落とせる。

### 実務で定着させる 2-state 防衛チェックリスト

- ビルドフラグには常に `--x-initial unique --x-assign unique` を入れる（`Makefile` の標準 `VFLAGS` に固定する）。
- CI のスモークテストでは、同一バイナリに対して最低でも **`+verilator+rand+reset+0`・`+verilator+rand+reset+1`・`+verilator+rand+reset+2 +verilator+seed+<複数>`** の 3 パターンを実行する（リビルド不要でランタイム引数だけで切り替えられるのが最大の利点）。
- 未定義の X 最適化に依存する `casez` / `casex` は使わず、`unique case` + `--assert` で明示的に検証する。
- トライステート（`inout` / `1'bz`）を含むパッド階層や非同期リセット解除（CDC）の X 伝播は、Verilator の責務外として明確に分離し、サインオフ用 4-state シミュレータまたは CDC 静的解析ツールで閉じる。

---

## 1.4 環境構築と前提バージョン確認スクリプト

本書では Ubuntu 24.04 LTS（Linux 64bit / 16 コア環境）をベースに、APT パッケージの Verilator 5.020 と Python 仮想環境（venv）上の cocotb 1.9.2 / pytest 9.2.0 を使用しています。

### パッケージインストール手順（Ubuntu 24.04）

```bash
sudo apt-get update
sudo apt-get install -y \
  verilator g++ make python3 python3-venv python3-dev \
  gtkwave ccache zlib1g-dev

# cocotb / pytest 用の隔離仮想環境
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "cocotb==1.9.2" "pytest==9.2.0"
```

> **補足（バージョン固定の重要性）**: Verilator はマイナーバージョン間（例: 5.020 と 5.028）で警告コードや SVA/ランダム化対応状況が変わります。また cocotb 2.0 系ではランナーモジュールのインポートパスが変更されるため、チーム開発や CI では必ずバージョンを固定し、起動前に確認スクリプトを走らせてください。

### 環境一括チェックスクリプト（`ch1/check_env.sh`）

以下は、検証チーム全員と CI ランナーで最初に実行する前提確認スクリプトです。

```bash
#!/usr/bin/env bash
# 検証環境の前提バージョンを一括確認するスクリプト
set -u

check() {
  local name="$1"; shift
  if command -v "$name" >/dev/null 2>&1; then
    printf '%-10s : %s\n' "$name" "$("$@" 2>&1 | head -n 1)"
  else
    printf '%-10s : NOT FOUND\n' "$name"
  fi
}

check verilator verilator --version
check g++       g++ --version
check make      make --version
check python3   python3 --version
check gtkwave   gtkwave --version

if python3 -c "import cocotb" >/dev/null 2>&1; then
  printf '%-10s : %s\n' cocotb "$(python3 -c 'import cocotb; print(cocotb.__version__)')"
else
  printf '%-10s : NOT FOUND (pip install "cocotb==1.9.2")\n' cocotb
fi
```

### 実測出力（本書検証環境）

```text
verilator  : Verilator 5.020 2024-01-01 rev (Debian 5.020-1)
g++        : g++ (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0
make       : GNU Make 4.3
python3    : Python 3.12.3
gtkwave    : GTKWave Analyzer v3.3.116 (w)1999-2023 BSI
cocotb     : 1.9.2
```

---

## 1.5 最初のスモークテストと `-Wall` 警告の実務知識

環境が整ったら、C++ ファイルを一切書かずに `--binary --timing` だけで SystemVerilog テストベンチがビルド・実行できることを確認します。

### 最小テストベンチ（`ch1/hello_tb.sv`）

```systemverilog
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

### ビルドと実行（実測ログ・実測ビルド時間）

```bash
verilator --binary --timing -j 0 hello_tb.sv
./obj_dir/Vhello_tb
```

```text
make: ディレクトリ '/tmp/verilator_book_check/ch1/obj_dir' に入ります
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd \
    -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=0 -DVM_TRACE_FST=0 -DVM_TRACE_VCD=0 \
    -DVL_TIME_CONTEXT -fcoroutines -c -o verilated.o /usr/share/verilator/include/verilated.cpp
g++ -Os ... -fcoroutines -c -o verilated_timing.o /usr/share/verilator/include/verilated_timing.cpp
g++ -Os ... -fcoroutines -c -o verilated_threads.o /usr/share/verilator/include/verilated_threads.cpp
g++ -Os ... -fcoroutines -c -o Vhello_tb__ALL.o Vhello_tb__ALL.cpp
Archive ar -rcs Vhello_tb__ALL.a Vhello_tb__ALL.o
g++ verilated.o verilated_timing.o verilated_threads.o Vhello_tb__ALL.a -pthread -lpthread -latomic -o Vhello_tb
make: ディレクトリ '/tmp/verilator_book_check/ch1/obj_dir' から出ます
real=2.87s user=5.76s sys=0.44s

[36000 ps] Hello, Verilator 5 (--binary --timing) cycles=4
- hello_tb.sv:15: Verilog $finish
```

出力時刻が **`36000 ps`**（= 36 ns）になっている点を確認してください。`clk` は 0 ns で `0`、5 ns（1 回目 posedge）、15 ns（2 回目）、25 ns（3 回目）、35 ns（4 回目）と立ち上がり、その直後の `#1`（1 ns = 1000 ps）で `$display` が呼ばれたため、`35 ns + 1 ns = 36000 ps`、かつ `cycles=4` となっています。タイムスケール（`1ns/1ps`）が Verilator 5 のイベントスケジューラで正確に評価されている証拠です。

### 実務で即踏む落とし穴：`-Wall` を付けた瞬間に `BLKSEQ` で落ちる

上記 `hello_tb.sv` に対して、実務標準の厳格オプション **`-Wall`** を付けてビルドすると、次のように即エラー停止します（実測ログ）。

```bash
verilator --binary --timing -Wall hello_tb.sv
```

```text
%Warning-BLKSEQ: hello_tb.sv:7:17: Blocking assignment '=' in sequential logic process
                                 : ... Suggest using delayed assignment '<='
    7 |   always #5 clk = ~clk;
      |                 ^
                 ... For warning description see https://verilator.org/warn/BLKSEQ?v=5.020
                 ... Use "/* verilator lint_off BLKSEQ */" and lint_on around source to disable this message.
%Error: Exiting due to 1 warning(s)
real=0.06s user=0.05s sys=0.00s
```

`always #5 clk = ~clk;` は Verilator の解析器から「`always` ブロック内のブロッキング代入（`=`）」とみなされ、`-Wall` で `%Warning-BLKSEQ`（警告をエラー扱い）になります。

**実務上の正解**は、`lint_off` で無理やり黙らせるのではなく、テストベンチのクロック生成を次のように **`initial forever`** で書くことです（第 2 章以降の全コードでこの記法を採用しています）。

```systemverilog
initial forever #5 clk = ~clk;   // -Wall でも BLKSEQ 警告が出ない
```

こうした細かなイディオムを最初から統一しておくと、RTL 側の重要な `BLKSEQ` 警告を誤って無効化せずに済み、`-Wall` をプロジェクト全体で維持できます。

---

## 1.6 本書の構成（第2〜6章）と実践リソース

第 2 章以降の有料パートでは、一貫して **APB3 スレーブレジスタファイル（`apb_regs.sv`、ウェイトサイクル可変・エラー応答対応）** を共通題材とし、現場の検証フローを段階的に高度化していきます。

- **第2章（Verilator 5 の `--timing`・DPI-C・波形とビルド高速化）**: APB3 セルフチェック TB、`semaphore::get()` の 5.020 実機バグと回避策、`constraint` 非対応の現実、C++ Golden Model との DPI-C 連携、VCD vs FST の実測 14.4 倍圧縮ベンチマーク、`-j 0`・`--threads`・`UNOPTFLAT` 解消法を網羅。
- **第3章（cocotb + Verilator 5 + pytest と GitHub Actions CI）**: Python 非同期 APB3 BFM、立ち上がり `ReadOnly()` サンプリングで踏むオフバイワンバグの実測デバッグ、制約ランダム + Golden Scoreboard + カバレッジ検証、`pytest` によるパラメータ掃引（キャッシュ時 1.02 秒）、失敗時のみ FST 波形を回収する GitHub Actions ワークフロー。
- **第4章（uvm_pkg 非依存の軽量 UVM クラス検証環境）**: Verilator 5 で確実に動くトランザクション・ドライバ・モニタ・スコアボード・仮想インターフェース構成と、`post_randomize()` による制約合法化パターン。
- **第5章（デバッグ・カバレッジ・多シードリグレッション運用）**: ライン／トグル／機能カバレッジのマージ（`verilator_coverage`）、再現シード管理、波形解析ワークフロー。
- **第6章（Verilator 5 対応 SVA サブセットとプロトコルチェッカ実務）**: 5.020 で動く SVA 構文・動かない SVA 構文の実測一覧表と、`bind` による非侵襲 APB3 プロトコルチェッカ実装。

### すぐに試せる補助リソース

- **無料 Web ツール（テストベンチ雛形ジェネレータ）**: モジュールポート定義から Verilator 5 向けテストベンチ／Makefile の骨子をブラウザ上で即生成できます。
  - https://dev-automation-portfolio.pages.dev/verilator_tb_generator.html
- **BOOTH スターターキット（完成テンプレート一式）**: 本書で解説する Verilator 5 + cocotb + CI の実務ディレクトリ構成・Makefile・テンプレートをまとめて手元に導入したい方向けのスターターキットも公開しています。
  - https://pepesoft.booth.pm/items/9356855

次章では、いよいよ実用 RTL（APB3 スレーブ）を題材に、Verilator 5 の `--timing` 並行制御・DPI-C・波形圧縮・ビルド最適化を実測データとともに深掘りします。


:::message
**法人・開発チーム向けオフライン検証スイート（買い切り・アフィリエイトなし）**
個人向けの本書に加え、5万円未満の部門決裁に収まる即納パッケージと1枚稟議キットを用意しています。
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=book1&utm_campaign=booth_9579943)
- [Pro#2 / Pro#3 法人ライセンス（BOOTH 9579922・¥37,800）](https://pepesoft.booth.pm/items/9579922?utm_source=zenn&utm_medium=book1&utm_campaign=booth_9579922)
- [法人導入枠（BOOTH 9579895・¥14,800〜）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=book1&utm_campaign=booth_9579895)
- [1枚稟議・導入効果説明キット（無料）](https://dev-automation-portfolio.pages.dev/corporate_justification_ja?utm_source=zenn&utm_medium=book1&utm_campaign=corp_sheet)
:::
