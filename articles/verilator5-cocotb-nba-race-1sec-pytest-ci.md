---
title: "cocotb × Verilator 5 の ReadOnly / NBA 競合回避と、pytest CI を 1 秒台に高速化する実装ガイド"
emoji: "⚡"
type: "tech"
topics: ["verilator", "cocotb", "systemverilog", "fpga", "ci"]
published: false
---

## はじめに

Verilator 5 と cocotb を組み合わせて RTL 検証の CI を構築すると、ほぼ必ず次の 2 つの壁に当たります。

1. **`RisingEdge(dut.clk)` 直後のサンプリング競合（NBA 競合）**：商用シミュレータでは通っていたテストベンチが、Verilator 5 上では 1 サイクル前の値を読んで間欠的に落ちる。
2. **Python テストを 1 行直しただけで C++ 再コンパイルが走る**：毎回の `pytest` 実行が 20〜30 秒かかり、開発リズムが崩れる。

本記事では、**Ubuntu 24.04 / Verilator 5.020 / cocotb 1.9.2** で実際に動作確認できる完全オフライン構成を前提に、

- `ReadOnly()` と `NextTimeStep()` を使った決定論的ドライバ・モニタ設計
- `Makefile` + SHA-256 キャッシュで Python 変更時の CI 時間を **約 25 秒 → 1 秒台** に短縮する手順
- 互換アサーションによる負論理テスト（正常系 PASS / 故障注入 FAIL の両立）

を実働コード付きで解説します。

---

## 1. なぜ `RisingEdge` 直後に値がズレるのか（NBA 競合）

SystemVerilog の `always_ff @(posedge clk)` によるノンブロッキング代入（`<=`）は、イベントスケジューリング上の **NBA（Non-Blocking Assignment）領域** で反映されます。

cocotb 側で `await RisingEdge(dut.clk)` の直後に信号を読むと、その瞬間はまだ Active 領域にいるため、**更新前の古い値** を観測してしまうことがあります。

### 避けるべきパターン（競合あり）

```python
import cocotb
from cocotb.triggers import RisingEdge

@cocotb.test()
async def bad_monitor_example(dut):
    await RisingEdge(dut.clk)
    # ❌ NBA 反映前の値を観測してしまう可能性がある
    assert dut.m_tvalid.value == 1
    dut.s_tvalid.value = 1
```

### 推奨パターン（`ReadOnly()` + `NextTimeStep()`）

モニタは **NBA 更新後の `ReadOnly()`** で観測し、ドライバは次の刺激を **`NextTimeStep()`** 以降に適用するルールを徹底します。

```python
import cocotb
from cocotb.triggers import RisingEdge, ReadOnly, NextTimeStep

async def wait_post_nba(clk):
    """クロック立上がり後の NBA 反映完了時点で値を観測する"""
    await RisingEdge(clk)
    await ReadOnly()

async def drive_next_cycle(dut, valid: int, data: int, last: int = 0):
    """ReadOnly フェーズを抜けてから安全に次サイクル入力を更新する"""
    await NextTimeStep()
    dut.s_tvalid.value = valid
    dut.s_tdata.value = data
    dut.s_tlast.value = last

@cocotb.test()
async def deterministic_handshake_test(dut):
    dut.rst_n.value = 0
    dut.s_tvalid.value = 0
    dut.m_tready.value = 1

    for _ in range(4):
        await RisingEdge(dut.clk)

    await NextTimeStep()
    dut.rst_n.value = 1

    for idx in range(16):
        await drive_next_cycle(dut, valid=1, data=0xA000_0000 + idx, last=1 if idx == 15 else 0)
        await wait_post_nba(dut.clk)
        # ここで観測する値はすべて post-NBA で決定論的
        if int(dut.m_tvalid.value) == 1 and int(dut.m_tready.value) == 1:
            cocotb.log.info("handshake out=0x%08x last=%d", int(dut.m_tdata.value), int(dut.m_tlast.value))
```

### 実装時の 3 原則

