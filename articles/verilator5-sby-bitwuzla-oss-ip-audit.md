---
title: "Verilator 5 + SymbiYosys + Bitwuzla によるエアギャップ外部RTL受入監査（98ファイル実測）"
emoji: "🛡️"
type: "tech"
topics: ["verilator", "verilog", "systemverilog", "fpga", "ci"]
published: true
---

## はじめに：なぜクラウドLLMに頼らない「決定論的RTL監査」が必要なのか

半導体・車載・産業機器・FPGA開発の現場では、外部ベンダーやOSS（Open Source Software）から受領したRTL IPを社内リポジトリへ統合する前に、**NDA（秘密保持契約）および情報セキュリティ規定を満たした状態**で品質・安全性を検査する必要があります。

しかし近年広まっているクラウドLLMベースのコードレビューは、**社外API送信が禁止されたエアギャップ環境／NDA VLAN上では利用できません**。さらに商用EDAツールの追加ライセンスは年間数百万円規模・購買稟議に数ヶ月を要するケースが大半です。

本記事では、**通信ゼロ・AI推論ゼロ・100%決定論的（Deterministic）**なオープンソース検証スタック（**Verilator 5 + Yosys + SymbiYosys + Bitwuzla**）を用い、実在する大規模OSSリポジトリ `alexforencich/verilog-ethernet`（**98 Verilog-2001ファイル**）を丸ごと受入監査した一次実測データと、実務でのトリアージ・証跡化（SARIF 2.1.0）手順を解説します。

---

## 1. 検証環境とツールチェーン実測構成

今回の一次ベンチマークは、以下の固定ツールチェーンで外部ネットワークを遮断したローカルLinux環境（`--workers 8`）にて実行しています。

| 項目 | 実測バージョン / 設定 |
| :--- | :--- |
| Audit CLI | `rtl-verify 1.0.0`（Zero-AI / Offline Deterministic Mode） |
| Simulator / Lint | `Verilator 5.055 devel rev v5.054-568-g9cc4d2c19 (mod)` |
| Synthesis / Elaboration | `Yosys 0.71+211`（Clang 21.1.8 Release） |
| Formal Orchestrator | `SBY v0.71-7-gb21f778` |
| SMT Solver | `Bitwuzla 0.9.1` |
| 対象リポジトリ | `alexforencich/verilog-ethernet`（commit `77320a9471d19c7dd383914bc049e02d9f4f1ffb`） |
| 対象ディレクトリ | `rtl/`（Verilog-2001、**98ファイル**） |
| 所要時間 | **60.9秒**（並列8ワーカー） |

### 1.1 選定時に確認した境界条件（`common_cells` との比較）

同じ実測バッチでは、まず `pulp-platform/common_cells`（commit `7bc4cf92`、`src/` 170ファイル）に対してもスタンドアロン走査を試みました。結果は次の通りです。

- 走査ファイル数：**170ファイル**
- 生指摘数：**414件**（`ERROR: 413`、`LATCH: 1`）
- ブロック理由：`common_cells/assertions.svh` や `` `ASSERT `` / `` `ASSERT_INIT `` / `` `FFARNC `` など、リポジトリ固有の **Bender / include フラグ**が未指定だと単独走査では413件のマクロ展開エラーが発生

この経験から、**外部RTL受入監査では「スタンドアロンで通る領域」と「ビルドシステム（Bender/FuseSoC/Makefile）のinclude解決が必要な領域」を最初から分離して記録する**ことが重要です。無理にエラーを握りつぶさず、境界条件として監査レポートに明記することで、レビューの再現性が飛躍的に高まります。

---

## 2. 98ファイル全量スキャンと `352件 → 実設計課題4件` のトリアージ実測

`alexforencich/verilog-ethernet/rtl/` に対する実行コマンドは以下の通りです。

```bash
rtl-verify scan /tmp/oss_audit_target/rtl \
  --workers 8 \
  --out /tmp/oss_audit_wave3_out/scan_all.json \
  --sarif /tmp/oss_audit_wave3_out/scan_all.sarif
