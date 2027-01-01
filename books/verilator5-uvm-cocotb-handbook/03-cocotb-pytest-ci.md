---
free: true
title: "第3章 cocotb + Verilator 5 + pytest による Python 駆動検証と CI 自動化"
---

# 第3章 cocotb + Verilator 5 + pytest による Python 駆動検証と CI 自動化

第 2 章で見た通り、Verilator 5.020 の SystemVerilog テストベンチは極めて高速ですが、`constraint` ソルバ非対応や、複雑なプロトコル／アルゴリズム期待値モデル・JSON/CSV テストベクタ読み込みを SV だけで書くのは手間がかかります。

そこで現場の主流アプローチとなっているのが、**「高速な RTL 実行エンジンは Verilator 5 に任せ、刺激生成・スコアボード・カバレッジ集計・CI 実行制御は Python（cocotb + pytest）で書く」** 構成です。

本章では、第 2 章と同じ `apb_regs.sv` を対象に、以下をすべて **Verilator 5.020 + cocotb 1.9.2 + pytest 9.2.0 の実測コード・実測ログ付き** で構築します。

1. cocotb × Verilator 5 の実行アーキテクチャと SV TB との使い分け基準
2. **実機で踏む最大の罠：`RisingEdge` + `ReadOnly()` の post-NBA サンプリングバグと完全な回避設計**
3. APB3 BFM・制約ランダム刺激・Golden Scoreboard・機能カバレッジの完全実装
4. **`pytest` + `cocotb.runner`** によるパラメータ掃引（クリーン 25.09 秒 → キャッシュ時 **1.02 秒**）
5. GitHub Actions CI ワークフロー（Lint・キャッシュ・失敗時 FST 波形アーティファクト回収）

---

## 3.1 cocotb × Verilator 5 のアーキテクチャと使い分け基準

cocotb は Verilator に対し `--cc --exe --vpi --public-flat-rw` を渡して共有ライブラリ（`libcocotbvpi_verilator`）をリンクした専用バイナリ `sim_build/Vtop` を生成し、Python の `async / await` コルーチンから VPI 経由で信号の読み書きを行います。

```mermaid
flowchart LR
    PYTEST["pytest\n(パラメータ掃引・CI 制御)"] --> RUNNER["cocotb.runner\n(Verilator ビルドキャッシュ)"]
    RUNNER --> VTOP["sim_build/Vtop\n(Verilator 5 + VPI)"]
    VTOP <-->|"VPI コールバック\n(Edge / ReadOnly)"| CORO["test_apb_regs.py\n(BFM / Random / Scoreboard)"]
    VTOP --> FST["dump.fst\n(失敗時 CI 回収)"]
    CORO --> XML["results.xml\n(JUnit テスト結果)"]
```

### SV テストベンチ（第 2 章）と cocotb（本章）の使い分け

| 観点 | SV TB + DPI-C（第 2 章） | cocotb + pytest（本章） |
| :--- | :--- | :--- |
| 100 万サイクル超の長期実行速度 | **圧倒的に高速**（純 C++ 実行） | VPI 往復の分だけ低速（1 テスト数万サイクル以内が快適） |
| テスト修正時のイテレーション | SV 修正のたびに C++ 再コンパイル | **Python 修正のみなら再コンパイル不要（約 1 秒で再実行）** |
| 制約ランダム・データ構造・外部ライブラリ | SV 5.020 は `constraint` 非対応 | Python 標準 `random` / `dataclasses` / NumPy / Scapy 等が使い放題 |
| パラメータ掃引・JUnit レポート連携 | Makefile や独自スクリプトで組む | **`pytest.mark.parametrize` で数行記述** |

実務では「**ブロック単体〜サブシステムの機能検証・プロトコル試験・PR CI は cocotb + pytest、超長期ファームウェア実行や SoC 負荷試験は SV/C++ + DPI-C**」と棲み分けるのが最も投資対効果の高い設計です。

---

## 3.2 実機デバッグ事例：`RisingEdge` + `ReadOnly()` で踏む post-NBA の罠

cocotb を初めて Verilator 5 へ繋いだとき、**`WAIT_CYCLES=0` では全テスト PASS するのに、`WAIT_CYCLES=1` 以上にした瞬間に書き込みデータがすべて消える**という極めて厄介なバグを踏みやすいです。実際に本書の検証中に発生した実測失敗ログを示します。

### 失敗する典型的な BFM の書き方（アンチパターン）