1. **同一エッジで駆動と観測を混ぜない**：ドライバとモニタを別コルーチンに分け、モニタは必ず `ReadOnly()` で読む。
2. **`ReadOnly()` 中に代入しない**：`ReadOnly()` 中に `dut.sig.value = ...` を実行すると cocotb がエラーを投げるため、必ず `await NextTimeStep()` または次の `RisingEdge` 後に代入する。
3. **リセット解除後の 1 サイクル目を明示検証する**：不定値や前回バーストの残留フラグが漏れないことをアサーションで確認する。

---

## 2. AXI4-Stream ハンドシェイクを壊さないモニタ＆スコアボード

バックプレッシャ（`m_tready == 0`）中の安定性違反を検出するため、スコアボード側に **1 サイクル前の期待状態** を保持する最小モニタを組み込みます。

```python
from collections import deque
import cocotb
from cocotb.triggers import RisingEdge, ReadOnly

async def axis_stability_monitor(dut, prefix: str, expected_q: deque):
    sig_valid = getattr(dut, f"{prefix}_tvalid")
    sig_ready = getattr(dut, f"{prefix}_tready")
    sig_data  = getattr(dut, f"{prefix}_tdata")
    sig_last  = getattr(dut, f"{prefix}_tlast")

    prev_stall = False
    prev_data = 0
    prev_last = 0

    while True:
        await RisingEdge(dut.clk)
        await ReadOnly()

        if int(dut.rst_n.value) == 0:
            prev_stall = False
            continue

        v = int(sig_valid.value)
        r = int(sig_ready.value)
        d = int(sig_data.value)
        l = int(sig_last.value)

        if prev_stall:
            assert v == 1, f"{prefix}: tvalid dropped while stalled"
            assert d == prev_data, f"{prefix}: tdata mutated while stalled"
            assert l == prev_last, f"{prefix}: tlast mutated while stalled"

        if v == 1 and r == 1:
            if expected_q is not None and prefix == "m":
                exp_d, exp_l = expected_q.popleft()
                assert d == exp_d and l == exp_l, f"mismatch got=({d:#x},{l}) exp=({exp_d:#x},{exp_l})"

        prev_stall = (v == 1 and r == 0)
        prev_data = d
        prev_last = l
```

---

## 3. pytest CI を約 25 秒 → 1 秒台に短縮するキャッシュ設計

`verilator` は SystemVerilog を C++ に変換し `g++` で共有ライブラリへコンパイルするため、テストファイルを少し編集しただけでフルリビルドが走ると CI が極端に遅くなります。

### ポイント 1：Verilator 5.020 では `--build-jobs 0` を使う

Ubuntu 24.04 標準の `Verilator 5.020` パッケージ環境では、並列コンパイル指定は `-j 0` ではなく **`--build-jobs 0`** を使うとクリーンに並列ビルドできます。

```makefile
# tb/Makefile
SIM ?= verilator
TOPLEVEL_LANG ?= verilog

VERILOG_SOURCES += $(PWD)/../rtl/apb3_lite_regs.sv
TOPLEVEL := apb3_lite_regs
MODULE   := test_apb3_smoke

COMPILE_ARGS += --build-jobs 0 -Wall --assert
export COCOTB_REDUCED_LOG_FMT := 1

include $(shell cocotb-config --makefiles)/Makefile.sim
```

### ポイント 2：RTL と Makefile のハッシュで `sim_build/` をキャッシュ

```yaml
# .github/workflows/rtl-ci.yml
name: Offline Verilator 5 + cocotb CI
on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Install Verilator 5 & cocotb
        run: |
          sudo apt-get update && sudo apt-get install -y verilator make g++ python3-pip
          python3 -m pip install --break-system-packages cocotb==1.9.2 pytest
      - name: Cache compiled sim_build by RTL/Makefile hash
        uses: actions/cache@v4
        with:
          path: tb/sim_build
          key: vlt5-${{ hashFiles('rtl/**/*.sv', 'tb/Makefile') }}
      - name: Lint gate (-Wall)
        run: make lint
      - name: Run cocotb / pytest suite
        run: make test
```

### 効果の目安（参考構成）

