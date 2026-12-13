---
title: "証券CSVのCP932文字化け・総平均法・浮動小数点誤差をゼロにする完全ローカル集計エンジンの設計と実装"
emoji: "📊"
type: "tech"
topics: ["javascript", "nodejs", "csv", "finance", "architecture"]
published: true
---

> **免責事項（金融商品取引法・税理士法・景品表示法コンプライアンス）**
> 本記事および掲載コードは、過去に約定・出力された証券会社CSVデータのローカル集計・文字コード正規化・整数演算検証に関する技術解説です。金融商品取引法上の投資助言・個別銘柄の推奨・将来の利益保証を行うものではなく、また税理士法上の税務代理・税務書類の作成・個別具体的な税務判断を提供するものでもありません。確定申告および最終的な税額計算にあたっては、各証券会社が交付する年間取引報告書および国税庁の最新法令・通達を確認のうえ、必要に応じて税理士または所轄税務署へご相談ください。

## 1. なぜ証券CSVの自前集計はExcelとナイーブなJSで必ず破綻するのか

SBI証券や楽天証券からダウンロードした約定履歴CSVを、Excelや簡易スクリプトで集計・検証しようとしたプロ投資家・個人開発者・マイクロ法人の多くが、以下の5つの構造的罠で数時間〜十数時間を溶かしています。

1. **文字コードと前置メタ行の混在**：SBI証券のCP932（Shift_JIS拡張：Windows-31J）と楽天証券のUTF-8 BOMが混在し、先頭数行のメタ情報行やRFC 4180クォート内カンマ・改行で単純な `split(',')` が即座に列ズレを起こす。
2. **浮動小数点誤差（IEEE 754）の蓄積**：JavaScriptの `Number` やExcelの浮動小数点演算では、米国株の小数株や為替レート乗算、手数料按分を繰り返すうちに1円〜数円の突合不能な丸め誤差が発生する。
3. **列マッピングの重複控除バグ**：証券会社ごとに異なる「手数料（税込）」「手数料（税抜）」「消費税」「諸費用」「金利・貸株料・逆日歩」を単純なキーワード検索で合算すると、税込列と税額列を二重控除してしまう。
4. **同日内「買 → 売 → 買」による法定総平均法の分断**：所得税法施行令第118条の「総平均法に準ずる方法」では、同一日に複数回の買付と売却がある場合、同日中の全買付を合算した単価で当日売却の原価を算出します。約定時刻順に逐次計算すると、午後の買付が反映されず証券会社の計算結果とズレが生じます。
5. **クラウドアップロードのセキュリティリスク**：資産規模・取引履歴・銘柄構成を含む証券CSVを外部サーバーへ送信すること自体が、プロ投資家や法人にとって大きな情報漏洩リスクとなります。

本記事では、これらすべての課題を**外部通信ゼロ（`fetch` / `XMLHttpRequest` / 外部CDN一切不使用）**・**`BigInt` 整数円演算**・**`file://` 直開き対応の単一HTML**として解決する完全ローカル集計エンジンの設計と、Node.jsでの10,000行ベンチマーク実測検証までを公開します。

---

## 2. 入力正規化設計：CP932 / UTF-8 BOM実バイト判別・RFC 4180・排他列マッピング

### 2.1 生バイト列からの自動デコード戦略
ブラウザの `FileReader.readAsText()` にエンコーディングを固定指定すると、SBI（CP932）と楽天（UTF-8 BOM）を混在投入した瞬間に文字化けが発生します。必ず `ArrayBuffer` / `Uint8Array` で生バイト列を受け取り、以下の3段階で確定判別します。

1. 先頭3バイトが `0xEF 0xBB 0xBF` → BOM除去して `utf-8` 復号（`utf-8-bom`）。
2. `new TextDecoder('utf-8', { fatal: true })` で厳格検証 → 成功すれば `utf-8`。
3. `TypeError` 送出時 → `new TextDecoder('shift_jis', { fatal: false })` で復号（WHATWG規格により `shift_jis` はWindows-31J / CP932として復号され、`①`・`㈱` や `表`(`0x95 0x5C`)・`能`(`0x94 0x5C`) といったダメ文字も正確に復元されます）。

### 2.2 前置メタ行スキップと排他列マッピング（二重控除防止）
証券CSVの先頭には「約定履歴照会」「出力日時」「対象期間」などのメタ行が挿入されるため、先頭30行を走査して「日付列・銘柄列・数量列・単価列」が揃う行を真のヘッダ行として自動検出し、前置行を安全にスキップします。

さらに `mapColumns()` では使用済み列インデックスを `used = new Set()` で排他管理します。特に費用列については以下の優先制御で二重加算を構造的に遮断します。

| ヘッダ構成パターン | `inclusiveFee` | `commission` | `commissionTax` | `marginAdminFee` | 設計意図 |
|---|---|---|---|---|---|
| `手数料(税込)`＋`手数料(税抜)`＋`消費税` 併記 | `手数料(税込)` を確保 | 確保しない | 確保しない（`税込`明記のため） | 独立した管理費のみ | 税込・税抜・消費税の二重・三重控除を完全防止 |
| SBI形式：`手数料/諸経費等`＋`税額` | `手数料/諸経費等` を確保 | 確保しない | `税額` を排他確保 | 諸経費重複を除外 | 税抜合算列＋別列税額の正確な合計 |
| 楽天形式：`手数料`＋`税金等`＋`諸費用` | なし | `手数料` を確保 | `税金等` を確保 | `諸費用` を確保 | 項目別列の漏れなき排他加算 |

---

## 3. 会計エンジン設計：日次バケット総平均法と信用取引FIFO・整数円演算

### 3.1 `BigInt` 固定小数点スケールと整数円演算
本エンジンでは一切の浮動小数点演算（`Number` / `parseFloat`）を排し、文字列から直接 `BigInt` へ変換します。

- 数量スケール：`QTY_SCALE = 1,000,000n`（米国株の小数株6桁まで厳密保持）
- 単価・為替スケール：`PRICE_SCALE = 10,000n` / `RATE_SCALE = 10,000n`（小数4桁まで厳密保持）
- 円換算確定時：`grossYen = (qtyScaled * unitPriceScaled * fxRateScaled) / (QTY_SCALE * PRICE_SCALE * RATE_SCALE)`（整数円・端数切捨）

### 3.2 同日「買 → 売 → 買」を分断しない日次バケット処理
現物取引は `(accountType, symbolCode)` ごとにポジション簿を分離し、同一約定日バケット内で必ず以下の順序で処理します。

1. **Phase 1（同日全買付の一括合算）**：同一日内に発生したすべての `SPOT_BUY`（午前・午後を問わない）を前日繰越残高へ一括合算し、当日確定の1株あたり平均取得単価を算出します。
   - **法定切上げモード（`CEIL`・デフォルト）**：所得税法施行令第118条の1円未満切上げ準拠 `ceil((totalCostYen * QTY_SCALE) / qtyScaled)`。
   - **按分切捨モード（`FLOOR`）**：凍結した当日総取得価額・総株数から比率按分し端数切捨。
2. **Phase 2（確定単価による同日全売却の原価計算）**：Phase 1 で確定した同日合算単価を用いて当日の `SPOT_SELL` を評価します。全量売却時は残簿価全額を消去し、複数回売却でも総取得原価を超過しない簿価保存則を担保します。

例えば同一日に「09:05 買100株@1,000円 → 11:00 売100株@1,500円 → 14:30 買100株@2,000円」が発生した場合、逐次処理では損益 `+50,000円` と誤計算されますが、本エンジンの日次バケット合算では同日買付200株（300,000円 → 平均1,500円）が先に確定するため、売却原価 `150,000円`・実現損益 `0円`・残簿価 `150,000円` として法令通りに一致します。

### 3.3 信用取引（新規建・部分返済・空売り・同日日計り・諸経費按分）
信用取引は買建（`LONG`）と売建（`SHORT`）を独立したFIFO建玉キューで管理します。
- 同一日バケット内では **Phase 3（新規建 `MARGIN_OPEN`）→ Phase 4（返済 `MARGIN_CLOSE`）** の順で処理するため、日付降順CSVで同日日計りの返済行が新規行より上に出現しても未突合エラーにならず、前日建玉がある場合もキュー先頭から正しくFIFO消化されます。
- 部分返済時の新規建手数料は `allocOpenFee = (lot.remainingOpenFee * consumeQty) / lot.remainingQty`（整数切捨）で按分し、最終返済時に端数残余を全額回収します。空売り返済時は `(openPrice - closePrice) * qty` から新規按分手数料・返済手数料・消費税・金利・貸株料・逆日歩・管理費をすべて控除します。