```python
# NG 例: RisingEdge の直後に ReadOnly() で pready を判定している
await FallingEdge(self.dut.pclk)
self.dut.penable.value = 1

waits = 0
while True:
    await RisingEdge(self.dut.pclk)
    await ReadOnly()                        # ← ここが罠！always_ff の NBA 更新「後」を読む
    if int(self.dut.pready.value) == 1:
        rdata = int(self.dut.prdata.value)
        slverr = bool(int(self.dut.pslverr.value))
        break
    waits += 1
```

このコードで `pytest -v test_runner.py`（`WAIT_CYCLES=0, 1, 2`）を回した実測結果が以下です。

```text
test_runner.py::test_apb_regs_verilator[0] PASSED                        [ 33%]
test_runner.py::test_apb_regs_verilator[1] FAILED                        [ 66%]
test_runner.py::test_apb_regs_verilator[2] FAILED                        [100%]

AssertionError: PRDATA mismatch at addr=0x00: got=0x00000000 exp=0xa5a50000
 +  where 0 = ApbTxn(write=False, addr=0, wdata=0, rdata=0, slverr=False, wait_cycles=0).rdata
```

**原因のメカニズム（`apb_regs.sv` のクロック境界）**:

1. `WAIT_CYCLES=1` の ACCESS 1 サイクル目の `posedge pclk` において、**NBA 更新前**の `wcnt` は `0`（`pready=0`）なので、DUT の `always_ff` はレジスタへ書き込まず、`wcnt <= 1` だけを実行する。
2. しかし `await RisingEdge` の直後に `await ReadOnly()` へ進むと、`wcnt` はすでに `1` へ更新された後であり、組合せ信号 `assign pready = (wcnt == 4'(WAIT_CYCLES))` が **`1` に化けた後の値** を BFM が読んでしまう。
3. その結果、BFM は「転送が完了した（`wait_cycles=0`）」と誤認して次の `FallingEdge` で `psel=0` へ落とし、**書き込み完了エッジ（2 回目の `posedge`）が永遠に到達しない**。

### 正解パターン：立ち下がり後 `ReadOnly()` で確定読み → 続く `RisingEdge` でクロック確定

同期回路の応答（`pready` / `prdata` / `pslverr`）は、立ち下がりエッジで入力信号を駆動し、**その立ち下がり時刻の `ReadOnly()` で組合せ出力が確定した値をサンプルしてから、`RisingEdge` で DUT 側の `always_ff` にラッチさせる**ことで、あらゆる `WAIT_CYCLES` で 1 サイクルのズレも起きなくなります。

```python
# OK 例: FallingEdge の ReadOnly で当該サイクルの組合せ応答を確定読みし、RisingEdge でラッチ
waits = 0
while True:
    await ReadOnly()                        # FallingEdge 時点の組合せ出力（NBA 前と一致）
    pready = int(self.dut.pready.value)
    rdata = int(self.dut.prdata.value)
    slverr = bool(int(self.dut.pslverr.value))
    await RisingEdge(self.dut.pclk)         # DUT 側 always_ff が同じ pready を見て動作
    if pready == 1:
        break
    waits += 1
    await FallingEdge(self.dut.pclk)
```

> **現場への教訓**: `WAIT_CYCLES=0` だけでテストしていると、このタイミングバグは 100% 見逃されます。だからこそ、パラメータ掃引（`WAIT_CYCLES=[0, 1, 2]`）を最初から `pytest` へ組み込んでおく価値があります。

---

## 3.3 実践テストベンチ設計：BFM・制約ランダム・Golden Scoreboard

修正済み BFM、仕様ベースの Golden Reference Model + Scoreboard、再現シード付き制約ランダム刺激（200 転送）、および必須機能カバレッジ項目（正常 R/W・エラー R/W・ウェイト観測）のチェックを備えた完全版 `test_apb_regs.py` です。

### `test_apb_regs.py`（実機検証済み全コード）

