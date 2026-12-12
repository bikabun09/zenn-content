---
title: "商用シミュレータ不要：Verilator 5＋UVM/cocotbで始めるRTL検証の最小構成とCI自動化"
emoji: "⚡"
type: "tech"
topics: ["verilator", "systemverilog", "uvm", "fpga", "cocotb"]
published: true
---

## はじめに
ASIC/FPGA の RTL 検証では商用シミュレータのライセンス費用が大きな障壁になりがちです。近年は **Verilator 5** のタイミング構文（`--timing`）対応が進み、オープンソース環境だけでも実用的な RTL 検証・CI 回帰テストが組めるようになっています。

本記事では、AMBA APB3 スレーブや FIFO / Arbiter / Skid Buffer などの基本ブロックを対象に、**Verilator 5 + cocotb / SVA / UVM** の最小構成と実機ベンチマークをまとめます。

## 最小ディレクトリ構成
```text
project/
├── dut/               # RTL (apb_slave.sv, fifo_sync.sv 等)
├── tb/                # UVM / cocotb テストベンチ
├── scripts/           # 回帰テストハーネス (test_harness.py)
└── Makefile           # lint + sim 一括実行
```

## まずは高速 Lint を CI の第1関門に置く
シミュレーションの前に `--lint-only` を回すだけで、ビット幅不一致やラッチ推論を数ミリ秒で検出できます。
```bash
verilator --lint-only -Wall -Wno-fatal dut/apb_slave.sv
```
実機環境（Verilator 5.055 devel）での計測では、`apb_slave.sv` の lint 通過は **0.013秒** で完了します。

## cocotb / SVA による自動回帰のベンチマーク
3つの典型ブロック（`fifo_sync` / `arbiter_rr` / `skid_buffer`）を Python ハーネス（`test_harness.py`）で連続回帰した実測結果は以下の通りです。

| モジュール | 処理内容 | 実測時間 | 結果 |
| :--- | :--- | :--- | :--- |
| `fifo_sync` | lint + sim | 15.56s | PASS |
| `arbiter_rr` | lint + sim | 15.29s | PASS |
| `skid_buffer` | lint + sim | 15.47s | PASS |

合計 **46.43秒** で3モジュールの lint + sim が完結するため、GitHub Actions 等の PR ゲートとしても現実的な実行時間です。

## UVM コンポーネント分離の勘所
Verilator で UVM 構成を扱う際は、最初から全機能（複雑な Factory オーバーライドや多層 Virtual Sequence）を詰め込むとビルドエラーの切り分けが重くなります。以下の最小セットから段階的に育てるのが安全です。
1. **Interface + Clocking Block** で DUT との境界を固定する
2. **Driver / Monitor** を先に疎通させ、波形（FST/VCD）でプロトコル準拠を確認する
3. **Scoreboard + SVA** で仕様違反を自動判定し、最後に Coverage / RAL を足す

## フル構成テンプレート・環境構築スポット支援
AMBA APB3 スレーブ向けの完全 UVM 環境（Agent / Driver / Monitor / Scoreboard / Coverage / RAL）、AXI/AHB 応用例、Docker 再現定義、AI 検証プロンプトガイド一式をまとめたスターターキットを公開しています。

- **技術実証ポートフォリオ＆ベンチマーク一覧**: https://dev-automation-portfolio.pages.dev
- **BOOTH（ZIP一式・4,980円）**: https://pepesoft.booth.pm/items/9356855
- **note（解説記事＋ZIP配布）**: https://note.com/real_alpaca3176/n/nb2a446b9ba4b

既存の FPGA/ASIC プロジェクトへの Verilator + cocotb / SVA CI 導入支援もスポットでお受けしています。
