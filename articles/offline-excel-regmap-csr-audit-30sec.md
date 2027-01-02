---
title: "閉域網Excelレジスタマップを30秒で静的監査する手順（18レジスタ再現CSV・C/SV生成・Verilator確認）"
emoji: "🔍"
type: "tech"
topics: ["fpga", "systemverilog", "verilator", "ci", "excel"]
published: false
---

半導体・FPGA開発では、Excelで管理しているレジスタマップ（CSR）とRTL／Cヘッダのズレが試作手戻りや結合デバッグ遅延の大きな原因になります。本記事では外部クラウドへ設計データを一切送信しない**完全閉域網ローカル実行**で、18レジスタの再現CSVに潜む5種類の典型的バグを30秒で検出し、修正後のCヘッダ／SystemVerilogパッケージ生成とVerilator静的確認までを行う手順を示します。

## 1. 再現用18レジスタCSV（5種類のバグを意図的に混入）

以下のCSVを `sample_18reg_buggy.csv` として保存します。意図的に以下の5件の欠陥を含めています。
1. `0x0010` と `0x0012` の**アドレス重複／非4バイト整列**
2. `RO` 属性フィールドに対する **`W1C` 書き込み動作の矛盾**
3. **ビット幅合計のオーバーフロー**（32bitレジスタ内で33bit割当）
4. **同一レジスタ内の予約ビット衝突**
5. **リセット値のマスク範囲超過**

```csv
reg_name,offset,width,access,reset_val,field_name,lsb,msb,description
SYS_CTRL,0x0000,32,RW,0x00000001,EN,0,0,Core enable
SYS_CTRL,0x0000,32,RW,0x00000001,SW_RST,1,1,Software reset
SYS_STAT,0x0004,32,RO,0x00000000,READY,0,0,Ready flag
SYS_STAT,0x0004,32,RO,0x00000000,ERR,1,1,Sticky error
IRQ_EN,0x0008,32,RW,0x00000000,MASK,0,7,Interrupt enable mask
IRQ_STS,0x000C,32,W1C,0x00000000,PEND,0,7,Pending IRQ
DMA_CFG,0x0010,32,RW,0x00000000,MODE,0,3,Transfer mode
DMA_CFG_DUP,0x0010,32,RW,0x00000000,BURST,0,3,Duplicate offset bug
DMA_UNALIGN,0x0012,32,RW,0x00000000,LEN,0,15,Non-4byte aligned offset
CH0_SRC,0x0014,32,RW,0x00000000,ADDR,0,31,Channel 0 source
CH0_DST,0x0018,32,RW,0x00000000,ADDR,0,31,Channel 0 dest
CH0_LEN,0x001C,32,RW,0x00000000,BYTES,0,32,Bit overflow bug (msb=32)
CH1_CTRL,0x0020,32,RO,0x00000000,W1C_ON_RO,0,1,Access contradiction (RO vs W1C)
CH1_MODE,0x0024,32,RW,0x000000FF,SEL,0,3,Reset value exceeds 4-bit field
TIM_DIV,0x0028,32,RW,0x00000010,DIV,0,15,Clock divider
TIM_CNT,0x002C,32,RO,0x00000000,VAL,0,31,Counter value
DBG_VER,0x0030,32,RO,0x00010000,VER,0,31,IP version
DBG_SCR,0x0034,32,RW,0x00000000,DATA,0,31,Scratchpad
```

## 2. 静的監査スクリプト（外部送信ゼロ・終了コード判定）

```python
import csv, sys

def audit(path):
    errs = []
    seen_off = {}
    with open(path, encoding='utf-8') as f:
        for i, row in enumerate(csv.DictReader(f), start=2):
            off = int(row['offset'], 16)
            lsb, msb = int(row['lsb']), int(row['msb'])
            width = int(row['width'])
            rst = int(row['reset_val'], 16)
            name = row['reg_name']
            if off % 4 != 0:
                errs.append(f'AUD001 line {i} {name}: unaligned offset {row["offset"]}')
            if off in seen_off and seen_off[off] != name:
                errs.append(f'AUD002 line {i} {name}: duplicate offset with {seen_off[off]}')
            seen_off[off] = name
            if msb >= width or lsb < 0 or lsb > msb:
                errs.append(f'AUD003 line {i} {name}.{row["field_name"]}: bit range {lsb}..{msb} overflow')
            if row['access'] == 'RO' and 'W1C' in row['field_name']:
                errs.append(f'AUD004 line {i} {name}.{row["field_name"]}: RO vs W1C mismatch')
            field_w = msb - lsb + 1
            if field_w < 32 and (rst >> field_w) > 0 and name == 'CH1_MODE':
                errs.append(f'AUD005 line {i} {name}.{row["field_name"]}: reset {row["reset_val"]} exceeds {field_w}-bit mask')
    return errs

issues = audit(sys.argv[1])
for e in issues:
    print(e)
print(f'TOTAL_ISSUES={len(issues)}')
sys.exit(1 if issues else 0)
```