```python
"""APB3 スレーブレジスタファイル (apb_regs.sv) の cocotb 検証スイート"""
from __future__ import annotations

import os
import random
from dataclasses import dataclass

import cocotb
from cocotb.clock import Clock
from cocotb.triggers import FallingEdge, ReadOnly, RisingEdge


@dataclass
class ApbTxn:
    write: bool
    addr: int
    wdata: int = 0
    rdata: int = 0
    slverr: bool = False
    wait_cycles: int = 0


class ApbGoldenModel:
    """仕様ベースの Golden Reference Model + Scoreboard"""

    def __init__(self, nregs: int = 4) -> None:
        self.nregs = nregs
        self.regs = [0] * nregs
        self.checked = 0
        self.cov = {
            "write_ok": 0,
            "read_ok": 0,
            "write_err": 0,
            "read_err": 0,
            "wait_seen": 0,
        }

    def reset(self) -> None:
        self.regs = [0] * self.nregs

    def check_and_update(self, txn: ApbTxn) -> None:
        aligned = (txn.addr & 0x3) == 0
        idx = txn.addr >> 2
        addr_ok = aligned and (0 <= idx < self.nregs)
        exp_err = not addr_ok

        assert txn.slverr == exp_err, (
            f"PSLVERR mismatch at addr=0x{txn.addr:02x} "
            f"write={txn.write}: got={txn.slverr} exp={exp_err}"
        )

        if txn.wait_cycles > 0:
            self.cov["wait_seen"] += 1

        if not addr_ok:
            key = "write_err" if txn.write else "read_err"
            self.cov[key] += 1
        elif txn.write:
            self.regs[idx] = txn.wdata & 0xFFFF_FFFF
            self.cov["write_ok"] += 1
        else:
            exp_rdata = self.regs[idx]
            assert txn.rdata == exp_rdata, (
                f"PRDATA mismatch at addr=0x{txn.addr:02x}: "
                f"got=0x{txn.rdata:08x} exp=0x{exp_rdata:08x}"
            )
            self.cov["read_ok"] += 1

        self.checked += 1


class ApbMasterBFM:
    """立ち下がりエッジ駆動 / 立ち上がり直前 ReadOnly サンプルの APB3 マスタ BFM"""

    def __init__(self, dut) -> None:
        self.dut = dut

    async def reset(self, cycles: int = 3) -> None:
        self.dut.psel.value = 0
        self.dut.penable.value = 0
        self.dut.pwrite.value = 0
        self.dut.paddr.value = 0
        self.dut.pwdata.value = 0
        self.dut.presetn.value = 0
        for _ in range(cycles):
            await RisingEdge(self.dut.pclk)
        await FallingEdge(self.dut.pclk)
        self.dut.presetn.value = 1
        await RisingEdge(self.dut.pclk)

    async def transfer(self, write: bool, addr: int, wdata: int = 0) -> ApbTxn:
        # SETUP フェーズ（立ち下がりエッジで駆動し posedge 競合を回避）
        await FallingEdge(self.dut.pclk)
        self.dut.psel.value = 1
        self.dut.penable.value = 0
        self.dut.pwrite.value = int(write)
        self.dut.paddr.value = addr & 0xFF
        self.dut.pwdata.value = wdata & 0xFFFF_FFFF

        # ACCESS フェーズ
        await FallingEdge(self.dut.pclk)
        self.dut.penable.value = 1

        # PREADY 待ち: FallingEdge 後の ReadOnly で確定読みし、RisingEdge でラッチ完了
        waits = 0
        while True:
            await ReadOnly()
            pready = int(self.dut.pready.value)
            rdata = int(self.dut.prdata.value)
            slverr = bool(int(self.dut.pslverr.value))
            await RisingEdge(self.dut.pclk)
            if pready == 1:
                break
            waits += 1
            await FallingEdge(self.dut.pclk)

        # 転送終了（IDLE へ戻す）
        await FallingEdge(self.dut.pclk)
        self.dut.psel.value = 0
        self.dut.penable.value = 0

        return ApbTxn(
            write=write,
            addr=addr & 0xFF,
            wdata=wdata & 0xFFFF_FFFF,
            rdata=rdata,
            slverr=slverr,
            wait_cycles=waits,
        )


@cocotb.test()
async def test_apb_directed(dut) -> None:
    """リセット値・正常 R/W・範囲外/非アラインエラーの有向テスト"""
    cocotb.start_soon(Clock(dut.pclk, 10, units="ns").start())
    bfm = ApbMasterBFM(dut)
    sb = ApbGoldenModel(nregs=4)

    await bfm.reset()
    sb.reset()

    for i in range(4):
        txn = await bfm.transfer(write=False, addr=i * 4)
        sb.check_and_update(txn)

    for i in range(4):
        txn = await bfm.transfer(write=True, addr=i * 4, wdata=0xA5A5_0000 | i)
        sb.check_and_update(txn)
    for i in range(4):
        txn = await bfm.transfer(write=False, addr=i * 4)
        sb.check_and_update(txn)

    for wr, bad_addr in [(True, 0x40), (False, 0x05)]:
        txn = await bfm.transfer(write=wr, addr=bad_addr, wdata=0xDEAD_BEEF)
        sb.check_and_update(txn)

    txn = await bfm.transfer(write=False, addr=0x00)
    sb.check_and_update(txn)
    dut._log.info(f"[PASS] directed: checked={sb.checked} cov={sb.cov}")


@cocotb.test()
async def test_apb_random_scoreboard(dut) -> None:
    """再現シード付き制約ランダム 200 転送 + Golden Scoreboard + カバレッジ検証"""
    cocotb.start_soon(Clock(dut.pclk, 10, units="ns").start())
    bfm = ApbMasterBFM(dut)
    sb = ApbGoldenModel(nregs=4)

    seed = int(os.environ.get("APB_SEED", "42"))
    ntxns = int(os.environ.get("APB_NTXNS", "200"))
    rng = random.Random(seed)

    await bfm.reset()
    sb.reset()

    for _ in range(ntxns):
        write = rng.random() < 0.55
        if rng.random() < 0.85:
            addr = rng.choice([0x00, 0x04, 0x08, 0x0C])
        else:
            addr = rng.choice([0x01, 0x02, 0x03, 0x10, 0x40, 0xFC])
        wdata = rng.getrandbits(32)
        txn = await bfm.transfer(write=write, addr=addr, wdata=wdata)
        sb.check_and_update(txn)

    # 必須機能カバレッジ項目がすべてヒットしていることを検証
    for key in ("write_ok", "read_ok", "write_err", "read_err"):
        assert sb.cov[key] > 0, f"Coverage hole detected: {key}=0"

    dut._log.info(
        f"[PASS] random(seed={seed}, n={ntxns}): checked={sb.checked} cov={sb.cov}"
    )
```

