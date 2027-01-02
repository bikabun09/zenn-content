---
title: "Verilator 5 -Wall警告20種トリアージ辞典：最小再現コードとCI安全な修正差分"
emoji: "🧰"
type: "tech"
topics: ["verilator", "systemverilog", "verilog", "fpga", "ci"]
published: false
---

## はじめに：レガシーRTLに `-Wall` を当てると最初に起きること

Verilator 5 で既存の SystemVerilog / Verilog リポジトリに `verilator --lint-only -Wall` を初めて実行すると、数十〜数百件の警告が一気に出ます。ここで `-Wno-fatal` やグローバルな `lint_off` で全件握りつぶしてしまうと、**本来のバグ（意図しないラッチ、ビット幅切り詰め、非同期リセット混在、組み合わせループ）まで CI をすり抜けます**。

この記事では、実機（Verilator 5.020 / 5.055）や外部 OSS IP の監査で頻出する **20種の警告** について、原因・最小再現・修正差分・`lint_off` の是非をトリアージ辞典としてまとめます。

---

## 警告トリアージの基本原則（3段階）

1. **即修正（バグ直結）**：`LATCH`、`BLKSEQ`、`COMBDLY`、`MULTIDRIVEN`、`UNDRIVEN`、`SYNCASYNCNET`、`CASEINCOMPLETE`、`CASEOVERLAP`、`UNOPTFLAT`
2. **設計基準を決めて修正（CIゲート化推奨）**：`WIDTHEXPAND`、`WIDTHTRUNC`、`WIDTHCONCAT`、`ALWCOMBORDER`、`PINMISSING`
3. **局所許容または整理（ノイズ分離）**：`UNUSED` / `UNUSEDSIGNAL`、`UNUSEDPARAM`、`PINCONNECTEMPTY`、`DECLFILENAME`、`TIMESCALEMOD`、`EOFNEWLINE`

```bash
# まず警告種別ごとに件数を集計して優先度を決める
verilator --lint-only -Wall --assert rtl/*.sv 2>&1 \
  | grep -oE '%Warning-[A-Z0-9_]+' | sort | uniq -c | sort -rn
```

---

## 20種トリアージ辞典（最小再現・修正差分）

### 1. `WIDTHEXPAND`（実機確認済み）
- **原因**：比較や演算の左右辺でビット幅が異なり、狭い側が暗黙拡張される（`clk_cnt == CLKS_PER_BIT - 1` など）。
- **最小再現**（Verilator 5.020 実測ログ）：
```text
%Warning-WIDTHEXPAND: uart_tx.sv:48:23: Operator EQ expects 32 bits on the LHS,
  but LHS's VARREF 'clk_cnt' generates 16 bits.
```
- **修正差分**：
```diff
+ localparam logic [15:0] BIT_MAX = 16'(CLKS_PER_BIT - 1);
  logic [15:0] clk_cnt;
- if (clk_cnt == CLKS_PER_BIT - 1) begin
+ if (clk_cnt == BIT_MAX) begin
```

### 2. `WIDTHTRUNC`
- **原因**：広い演算結果を狭いレジスタへ代入して上位ビットが切り詰められる。
- **最小再現**：
```systemverilog
logic [7:0] a, b, y;
assign y = a + b; // 9bit -> 8bit
```
- **修正差分**：
```diff
- assign y = a + b;
+ assign y = (a + b)[7:0]; // もしくは logic [8:0] y に拡張
```

### 3. `WIDTHCONCAT`
- **原因**：ビット結合 `{...}` 内にサイズ未指定リテラル `0` を書く（32ビットに展開される）。
- **修正差分**：
```diff
- assign out = {valid, 0};
+ assign out = {valid, 1'b0};
```

### 4. `UNOPTFLAT`
- **原因**：組み合わせループ、または同一パックベクタ内での自己参照依存により Verilator のフラットスケジューリングが破綻する。
- **最小再現**：
```systemverilog
logic [3:0] chain;
assign chain[0] = in_bit;
assign chain[3:1] = chain[2:0]; // 同一ベクタへの連続代入
```
- **修正差分**：
```diff
- logic [3:0] chain;
- assign chain[0] = in_bit;
- assign chain[3:1] = chain[2:0];
+ logic c0, c1, c2, c3;
+ assign c0 = in_bit;
+ assign c1 = c0;
+ assign c2 = c1;
+ assign c3 = c2;
```
※ 真の循環ループがある場合はレジスタを挟むか、論理構造を修正します。`lint_off UNOPTFLAT` は最後の手段です。

### 5. `LATCH`
- **原因**：`always_comb` 内で全分岐が代入されておらず、意図しないラッチが推論される。
- **修正差分**：
```diff
  always_comb begin
+   y = '0;
    if (en) y = d;
  end
```

### 6. `BLKSEQ`
- **原因**：クロック同期の `always_ff` 内でブロッキング代入 `=` を使用している。
- **修正差分**：
```diff
  always_ff @(posedge clk) begin
-   q = d;
+   q <= d;
  end
```

### 7. `COMBDLY`
- **原因**：組み合わせ回路の `always_comb` 内でノンブロッキング代入 `<=` を使用している。
- **修正差分**：
```diff
  always_comb begin
-   y <= a & b;
+   y = a & b;
  end
```