```

### 2.1 生指摘（SARIF 2.1.0）の内訳

全98ファイルを **60.9秒** で走査し、SARIF 2.1.0 形式で **合計352件**（Error 2件・Warning 350件）の指摘を抽出しました。

| Verilator Rule ID | 件数 | 比率 | 一次トリアージ分類 |
| :--- | ---: | ---: | :--- |
| `PINMISSING` | 348 | 98.9% | 設計イディオム・任意ポート未接続（10ファイルに集中） |
| `BLKSEQ` | 2 | 0.6% | **実設計課題（シミュレーション競合リスク）** |
| `ERROR` | 1 | 0.3% | **実設計課題（エラボレーション失敗）** |
| `PINNOTFOUND` | 1 | 0.3% | **実設計課題（未宣言パラメータ参照）** |
| **合計** | **352** | **100.0%** | **実設計課題 4件 / イディオム 348件** |

### 2.2 `PINMISSING` 348件の集中箇所

348件の `PINMISSING` はわずか10ファイルに集中しており、特に上位5つのMAC/FIFOラッパーで336件（96.6%）を占めています。

```text
eth_mac_1g_fifo.v       : 69
eth_mac_1g_gmii.v       : 69
eth_mac_1g_rgmii.v      : 69
eth_mac_mii.v           : 67
eth_mac_10g_fifo.v      : 64
eth_mac_phy_10g_fifo.v  :  3
eth_mac_mii_fifo.v      :  2
eth_mac_phy_10g_rx.v    :  2
ip_complete.v           :  2
udp_64.v                :  1
```

大規模IPでは「未接続ポートの警告を全量人間が眺める」とアラート疲れを起こし、**本当に致命的な1件のエラーを見落とします**。必ずルール別・ファイル別に集計してから、高重大度ルール（`ERROR` / `PINNOTFOUND` / `BLKSEQ` / `LATCH` / `MULTIDRIVEN`）を優先精査するのが鉄則です。

---

## 3. 抽出された実設計課題 4件の詳細分析

### 3.1 `LINT-REAL-01`: `rtl/ssio_sdr_in_diff.v:104`（`ERROR` + `PINNOTFOUND`、計2件）

```verilog
ssio_sdr_in #(
    .TARGET(TARGET),
    .IODDR_STYLE(IODDR_STYLE),
    .CLOCK_INPUT_STYLE(CLOCK_INPUT_STYLE),
    .WIDTH(WIDTH)
) ssio_ddr_in_inst ( ... );
```

- **原因**: `ssio_sdr_in_diff.v:34-45` および `ssio_sdr_in.v:34-45` のどちらのモジュールもパラメータ `IODDR_STYLE` を宣言していません。インスタンス名が `ssio_ddr_in_inst` となっていることからも、`ssio_ddr_in_diff.v` からのコピー＆ペースト残骸であることが確認できます。
- **影響**: `` `default_nettype none `` 環境下では未宣言識別子＋未知パラメータとして**エラボレーションが確実に失敗**します。

### 3.2 `LINT-REAL-02`: `rtl/ptp_td_leaf.v:164`（`BLKSEQ`、1件）

```verilog
always @(posedge ptp_clk) begin
    ...
    td_sync_reg = !td_sync_reg; // ライン164: 順序回路内のブロッキング代入
end

always @(posedge clk) begin
    td_sync_sync1_reg <= td_sync_reg; // ライン195: 異クロックドメインのシンクロナイザへ入力
end
```

- **原因**: 同一ブロック内の兄弟レジスタはすべてノンブロッキング代入（`<=`）であるにもかかわらず、`td_sync_reg` だけブロッキング代入（`=`）が使われています。
- **影響**: シミュレータのイベント評価順序に依存する**レースコンディション（シミュレーション競合）**のリスクがあり、特にCDC（Clock Domain Crossing）境界をまたぐ信号では再現性の低いバグの原因になります。

### 3.3 `LINT-REAL-03`: `rtl/ptp_td_rel2tod.v:127`（`BLKSEQ`、1件）

- `ptp_td_leaf.v:164` とまったく同一のパターンが、`always @(posedge ptp_clk)` ブロックから `always @(posedge clk)` シンクロナイザへ供給される信号に存在します。
- 横断スキャンを行うと、**1箇所見つけたバグパターンと同一のコピー元・兄弟モジュールを機械的に洗い出せる**点が、LLMレビューにはない決定論的ツールの強みです。

---

## 4. SymbiYosys + Bitwuzla による Formal 検証の設計ポイント

Lintだけでは検出できないプロトコル違反（Valid/Readyハンドシェイク違反、TLAST境界、FIFOオーバーフロー/アンダーフロー、バックプレッシャー時のデータ損失など）は、**SymbiYosys + Bitwuzla** による Bounded Model Checking（BMC）および Cover 解析で補強します。

### 4.1 最小 `.sby` 設定テンプレート