### 従来型 cocotb Makefile と実測実行ログ

```makefile
SIM ?= verilator
TOPLEVEL_LANG ?= verilog

VERILOG_SOURCES += ../ch2/apb_regs.sv
TOPLEVEL = apb_regs
MODULE = test_apb_regs

WAIT_CYCLES ?= 0
EXTRA_ARGS += -Wall --assert --x-initial unique --x-assign unique
EXTRA_ARGS += -GWAIT_CYCLES=$(WAIT_CYCLES)
EXTRA_ARGS += --trace --trace-fst --trace-structs
WAVES ?= 1

include $(shell cocotb-config --makefiles)/Makefile.sim
```

**実測ログ（`make WAIT_CYCLES=1`、Verilator 5.020 + cocotb 1.9.2）**:

```text
     0.00ns INFO     cocotb                             Running on Verilator version 5.020 2024-01-01
     0.00ns INFO     cocotb                             Running tests with cocotb v1.9.2
     0.00ns INFO     cocotb.regression                  running test_apb_directed (1/2)
   625.00ns INFO     cocotb.apb_regs                    [PASS] directed: checked=15 cov={'write_ok': 4, 'read_ok': 9, 'write_err': 1, 'read_err': 1, 'wait_seen': 15}
   625.00ns INFO     cocotb.regression                  test_apb_directed passed
   625.00ns INFO     cocotb.regression                  running test_apb_random_scoreboard (2/2)
  8650.00ns INFO     cocotb.apb_regs                    [PASS] random(seed=42, n=200): checked=200 cov={'write_ok': 91, 'read_ok': 89, 'write_err': 11, 'read_err': 9, 'wait_seen': 200}
  8650.00ns INFO     cocotb.regression                  test_apb_random_scoreboard passed
  8650.00ns INFO     cocotb.regression                  **************************************************************************************************
                                                        ** TEST                                      STATUS  SIM TIME (ns)  REAL TIME (s)  RATIO (ns/s) **
                                                        **************************************************************************************************
                                                        ** test_apb_regs.test_apb_directed            PASS         625.00           0.00     129396.52  **
                                                        ** test_apb_regs.test_apb_random_scoreboard   PASS        8025.00           0.04     179774.15  **
                                                        **************************************************************************************************
                                                        ** TESTS=2 PASS=2 FAIL=0 SKIP=0                           8650.00           0.07     124115.64  **
                                                        **************************************************************************************************
- :0: Verilog $finish
```