---

## 4. 実務境界設計：特定/一般/NISA分離・米国株為替基準日ズレ・異常行隔離

実務で最も事故が多いのは「集計できないデータを黙って0円や通常行として混ぜること」です。本エンジンでは以下の境界を監査ログとして明示的に分離します。

1. **口座区分の完全分離**：特定口座（`SPECIFIC`）・一般口座（`GENERAL`）・NISA口座（`NISA`）でポジション簿を分離し、出力サマリも「課税口座計（特定＋一般）」と「NISA非課税参考計」を分離します。
2. **米国株外貨決済と為替基準日ズレ検知**：外貨建取引で為替レートが欠損している行は `QUARANTINE_MISSING_FX_RATE` として隔離します。また、為替基準日（`fxRefDate`）と約定日（`tradeDate`）が異なる場合は整数円換算を行いつつ `WARN_FX_DATE_MISMATCH` を記録し、株式譲渡損益（申告分離課税）と外貨決済に伴う為替差損益（雑所得・総合課税）の切り分け確認対象として明示します。
3. **欠損セル・取消訂正行の隔離監査ログ**：`--` 等の欠損数値セル（`QUARANTINE_MISSING_REQUIRED_NUMERIC`）、取消・訂正・失効行（`QUARANTINE_CANCELLED_OR_AMENDED`）、配当・入出金・現引現渡などの対象外イベント（`QUARANTINE_UNSUPPORTED_TX`）、期首残不足による売却超過（`QUARANTINE_INSUFFICIENT_POSITION`）はすべて行番号と生データ付きで `quarantine` 配列へ隔離します。

---

## 5. 単一ファイル完結・オフラインHTML実行器（`file://` 直開き対応・外部通信ゼロ）