| 実行パターン | 所要時間の目安 | 再ビルド有無 |
| :--- | :---: | :---: |
| 初回（RTL / Makefile 変更時） | 約 25 秒 | Verilate + `g++` あり |
| Python テスト（`tb/*.py`）のみ編集 | **約 1.02 秒** | キャッシュ再利用でスキップ |

---

## 4. 負論理テスト（本当にバグで落ちるかの実証）

テストベンチや SVA が「常に PASS するハリボテ」になっていないことを確認するため、`-DBUG_DROP_ACK` のような故障注入マクロを用意し、**正常系は PASS・異常系は期待通り FAIL（非ゼロ終了）** することを CI に組み込みます。

公開リポジトリ [`bikabun09/verilator5-ci-lite`](https://github.com/bikabun09/verilator5-ci-lite/tree/main/examples/sva_compat_macros_lite) では、Verilator 5.020 で実際に次を検証できます。

```bash
git clone https://github.com/bikabun09/verilator5-ci-lite.git
cd verilator5-ci-lite/examples/sva_compat_macros_lite
make lint   # 0 warnings
make pass   # PASS: sva_compat_demo completed without SVA timeout
make bug    # -DBUG_DROP_ACK 注入時に SVA_TIMEOUT で非ゼロ終了を検出
```

---

## 5. さらに深く学ぶ・社内導入するための関連リソース

- **実務ハンドブック（第3章 無料公開中）**：
  [Verilator 5 + UVM + cocotb 実務ハンドブック（Zenn Book・¥2,900）](https://zenn.dev/bikabun06/books/verilator5-uvm-cocotb-handbook?utm_source=zenn&utm_medium=article_cta&utm_campaign=cocotb_nba_race_ci)
- **検証済み OSS スターター（MIT・無料）**：
  [bikabun09/verilator5-ci-lite（GitHub）](https://github.com/bikabun09/verilator5-ci-lite)
- **そのまま使える商用オフライン検証スイート（BOOTH・稟議見積対応）**：
  - [Pro #1 AXI4-Lite/APB3 本番CIフレームワーク（BOOTH）](https://pepesoft.booth.pm/items/9551182?utm_source=zenn&utm_medium=article_cta&utm_campaign=cocotb_nba_race_ci)
  - [国内法人一括スイート（Pro #1〜#3 収録・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=cocotb_nba_race_ci)
- **稟議・情シス確認用資料（1ページ `.txt`）**：
  [オフライン調達・無通信ポリシーシート](https://dev-automation-portfolio.pages.dev/assets/corporate_expense_airgap_kit.txt)

---

## まとめ

- cocotb × Verilator 5 の間欠バグの多くは **`RisingEdge` 直後サンプリングの NBA 競合** が原因。観測は `ReadOnly()`、駆動は `NextTimeStep()` へ分離する。
- **`--build-jobs 0` + `sim_build/` SHA-256 キャッシュ** を組み合わせると、Python テスト修正時のフィードバックループを 1 秒台まで短縮できる。
- 正常系 PASS だけでなく、**故障注入（`-DBUG_*`）で確実に FAIL すること** を CI で確認して初めて信頼できる回帰ゲートになる。

---

## よくある質問（FAQ）

**Q. `ReadOnly()` の直後に `dut.sig.value = 1` と書くとエラーになります。どうすればいいですか？**
A. `ReadOnly()` フェーズ中は信号の書き換えが禁止されています。観測だけを終えた後、必ず `await NextTimeStep()` または次の `await RisingEdge(dut.clk)` を挟んでから代入してください。

**Q. `--build-jobs 0` を使うと古い Verilator 4 系で動きませんか？**
A. 本記事のフラグは Ubuntu 24.04 標準の Verilator 5.020 系を前提としています。旧バージョンで未対応の場合は `--build-jobs` を外して通常ビルドへ切り替えてください。

**Q. 波形（FST）を毎回出力すると CI が遅くなりませんか？**
A. 通常回帰では FST をオフにし、テスト失敗時のみ環境変数 `WAVES=1` で再実行する構成が高速・省容量です。