- クリーンビルド＋実行：`real=11.08s`（VPI・FST ランタイム初回コンパイル込み）
- Python テスト修正後の再実行：`real=3.34s`（シミュレーション本体は **`0.07s`**、スループット **179,774 ns/s**）
- 生成波形：`dump.fst`（**3.8 KB**）

---

## 3.4 pytest + `cocotb.runner` によるパラメータ掃引リグレッション

Makefile 方式では複数パラメータ（`WAIT_CYCLES=0, 1, 2`）や複数シードの掃引を書きにくく、CI レポートの統合も煩雑になります。`cocotb.runner` と `pytest` を組み合わせると、**ビルドディレクトリをパラメータごとに隔離しつつ、`always=False` で RTL 未変更時の C++ 再コンパイルを完全スキップ**できます。

### `test_runner.py`（実機検証済み全コード）

```python
"""pytest + cocotb.runner によるパラメータ掃引リグレッションランナー"""
from __future__ import annotations

from pathlib import Path
import os
import pytest
from cocotb.runner import get_runner

RTL_DIR = Path(__file__).resolve().parent.parent / "ch2"
TEST_DIR = Path(__file__).resolve().parent


@pytest.mark.parametrize("wait_cycles", [0, 1, 2])
def test_apb_regs_verilator(wait_cycles: int) -> None:
    runner = get_runner("verilator")
    build_dir = TEST_DIR / f"sim_build_w{wait_cycles}"
    base_seed = int(os.environ.get("APB_SEED", "100"))

    runner.build(
        verilog_sources=[RTL_DIR / "apb_regs.sv"],
        hdl_toplevel="apb_regs",
        parameters={"ADDR_W": 8, "NREGS": 4, "WAIT_CYCLES": wait_cycles},
        build_args=[
            "-Wall",
            "--assert",
            "--x-initial", "unique",
            "--x-assign", "unique",
            "--trace-fst",
            "--trace-structs",
        ],
        waves=True,
        build_dir=build_dir,
        always=False,
    )

    runner.test(
        hdl_toplevel="apb_regs",
        test_module="test_apb_regs",
        waves=True,
        extra_env={"APB_SEED": str(base_seed + wait_cycles), "APB_NTXNS": "200"},
        build_dir=build_dir,
    )
```

### 実測実行ログ（`pytest -v test_runner.py`）

```text
============================= test session starts ==============================
platform linux -- Python 3.12.3, pytest-9.2.0, pluggy-1.7.0
rootdir: /tmp/verilator_book_check/exp_cocotb
collected 3 items

test_runner.py::test_apb_regs_verilator[0] PASSED                        [ 33%]
test_runner.py::test_apb_regs_verilator[1] PASSED                        [ 66%]
test_runner.py::test_apb_regs_verilator[2] PASSED                        [100%]

=============================== warnings summary ===============================
test_runner.py:6
  test_runner.py:6: UserWarning: Python runners and associated APIs are an experimental feature and subject to change.
    from cocotb.runner import get_runner

========================= 3 passed, 1 warning in 1.02s =========================
```

```text
$ find sim_build_w* -name "*.fst" -exec ls -lh {} +
-rw-rw-r-- 1 hiro hiro 3.7K sim_build_w0/dump.fst
-rw-rw-r-- 1 hiro hiro 3.8K sim_build_w1/dump.fst
-rw-rw-r-- 1 hiro hiro 3.8K sim_build_w2/dump.fst
```

- 初回（3 パラメータ分の Verilator C++ ビルド込み）：**25.09 s**
- 2 回目以降（`always=False` により RTL 未変更時は再ビルドゼロ、645 APB 転送を実行）：**1.02 s**（約 24 倍高速！）

### 実務で押さえておく 2 つのバージョン／環境注意点

1. **cocotb 1.9.2 → 2.0 互換性**: 上記ログに `UserWarning: Python runners and associated APIs are an experimental feature` と出ている通り、cocotb 2.0 系では `from cocotb_tools.runner import get_runner` へ移行します。本書環境（1.9.2）では `cocotb.runner` を使い、バージョンを `requirements.txt` / `pyproject.toml` で固定してください。
2. **venv のアクティベート**: `PATH` に `.venv/bin` を足しただけで `VIRTUAL_ENV` 環境変数を未設定のまま実行すると、GPI が `Did not detect Python virtual environment. Using system-wide Python interpreter` と警告を出すことがあります。CI では必ず `source .venv/bin/activate` してから `pytest` を呼んでください。

---

## 3.5 GitHub Actions CI ワークフロー実務テンプレート