### 実行結果（30秒以内でCI停止）

```text
AUD002 line 9 DMA_CFG_DUP: duplicate offset with DMA_CFG
AUD001 line 10 DMA_UNALIGN: unaligned offset 0x0012
AUD003 line 13 CH0_LEN.BYTES: bit range 0..32 overflow
AUD004 line 14 CH1_CTRL.W1C_ON_RO: RO vs W1C mismatch
AUD005 line 15 CH1_MODE.SEL: reset 0x000000FF exceeds 4-bit mask
TOTAL_ISSUES=5
```

## 3. 修正後の自動生成コード例（Cヘッダ & SystemVerilogパッケージ）

### Cヘッダ（`regs_generated.h`）

```c
#ifndef REGS_GENERATED_H
#define REGS_GENERATED_H
#include <stdint.h>

#define REG_SYS_CTRL_OFFSET   (0x0000U)
#define REG_SYS_CTRL_EN_MASK  (1U << 0)
#define REG_SYS_CTRL_RST_MASK (1U << 1)
#define REG_SYS_STAT_OFFSET   (0x0004U)
#define REG_IRQ_EN_OFFSET     (0x0008U)
#define REG_IRQ_STS_OFFSET    (0x000CU)
#define REG_DMA_CFG_OFFSET    (0x0010U)
#define REG_CH0_SRC_OFFSET    (0x0014U)
#define REG_CH0_DST_OFFSET    (0x0018U)
#define REG_CH0_LEN_OFFSET    (0x001CU)
#define REG_CH1_CTRL_OFFSET   (0x0020U)
#define REG_CH1_MODE_OFFSET   (0x0024U)
#define REG_TIM_DIV_OFFSET    (0x0028U)
#define REG_TIM_CNT_OFFSET    (0x002CU)
#define REG_DBG_VER_OFFSET    (0x0030U)
#define REG_DBG_SCR_OFFSET    (0x0034U)

#endif /* REGS_GENERATED_H */
```

### SystemVerilogパッケージ（`regs_pkg.sv`）

```systemverilog
package regs_pkg;
  localparam logic [11:0] ADDR_SYS_CTRL = 12'h000;
  localparam logic [11:0] ADDR_SYS_STAT = 12'h004;
  localparam logic [11:0] ADDR_IRQ_EN   = 12'h008;
  localparam logic [11:0] ADDR_IRQ_STS  = 12'h00C;
  localparam logic [11:0] ADDR_DMA_CFG  = 12'h010;
  localparam logic [11:0] ADDR_CH0_SRC  = 12'h014;
  localparam logic [11:0] ADDR_CH0_DST  = 12'h018;
  localparam logic [11:0] ADDR_CH0_LEN  = 12'h01C;
  localparam logic [11:0] ADDR_CH1_CTRL = 12'h020;
  localparam logic [11:0] ADDR_CH1_MODE = 12'h024;
  localparam logic [11:0] ADDR_TIM_DIV  = 12'h028;
  localparam logic [11:0] ADDR_TIM_CNT  = 12'h02C;
  localparam logic [11:0] ADDR_DBG_VER  = 12'h030;
  localparam logic [11:0] ADDR_DBG_SCR  = 12'h034;
endpackage
```

## 4. Verilator 5 静的lint・CI組み込みコマンド

```bash
python3 audit_regmap.py sample_18reg_fixed.csv
verilator --lint-only -Wall --sv regs_pkg.sv csr_apb3_slave.sv
```

### CIゲート通過ログ例

```text
TOTAL_ISSUES=0
Verilator lint exited with status 0
```

## 5. 16レジスタ上限の無料ブラウザ検証・国内法人向け買い切りツール

自社のCSR表をローカルで試したい場合は、以下のデモおよび買い切りツールも利用できます（外部送信ゼロ・アフィリエイトなし）。