### 8. `MULTIDRIVEN`
- **原因**：同一信号に対して複数の `always` ブロックや `assign` がドライブしている。
- **修正差分**：ドライバを1つの `always_ff` または `always_comb` に統合する。

### 9. `UNDRIVEN`
- **原因**：宣言・参照されているのにどこからも代入されていない信号／出力ポート。
- **修正差分**：明示的に値を代入するか、不要ポートを削除する。

### 10. `SYNCASYNCNET`
- **原因**：非同期リセット線（`rst_n`）を通常の同期データ論理にも混用している。
- **修正差分**：リセットネットをデータパスから分離し、同期化済み信号を別途定義する。

### 11. `CASEINCOMPLETE`
- **原因**：`case` 文が取り得る全値（`enum` やビット列）を網羅していない。
- **修正差分**：
```diff
  unique case (state)
    IDLE: next_state = RUN;
    RUN:  next_state = IDLE;
+   default: next_state = IDLE;
  endcase
```

### 12. `CASEOVERLAP`
- **原因**：`casex` や複数の `case` 項目が同じ入力値に同時にマッチする。
- **修正差分**：優先順位を明示するか、`case inside` / `if-else if` へ書き換える。

### 13. `ALWCOMBORDER`
- **原因**：`always_comb` 内で、後から代入される変数を先に参照している。
- **修正差分**：依存関係が上から下へ流れる順序に並べ替える。

### 14. `PINMISSING`
- **原因**：サブモジュールのインスタンス化でポート接続を省略している。
- **修正差分**：全ポートを明示接続する（`.*` を使う場合も未接続チェックを CI に残す）。

### 15. `PINCONNECTEMPTY`
- **原因**：`.debug_out()` のように意図的に空接続にしている。
- **修正差分**：意図的な未使用出力であれば該当行のみ局所的に抑制する。
```systemverilog
/* verilator lint_off PINCONNECTEMPTY */
sub u_sub (.clk(clk), .debug_out());
/* verilator lint_on PINCONNECTEMPTY */
```

### 16. `UNUSEDSIGNAL` / `UNUSED`
- **原因**：宣言された内部信号や入力ポートが一度も読まれていない。
- **修正差分**：デッドコードを削るか、AXI/APB インターフェース互換で残す信号のみコメント付きで局所 `lint_off` にする。

### 17. `UNUSEDPARAM`
- **原因**：パラメータが宣言されているがモジュール内で未使用。
- **修正差分**：`generate` / `assert` で使うか削除する。

### 18. `DECLFILENAME`
- **原因**：モジュール名とファイル名が一致していない（`foo.sv` に `module bar` など）。
- **修正差分**：可能であればファイル名をモジュール名に合わせる。移行期のみ CLI に `-Wno-DECLFILENAME` を付ける。

### 19. `TIMESCALEMOD`
- **原因**：一部モジュールだけ `` `timescale `` が欠落している。
- **修正差分**：全ソースでヘッダを統一するか、Verilator コマンドに `--timescale 1ns/1ps` を付与する。

### 20. `EOFNEWLINE`
- **原因**：ファイル末尾に改行コード（LF）がない。
- **修正差分**：エディタまたは pre-commit フックで末尾 LF を自動付与する。

---

## CI で運用するおすすめの `.vlt`（Waiver）方針

コード自体を触りたくない外部 OSS IP では、ソースを書き換える代わりに **Waiver ファイル（`.vlt`）** を使い、「どのファイルのどの警告をなぜ許容したか」を Git でレビュー可能にします。

```systemverilog
// lint_waiver.vlt — 対象ファイルとルールを最小範囲に限定
`verilator_config
lint_off -rule DECLFILENAME -file "vendor/*"
lint_off -rule UNUSEDSIGNAL -file "vendor/axis_adapter.sv" -match "*tuser*"
```

```bash
verilator --lint-only -Wall --assert lint_waiver.vlt rtl/*.sv
```

---

## まとめ：まず「件数集計 → 3段階分類 → 局所 `.vlt`」で回す

1. `-Wno-fatal` による全件握りつぶしは避ける。
2. `sort | uniq -c | sort -rn` で警告種別ごとの件数を可視化する。
3. **バグ直結9種** を最優先で潰し、残りをサイズ明示や `.vlt` で段階的に CI ゲート化する。

---

## 関連リソース（完全オフライン / 商用EDA不要）

- **スポットRTL監査（BOOTH ¥39,800）**：既存 RTL の `-Wall` 警告トリアージ・負テスト・再現 Makefile 一式を固定単価で納品します。  
  https://pepesoft.booth.pm/items/9463780?utm_source=zenn&utm_medium=article_cta&utm_campaign=verilator5_wall_triage
- **サンプル監査レポート（APB3 / AXI4-Lite）**：  
  https://dev-automation-portfolio.pages.dev/sample_apb3_axi4lite_audit_report_ja
- **Verilator 5 + cocotb 実践ガイド（Zenn Book・¥2,900）**：  
  https://zenn.dev/bikabun06/books/verilator5-cocotb-ci-guide?utm_source=zenn&utm_medium=article_cta&utm_campaign=verilator5_wall_triage
- **OSS 検証スターター（GitHub・MIT）**：  
  https://github.com/bikabun09/verilator5-ci-lite