```ini
[options]
mode bmc
depth 24

[engines]
smtbmc bitwuzla

[script]
read -formal -sv dut_wrapper.sv
prep -top dut_wrapper

[files]
dut_wrapper.sv
```

### 4.2 `mode cover` による「Vacuous Pass（空振り合格）」の排除

BMC（安全性プロパティ）だけが通っても、前提条件（`assume`）が強すぎて到達不能な状態になっていると、バグがあっても絶対に失敗しない **空振り合格** になります。必ず以下の2点をCIゲートに組み込みます。

1. `mode bmc` で違反ゼロ（`PASS`）を確認
2. `mode cover` で主要イベント（トランザクション完了・バックプレッシャー解除・FIFO満杯復帰）が実際に到達可能（`cover: PASS`）であることを確認

---

## 5. SARIF 2.1.0 による監査証跡の固定化

受入監査で最も重要なのは「**誰がいつどの条件で検査したか**」を後から第三者が再検証できる形で残すことです。SARIF 2.1.0（Static Analysis Results Interchange Format）を出力しておけば、以下の運用が可能になります。

- GitHub Code Scanning / GitLab SAST 画面へそのまま取り込み可能
- `SHA256SUMS` とあわせて保管することで、テープアウト前・納品前の改ざん検知に対応
- 社内レビュー時に「全352件のうち、ルール別根拠をもって4件を精査し、348件を既知イディオムとして許容した」と客観的に説明可能

### 5.1 監査ワークフローのチェックリスト

- [ ] 外部受領RTLのGitコミットハッシュまたはアーカイブSHA-256を記録した
- [ ] スタンドアロン走査で通る範囲と、include/マクロ解決が必要な範囲を分離した
- [ ] ルール別・ファイル別件数を集計し、高重大度ルールから優先精査した
- [ ] `BLKSEQ` / `PINNOTFOUND` / `LATCH` の各候補をソースコード行番号で一次確認した
- [ ] Formal 検証では `bmc` と `cover` の両方を実行した
- [ ] 最終レポートを SARIF 2.1.0 + Markdown/HTML で保管した

---

## 6. 社内のNDA環境へそのまま導入するための実践資料

本記事で紹介した「通信ゼロ・Zero-AI・決定論的RTL検証ゲート」をゼロから社内構築すると、Verilator 5 / SBY / Bitwuzla / SARIF 連携の整備だけでシニア技術者2週間程度の工数がかかります。

すでに検証済みのテンプレート・ハンドブック・法人導入資料も公開していますので、用途に応じてご活用ください。