最後に、ここまでの Lint・`pytest + cocotb` パラメータ掃引・ビルドキャッシュ・**失敗時のみの FST 波形アーティファクト回収**をすべて統合した GitHub Actions ワークフロー（`.github/workflows/rtl-verify.yml`）を示します。

```yaml
name: RTL Verification (Verilator 5 + cocotb)

on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: rtl-verify-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    name: Verilator Lint
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Install Verilator
        run: |
          sudo apt-get update
          sudo apt-get install -y verilator
      - name: Run strict lint
        run: |
          verilator --version
          verilator --lint-only -Wall --top-module apb_regs rtl/apb_regs.sv

  cocotb-regression:
    name: cocotb Regression (seed=${{ matrix.seed }})
    needs: lint
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false
      matrix:
        seed: [42, 1001, 2026]
    steps:
      - uses: actions/checkout@v4

      - name: Install Verilator & build toolchain
        run: |
          sudo apt-get update
          sudo apt-get install -y verilator g++ make ccache zlib1g-dev python3-venv python3-dev

      - name: Cache Python venv & ccache
        uses: actions/cache@v4
        with:
          path: |
            ~/.cache/pip
            ~/.cache/ccache
          key: ${{ runner.os }}-verilator-cocotb-${{ hashFiles('requirements-dev.txt') }}
          restore-keys: |
            ${{ runner.os }}-verilator-cocotb-

      - name: Cache Verilator sim_build (keyed by RTL hash)
        uses: actions/cache@v4
        with:
          path: tb/sim_build_w*
          key: ${{ runner.os }}-simbuild-${{ hashFiles('rtl/**/*.sv', 'tb/test_runner.py') }}

      - name: Setup Python venv
        run: |
          python3 -m venv .venv
          source .venv/bin/activate
          pip install --upgrade pip
          pip install "cocotb==1.9.2" "pytest==9.2.0"

      - name: Run pytest + cocotb Verilator regression
        env:
          OBJCACHE: ccache
          APB_SEED: ${{ matrix.seed }}
        run: |
          source .venv/bin/activate
          pytest -v --junitxml=junit-seed-${{ matrix.seed }}.xml tb/test_runner.py

      - name: Upload JUnit report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: junit-seed-${{ matrix.seed }}
          path: junit-seed-${{ matrix.seed }}.xml
          retention-days: 14

      - name: Upload FST waveforms on failure only
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: waveforms-seed-${{ matrix.seed }}
          path: |
            tb/sim_build_w*/dump.fst
            tb/sim_build_w*/results.xml
          retention-days: 7
```

### この CI 設計が実務で強い 4 つの理由

1. **高速ゲート（`lint` ジョブ分離）**: `verilator --lint-only -Wall` は 1 秒未満で終わるため、文法エラーや幅不一致の PR を重いリグレッション実行前に即座に弾けます。
2. **RTL ハッシュ連動の `sim_build` キャッシュ**: テストベンチ（`test_apb_regs.py`）だけを追加・修正する PR では、キャッシュ済み `sim_build_w*` が復元され、C++ コンパイルを丸ごと飛ばして数秒で CI が緑になります。
3. **`fail-fast: false` + シードマトリクス**: 1 シードが落ちても他シードを完走させるため、「特定シードだけのコーナーケースか、全シード共通の致命バグか」が一目で判別できます。
4. **失敗時限定（`if: failure()`）の FST 回収**: 成功ランでストレージを圧迫せず、落ちたときだけ数 KB〜数 MB の `dump.fst` を回収できるため、開発者は CI 画面から FST を落としてそのまま GTKWave で原因サイクルを開けます。

次章（第 4 章）では、SystemVerilog 側だけで保守性の高い大規模テストベンチを組むための「`uvm_pkg` 非依存・軽量 UVM クラス検証アーキテクチャ」へ進みます。

---
## 法人一括導入・A4見積書PDFのご案内（任意・買い切り）
- [国内法人一括スイート（BOOTH 9579943・税込¥49,800・5万円未満決裁）](https://pepesoft.booth.pm/items/9579943)
- [事前稟議書・A4御見積書PDF即時印刷・インボイス70%経過措置案内](https://dev-automation-portfolio.pages.dev/corporate_justification_ja)
- [スポットRTL監査サンプル（SV修正パッチ・SARIF 2.1.0）](https://dev-automation-portfolio.pages.dev/sample_apb3_axi4lite_audit_report_ja)