以下のHTMLをそのまま `tradelens-offline-auditor.html` として保存すれば、ローカルPC上でダブルクリック（`file://` 直開き）するだけで即座に動作します。外部JSの `import`・外部CDN・ネットワーク通信は一切含んでいません。また、コアロジック（`<script id="tradelens-core">`）は次章のNode.js検証ハーネスからそのまま抽出して自動テストできる単一ソース構造になっています。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TradeLens OSS Core — 完全ローカル証券CSV集計・監査エンジン</title>
  <style>
    :root { --bg: #0f172a; --card: #1e293b; --text: #e2e8f0; --muted: #94a3b8; --accent: #38bdf8; --ok: #22c55e; --warn: #f59e0b; --err: #ef4444; }
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--text); padding: 20px; line-height: 1.5; }
    .wrap { max-width: 1120px; margin: 0 auto; }
    h1 { font-size: 1.4rem; margin: 0 0 6px; }
    .sub { color: var(--muted); font-size: 0.9rem; margin: 0 0 18px; }
    .panel { background: var(--card); border: 1px solid #334155; border-radius: 10px; padding: 16px; margin-bottom: 16px; }
    .controls { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; }
    input[type="file"], select, button { background: #0f172a; color: var(--text); border: 1px solid #475569; border-radius: 6px; padding: 8px 12px; font-size: 0.9rem; }
    button { background: var(--accent); color: #0f172a; font-weight: 700; border: none; cursor: pointer; }
    button:hover { opacity: 0.9; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 12px; }
    .kpi { background: #0f172a; border: 1px solid #334155; border-radius: 8px; padding: 12px; }
    .kpi-label { font-size: 0.8rem; color: var(--muted); }
    .kpi-val { font-size: 1.25rem; font-weight: 700; margin-top: 4px; font-variant-numeric: tabular-nums; }
    table { width: 100%; border-collapse: collapse; font-size: 0.85rem; margin-top: 8px; }
    th, td { border-bottom: 1px solid #334155; padding: 7px 8px; text-align: left; }
    th { color: var(--muted); font-weight: 600; }
    .num { text-align: right; font-variant-numeric: tabular-nums; }
    .badge { display: inline-block; padding: 2px 7px; border-radius: 999px; font-size: 0.75rem; font-weight: 700; }
    .b-warn { background: rgba(245, 158, 11, 0.2); color: var(--warn); }
    .b-err { background: rgba(239, 68, 68, 0.2); color: var(--err); }
    .b-ok { background: rgba(34, 197, 94, 0.2); color: var(--ok); }
    .mono { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.8rem; white-space: pre-wrap; word-break: break-all; }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>TradeLens OSS Core — 完全ローカル証券CSV集計・監査エンジン</h1>
    <p class="sub">外部通信ゼロ・CP932/UTF-8 BOM自動判別・排他列マッピング・同日合算総平均法・BigInt整数円演算（file:// 単一HTML完結）</p>

    <div class="panel">
      <div class="controls">
        <input id="csvFiles" type="file" accept=".csv,.txt" multiple />
        <label>単価丸め:
          <select id="roundingMode">
            <option value="CEIL" selected>法定1円未満切上げ（所得税法施行令第118条）</option>
            <option value="FLOOR">総取得価額按分・端数切捨（管理会計）</option>
          </select>
        </label>
        <button id="runBtn" type="button">ローカル集計を実行</button>
        <button id="exportBtn" type="button">監査JSONをダウンロード</button>
      </div>
      <div id="statusMsg" class="sub" style="margin-top:10px; margin-bottom:0;">SBI・楽天証券などの約定CSVを複数選択して実行してください（データはブラウザ外へ一切送信されません）。</div>
    </div>

    <div class="grid" id="kpiGrid"></div>

    <div class="panel">
      <strong>口座・ファイル別処理メタ情報</strong>
      <div id="fileMeta"></div>
    </div>

    <div class="panel">
      <strong>隔離監査ログ・為替基準日ズレ警告（先頭100件表示）</strong>
      <div id="auditLog"></div>
    </div>
  </div>

<script id="tradelens-core">
(function (root) {
  'use strict';

  const QTY_SCALE = 1000000n;
  const PRICE_SCALE = 10000n;
  const RATE_SCALE = 10000n;

  function divFloorPos(num, den) {
    if (den <= 0n) throw new Error('Denominator must be positive');
    if (num < 0n) throw new Error('Numerator must be non-negative');
    return num / den;
  }

  function divCeilPos(num, den) {
    if (den <= 0n) throw new Error('Denominator must be positive');
    if (num < 0n) throw new Error('Numerator must be non-negative');
    if (num === 0n) return 0n;
    return (num + den - 1n) / den;
  }

  function parseDecimalToScaledBigInt(raw, scaleDigits) {
    if (raw == null) return null;
    const cleaned = String(raw)
      .replace(/[\s,¥￥$＄円株口]/g, '')
      .replace(/[＋]/g, '+')
      .replace(/[－−ー―]/g, '-')
      .trim();
    if (!cleaned || /^[-]+$/.test(cleaned) || /^(N\/A|null|undefined)$/i.test(cleaned)) {
      return null;
    }
    const m = cleaned.match(/^([+-]?)(\d+)(?:\.(\d+))?$/);
    if (!m) return null;
    const sign = m[1] === '-' ? -1n : 1n;
    const intPart = m[2];
    const fracPart = (m[3] || '').slice(0, scaleDigits).padEnd(scaleDigits, '0');
    const scaleMul = 10n ** BigInt(scaleDigits);
    return sign * (BigInt(intPart) * scaleMul + BigInt(fracPart || '0'));
  }

  function formatScaledBigInt(val, scaleDigits) {
    const neg = val < 0n;
    const abs = neg ? -val : val;
    const s = abs.toString().padStart(scaleDigits + 1, '0');
    if (scaleDigits === 0) {
      return (neg ? '-' : '') + s.replace(/\B(?=(\d{3})+(?!\d))/g, ',');
    }
    const intPart = s.slice(0, s.length - scaleDigits).replace(/\B(?=(\d{3})+(?!\d))/g, ',');
    const fracPart = s.slice(s.length - scaleDigits).replace(/0+$/, '');
    return (neg ? '-' : '') + intPart + (fracPart ? '.' + fracPart : '');
  }

  function decodeBrokerBytes(input) {
    const bytes = input instanceof Uint8Array
      ? input
      : (ArrayBuffer.isView(input)
          ? new Uint8Array(input.buffer, input.byteOffset, input.byteLength)
          : new Uint8Array(input));

    if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
      return {
        encoding: 'utf-8-bom',
        bomStripped: true,
        text: new TextDecoder('utf-8', { fatal: false }).decode(bytes.subarray(3))
      };
    }
    try {
      return {
        encoding: 'utf-8',
        bomStripped: false,
        text: new TextDecoder('utf-8', { fatal: true }).decode(bytes)
      };
    } catch (_) {
      return {
        encoding: 'cp932',
        bomStripped: false,
        text: new TextDecoder('shift_jis', { fatal: false }).decode(bytes)
      };
    }
  }

  function parseRfc4180(text) {
    const rows = [];
    let row = [];
    let field = '';
    let inQuotes = false;
    let i = 0;
    const len = text.length;

    while (i < len) {
      const ch = text[i];
      if (inQuotes) {
        if (ch === '"') {
          if (i + 1 < len && text[i + 1] === '"') {
            field += '"';
            i += 2;
            continue;
          }
          inQuotes = false;
          i += 1;
          continue;
        }
        field += ch;
        i += 1;
      } else {
        if (ch === '"' && field.length === 0) {
          inQuotes = true;
          i += 1;
        } else if (ch === ',') {
          row.push(field);
          field = '';
          i += 1;
        } else if (ch === '\r') {
          row.push(field);
          rows.push(row);
          row = [];
          field = '';
          i += (i + 1 < len && text[i + 1] === '\n') ? 2 : 1;
        } else if (ch === '\n') {
          row.push(field);
          rows.push(row);
          row = [];
          field = '';
          i += 1;
        } else {
          field += ch;
          i += 1;
        }
      }
    }
    if (field.length > 0 || row.length > 0) {
      row.push(field);
      rows.push(row);
    }
    return rows;
  }

  function normalizeHeaderCell(cell) {
    return String(cell || '')
      .replace(/^\uFEFF/, '')
      .replace(/[\r\n\t\s ]+/g, '')
      .replace(/[（［【]/g, '(')
      .replace(/[）］】]/g, ')')
      .toLowerCase();
  }

  function detectHeaderRow(rows) {
    const limit = Math.min(rows.length, 30);
    for (let r = 0; r < limit; r++) {
      const cells = rows[r].map(normalizeHeaderCell);
      if (cells.length < 4) continue;
      const hasDate = cells.some((c) => /(約定日|取引日|tradedate)/.test(c));
      const hasSymbol = cells.some((c) => /(銘柄コード|ティッカー|銘柄|symbol|ticker)/.test(c));
      const hasQty = cells.some((c) => /(数量|株数|qty|quantity)/.test(c));
      const hasPrice = cells.some((c) => /(単価|価格|price)/.test(c));
      if (hasDate && hasSymbol && hasQty && hasPrice) {
        return r;
      }
    }
    return -1;
  }

  function mapColumns(headerRow) {
    const norm = headerRow.map(normalizeHeaderCell);
    const used = new Set();

    function claimFirst(regexList) {
      for (const re of regexList) {
        for (let i = 0; i < norm.length; i++) {
          if (used.has(i)) continue;
          if (re.test(norm[i])) {
            used.add(i);
            return i;
          }
        }
      }
      return -1;
    }

    const tradeDate = claimFirst([/^約定日$/, /約定日/, /^取引日$/, /tradedate/]);
    const settleDate = claimFirst([/^受渡日$/, /受渡日/, /settledate/]);
    const symbolCode = claimFirst([/^銘柄コード$/, /銘柄コード/, /ティッカー/, /^code$/, /symbolcode|ticker/]);
    const symbolName = claimFirst([/^銘柄名$/, /^銘柄$/, /銘柄名称/, /symbolname/]);
    const accountType = claimFirst([/^口座区分$/, /^預り$/, /^口座$/, /口座区分|預り区分|預り/, /account/]);

    const sideType = claimFirst([/^売買区分$/, /^売買$/, /売買区分|side/]);
    const txType = claimFirst([/^取引区分$/, /^取引$/, /取引区分|取引種類|txtype/]);
    const creditType = claimFirst([/^信用区分$/, /信用区分|弁済区分/]);
    const status = claimFirst([/^状態$/, /^ステータス$/, /取消|訂正|status/]);

    const quantity = claimFirst([/^約定数量/, /^数量/, /約定数量|数量|株数|quantity|qty/]);
    const unitPrice = claimFirst([/^約定単価/, /^単価/, /約定単価|単価|price/]);
    const currency = claimFirst([/^通貨$/, /^決済通貨$/, /通貨|currency/]);
    const fxRefDate = claimFirst([/為替基準日|換算基準日|fxrefdate|fxdate/]);
    const fxRate = claimFirst([/為替レート|適用為替|換算レート|fxrate/]);
    const settleAmount = claimFirst([/受渡金額|決済損益|受渡代金|settleamount/]);

    // 費用列の排他確保（税込合算列と税抜・消費税列の二重加算を防止）
    const inclusiveFee = claimFirst([
      /手数料\(税込\)|委託手数料\(税込\)|手数料合計|諸費用合計|手数料\/諸経費/
    ]);

    let commission = -1;
    let commissionTax = -1;
    if (inclusiveFee === -1) {
      commission = claimFirst([/^手数料/, /委託手数料|売買手数料|手数料|commission|fee/]);
      commissionTax = claimFirst([/^消費税/, /^税額$/, /^税金等/, /手数料消費税|消費税|税額|tax/]);
    } else {
      const incLabel = norm[inclusiveFee];
      if (!/税込/.test(incLabel)) {
        commissionTax = claimFirst([/^消費税/, /^税額$/, /^税金等/, /手数料消費税/]);
      }
    }

    const marginInterest = claimFirst([/金利|日歩|買方金利/]);
    const marginLendingFee = claimFirst([/貸株料/]);
    const marginReverseRepo = claimFirst([/逆日歩|品貸料/]);
    const inclusiveCoversAdmin = inclusiveFee !== -1 && /諸費用|諸経費/.test(norm[inclusiveFee]);
    const marginAdminFee = inclusiveCoversAdmin
      ? claimFirst([/管理費|事務管理費|名義書換料/])
      : claimFirst([/管理費|事務管理費|名義書換料|諸費用|諸経費/]);

    const map = {
      tradeDate, settleDate, symbolCode, symbolName, accountType,
      txType, sideType, creditType, status,
      quantity, unitPrice, currency, fxRate, fxRefDate, settleAmount,
      inclusiveFee, commission, commissionTax,
      marginInterest, marginLendingFee, marginReverseRepo, marginAdminFee
    };

    const assigned = Object.values(map).filter((idx) => idx >= 0);
    if (new Set(assigned).size !== assigned.length) {
      throw new Error('Column mapping exclusivity invariant violated');
    }

    return { map, normalizedHeaders: norm, usedIndices: Array.from(used) };
  }

  function normalizeDate(raw) {
    const s = String(raw || '').trim();
    const m = s.match(/^(\d{4})[\/\-年](\d{1,2})[\/\-月](\d{1,2})日?$/);
    if (!m) return null;
    return `${m[1]}-${m[2].padStart(2, '0')}-${m[3].padStart(2, '0')}`;
  }

  function normalizeAccountType(raw) {
    const s = String(raw || '').trim();
    if (/NISA|ﾆｰｻ|ニーサ|成長投資|つみたて/i.test(s)) return 'NISA';
    if (/一般/.test(s)) return 'GENERAL';
    return 'SPECIFIC';
  }

  function normalizeCurrency(raw, priceHeaderNorm) {
    const s = String(raw || '').trim().toUpperCase();
    if (s === 'USD' || s === 'US$' || s === 'ドル' || s === '米ドル') return 'USD';
    if (s === 'JPY' || s === '円') return 'JPY';
    if (s) return s;
    if (priceHeaderNorm && /\(usd\)|usd|ドル/.test(priceHeaderNorm)) return 'USD';
    return 'JPY';
  }

  function classifyTransaction(txRaw, sideRaw, creditRaw, statusRaw) {
    const statusStr = String(statusRaw || '').trim();
    const combined = `${txRaw || ''} ${sideRaw || ''} ${creditRaw || ''}`.trim();

    if (/(取消|訂正|キャンセル|失効|無効)/.test(statusStr) || /(取消|訂正|キャンセル|失効)/.test(combined)) {
      return { kind: 'CANCELLED', reason: `取消/訂正行を隔離: ${statusStr || combined}` };
    }
    if (/(配当|出金|入金|入庫|出庫|分割|併合|償還|振替|現引|現渡)/.test(combined)) {
      return { kind: 'UNSUPPORTED', reason: `売買外・別境界イベントを隔離: ${combined}` };
    }

    const isMargin = /(信用|制度|一般信|日計|買建|売建|返済|弁済)/.test(combined);
    if (isMargin) {
      const isClose = /(返済|弁済|決済|売埋|買埋)/.test(combined);
      const isBuy = /(買|ロング|LONG)/i.test(combined);
      const isSell = /(売|ショート|SHORT)/i.test(combined);
      if (isClose) {
        if (/返済売|売埋|買建返済/.test(combined) || (isSell && !isBuy)) return { kind: 'MARGIN_CLOSE_LONG' };
        if (/返済買|買埋|売建返済/.test(combined) || (isBuy && !isSell)) return { kind: 'MARGIN_CLOSE_SHORT' };
        return { kind: 'UNSUPPORTED', reason: `信用返済区分を特定不可: ${combined}` };
      }
      if (/新規買|買建/.test(combined) || (isBuy && !isSell)) return { kind: 'MARGIN_OPEN_LONG' };
      if (/新規売|売建/.test(combined) || (isSell && !isBuy)) return { kind: 'MARGIN_OPEN_SHORT' };
      return { kind: 'UNSUPPORTED', reason: `信用新規区分を特定不可: ${combined}` };
    }

    if (/(買|購入|BUY)/i.test(combined) && !/(売|SELL)/i.test(combined)) return { kind: 'SPOT_BUY' };
    if (/(売|売却|SELL)/i.test(combined) && !/(買|BUY)/i.test(combined)) return { kind: 'SPOT_SELL' };
    return { kind: 'UNSUPPORTED', reason: `売買区分を特定不可: ${combined}` };
  }

  function convertFeeToYen(rawVal, colIdx, normalizedHeaders, currency, fxRateScaled) {
    if (colIdx < 0 || rawVal == null || String(rawVal).trim() === '') return 0n;
    const parsed = parseDecimalToScaledBigInt(rawVal, 4);
    if (parsed == null) return 0n;
    const absVal = parsed < 0n ? -parsed : parsed;
    const hdr = normalizedHeaders[colIdx] || '';
    const isExplicitJpy = /\(円\)|\(jpy\)|円/.test(hdr);
    if (currency === 'JPY' || isExplicitJpy) {
      return divFloorPos(absVal, PRICE_SCALE);
    }
    return divFloorPos(absVal * fxRateScaled, PRICE_SCALE * RATE_SCALE);
  }

  function processBrokerCsvBatch(files, options) {
    const opts = Object.assign({ unitCostRounding: 'CEIL' }, options || {});
    const events = [];
    const quarantine = [];
    const warnings = [];
    const fileReports = [];
    let seq = 0;

    for (const file of files) {
      const decoded = decodeBrokerBytes(file.bytes);
      const rows = parseRfc4180(decoded.text);
      const headerIdx = detectHeaderRow(rows);
      if (headerIdx < 0) {
        quarantine.push({
          file: file.name,
          rowNumber: 0,
          code: 'QUARANTINE_HEADER_NOT_FOUND',
          reason: '必須列（約定日・銘柄・数量・単価）を含むヘッダ行を検出できませんでした',
          rawRow: []
        });
        fileReports.push({
          name: file.name,
          encoding: decoded.encoding,
          bomStripped: decoded.bomStripped,
          skippedMetaRows: rows.length,
          dataRows: 0,
          columnMap: null
        });
        continue;
      }

      const { map, normalizedHeaders } = mapColumns(rows[headerIdx]);
      let dataRows = 0;

      for (let r = headerIdx + 1; r < rows.length; r++) {
        const cols = rows[r];
        if (!cols || cols.every((c) => String(c || '').trim() === '')) continue;
        dataRows += 1;
        const rowNumber = r + 1;
        const get = (idx) => (idx >= 0 && idx < cols.length ? cols[idx] : '');

        const cls = classifyTransaction(get(map.txType), get(map.sideType), get(map.creditType), get(map.status));
        if (cls.kind === 'CANCELLED') {
          quarantine.push({ file: file.name, rowNumber, code: 'QUARANTINE_CANCELLED_OR_AMENDED', reason: cls.reason, rawRow: cols });
          continue;
        }
        if (cls.kind === 'UNSUPPORTED') {
          quarantine.push({ file: file.name, rowNumber, code: 'QUARANTINE_UNSUPPORTED_TX', reason: cls.reason, rawRow: cols });
          continue;
        }

        const tradeDate = normalizeDate(get(map.tradeDate));
        const settleDate = normalizeDate(get(map.settleDate)) || tradeDate;
        const symbolCode = String(get(map.symbolCode) || get(map.symbolName) || '').trim();
        const symbolName = String(get(map.symbolName) || symbolCode).trim();
        const qtyScaled = parseDecimalToScaledBigInt(get(map.quantity), 6);
        const unitPriceScaled = parseDecimalToScaledBigInt(get(map.unitPrice), 4);

        if (!tradeDate || !symbolCode || qtyScaled == null || qtyScaled <= 0n || unitPriceScaled == null || unitPriceScaled < 0n) {
          quarantine.push({
            file: file.name,
            rowNumber,
            code: 'QUARANTINE_MISSING_REQUIRED_NUMERIC',
            reason: '必須項目（約定日・銘柄・正の数量・単価）の欠損または不正セルを隔離',
            rawRow: cols
          });
          continue;
        }

        const accountType = normalizeAccountType(get(map.accountType));
        const priceHeader = map.unitPrice >= 0 ? normalizedHeaders[map.unitPrice] : '';
        const currency = normalizeCurrency(get(map.currency), priceHeader);

        let fxRateScaled = RATE_SCALE;
        if (currency !== 'JPY') {
          const parsedFx = parseDecimalToScaledBigInt(get(map.fxRate), 4);
          if (parsedFx == null || parsedFx <= 0n) {
            quarantine.push({
              file: file.name,
              rowNumber,
              code: 'QUARANTINE_MISSING_FX_RATE',
              reason: `外貨取引(${currency})の為替レートが欠損しているため隔離`,
              rawRow: cols
            });
            continue;
          }
          fxRateScaled = parsedFx;
          const fxRefDate = normalizeDate(get(map.fxRefDate));
          if (fxRefDate && fxRefDate !== tradeDate) {
            warnings.push({
              file: file.name,
              rowNumber,
              code: 'WARN_FX_DATE_MISMATCH',
              reason: `外貨決済の為替基準日ズレを検知（約定日:${tradeDate} / 為替基準日:${fxRefDate} / 適用レート:${formatScaledBigInt(fxRateScaled, 4)}）`,
              symbolCode,
              currency
            });
          }
        }

        const feeCols = [
          map.inclusiveFee, map.commission, map.commissionTax,
          map.marginInterest, map.marginLendingFee, map.marginReverseRepo, map.marginAdminFee
        ];
        let totalFeesYen = 0n;
        for (const fc of feeCols) {
          totalFeesYen += convertFeeToYen(get(fc), fc, normalizedHeaders, currency, fxRateScaled);
        }

        const grossYen = divFloorPos(
          qtyScaled * unitPriceScaled * fxRateScaled,
          QTY_SCALE * PRICE_SCALE * RATE_SCALE
        );

        events.push({
          seq: seq++,
          file: file.name,
          rowNumber,
          tradeDate,
          settleDate,
          accountType,
          symbolCode,
          symbolName,
          kind: cls.kind,
          currency,
          qtyScaled,
          unitPriceScaled,
          fxRateScaled,
          grossYen,
          totalFeesYen
        });
      }

      fileReports.push({
        name: file.name,
        encoding: decoded.encoding,
        bomStripped: decoded.bomStripped,
        skippedMetaRows: headerIdx,
        dataRows,
        columnMap: map
      });
    }

    // 日次バケット構築（同一口座・同一銘柄・同一約定日単位で法定処理順序を強制）
    const byDate = new Map();
    for (const ev of events) {
      if (!byDate.has(ev.tradeDate)) byDate.set(ev.tradeDate, []);
      byDate.get(ev.tradeDate).push(ev);
    }
    const sortedDates = Array.from(byDate.keys()).sort();

    const spotPositions = new Map(); // key: account::symbol -> { qtyScaled, totalCostYen }
    const marginLots = new Map();    // key: account::symbol::LONG|SHORT -> Array<Lot>

    const realizedTrades = [];
    const summaryByAccount = {
      SPECIFIC: { spotRealizedPnlYen: 0n, marginRealizedPnlYen: 0n, totalFeesYen: 0n, tradeCount: 0 },
      GENERAL:  { spotRealizedPnlYen: 0n, marginRealizedPnlYen: 0n, totalFeesYen: 0n, tradeCount: 0 },
      NISA:     { spotRealizedPnlYen: 0n, marginRealizedPnlYen: 0n, totalFeesYen: 0n, tradeCount: 0 }
    };

    for (const date of sortedDates) {
      const dayEvents = byDate.get(date);

      // --- 現物: (account, symbol) 単位で同日バケット化 ---
      const spotBuckets = new Map();
      const marginOpens = [];
      const marginCloses = [];

      for (const ev of dayEvents) {
        summaryByAccount[ev.accountType].totalFeesYen += ev.totalFeesYen;
        if (ev.kind === 'SPOT_BUY' || ev.kind === 'SPOT_SELL') {
          const sk = `${ev.accountType}::${ev.symbolCode}`;
          if (!spotBuckets.has(sk)) spotBuckets.set(sk, { buys: [], sells: [] });
          if (ev.kind === 'SPOT_BUY') spotBuckets.get(sk).buys.push(ev);
          else spotBuckets.get(sk).sells.push(ev);
        } else if (ev.kind === 'MARGIN_OPEN_LONG' || ev.kind === 'MARGIN_OPEN_SHORT') {
          marginOpens.push(ev);
        } else if (ev.kind === 'MARGIN_CLOSE_LONG' || ev.kind === 'MARGIN_CLOSE_SHORT') {
          marginCloses.push(ev);
        }
      }

      // Phase 1 & Phase 2: 同日現物買付を全合算してから同日売却を評価（買→売→買分断防止）
      for (const [sk, bucket] of spotBuckets.entries()) {
        let pos = spotPositions.get(sk);
        if (!pos) {
          pos = { qtyScaled: 0n, totalCostYen: 0n };
          spotPositions.set(sk, pos);
        }

        // Phase 1: 同日すべての現物買付を一括合算
        for (const buy of bucket.buys) {
          pos.qtyScaled += buy.qtyScaled;
          pos.totalCostYen += (buy.grossYen + buy.totalFeesYen);
          summaryByAccount[buy.accountType].tradeCount += 1;
        }

        if (bucket.sells.length === 0) continue;

        // 当日確定パラメータを凍結
        const frozenDayQty = pos.qtyScaled;
        const frozenDayCost = pos.totalCostYen;
        const frozenAvgUnitYen = frozenDayQty > 0n
          ? (opts.unitCostRounding === 'FLOOR'
              ? divFloorPos(frozenDayCost * QTY_SCALE, frozenDayQty)
              : divCeilPos(frozenDayCost * QTY_SCALE, frozenDayQty))
          : 0n;

        // Phase 2: 同日確定単価で当日売却を評価
        for (const sell of bucket.sells) {
          if (sell.qtyScaled > pos.qtyScaled) {
            quarantine.push({
              file: sell.file,
              rowNumber: sell.rowNumber,
              code: 'QUARANTINE_INSUFFICIENT_POSITION',
              reason: `保有株数不足のため現物売却を隔離（売却:${formatScaledBigInt(sell.qtyScaled, 6)} / 保有:${formatScaledBigInt(pos.qtyScaled, 6)}）`,
              rawRow: [sell.tradeDate, sell.symbolCode, formatScaledBigInt(sell.qtyScaled, 6)]
            });
            continue;
          }

          let costBasisYen;
          if (sell.qtyScaled === pos.qtyScaled) {
            // 全量売却時は残簿価全額消去（簿価保存則）
            costBasisYen = pos.totalCostYen;
          } else if (opts.unitCostRounding === 'FLOOR') {
            costBasisYen = divFloorPos(frozenDayCost * sell.qtyScaled, frozenDayQty);
          } else {
            const rawCost = divFloorPos(frozenAvgUnitYen * sell.qtyScaled, QTY_SCALE);
            costBasisYen = rawCost > pos.totalCostYen ? pos.totalCostYen : rawCost;
          }

          const netProceedsYen = sell.grossYen - sell.totalFeesYen;
          const realizedPnlYen = netProceedsYen - costBasisYen;

          pos.qtyScaled -= sell.qtyScaled;
          pos.totalCostYen -= costBasisYen;

          summaryByAccount[sell.accountType].spotRealizedPnlYen += realizedPnlYen;
          summaryByAccount[sell.accountType].tradeCount += 1;
          realizedTrades.push({
            tradeDate: sell.tradeDate,
            accountType: sell.accountType,
            symbolCode: sell.symbolCode,
            kind: 'SPOT_SELL',
            qtyScaled: sell.qtyScaled,
            proceedsYen: sell.grossYen,
            feesYen: sell.totalFeesYen,
            costBasisYen,
            realizedPnlYen
          });
        }
      }

      // Phase 3: 信用新規建（同日日計りの降順CSVでも返済前に確実に建玉登録）
      for (const open of marginOpens) {
        const side = open.kind === 'MARGIN_OPEN_LONG' ? 'LONG' : 'SHORT';
        const mk = `${open.accountType}::${open.symbolCode}::${side}`;
        if (!marginLots.has(mk)) marginLots.set(mk, []);
        marginLots.get(mk).push({
          openDate: open.tradeDate,
          openPriceScaled: open.unitPriceScaled,
          openFxRateScaled: open.fxRateScaled,
          remainingQtyScaled: open.qtyScaled,
          remainingOpenFeeYen: open.totalFeesYen
        });
        summaryByAccount[open.accountType].tradeCount += 1;
      }

      // Phase 4: 信用返済（FIFO消化・部分返済手数料按分・諸経費全控除）
      for (const close of marginCloses) {
        const side = close.kind === 'MARGIN_CLOSE_LONG' ? 'LONG' : 'SHORT';
        const mk = `${close.accountType}::${close.symbolCode}::${side}`;
        const queue = marginLots.get(mk) || [];
        const availableQty = queue.reduce((acc, lot) => acc + lot.remainingQtyScaled, 0n);

        if (close.qtyScaled > availableQty) {
          quarantine.push({
            file: close.file,
            rowNumber: close.rowNumber,
            code: 'QUARANTINE_INSUFFICIENT_POSITION',
            reason: `信用建玉不足のため返済行を隔離（返済:${formatScaledBigInt(close.qtyScaled, 6)} / 建玉:${formatScaledBigInt(availableQty, 6)}）`,
            rawRow: [close.tradeDate, close.symbolCode, side, formatScaledBigInt(close.qtyScaled, 6)]
          });
          continue;
        }

        let needQty = close.qtyScaled;
        let grossPnlYen = 0n;
        let allocOpenFeeTotalYen = 0n;

        while (needQty > 0n && queue.length > 0) {
          const lot = queue[0];
          const consumeQty = needQty < lot.remainingQtyScaled ? needQty : lot.remainingQtyScaled;
          const isFullLotClose = consumeQty === lot.remainingQtyScaled;

          const allocOpenFeeYen = isFullLotClose
            ? lot.remainingOpenFeeYen
            : divFloorPos(lot.remainingOpenFeeYen * consumeQty, lot.remainingQtyScaled);

          const priceDiffScaled = side === 'LONG'
            ? (close.unitPriceScaled - lot.openPriceScaled)
            : (lot.openPriceScaled - close.unitPriceScaled);

          const legGrossPnlYen = (priceDiffScaled * consumeQty * close.fxRateScaled)
            / (PRICE_SCALE * QTY_SCALE * RATE_SCALE);

          grossPnlYen += legGrossPnlYen;
          allocOpenFeeTotalYen += allocOpenFeeYen;

          lot.remainingQtyScaled -= consumeQty;
          lot.remainingOpenFeeYen -= allocOpenFeeYen;
          needQty -= consumeQty;

          if (lot.remainingQtyScaled === 0n) {
            queue.shift();
          }
        }

        const netPnlYen = grossPnlYen - allocOpenFeeTotalYen - close.totalFeesYen;
        summaryByAccount[close.accountType].marginRealizedPnlYen += netPnlYen;
        summaryByAccount[close.accountType].tradeCount += 1;

        realizedTrades.push({
          tradeDate: close.tradeDate,
          accountType: close.accountType,
          symbolCode: close.symbolCode,
          kind: close.kind,
          qtyScaled: close.qtyScaled,
          grossPnlYen,
          allocOpenFeeYen: allocOpenFeeTotalYen,
          closeExpensesYen: close.totalFeesYen,
          realizedPnlYen: netPnlYen
        });
      }
    }

    const taxableSpotPnlYen = summaryByAccount.SPECIFIC.spotRealizedPnlYen + summaryByAccount.GENERAL.spotRealizedPnlYen;
    const taxableMarginPnlYen = summaryByAccount.SPECIFIC.marginRealizedPnlYen + summaryByAccount.GENERAL.marginRealizedPnlYen;
    const taxableTotalPnlYen = taxableSpotPnlYen + taxableMarginPnlYen;

    return {
      options: opts,
      fileReports,
      summaryByAccount,
      taxableTotal: {
        spotRealizedPnlYen: taxableSpotPnlYen,
        marginRealizedPnlYen: taxableMarginPnlYen,
        netRealizedPnlYen: taxableTotalPnlYen
      },
      nisaTotal: {
        spotRealizedPnlYen: summaryByAccount.NISA.spotRealizedPnlYen,
        marginRealizedPnlYen: summaryByAccount.NISA.marginRealizedPnlYen,
        netRealizedPnlYen: summaryByAccount.NISA.spotRealizedPnlYen + summaryByAccount.NISA.marginRealizedPnlYen
      },
      spotPositions: Object.fromEntries(spotPositions.entries()),
      marginOpenLots: Object.fromEntries(marginLots.entries()),
      realizedTrades,
      warnings,
      quarantine
    };
  }

  function processBrokerCsv(bytes, options) {
    return processBrokerCsvBatch([{ name: 'input.csv', bytes }], options);
  }

  root.TradeLensCore = {
    QTY_SCALE,
    PRICE_SCALE,
    RATE_SCALE,
    divFloorPos,
    divCeilPos,
    parseDecimalToScaledBigInt,
    formatScaledBigInt,
    decodeBrokerBytes,
    parseRfc4180,
    detectHeaderRow,
    mapColumns,
    processBrokerCsv,
    processBrokerCsvBatch
  };
})(typeof globalThis !== 'undefined' ? globalThis : window);
</script>

<script id="tradelens-ui">
(function () {
  'use strict';
  if (typeof document === 'undefined') return;

  const core = globalThis.TradeLensCore;
  let lastResult = null;

  function escapeHtml(s) {
    return String(s).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
  }

  function renderResult(res, elapsedMs) {
    const kpiGrid = document.getElementById('kpiGrid');
    kpiGrid.innerHTML = [
      ['課税口座 純実現損益（特定＋一般）', `${core.formatScaledBigInt(res.taxableTotal.netRealizedPnlYen, 0)} 円`],
      ['内訳：現物 / 信用', `${core.formatScaledBigInt(res.taxableTotal.spotRealizedPnlYen, 0)} / ${core.formatScaledBigInt(res.taxableTotal.marginRealizedPnlYen, 0)} 円`],
      ['NISA口座 参考損益（非課税）', `${core.formatScaledBigInt(res.nisaTotal.netRealizedPnlYen, 0)} 円`],
      ['隔離監査件数 / 為替警告', `${res.quarantine.length} 件 / ${res.warnings.length} 件（${elapsedMs.toFixed(1)} ms）`]
    ].map(([label, val]) => `<div class="kpi"><div class="kpi-label">${escapeHtml(label)}</div><div class="kpi-val">${escapeHtml(val)}</div></div>`).join('');

    const fileMeta = document.getElementById('fileMeta');
    fileMeta.innerHTML = '<table><thead><tr><th>ファイル</th><th>判定文字コード</th><th class="num">メタ行スキップ</th><th class="num">データ行数</th></tr></thead><tbody>'
      + res.fileReports.map((f) => `<tr><td>${escapeHtml(f.name)}</td><td><span class="badge b-ok">${escapeHtml(f.encoding)}</span></td><td class="num">${f.skippedMetaRows}</td><td class="num">${f.dataRows}</td></tr>`).join('')
      + '</tbody></table>';

    const auditItems = [
      ...res.warnings.map((w) => ({ level: 'WARN', file: w.file, row: w.rowNumber, code: w.code, reason: w.reason })),
      ...res.quarantine.map((q) => ({ level: 'QUARANTINE', file: q.file, row: q.rowNumber, code: q.code, reason: q.reason }))
    ].slice(0, 100);

    const auditLog = document.getElementById('auditLog');
    if (auditItems.length === 0) {
      auditLog.innerHTML = '<p class="sub">隔離行および警告はありません。</p>';
    } else {
      auditLog.innerHTML = '<table><thead><tr><th>種別</th><th>ファイル:行</th><th>コード</th><th>理由</th></tr></thead><tbody>'
        + auditItems.map((it) => `<tr><td><span class="badge ${it.level === 'WARN' ? 'b-warn' : 'b-err'}">${it.level}</span></td><td>${escapeHtml(it.file)}:${it.row}</td><td class="mono">${escapeHtml(it.code)}</td><td>${escapeHtml(it.reason)}</td></tr>`).join('')
        + '</tbody></table>';
    }
  }

  document.getElementById('runBtn').addEventListener('click', async () => {
    const input = document.getElementById('csvFiles');
    const statusMsg = document.getElementById('statusMsg');
    if (!input.files || input.files.length === 0) {
      statusMsg.textContent = 'CSVファイルを1件以上選択してください。';
      return;
    }
    const files = [];
    for (const f of input.files) {
      const buf = await f.arrayBuffer();
      files.push({ name: f.name, bytes: new Uint8Array(buf) });
    }
    const roundingMode = document.getElementById('roundingMode').value;
    const t0 = performance.now();
    lastResult = core.processBrokerCsvBatch(files, { unitCostRounding: roundingMode });
    const elapsedMs = performance.now() - t0;
    statusMsg.textContent = `完了: ${files.length}ファイル処理（${elapsedMs.toFixed(1)} ms・外部通信0回）`;
    renderResult(lastResult, elapsedMs);
  });

  document.getElementById('exportBtn').addEventListener('click', () => {
    if (!lastResult) return;
    const json = JSON.stringify(lastResult, (_, v) => (typeof v === 'bigint' ? v.toString() : v), 2);
    const blob = new Blob([json], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'tradelens-audit-report.json';
    a.click();
    URL.revokeObjectURL(url);
  });
})();
</script>
</body>
</html>
```

---

## 6. 再現可能なNode.js検証ハーネス全文と10,000行ベンチマーク実測結果

以下は、第5章のHTMLコードブロック内 `<script id="tradelens-core">` からコアエンジンを直接抽出し、全エッジケースを `node:assert/strict` で1円単位検証＋10,000行ベンチマーク実行する自己完結ハーネスです。外部npmパッケージは一切不要で、標準Node.js（v18以上）のみで実行可能です。

### 6.1 検証スクリプト本体（`verify_tradelens.mjs`）

```javascript
import assert from 'node:assert/strict';
import fs from 'node:fs';
import vm from 'node:vm';
import { performance } from 'node:perf_hooks';

// 1. 記事Markdown（または抽出HTML）から単一HTMLと <script id="tradelens-core"> を抽出してロード
const sourcePath = process.argv[2] || './tradelens-local-csv-backtest-architecture.md';
const rawDoc = fs.readFileSync(sourcePath, 'utf8');
const htmlMatch = rawDoc.match(/```html\n([\s\S]*?)\n```/);
const htmlBody = htmlMatch ? htmlMatch[1] : rawDoc;
const coreMatch = htmlBody.match(/<script id="tradelens-core">([\s\S]*?)<\/script>/);
assert.ok(coreMatch, 'HTML内から <script id="tradelens-core"> を抽出できませんでした');

// 外部通信・外部importがコアおよびHTML内に存在しないことを静的検査
assert.equal(/\bimport\s+[\s\S]*?from\s+['"]/.test(htmlBody), false, '単一HTML内に外部importが残存しています');
assert.equal(/\b(fetch|XMLHttpRequest|WebSocket|sendBeacon)\b/.test(htmlBody), false, '外部通信APIが残存しています');
assert.equal(/https?:\/\//.test(htmlBody), false, '単一HTML内に外部URL/CDN参照が残存しています');

const sandbox = { TextDecoder, Uint8Array, ArrayBuffer, Map, Set, BigInt, Error, Object, Array, String, Math, RegExp };
sandbox.globalThis = sandbox;
vm.runInNewContext(coreMatch[1], sandbox);
const core = sandbox.TradeLensCore;
assert.ok(core && typeof core.processBrokerCsvBatch === 'function', 'TradeLensCore のロードに失敗しました');

// 2. 外部npm不要のビルトイン CP932（Shift_JIS）厳密エンコーダ（TextDecoder逆引き構築）
function buildCp932Encoder() {
  const dec = new TextDecoder('shift_jis');
  const map = new Map();
  for (let b = 0x00; b <= 0x7f; b++) map.set(String.fromCharCode(b), [b]);
  for (let b = 0xa1; b <= 0xdf; b++) map.set(dec.decode(Uint8Array.of(b)), [b]);
  for (let lead = 0x81; lead <= 0xfc; lead++) {
    if (lead >= 0xa0 && lead <= 0xdf) continue;
    for (let trail = 0x40; trail <= 0xfc; trail++) {
      if (trail === 0x7f) continue;
      const ch = dec.decode(Uint8Array.of(lead, trail));
      if (ch && ch !== '\uFFFD' && !map.has(ch)) map.set(ch, [lead, trail]);
    }
  }
  return (str) => {
    const out = [];
    for (const ch of str) {
      const bytes = map.get(ch);
      if (!bytes) throw new Error(`CP932非対応文字: ${ch}`);
      out.push(...bytes);
    }
    return Uint8Array.from(out);
  };
}

const encodeCp932 = buildCp932Encoder();
const encodeUtf8Bom = (str) => {
  const body = Buffer.from(str, 'utf8');
  return Uint8Array.from([0xef, 0xbb, 0xbf, ...body]);
};

// --- [TEST 1] CP932実バイト列（ダメ文字「表」「能」・前置メタ行・RFC4180改行/カンマ）＋UTF-8 BOM混在 ---
{
  const sbiCp932Csv = [
    '約定履歴照会',
    '対象期間,2026/01/01-2026/01/31',
    '',
    '約定日,銘柄,銘柄コード,市場,取引,預り,約定数量,約定単価,手数料/諸経費等,税額,受渡日',
    '2026/01/05,"トヨタ,自動車\n性能表①",7203,東証,株式現物買,特定,100,1000,100,10,2026/01/07',
    '2026/01/06,"トヨタ,自動車\n性能表①",7203,東証,株式現物買,特定,200,1003,200,20,2026/01/08',
    '2026/01/06,"トヨタ,自動車\n性能表①",7203,東証,株式現物売,特定,100,1200,100,10,2026/01/08'
  ].join('\r\n') + '\r\n';

  // 税込・税抜・消費税が併記された罠ヘッダ（UTF-8 BOM）で排他マッピングを検証
  const rakutenTrapUtf8Bom = [
    '約定日,受渡日,銘柄コード,銘柄名,口座区分,取引区分,売買区分,数量［株］,単価［円］,手数料(税込),手数料(税抜),消費税',
    '2026/01/09,2026/01/13,7203,トヨタ自動車,特定,現物,売却,200,1200,110,100,10'
  ].join('\r\n') + '\r\n';

  const res = core.processBrokerCsvBatch([
    { name: 'sbi_cp932.csv', bytes: encodeCp932(sbiCp932Csv) },
    { name: 'rakuten_utf8bom.csv', bytes: encodeUtf8Bom(rakutenTrapUtf8Bom) }
  ], { unitCostRounding: 'CEIL' });

  assert.equal(res.fileReports[0].encoding, 'cp932');
  assert.equal(res.fileReports[0].skippedMetaRows, 3);
  assert.equal(res.fileReports[1].encoding, 'utf-8-bom');
  assert.equal(res.fileReports[1].bomStripped, true);

  // 罠ヘッダで税込(110)のみ計上され、税抜(100)・消費税(10)が二重加算されていないこと
  assert.equal(res.fileReports[1].columnMap.inclusiveFee, 9);
  assert.equal(res.fileReports[1].columnMap.commission, -1);
  assert.equal(res.fileReports[1].columnMap.commissionTax, -1);

  // 手計算検証:
  // 1/5買: 100*1000 + 110 = 100,110円
  // 1/6買: 200*1003 + 220 = 200,820円 → 累計300株・300,930円 → 法定切上単価 ceil(300930/300) = 1,004円
  // 1/6売100株: 120,000 - 110 - (1,004*100) = 19,490円 / 残200株・残簿価 200,530円
  // 1/9売200株(全量): 240,000 - 110 - 200,530 = 39,360円 / 残0株・残簿価 0円
  // 合計現物実現損益 = 19,490 + 39,360 = 58,850円
  assert.equal(res.taxableTotal.spotRealizedPnlYen, 58850n);
  assert.equal(res.spotPositions['SPECIFIC::7203'].qtyScaled, 0n);
  assert.equal(res.spotPositions['SPECIFIC::7203'].totalCostYen, 0n);
}

// --- [TEST 2] 同日「買 → 売 → 買」法定総平均法（所得税法施行令第118条・分断バグ防止検証） ---
{
  const sameDayCsv = [
    '約定日,銘柄コード,口座区分,取引区分,売買区分,数量,単価,手数料',
    '2026/01/10,6758,特定,現物,買付,100,1000,0',
    '2026/01/10,6758,特定,現物,売付,100,1500,0',
    '2026/01/10,6758,特定,現物,買付,100,2000,0'
  ].join('\n');

  const res = core.processBrokerCsv(Buffer.from(sameDayCsv, 'utf8'), { unitCostRounding: 'CEIL' });
  // 同日全買付200株・300,000円 → 平均1,500円 → 100株売却@1,500円の実現損益は厳密に0円、残100株・簿価150,000円
  assert.equal(res.taxableTotal.spotRealizedPnlYen, 0n);
  assert.equal(res.spotPositions['SPECIFIC::6758'].qtyScaled, 100n * core.QTY_SCALE);
  assert.equal(res.spotPositions['SPECIFIC::6758'].totalCostYen, 150000n);
}

// --- [TEST 3] 信用取引（複数日部分返済＋空売り＋諸経費全控除＋同日日計り降順CSV） ---
{
  const marginCsv = [
    '約定日,銘柄コード,口座区分,取引区分,売買区分,数量,単価,手数料,消費税,金利,貸株料,逆日歩,管理費',
    // 買建300株 → 100株部分返済 → 200株最終返済
    '2026/02/02,9984,特定,信用新規,買付,300,1000,300,30,0,0,0,0',
    '2026/02/05,9984,特定,信用返済,売付,100,1200,100,10,45,0,0,110',
    '2026/02/10,9984,特定,信用返済,売付,200,1100,200,20,90,0,0,0',
    // 空売り200株 → 返済買（貸株料・逆日歩控除）
    '2026/02/12,9984,特定,信用新規,売付,200,3000,200,20,0,0,0,0',
    '2026/02/16,9984,特定,信用返済,買付,200,2700,200,20,0,85,150,0',
    // 同日信用日計り（CSV日付降順で返済行が先に出現）
    '2026/02/18,8035,特定,信用返済,売付,100,1050,0,0,0,0,0,0',
    '2026/02/18,8035,特定,信用新規,買付,100,1000,0,0,0,0,0,0'
  ].join('\n');

  const res = core.processBrokerCsv(Buffer.from(marginCsv, 'utf8'));
  // 買建返済1: (1200-1000)*100 - 110(按分) - 265 = 19,625円
  // 買建返済2: (1100-1000)*200 - 220(残按分) - 310 = 19,470円
  // 空売返済:  (3000-2700)*200 - 220 - 455 = 59,325円
  // 日計り:    (1050-1000)*100 = 5,000円
  // 合計 = 103,420円
  assert.equal(res.taxableTotal.marginRealizedPnlYen, 103420n);
  assert.equal(res.quarantine.length, 0);
}

// --- [TEST 4] 米国株小数株・特定/一般/NISA分離・為替基準日ズレ警告・異常行隔離 ---
{
  const usAndAuditCsv = [
    '約定日,受渡日,ティッカー,銘柄名,口座区分,売買区分,数量,約定単価(USD),手数料(USD),為替レート,為替基準日,通貨,状態',
    '2026/03/02,2026/03/04,AAPL,Apple Inc.,特定,買付,0.5,200.00,0,150.00,2026/03/02,USD,約定',
    '2026/03/03,2026/03/05,AAPL,Apple Inc.,特定,買付,0.25,220.00,0,150.00,2026/03/03,USD,約定',
    '2026/03/10,2026/03/12,AAPL,Apple Inc.,特定,売付,0.25,240.00,1.00,150.00,2026/03/11,USD,約定',
    // NISA口座の同銘柄（特定口座と完全分離されること）
    '2026/03/02,2026/03/04,AAPL,Apple Inc.,NISA,買付,1,100.00,0,150.00,2026/03/02,USD,約定',
    '2026/03/10,2026/03/12,AAPL,Apple Inc.,NISA,売付,1,120.00,0,150.00,2026/03/10,USD,約定',
    // 異常行3種（取消行・欠損"--"セル・為替欠損行）
    '2026/03/11,2026/03/13,AAPL,Apple Inc.,特定,売付,0.1,240.00,0,150.00,2026/03/11,USD,取消',
    '2026/03/11,2026/03/13,AAPL,Apple Inc.,特定,買付,--,240.00,0,150.00,2026/03/11,USD,約定',
    '2026/03/11,2026/03/13,AAPL,Apple Inc.,特定,買付,0.1,240.00,0,--,2026/03/11,USD,約定'
  ].join('\n');

  const res = core.processBrokerCsv(Buffer.from(usAndAuditCsv, 'utf8'), { unitCostRounding: 'FLOOR' });
  // 特定口座: 0.5*200*150(15,000) + 0.25*220*150(8,250) = 23,250円 / 0.75株 (31,000円/株)
  // 0.25株売却: 収入 9,000 - 手数料 150 - 原価 7,750 = 1,100円
  assert.equal(res.taxableTotal.spotRealizedPnlYen, 1100n);
  // NISA口座: (120-100)*1*150 = 3,000円（課税口座へ非混入）
  assert.equal(res.nisaTotal.spotRealizedPnlYen, 3000n);
  // 為替基準日ズレ警告 1件、隔離監査ログ 3件
  assert.equal(res.warnings.length, 1);
  assert.equal(res.warnings[0].code, 'WARN_FX_DATE_MISMATCH');
  assert.deepEqual(
    Array.from(res.quarantine, (q) => q.code),
    ['QUARANTINE_CANCELLED_OR_AMENDED', 'QUARANTINE_MISSING_REQUIRED_NUMERIC', 'QUARANTINE_MISSING_FX_RATE']
  );
}

// --- [TEST 5] 10,000行規模CSVベンチマーク（実測スループット・ヒープメモリ計測） ---
{
  const TOTAL_ROWS = 10000;
  const lines = ['約定日,銘柄コード,銘柄名,口座区分,取引区分,売買区分,数量,単価,手数料,消費税,状態'];
  const symbols = ['7203', '6758', '9984', '8035', '8306'];
  for (let i = 0; i < TOTAL_ROWS; i++) {
    const pair = Math.floor(i / 2);
    const day = String((pair % 28) + 1).padStart(2, '0');
    const month = String((Math.floor(pair / 400) % 12) + 1).padStart(2, '0');
    const sym = symbols[pair % symbols.length];
    if (i % 500 === 499) {
      lines.push(`2026/${month}/${day},${sym},"テスト,銘柄",特定,現物,買付,--,1000,100,10,約定`);
    } else if (i % 2 === 0) {
      lines.push(`2026/${month}/${day},${sym},"テスト,銘柄",特定,現物,買付,100,${1000 + (pair % 50)},100,10,約定`);
    } else {
      lines.push(`2026/${month}/${day},${sym},"テスト,銘柄",特定,現物,売付,100,${1020 + (pair % 50)},100,10,約定`);
    }
  }
  const benchBuf = encodeUtf8Bom(lines.join('\r\n') + '\r\n');

  const t0 = performance.now();
  const res = core.processBrokerCsv(benchBuf, { unitCostRounding: 'CEIL' });
  const elapsedMs = performance.now() - t0;
  const mem = process.memoryUsage();
  const heapUsedMb = mem.heapUsed / (1024 * 1024);
  const rowsPerSec = Math.round((TOTAL_ROWS / elapsedMs) * 1000);

  assert.equal(res.fileReports[0].dataRows, TOTAL_ROWS);
  assert.equal(res.quarantine.length, 20); // 10000 / 500 = 20件の欠損行隔離

  console.log(JSON.stringify({
    status: 'PASS',
    nodeVersion: process.version,
    assertions: {
      cp932AndUtf8BomMixed: 'PASS',
      exclusiveFeeMapping: 'PASS',
      sameDaySpotBuySellBuy: 'PASS',
      marginPartialShortAndDayTrade: 'PASS',
      usFractionalFxMismatchAndQuarantine: 'PASS'
    },
    benchmark10k: {
      rows: TOTAL_ROWS,
      elapsedMs: Number(elapsedMs.toFixed(2)),
      rowsPerSec,
      heapUsedMb: Number(heapUsedMb.toFixed(2)),
      quarantineCount: res.quarantine.length,
      taxableNetPnlYen: res.taxableTotal.netRealizedPnlYen.toString()
    }
  }, null, 2));
}
```

### 6.2 一次実測ログ（Node.js 10,000行ベンチマーク実行結果）

```json
{
  "status": "PASS",
  "nodeVersion": "v24.20.0",
  "assertions": {
    "cp932AndUtf8BomMixed": "PASS",
    "exclusiveFeeMapping": "PASS",
    "sameDaySpotBuySellBuy": "PASS",
    "marginPartialShortAndDayTrade": "PASS",
    "usFractionalFxMismatchAndQuarantine": "PASS"
  },
  "benchmark10k": {
    "rows": 10000,
    "elapsedMs": 79.36,
    "rowsPerSec": 126013,
    "heapUsedMb": 62,
    "quarantineCount": 20,
    "taxableNetPnlYen": "8819150"
  }
}
```

---

## 7. 次のアクション：無料診断ツールと TradeLens Pro の機能境界

### Step 1：手元の証券CSVを30秒で無料診断する（登録不要・完全ローカル処理）

まずはご自身のSBI・楽天証券CSVで、CP932文字化け・改行ズレ・Excel浮動小数点誤差が潜んでいないかを無料ツールで即時確認できます。

- **文字化け・CSV構造を30秒で無料診断**：[CSV Encoding & Structure Diagnostics（無料）](https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html)
- **浮動小数点誤差とローカル集計をブラウザ体験**：[TradeLens 無料デモ版](https://dev-automation-portfolio.pages.dev/demo_tradelens.html)

### Step 2：複数年・複数口座の確定申告突合と銘柄別分析を自動化する（TradeLens Pro）

本記事に掲載したOSSコアは「単年・基本集計・監査ログ抽出」の検証基盤としてそのままご活用いただけます。一方で、複数年の繰越残高を跨ぐ投資家・複数証券口座を運用する開発者・決算突合を行うマイクロ法人向けには、買い切り版の **TradeLens Pro（2,980円）** を提供しています。

| 機能・実務観点 | 記事内OSSコア（無料） | TradeLens Pro（2,980円・買い切り） |
|---|---|---|
| CP932 / UTF-8 BOM自動判別・外部通信ゼロ | 対応 | 対応 |
| 同日合算総平均法・信用FIFO・BigInt整数円演算 | 対応 | 対応 |
| 複数年・複数証券口座（SBI/楽天/米国株）の一括自動統合 | 手動マージ前提 | **自動統合・期首残高自動引継** |
| 銘柄別プロフィットファクター（PF）・勝率・最大ドローダウン（DD）分析 | 未搭載 | **銘柄別・戦略別PF / 最大DD / 資産曲線を即時出力** |
| 確定申告・年間取引報告書との突合用監査レポート出力 | 基本JSONのみ | **証券会社別・口座別・為替差損益切り分け突合表（CSV/Excel検証用）** |
| 想定工数削減ROI（年次集計・突合・検証） | 基礎検証向け | **年間10〜15時間の手作業・突合ミス修正工数を数分へ短縮** |

- **BOOTH で TradeLens Pro（2,980円）を入手する**：https://pepesoft.booth.pm/items/9356809
- **note で TradeLens Pro（2,980円）の詳細・購入を確認する**：https://note.com/real_alpaca3176/n/n01cb041edbe5

---

## 8. 法規免責・利用上の注意

- 本記事のコードおよび関連ツールは、利用者が保有する過去の取引CSVデータをローカル環境で集計・可視化・検証するためのソフトウェア技術情報です。
- 特定の有価証券の売買・投資判断を推奨するものではなく、将来の運用成績や利益を一切保証しません。
- 税務申告上の最終的な取得費・譲渡損益・為替差損益の区分判断は、法令改正や個別状況により異なる場合があります。必ず各証券会社の年間取引報告書・国税庁の一次資料を確認し、個別の税務相談は税理士または所轄税務署へご依頼ください。