- **体系的に学ぶ（Verilator 5 + SVA + cocotb）**: [Zenn 実践ハンドブック（¥2,900）](https://zenn.dev/bikabun06/books/verilator5-uvm-cocotb-handbook?utm_source=zenn&utm_medium=article&utm_campaign=oss_ip_audit)
- **すぐ動くCIテンプレート（買い切り・法人対応）**: [BOOTH Verilator CI Pro #1（個人 ¥14,800 ／ 法人 ¥37,800）](https://pepesoft.booth.pm/items/9551182?utm_source=zenn&utm_medium=article&utm_campaign=oss_ip_audit)
- **オフラインCSR／SystemVerilog／Cヘッダ生成**: [RegMap Local Studio Pro（¥3,980）](https://pepesoft.booth.pm/items/9490040?utm_source=zenn&utm_medium=article&utm_campaign=oss_ip_audit)
- **5万円未満・部門決裁で通す社内説明資料**: [1枚稟議・情シス安全証明キット（A4印刷/PDF保存・楽楽精算コピペ対応）](https://dev-automation-portfolio.pages.dev/corporate_justification_ja?utm_source=zenn&utm_medium=article&utm_campaign=oss_ip_audit)

---

## まとめ

- クラウドLLMが使えないNDA/エアギャップ環境でも、**Verilator 5 + Yosys + SymbiYosys + Bitwuzla** を組み合わせれば完全オフラインで高精度な外部RTL受入監査が可能です。
- `alexforencich/verilog-ethernet`（98ファイル）の実測では、**60.9秒・352件** の生指摘から **実設計課題4件（`PINNOTFOUND`/`ERROR` と CDC境界 `BLKSEQ`）** を決定論的に特定できました。
- 大事なのは「ツールを1回流すこと」ではなく、**境界条件の記録・ルール別トリアージ・`bmc` + `cover` 併用・SARIF 2.1.0 証跡保管**をセットでCIゲート化することです。

ぜひ自社リポジトリの受入ゲート設計の参考にしてみてください。
---

## 7. GitHub Actions（エアギャップ / Self-Hosted Runner）組込例

社内のセルフホストランナー上で PR ごとに Verilator Lint + SARIF アップロードを自動化する最小ワークフロー例です。外部API呼び出しはゼロです。

```yaml
name: offline-rtl-audit
on: [pull_request]

jobs:
  audit:
    runs-on: self-hosted
    permissions:
      security-events: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Run deterministic Verilator 5 scan
        run: |
          rtl-verify scan ./rtl --workers 8 \
            --out out/scan_all.json \
            --sarif out/scan_all.sarif
      - name: Verify SHA-256 manifest
        run: |
          sha256sum out/scan_all.json out/scan_all.sarif > out/SHA256SUMS.txt
      - name: Upload SARIF to Code Scanning
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: out/scan_all.sarif
```

## 8. 最小 SARIF 2.1.0 出力例

以下は `LINT-REAL-01`（`rtl/ssio_sdr_in_diff.v:104`）を SARIF 2.1.0 として表現した抜粋です。

```json
{
  "version": "2.1.0",
  "$schema": "https://json.schemastore.org/sarif-2.1.0.json",
  "runs": [
    {
      "tool": {
        "driver": {
          "name": "rtl-verify",
          "semanticVersion": "1.0.0"
        }
      },
      "results": [
        {
          "ruleId": "PINNOTFOUND",
          "level": "error",
          "message": {
            "text": "Parameter IODDR_STYLE passed to ssio_sdr_in is not declared."
          },
          "locations": [
            {
              "physicalLocation": {
                "artifactLocation": { "uri": "rtl/ssio_sdr_in_diff.v" },
                "region": { "startLine": 104 }
              }
            }
          ]
        }
      ]
    }
  ]
}
```

## 9. よくある質問（FAQ）

**Q. 外部OSSの `PINMISSING` 警告が大量に出る場合はどうすればよいですか？**
A. 無条件に `-Wno-PINMISSING` で全件非表示にするのではなく、一度ルール別・ファイル別に集計して「意図的な任意ポート未接続か」を監査記録に残した上で、CIゲート側でベースライン抑制を行うのが安全です。

**Q. `BLKSEQ` が検出されたら必ず実バグですか？**
A. 組み合わせ回路（`always_comb` / `always @*`）では `=` が正です。一方、順序回路（`always @(posedge clk)`）内で他クロックドメインや兄弟フリップフロップから参照されるレジスタに `=` が使われている場合は、優先的に精査すべき実設計課題となります。

**Q. クラウドLLMと併用するメリットはありますか？**
A. 公開OSSであれば補助的に利用できますが、NDA対象RTLではまず**決定論的ツールで100%オフラインの一次監査・証跡固定**を完結させることが情報セキュリティ上の大前提になります。


:::message
**閉域・法人向け RTL 検証スイート（買い切り・アフィリエイトなし）**
- [外部 OSS RTL IP 受入監査ガイド（98ファイル / 31ファイル実測）](https://dev-automation-portfolio.pages.dev/airgap_oss_ip_audit_guide_ja?utm_source=zenn&utm_medium=article_cta&utm_campaign=oss_audit)
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579943)
- [Pro#2 / Pro#3 法人ライセンス（BOOTH 9579922・¥37,800）](https://pepesoft.booth.pm/items/9579922?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579922)
- [法人導入枠（BOOTH 9579895・¥14,800〜）](https://pepesoft.booth.pm/items/9579895?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9579895)
:::

---
## 関連デモ・国内法人一括導入（任意・買い切り）
- [Verilator 5 CI フレームワーク詳細・デモ（日本語）](https://dev-automation-portfolio.pages.dev/rtl_signoff_suite_ja?utm_source=zenn&utm_medium=article&utm_campaign=sby_audit)
- [商用EDA・クラウドAI vs 閉域網買い切り比較](https://dev-automation-portfolio.pages.dev/commercial_eda_cloud_ai_vs_airgap_rtl_ja)
- [国内法人一括スイート（BOOTH 9579943・¥49,800）](https://pepesoft.booth.pm/items/9579943?utm_source=zenn&utm_medium=article_cta&utm_campaign=oss_ip_audit)
- [事前稟議書・PDF見積・インボイス70%経過措置案内](https://dev-automation-portfolio.pages.dev/corporate_justification_ja)