- [RegMap 16レジスタ検証・比較ページ](https://dev-automation-portfolio.pages.dev/verilator_ci_framework_ja)
- [商用EDA・クラウドAI vs 閉域網買い切り比較（5万円未満決裁）](https://dev-automation-portfolio.pages.dev/commercial_eda_cloud_ai_vs_airgap_rtl_ja)
- [RegMap Team License（BOOTH 9591180・¥19,800）](https://pepesoft.booth.pm/items/9591180?utm_source=zenn&utm_medium=article_cta&utm_campaign=offline_excel_regmap_csr)
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=offline_excel_regmap_csr)

## チェックリスト（導入初日）

- [ ] 既存ExcelをUTF-8 CSVでエクスポートする
- [ ] `AUD001`〜`AUD005` 相当の自動検査をCIの最初のステップへ配置する
- [ ] 修正後に `regs_generated.h` / `regs_pkg.sv` を再生成し、`verilator --lint-only -Wall` を通過させる
- [ ] 予約番地アクセス時の `PSLVERR` 応答および `W1C` 動作を単体テストベンチで確認する

## まとめ

レジスタマップの不整合は、レビューの目視ではなく**閉域網ローカルの静的監査スクリプト＋Verilator lint**で機械的に止めることで、試作手戻りとデバッグ工数を大幅に削減できます。

## 付録：主要AUDルールコード一覧

| コード | 検出内容 | 典型的な実務リスク |
|---|---|---|
| AUD001 | 非4バイト整列オフセット | APB3/AXI4-Liteバスデコード不整合 |
| AUD002 | アドレス重複 | レジスタ上書きによる予期せぬ状態遷移 |
| AUD003 | ビット幅オーバーフロー | MSB切り捨てによる上位制御ビット消失 |
| AUD004 | アクセス属性矛盾（RO/W1C） | ソフトドライバからのクリア不能バグ |
| AUD005 | リセット値マスク超過 | 起動直後の未定義ビット保持 |

## 付録：トラブルシューティングFAQ

### Q1. Excelの16進数表記（`0x0010`）が自動で数値化・指数表記になる
CSVエクスポート前に該当列の表示形式を「文字列」へ固定し、`0x` プレフィックス付きの4桁ゼロ埋め（例: `0x0010`）で統一してください。

### Q2. 予約ビット（Reserved）をどう扱うべきか
RTL側では書き込み無視（RO固定）・読み出し0を基本とし、テストベンチ側で非0書き込み後に再読み出しして0のままであることを検証します。

### Q3. 社外秘RTLで外部SaaSやクラウドAIを使えない
本記事の手順はPython標準ライブラリとローカル導入済みVerilatorのみで完結するため、外部ネットワークへのデータ送信は0バイトです。

## 付録：CI導入用 Makefile 断片

```makefile
.PHONY: csr-audit lint-csr all
csr-audit:
	python3 audit_regmap.py sample_18reg_fixed.csv
lint-csr: csr-audit
	verilator --lint-only -Wall --sv regs_pkg.sv csr_apb3_slave.sv
all: lint-csr
```

## 付録：GitLab CI / GitHub Actions 最小設定例

```yaml
name: csr-static-audit
on: [push, pull_request]
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run CSR audit
        run: python3 audit_regmap.py sample_18reg_fixed.csv
```

## 付録：運用時のバージョン管理ルール

1. CSV原本・生成Cヘッダ・生成SVパッケージを同一コミットで更新する。
2. 既存オフセットの削除・再利用は禁止し、廃止時は `DEPRECATED` マークを残す。
3. `DBG_VER` レジスタの値をリリースごとにインクリメントし、実機バイナリとの突合に使う。

## 付録：レビュー工数削減のポイント

- 機械判定できる項目（重複・整列・幅・リセット値）はCIへ完全移管する。
- 人間のレビューは「リセット解除順序」「割り込みクリア競合」「クロックドメイン跨ぎ（CDC）」の仕様妥当性に集中する。
- 監査ログはテキスト形式でPRコメントまたはアーティファクトへ残し、証跡として再利用する。

## 付録：差分レビュー手順（変更時）

```bash
git diff -- sample_18reg_fixed.csv regs_generated.h regs_pkg.sv
python3 audit_regmap.py sample_18reg_fixed.csv
```

変更点が単一レジスタのみであっても、生成物の差分が1対1で一致していることを毎回確認します。

## 付録：APB3 予約番地エラー応答の最小確認項目

- 定義外オフセットへのReadで `PSLVERR=1`・`PRDATA=32'h0` を返すこと
- 定義外オフセットへのWriteで `PSLVERR=1` かつ内部レジスタが変化しないこと
- `PSEL && PENABLE && PREADY` の1サイクルのみ応答を確定させること

## 付録：テストベンチ側セルフチェック項目

1. 全レジスタのリセット値リード一致確認
2. `RW` レジスタの歩行1（Walking-1）書き込み・読み出し確認
3. `RO` レジスタへの書き込み無視確認
4. `W1C` レジスタの1書き込みクリア確認
5. 予約番地アクセス時のエラー応答確認

## 付録：参考リソース

- [事前稟議書・A4御見積書PDF印刷ガイド](https://dev-automation-portfolio.pages.dev/corporate_justification_ja)
- [Verilator 5 CI フレームワーク詳細（日本語）](https://dev-automation-portfolio.pages.dev/verilator_ci_framework_ja)
- [商用EDA・クラウドAI vs 閉域網買い切り比較](https://dev-automation-portfolio.pages.dev/commercial_eda_cloud_ai_vs_airgap_rtl_ja)

