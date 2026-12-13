---
title: "証券CSVローカル集計の設計：SBI/楽天実データ対応とBigInt整数円エンジン"
emoji: "🧮"
type: "tech"
topics: ["javascript", "nodejs", "csv", "fintech", "architecture"]
published: true
---

## 1. なぜ証券CSV集計は「ブラウザ完全ローカル × BigInt整数円」で設計すべきか

国内証券会社（SBI証券・楽天証券など）から出力される約定履歴CSVを自前で集計・検証しようとすると、一般的なCSVライブラリや表計算ソフトでは実務上の破綻が頻発します。主な原因は次の4点です。

1. **文字コードと前置メタ行の混在**: 証券会社の約定履歴CSVは Shift_JIS（CP932）で出力されることが多く、先頭に「照会期間」「口座情報」などのメタ情報行や空行が数行挟まります。UTF-8 BOM 付きファイルと混在した状態で機械的に先頭行をヘッダ扱いすると即座に破綻します。
2. **証券会社ごとの列構造と複合ヘッダの罠**: たとえば SBI 証券の国内株式CSVでは `手数料/諸経費等` と `税額` のように複合ヘッダが存在します。単純な正規表現で `fee` と `tax` を独立マッチさせると、同一列を2回参照して手数料が二重控除されます。また楽天証券では `取引区分`（現物/信用）と `売買区分`（買付/売建/買埋等）が2列に分離されており、1列前提のパーサでは全行が判定不能になります。
3. **Excel / JavaScript `Number` による浮動小数点誤差**: JavaScript の `Number`（IEEE-754 倍精度浮動小数点）や Excel で単価・為替レート・按分計算を繰り返すと、`0.1 + 0.2 !== 0.3` に起因する 1 円単位のズレが累積し、年間取引報告書との突合が崩れます。
4. **資産データの外部送信リスク**: 約定履歴CSVには保有銘柄・資産規模・売買履歴が含まれるため、クラウドAPIへアップロードする設計は個人投資家にとってもマイクロ法人にとってもセキュリティ・ガバナンス上の障壁になります。

本記事では、**外部通信ゼロ（`fetch` / `XMLHttpRequest` / 外部CDNを一切使わない単一HTML/JS）**で動作し、SBI証券・楽天証券の実フォーマット、現物（総平均法準拠）・信用（個別建玉管理）・米国株外貨決済（約定日為替のBigInt邦貨換算）までを破綻なく処理する集計エンジンの設計と完全実装、さらに Node.js による 10,000 行ベンチマークの実機検証結果を公開します。

---

## 2. CP932 / UTF-8 BOM 実バイト判別と RFC 4180 パーサ設計

ファイル拡張子やブラウザの推測に頼らず、生バイト列（`Uint8Array`）から決定論的にデコードする 3 段パイプラインを採用します。

1. **UTF-8 BOM 検査**: 先頭 3 バイトが `0xEF 0xBB 0xBF` であれば BOM を除去し、厳密モード `new TextDecoder('utf-8', { fatal: true })` でデコードします。
2. **厳密 UTF-8 試行 → CP932（Shift_JIS）フォールバック**: BOM がない場合も、まず `fatal: true` の UTF-8 デコードを試行します。CP932 の日本語マルチバイト列は UTF-8 として不正バイトシーケンスになるため例外が発生し、即座に `new TextDecoder('shift_jis')` へ安全にフォールバックできます。
3. **RFC 4180 状態遷移パーサと前置メタ行スキップ**: `line.split(',')` は銘柄名内のカンマ（例: `"ABC, Inc."`）やクォート内改行（`\r\n`）で列ズレを起こします。[RFC 4180](https://datatracker.ietf.org/doc/html/rfc4180) 準拠の文字単位状態機械で全行をトークン化した後、先頭 40 行を走査して「日付列（`約定日` / `取引日`）＋銘柄コード・数量・単価・取引区分のうち2項目以上」を満たす最初の行を実ヘッダ行として特定します。

---

## 3. SBI・楽天証券の実CSV列マッピングと手数料二重控除の根絶

机上の汎用パーサが実データで壊れる最大の原因は「列インデックスの重複取得」と「2列分離アクションの見落とし」です。本設計では以下の2ルールでこれを構造的に根絶します。

### 3.1 `used` セットによる排他列割当と `costCols` 重複排除集計

ヘッダ配列に対し、すでに別ロールへ割り当てた列インデックスを `Set` で排他管理します。

- `symbol`（`銘柄コード` / `ティッカー` / `コード`）を `name`（`銘柄名` / `銘柄`）より**先に**確定させることで、`銘柄` 正規表現が `銘柄コード` 列へ誤マッチするバグを防止します。
- `openDate`（`建約定日` / `建日`）および `openPrice`（`建単価`）を `tradeDate`（`約定日`）・`price`（`約定単価` / `単価`）より先に確定させ、信用返済行の建玉情報と返済約定情報の取り違えを防ぎます。
- 費用関連列（`手数料/諸経費等`, `税額`, `手数料［円］`, `税金等［円］`, `諸費用［円］`, `金利［円］`, `貸株料［円］`, `品貸料［円］`, `逆日歩`, `管理費［円］`）は、`fee` と `tax` に分断せず**未割当列から重複なしで `costCols` 配列へ全収集**します。これにより SBI 証券の単一列 `手数料/諸経費等` が 2 回加算される事故は原理的に発生せず、楽天証券の信用返済諸経費も漏れなく合算されます。

### 3.2 単一列（SBI）と2列分離（楽天）の両対応アクション分類

`tradeTypeCol`（`取引区分` / `信用区分` / `取引`）と `sideCol`（`売買区分` / `売買`）を独立して読み込み、正規化後に結合して判定します。

| 証券会社フォーマット例 | `取引区分` / `取引` | `売買区分` | 内部アクション種別 | 処理台帳 |
|---|---|---|---|---|
| SBI 国内現物 | `株式現物買` / `株式現物売` | （なし） | `SPOT_BUY` / `SPOT_SELL` | 現物台帳 |
| SBI 国内信用 | `信用新規買` / `信用返済売` | （なし） | `MARGIN_OPEN_LONG` / `MARGIN_CLOSE_LONG` | 信用建玉台帳 |
| SBI 空売り | `信用新規売` / `信用返済買` | （なし） | `MARGIN_OPEN_SHORT` / `MARGIN_CLOSE_SHORT` | 信用建玉台帳 |
| 楽天 国内現物 | `現物` | `買付` / `売却` | `SPOT_BUY` / `SPOT_SELL` | 現物台帳 |
| 楽天 国内信用 | `信用` | `買建` / `売埋` | `MARGIN_OPEN_LONG` / `MARGIN_CLOSE_LONG` | 信用建玉台帳 |
| 楽天 空売り | `信用` | `売建` / `買埋` | `MARGIN_OPEN_SHORT` / `MARGIN_CLOSE_SHORT` | 信用建玉台帳 |
| 現引・現渡・取消行 | `信用` / `株式現物買(取消)` | `現引` / `現渡` 等 | `QUARANTINE` | 監査隔離ログ |

`現引`・`現渡` は信用建玉から現物口座への移管（またはその逆）を伴い、単一の約定履歴CSVだけでは正確な取得費引継ぎや決済差額を断定できないケースがあるため、誤集計せず明示コード（`MARGIN_DELIVERY_MANUAL_REVIEW`）で監査隔離します。

---

## 4. 現物・信用・米国株外貨決済の実務境界とBigInt固定小数点設計

### 4.1 現物株式（総平均法に準ずる方法）と信用取引（個別建玉管理）の厳密分離

日本の証券実務および税制（[国税庁タックスアンサー No.1466](https://www.nta.go.jp/taxes/shiraberu/taxanswer/shotoku/1466.htm) 参照）では、**総平均法に準ずる方法（移動平均ベース）が適用されるのは同一口座区分内の現物株式**です。信用取引は建玉ごとに建値・建日・金利・貸株料・品貸料（逆日歩）が紐づく**個別建玉決済**であり、現物と同じプール平均法に混ぜてはいけません。

本エンジンでは両者を完全に別台帳（`spotPools` と `marginLots`）へ分離し、同日処理順序も明確に使い分けます。

- **現物（`SPOT`）**: 口座区分（`特定` / `一般` / `NISA`）× 銘柄コード単位でプールを分離します。約定時刻を持たないCSVで同日に買付と売却が混在する場合、同日の買付を先に平均取得単価へ合算してから同日売却を処理します。
- **信用（`MARGIN`）**: 同日内の買建・売埋を機械的に「新規先入れ」へ並べ替えると、**同日日計り（既存建玉の返済後に新規再エントリー）の時系列が逆転し、架空の建玉合算が発生**します。そのため信用台帳は、入力CSVの昇順・降順を自動判定して本来の時系列（`seq`）へ戻したうえで、同日内も約定順序を厳格に維持します。
- **信用建玉の消込優先順位と技術的境界**: CSVに `建約定日`・`建単価` 列がある場合（楽天証券の詳細履歴等）は一致建玉を優先消込（`EXACT_LOT`）します。これらが存在しない簡易CSVでは先入先出（`FIFO_FALLBACK`）で部分返済を処理し、監査メタデータへ消込方式を記録します（投資家が証券会社画面で明示的に後入先出や特定建玉を指定していた場合は、簡易CSV単体では復元不能な境界となります）。

### 4.2 BigInt 固定小数点と端数処理の透明性

浮動小数点を完全排除するため、価格・為替・外貨諸経費はすべて文字列から直接 `SCALE = 10000n`（小数第4位まで保持）の `BigInt` へ変換します。

- **現物の売却原価（BigInt 整数円・端数切捨）**:
  `costBasisYen = (pool.totalCostYen * sellQty) / pool.qty`
  売却後に `pool.totalCostYen -= costBasisYen` と差し引くことで、**複数回の部分売却を行っても最終的な累計原価が買付総原価と 1 円単位で完全一致（総原価保存）**します。
- **特定口座の法定端数処理との境界**: 日本の特定口座における法定計算では、1 株あたり平均取得単価の 1 円未満を「切り上げ」て取得費を算出します。本エンジンの既定モード（`FLOOR`）はポートフォリオ損益の総原価保存を優先した整数切捨であり、特定口座の年間取引報告書とは端数処理により数円単位の差異が生じ得る点を仕様上明示しています。

### 4.3 特定/一般口座と米国株外貨決済（為替換算基準日ズレ）の境界設計

米国株を米ドル（USD）のまま売買する外貨決済では、円ベース損益の算出にあたり**約定日の為替レート（取得時は約定日TTS、売却時は約定日TTB等）**を基準とするのが実務原則です。一方で、証券会社CSVによっては「為替レート列が空欄（`--`）」であったり、「受渡日基準の為替レート」しか記載されていないケースがあります。

本エンジンでは外貨取引を安易にスキップせず、次の3分岐で厳密に処理します。

1. **約定日為替レートあり**: `jpyGrossYen = (qty * priceScaled4 * fxScaled4) / 100000000n` および外貨諸経費 `jpyCostYen = (costUsdScaled4 * fxScaled4) / 100000000n` を BigInt 整数円で算出し、口座区分（特定/一般/NISA）別プールで邦貨損益を確定します。
2. **為替レート欠損（空欄 / `--` / `0`）**: 外部APIから為替を補完するとローカル完結性が破綻し基準レートも不確定になるため、`FX_RATE_MISSING_TRADE_DATE` として監査ログへ隔離します。
3. **受渡日為替のみ（基準日ズレ）**: ヘッダまたは為替種別列に受渡基準が明示されている場合、約定日基準の損益へ混入させず `FX_DATE_MISMATCH_SETTLEMENT_ONLY` として警告隔離します。

---

## 5. 外部通信ゼロの単一HTML/JS完全実装

以下は、ローカルPCへ `.html` として保存するだけでブラウザ単体動作し、同時に `TRADELENS_CORE_START`〜`TRADELENS_CORE_END` 間をそのまま Node.js モジュールとしても検証できる完全実装です。`fetch` / `XMLHttpRequest` / 外部CDNは一切使用していません。

```html
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>TradeLens OSS Core - ローカル完結 証券CSV集計エンジン</title>
  <style>
    body { font-family: system-ui, -apple-system, sans-serif; margin: 24px; line-height: 1.5; color: #1f2937; }
    .card { border: 1px solid #d1d5db; border-radius: 8px; padding: 16px; margin-bottom: 16px; }
    pre { background: #111827; color: #f9fafb; padding: 12px; border-radius: 6px; overflow: auto; max-height: 360px; }
    table { border-collapse: collapse; width: 100%; font-size: 13px; margin-top: 8px; }
    th, td { border: 1px solid #d1d5db; padding: 6px 8px; text-align: left; }
    th { background: #f3f4f6; }
  </style>
</head>
<body>
  <h1>TradeLens OSS Core（外部通信ゼロ・ローカル実行）</h1>
  <div class="card">
    <p>SBI証券・楽天証券の約定履歴CSV（CP932 / UTF-8 BOM）を選択してください。データはブラウザメモリ内のみで処理され、外部へ送信されません。</p>
    <input id="csvInput" type="file" accept=".csv,text/csv" />
  </div>
  <div class="card">
    <h2>集計サマリー</h2>
    <pre id="summaryOut">CSVファイルを選択すると結果が表示されます。</pre>
  </div>
  <div class="card">
    <h2>監査隔離ログ（欠損・取消・為替基準日ズレ等）</h2>
    <pre id="auditOut">なし</pre>
  </div>

<script>
// === TRADELENS_CORE_START ===
'use strict';

const SCALE = 10000n;
const SCALE_SQ = 100000000n;

function normalizeText(value) {
  return String(value == null ? '' : value)
    .normalize('NFKC')
    .replace(/\uFEFF/g, '')
    .trim();
}

function decodeCsvBytes(inputBytes) {
  const bytes = inputBytes instanceof Uint8Array ? inputBytes : new Uint8Array(inputBytes);
  if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
    const decoder = new TextDecoder('utf-8', { fatal: true });
    return { encoding: 'utf-8-bom', text: decoder.decode(bytes.subarray(3)) };
  }
  try {
    const utf8 = new TextDecoder('utf-8', { fatal: true });
    return { encoding: 'utf-8', text: utf8.decode(bytes) };
  } catch (_) {
    const sjis = new TextDecoder('shift_jis');
    return { encoding: 'cp932', text: sjis.decode(bytes) };
  }
}

function parseRfc4180(text) {
  const rows = [];
  let row = [];
  let field = '';
  let inQuotes = false;

  for (let i = 0; i < text.length; i++) {
    const ch = text[i];
    if (inQuotes) {
      if (ch === '"') {
        if (text[i + 1] === '"') {
          field += '"';
          i++;
        } else {
          inQuotes = false;
        }
      } else {
        field += ch;
      }
    } else if (ch === '"') {
      inQuotes = true;
    } else if (ch === ',') {
      row.push(field);
      field = '';
    } else if (ch === '\r') {
      if (text[i + 1] === '\n') i++;
      row.push(field);
      rows.push(row);
      row = [];
      field = '';
    } else if (ch === '\n') {
      row.push(field);
      rows.push(row);
      row = [];
      field = '';
    } else {
      field += ch;
    }
  }
  if (field.length > 0 || row.length > 0) {
    row.push(field);
    rows.push(row);
  }
  return rows;
}

function findHeaderRowIndex(rows) {
  const limit = Math.min(rows.length, 40);
  for (let r = 0; r < limit; r++) {
    const cells = rows[r].map(normalizeText);
    const hasDate = cells.some((c) => /(約定日|取引日|trade_?date)/i.test(c) && !/建約定日|建日/.test(c));
    if (!hasDate) continue;
    let signals = 0;
    if (cells.some((c) => /(銘柄コード|ティッカー|コード|symbol|ticker)/i.test(c))) signals++;
    if (cells.some((c) => /(数量|株数|qty|quantity)/i.test(c))) signals++;
    if (cells.some((c) => /(単価|price)/i.test(c))) signals++;
    if (cells.some((c) => /(売買|取引|action|side)/i.test(c))) signals++;
    if (signals >= 2) return r;
  }
  return -1;
}

function mapColumns(headerRow) {
  const headers = headerRow.map(normalizeText);
  const used = new Set();

  const claim = (predicates) => {
    for (const pred of predicates) {
      for (let i = 0; i < headers.length; i++) {
        if (used.has(i)) continue;
        if (pred(headers[i])) {
          used.add(i);
          return i;
        }
      }
    }
    return -1;
  };

  const symbol = claim([
    (h) => /^(銘柄コード|証券コード|ティッカー|コード|symbol|ticker)$/i.test(h),
    (h) => /(銘柄コード|証券コード|ティッカー|コード)/i.test(h)
  ]);

  const name = claim([
    (h) => /^(銘柄名|銘柄|商品名|name)$/i.test(h),
    (h) => !/コード/.test(h) && /(銘柄名|銘柄)/.test(h)
  ]);

  const openDate = claim([
    (h) => /(建約定日|建日|新規約定日|open_?date)/i.test(h)
  ]);

  const openPrice = claim([
    (h) => /(建単価|新規単価|建値|open_?price)/i.test(h)
  ]);

  const tradeDate = claim([
    (h) => /^(国内約定日|約定日|取引日|trade_?date)$/i.test(h),
    (h) => !/建/.test(h) && /(約定日|取引日)/i.test(h)
  ]);

  const settleDate = claim([
    (h) => /(受渡日|決済日|settle_?date)/i.test(h)
  ]);

  const account = claim([
    (h) => /(口座区分|預り|口座|課税区分|account)/i.test(h)
  ]);

  const side = claim([
    (h) => /^(売買区分|売買|side)$/i.test(h),
    (h) => /売買/.test(h)
  ]);

  const tradeType = claim([
    (h) => /^(取引区分|取引|信用区分|action)$/i.test(h),
    (h) => /(取引区分|信用区分|取引)/.test(h)
  ]);

  const quantity = claim([
    (h) => /(約定数量|数量|株数|qty|quantity)/i.test(h)
  ]);

  const price = claim([
    (h) => !/建/.test(h) && /(約定単価|単価|price)/i.test(h)
  ]);

  const settlementAmount = claim([
    (h) => /(受渡金額|決済損益|受渡代金|settlement)/i.test(h)
  ]);

  const currency = claim([
    (h) => /(決済通貨|通貨|currency)/i.test(h)
  ]);

  const fxDateType = claim([
    (h) => /(為替基準日|為替種別|fx_?date_?type)/i.test(h)
  ]);

  const fxRate = claim([
    (h) => /(為替レート|適用為替|為替|fx_?rate)/i.test(h)
  ]);

  const costCols = [];
  const costPattern = /(手数料|諸経費|諸費用|税額|税金|消費税|金利|貸株料|品貸料|逆日歩|管理費|名義書換|fee|tax|commission|interest)/i;
  for (let i = 0; i < headers.length; i++) {
    if (used.has(i)) continue;
    if (costPattern.test(headers[i])) {
      used.add(i);
      costCols.push({
        index: i,
        header: headers[i],
        isUsd: /(\(USD\)|\[USD\]|米ドル|ドル|USD)/i.test(headers[i]),
        isJpy: /(\(円\)|\[円\]|JPY|円)/i.test(headers[i])
      });
    }
  }

  return {
    headers,
    symbol,
    name,
    openDate,
    openPrice,
    tradeDate,
    settleDate,
    account,
    side,
    tradeType,
    quantity,
    price,
    settlementAmount,
    currency,
    fxDateType,
    fxRate,
    costCols,
    fxHeaderIsSettlementOnly: fxRate !== -1 && /受渡/.test(headers[fxRate]),
    priceHeaderIsUsd: price !== -1 && /(\(USD\)|\[USD\]|USD|ドル)/i.test(headers[price])
  };
}

function normalizeDate(raw) {
  const s = normalizeText(raw).replace(/[年月]/g, '/').replace(/日/g, '');
  const m = s.match(/^(\d{4})[\/\-](\d{1,2})[\/\-](\d{1,2})$/);
  if (!m) return null;
  return `${m[1]}-${m[2].padStart(2, '0')}-${m[3].padStart(2, '0')}`;
}

function parseScaledBigInt(raw, decimals = 4) {
  const s = normalizeText(raw).replace(/[,¥￥$円株+]/g, '');
  if (!s || /^(-|--|―|−|N\/A|null)$/i.test(s)) return null;
  const neg = s.startsWith('-') || s.startsWith('−');
  const body = neg ? s.slice(1) : s;
  const m = body.match(/^(\d+)(?:\.(\d+))?$/);
  if (!m) return null;
  const intPart = m[1];
  const fracRaw = m[2] || '';
  const fracPart = decimals > 0 ? fracRaw.slice(0, decimals).padEnd(decimals, '0') : '';
  const mult = 10n ** BigInt(decimals);
  const val = BigInt(intPart) * mult + (decimals > 0 ? BigInt(fracPart) : 0n);
  return neg ? -val : val;
}

function parseStrictPositiveInt(raw) {
  const s = normalizeText(raw).replace(/[,株+]/g, '');
  if (!/^\d+$/.test(s)) return null;
  const val = BigInt(s);
  return val > 0n ? val : null;
}

function parseOptionalCostScaled4(raw) {
  const s = normalizeText(raw).replace(/[,¥￥$円+]/g, '');
  if (!s || /^(-|--|―|−|0|0\.0+)$/.test(s)) return 0n;
  const parsed = parseScaledBigInt(s, 4);
  if (parsed === null) return null;
  return parsed < 0n ? -parsed : parsed;
}

function normalizeAccount(raw) {
  const s = normalizeText(raw);
  if (/特定/.test(s)) return 'SPECIFIC';
  if (/一般/.test(s)) return 'GENERAL';
  if (/(NISA|ニーサ|つみたて|成長投資)/i.test(s)) return 'NISA';
  return 'UNSPECIFIED';
}

function normalizeCurrency(raw, priceHeaderIsUsd) {
  const s = normalizeText(raw).toUpperCase();
  if (!s || /^(-|--|―)$/.test(s)) return priceHeaderIsUsd ? 'USD' : 'JPY';
  if (/^(JPY|円|日本円)$/.test(s)) return 'JPY';
  if (/^(USD|米ドル|ドル)$/.test(s)) return 'USD';
  return s;
}

function classifyAction(tradeTypeRaw, sideRaw) {
  const t = normalizeText(tradeTypeRaw);
  const s = normalizeText(sideRaw);
  const combined = `${t} ${s}`.trim();

  if (!combined) return { kind: 'QUARANTINE', reason: 'EMPTY_ACTION' };
  if (/(取消|訂正|配当|入出金|振替|分割|併合|権利|出庫|入庫)/.test(combined)) {
    return { kind: 'QUARANTINE', reason: 'NON_TRADE_OR_CANCEL_ROW' };
  }
  if (/(現引|現渡)/.test(combined)) {
    return { kind: 'QUARANTINE', reason: 'MARGIN_DELIVERY_MANUAL_REVIEW' };
  }

  const isMargin = /(信用|制度|一般信用|買建|売建|買埋|売埋|返済)/.test(combined);
  if (isMargin) {
    if (/(新規買|買建|買新規)/.test(combined) || (/新規/.test(combined) && /買/.test(combined))) {
      return { kind: 'TRADE', ledger: 'MARGIN', action: 'MARGIN_OPEN_LONG' };
    }
    if (/(返済売|売埋|売返済)/.test(combined) || (/(返済|埋)/.test(combined) && /売/.test(combined))) {
      return { kind: 'TRADE', ledger: 'MARGIN', action: 'MARGIN_CLOSE_LONG' };
    }
    if (/(新規売|売建|売新規)/.test(combined) || (/新規/.test(combined) && /売/.test(combined))) {
      return { kind: 'TRADE', ledger: 'MARGIN', action: 'MARGIN_OPEN_SHORT' };
    }
    if (/(返済買|買埋|買返済)/.test(combined) || (/(返済|埋)/.test(combined) && /買/.test(combined))) {
      return { kind: 'TRADE', ledger: 'MARGIN', action: 'MARGIN_CLOSE_SHORT' };
    }
    return { kind: 'QUARANTINE', reason: 'UNSUPPORTED_MARGIN_ACTION' };
  }

  const spotTarget = s || t;
  if (/(現物買|買付|^買$|^BUY$)/i.test(spotTarget)) {
    return { kind: 'TRADE', ledger: 'SPOT', action: 'SPOT_BUY' };
  }
  if (/(現物売|売却|^売$|^SELL$)/i.test(spotTarget)) {
    return { kind: 'TRADE', ledger: 'SPOT', action: 'SPOT_SELL' };
  }
  return { kind: 'QUARANTINE', reason: 'UNSUPPORTED_ACTION' };
}

function runTradeLensEngine(inputBytesOrText, options = {}) {
  const decoded = typeof inputBytesOrText === 'string'
    ? { encoding: 'string', text: inputBytesOrText.replace(/^\uFEFF/, '') }
    : decodeCsvBytes(inputBytesOrText);

  const rows = parseRfc4180(decoded.text);
  const headerIdx = findHeaderRowIndex(rows);
  if (headerIdx === -1) {
    return {
      ok: false,
      encoding: decoded.encoding,
      error: 'HEADER_ROW_NOT_FOUND',
      auditLog: [{ rowNumber: 0, reason: 'HEADER_ROW_NOT_FOUND', raw: '' }]
    };
  }

  const cols = mapColumns(rows[headerIdx]);
  const auditLog = [];
  const parsedTrades = [];
  const csvOrder = options.csvOrder || 'AUTO';

  for (let r = headerIdx + 1; r < rows.length; r++) {
    const row = rows[r];
    if (row.every((c) => normalizeText(c) === '')) continue;
    const rowNumber = r + 1;

    const tradeTypeRaw = cols.tradeType !== -1 ? row[cols.tradeType] : '';
    const sideRaw = cols.side !== -1 ? row[cols.side] : '';
    const classified = classifyAction(tradeTypeRaw, sideRaw);
    if (classified.kind !== 'TRADE') {
      auditLog.push({ rowNumber, reason: classified.reason, detail: `${tradeTypeRaw}|${sideRaw}` });
      continue;
    }

    const tradeDate = cols.tradeDate !== -1 ? normalizeDate(row[cols.tradeDate]) : null;
    const symbol = cols.symbol !== -1 ? normalizeText(row[cols.symbol]) : '';
    const qty = cols.quantity !== -1 ? parseStrictPositiveInt(row[cols.quantity]) : null;
    const priceScaled4 = cols.price !== -1 ? parseScaledBigInt(row[cols.price], 4) : null;

    if (!tradeDate || !symbol || qty === null || priceScaled4 === null || priceScaled4 < 0n) {
      auditLog.push({
        rowNumber,
        reason: 'INVALID_NUMERIC_FIELD',
        detail: `date=${tradeDate},symbol=${symbol},qty=${cols.quantity !== -1 ? row[cols.quantity] : ''},price=${cols.price !== -1 ? row[cols.price] : ''}`
      });
      continue;
    }

    const account = cols.account !== -1 ? normalizeAccount(row[cols.account]) : 'UNSPECIFIED';
    const currency = normalizeCurrency(cols.currency !== -1 ? row[cols.currency] : '', cols.priceHeaderIsUsd);
    const fxDateTypeRaw = cols.fxDateType !== -1 ? normalizeText(row[cols.fxDateType]).toUpperCase() : '';
    const fxScaled4 = cols.fxRate !== -1 ? parseScaledBigInt(row[cols.fxRate], 4) : null;

    if (currency !== 'JPY') {
      if (cols.fxHeaderIsSettlementOnly || /(SETTLEMENT|受渡)/.test(fxDateTypeRaw)) {
        auditLog.push({ rowNumber, reason: 'FX_DATE_MISMATCH_SETTLEMENT_ONLY', detail: `${symbol} ${currency}` });
        continue;
      }
      if (fxScaled4 === null || fxScaled4 <= 0n) {
        auditLog.push({ rowNumber, reason: 'FX_RATE_MISSING_TRADE_DATE', detail: `${symbol} ${currency}` });
        continue;
      }
    }

    let totalCostYen = 0n;
    let costError = false;
    for (const cc of cols.costCols) {
      const valScaled4 = parseOptionalCostScaled4(row[cc.index]);
      if (valScaled4 === null) {
        costError = true;
        break;
      }
      if (currency === 'JPY' || cc.isJpy) {
        totalCostYen += valScaled4 / SCALE;
      } else {
        totalCostYen += (valScaled4 * fxScaled4) / SCALE_SQ;
      }
    }
    if (costError) {
      auditLog.push({ rowNumber, reason: 'INVALID_COST_FIELD', detail: symbol });
      continue;
    }

    const grossYen = currency === 'JPY'
      ? (qty * priceScaled4) / SCALE
      : (qty * priceScaled4 * fxScaled4) / SCALE_SQ;

    const openDate = cols.openDate !== -1 ? normalizeDate(row[cols.openDate]) : null;
    const openPriceScaled4 = cols.openPrice !== -1 ? parseScaledBigInt(row[cols.openPrice], 4) : null;

    parsedTrades.push({
      rowNumber,
      seq: parsedTrades.length,
      tradeDate,
      account,
      symbol,
      currency,
      ledger: classified.ledger,
      action: classified.action,
      qty,
      priceScaled4,
      fxScaled4: currency === 'JPY' ? SCALE : fxScaled4,
      grossYen,
      totalCostYen,
      openDate,
      openPriceScaled4
    });
  }

  let reversedInput = false;
  if (csvOrder === 'DESC' || (csvOrder === 'AUTO' && parsedTrades.length >= 2 && parsedTrades[0].tradeDate > parsedTrades[parsedTrades.length - 1].tradeDate)) {
    parsedTrades.reverse();
    reversedInput = true;
    for (let i = 0; i < parsedTrades.length; i++) parsedTrades[i].seq = i;
  }

  parsedTrades.sort((a, b) => {
    const d = a.tradeDate.localeCompare(b.tradeDate);
    if (d !== 0) return d;
    const la = a.ledger === 'SPOT' ? 0 : 1;
    const lb = b.ledger === 'SPOT' ? 0 : 1;
    if (la !== lb) return la - lb;
    if (a.ledger === 'SPOT') {
      const pa = a.action === 'SPOT_BUY' ? 0 : 1;
      const pb = b.action === 'SPOT_BUY' ? 0 : 1;
      if (pa !== pb) return pa - pb;
    }
    return a.seq - b.seq;
  });

  const spotPools = new Map();
  const marginLots = new Map();
  const realizedEvents = [];

  for (const t of parsedTrades) {
    if (t.ledger === 'SPOT') {
      const key = `${t.account}::${t.symbol}`;
      let pool = spotPools.get(key);
      if (!pool) {
        pool = { account: t.account, symbol: t.symbol, qty: 0n, totalCostYen: 0n };
        spotPools.set(key, pool);
      }
      if (t.action === 'SPOT_BUY') {
        pool.qty += t.qty;
        pool.totalCostYen += t.grossYen + t.totalCostYen;
      } else {
        if (pool.qty < t.qty) {
          auditLog.push({ rowNumber: t.rowNumber, reason: 'UNMATCHED_SPOT_SELL_NO_PRIOR_HOLDING', detail: `${key} sell=${t.qty} hold=${pool.qty}` });
          continue;
        }
        const costBasisYen = (pool.totalCostYen * t.qty) / pool.qty;
        pool.totalCostYen -= costBasisYen;
        pool.qty -= t.qty;
        const netPnlYen = t.grossYen - costBasisYen - t.totalCostYen;
        realizedEvents.push({
          rowNumber: t.rowNumber,
          tradeDate: t.tradeDate,
          ledger: 'SPOT',
          account: t.account,
          taxable: t.account !== 'NISA',
          symbol: t.symbol,
          currency: t.currency,
          qty: t.qty,
          grossProceedsYen: t.grossYen,
          costBasisYen,
          closeCostYen: t.totalCostYen,
          netPnlYen
        });
      }
    } else {
      const isLong = t.action === 'MARGIN_OPEN_LONG' || t.action === 'MARGIN_CLOSE_LONG';
      const sideKey = isLong ? 'LONG' : 'SHORT';
      const key = `${t.account}::${t.symbol}::${sideKey}`;
      let lots = marginLots.get(key);
      if (!lots) {
        lots = [];
        marginLots.set(key, lots);
      }

      if (t.action === 'MARGIN_OPEN_LONG' || t.action === 'MARGIN_OPEN_SHORT') {
        lots.push({
          openRow: t.rowNumber,
          openDate: t.tradeDate,
          openPriceScaled4: t.priceScaled4,
          remainingQty: t.qty,
          remainingOpenCostYen: t.totalCostYen,
          fxScaled4: t.fxScaled4,
          currency: t.currency
        });
      } else {
        let remainingToClose = t.qty;
        let allocatedOpenCostTotal = 0n;
        let openGrossTotal = 0n;
        let usedExact = false;
        let usedFifo = false;

        const consumeLot = (lot, mode) => {
          const take = remainingToClose < lot.remainingQty ? remainingToClose : lot.remainingQty;
          const allocOpenCost = (lot.remainingOpenCostYen * take) / lot.remainingQty;
          const lotOpenGross = lot.currency === 'JPY'
            ? (take * lot.openPriceScaled4) / SCALE
            : (take * lot.openPriceScaled4 * lot.fxScaled4) / SCALE_SQ;

          lot.remainingOpenCostYen -= allocOpenCost;
          lot.remainingQty -= take;
          allocatedOpenCostTotal += allocOpenCost;
          openGrossTotal += lotOpenGross;
          remainingToClose -= take;
          if (mode === 'EXACT') usedExact = true; else usedFifo = true;
        };

        if (t.openDate || t.openPriceScaled4 !== null) {
          for (const lot of lots) {
            if (remainingToClose === 0n) break;
            if (lot.remainingQty === 0n) continue;
            const dateOk = !t.openDate || lot.openDate === t.openDate;
            const priceOk = t.openPriceScaled4 === null || lot.openPriceScaled4 === t.openPriceScaled4;
            if (dateOk && priceOk) consumeLot(lot, 'EXACT');
          }
        }

        for (const lot of lots) {
          if (remainingToClose === 0n) break;
          if (lot.remainingQty === 0n) continue;
          consumeLot(lot, 'FIFO');
        }

        if (remainingToClose > 0n) {
          auditLog.push({
            rowNumber: t.rowNumber,
            reason: 'UNMATCHED_MARGIN_CLOSE_NO_PRIOR_LOT',
            detail: `${key} unmatched=${remainingToClose}`
          });
          if (remainingToClose === t.qty) continue;
        }

        const matchedQty = t.qty - remainingToClose;
        const matchedCloseGross = matchedQty === t.qty
          ? t.grossYen
          : (t.grossYen * matchedQty) / t.qty;
        const grossDiff = isLong
          ? (matchedCloseGross - openGrossTotal)
          : (openGrossTotal - matchedCloseGross);
        const netPnlYen = grossDiff - allocatedOpenCostTotal - t.totalCostYen;

        realizedEvents.push({
          rowNumber: t.rowNumber,
          tradeDate: t.tradeDate,
          ledger: 'MARGIN',
          side: sideKey,
          matchMethod: usedExact && !usedFifo ? 'EXACT_LOT' : (usedExact ? 'EXACT_THEN_FIFO' : 'FIFO_FALLBACK'),
          account: t.account,
          taxable: t.account !== 'NISA',
          symbol: t.symbol,
          currency: t.currency,
          qty: matchedQty,
          openGrossYen: openGrossTotal,
          closeGrossYen: matchedCloseGross,
          allocatedOpenCostYen: allocatedOpenCostTotal,
          closeCostYen: t.totalCostYen,
          netPnlYen
        });
      }
    }
  }

  let spotRealizedPnlYen = 0n;
  let marginRealizedPnlYen = 0n;
  let taxableRealizedPnlYen = 0n;
  let nisaRealizedPnlYen = 0n;

  for (const ev of realizedEvents) {
    if (ev.ledger === 'SPOT') spotRealizedPnlYen += ev.netPnlYen;
    else marginRealizedPnlYen += ev.netPnlYen;
    if (ev.taxable) taxableRealizedPnlYen += ev.netPnlYen;
    else nisaRealizedPnlYen += ev.netPnlYen;
  }

  return {
    ok: true,
    encoding: decoded.encoding,
    headerRowNumber: headerIdx + 1,
    reversedInput,
    mappedCostColumns: cols.costCols.map((c) => c.header),
    processedRows: parsedTrades.length,
    quarantinedRows: auditLog.length,
    summary: {
      spotRealizedPnlYen,
      marginRealizedPnlYen,
      totalRealizedPnlYen: spotRealizedPnlYen + marginRealizedPnlYen,
      taxableRealizedPnlYen,
      nisaRealizedPnlYen,
      realizedCount: realizedEvents.length
    },
    realizedEvents,
    spotPools,
    marginLots,
    auditLog
  };
}

if (typeof module !== 'undefined' && module.exports) {
  module.exports = {
    decodeCsvBytes,
    parseRfc4180,
    findHeaderRowIndex,
    mapColumns,
    classifyAction,
    parseScaledBigInt,
    runTradeLensEngine
  };
}
// === TRADELENS_CORE_END ===

if (typeof document !== 'undefined') {
  const input = document.getElementById('csvInput');
  const summaryOut = document.getElementById('summaryOut');
  const auditOut = document.getElementById('auditOut');
  const bigIntReplacer = (_, v) => (typeof v === 'bigint' ? v.toString() : v);

  input.addEventListener('change', async (e) => {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    const buf = await file.arrayBuffer();
    const result = runTradeLensEngine(new Uint8Array(buf));
    summaryOut.textContent = JSON.stringify({
      ok: result.ok,
      encoding: result.encoding,
      headerRowNumber: result.headerRowNumber,
      mappedCostColumns: result.mappedCostColumns,
      processedRows: result.processedRows,
      quarantinedRows: result.quarantinedRows,
      summary: result.summary
    }, bigIntReplacer, 2);
    auditOut.textContent = result.auditLog.length
      ? JSON.stringify(result.auditLog, bigIntReplacer, 2)
      : '隔離行なし';
  });
}
</script>
</body>
</html>
```

---

## 6. Node.js 再現検証ハーネスと 10,000 行ベンチマーク一次実測ログ

本記事のコードが「手計算期待値と 1 円単位で完全一致すること」「実 CP932 バイト列・UTF-8 BOM・RFC 4180 クォート内改行を正しく処理すること」「10,000 行規模のCSVをブラウザ単体で実用速度かつ低メモリで完走すること」は、以下の検証ハーネスを Node.js で実行することで誰でも手元で再現できます。

```js
// verify_tradelens.mjs（本記事の Markdown からコアコードを直接抽出して実行）
import fs from 'node:fs';
import vm from 'node:vm';
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { performance } from 'node:perf_hooks';

const mdPath = process.argv[2] || 'articles/tradelens-local-csv-backtest-architecture.md';
const md = fs.readFileSync(mdPath, 'utf8');
const match = md.match(/\/\/ === TRADELENS_CORE_START ===([\s\S]*?)\/\/ === TRADELENS_CORE_END ===/);
assert.ok(match, 'TRADELENS_CORE markers not found');

const sandbox = { module: { exports: {} }, exports: {}, TextDecoder };
vm.runInNewContext(match[1], sandbox);
const core = sandbox.module.exports;

// 1. 実 CP932 バイト列（SBI複合ヘッダ・前置メタ行・クォート内カンマ＆改行・欠損・取消）
const sbiCsvText = [
  'SBI証券 国内株式 約定履歴',
  '照会期間: 2026/01/01-2026/01/31',
  '',
  '約定日,銘柄,銘柄コード,市場,取引,預り,約定数量,約定単価,手数料/諸経費等,税額,受渡日,受渡金額/決済損益',
  '2026/01/05,"トヨタ自動車,\r\n本社株",7203,東証,株式現物買,特定,100,1000,500,50,2026/01/07,100550',
  '2026/01/05,トヨタ自動車,7203,東証,株式現物買,特定,200,1150,1000,100,2026/01/07,231100',
  '2026/01/05,トヨタ自動車,7203,東証,株式現物売,特定,100,1200,500,50,2026/01/07,119450',
  '2026/01/06,トヨタ自動車,7203,東証,株式現物買,特定,100,1300,500,50,2026/01/08,130550',
  '2026/01/08,トヨタ自動車,7203,東証,株式現物売,特定,100,1400,500,50,2026/01/12,139450',
  '2026/01/09,トヨタ自動車,7203,東証,株式現物買(取消),特定,100,1400,0,0,2026/01/13,0',
  '2026/01/09,トヨタ自動車,7203,東証,株式現物買,特定,--,1400,0,0,2026/01/13,--'
].join('\r\n');

const sbiCp932Bytes = execFileSync('python3', [
  '-c',
  'import sys; sys.stdout.buffer.write(sys.stdin.read().encode("cp932"))'
], { input: sbiCsvText });

const sbiRes = core.runTradeLensEngine(new Uint8Array(sbiCp932Bytes));
assert.equal(sbiRes.ok, true);
assert.equal(sbiRes.encoding, 'cp932');
assert.equal(sbiRes.headerRowNumber, 4);
assert.deepEqual(Array.from(sbiRes.mappedCostColumns), ['手数料/諸経費等', '税額']);
assert.equal(sbiRes.processedRows, 5);
assert.equal(sbiRes.quarantinedRows, 2);
assert.equal(sbiRes.summary.spotRealizedPnlYen, 31134n); // 8900 + 22234
assert.equal(sbiRes.spotPools.get('SPECIFIC::7203').qty, 200n);
assert.equal(sbiRes.spotPools.get('SPECIFIC::7203').totalCostYen, 234434n);

// 2. UTF-8 BOM + 楽天2列分離（信用部分返済・日計り時系列維持・空売り・諸経費・現引隔離）
const rakutenCsvText = [
  '約定日,受渡日,コード,銘柄名,口座区分,取引区分,売買区分,数量［株］,単価［円］,手数料［円］,税金等［円］,金利［円］,貸株料［円］,品貸料［円］',
  '2026/01/10,2026/01/14,9984,ソフトバンクG,特定,信用,買建,200,5000,400,40,0,0,0',
  '2026/01/12,2026/01/15,9984,ソフトバンクG,特定,信用,売埋,100,5300,200,20,150,0,0',
  '2026/01/12,2026/01/15,9984,ソフトバンクG,特定,信用,買建,100,5400,200,20,0,0,0',
  '2026/01/15,2026/01/19,9984,ソフトバンクG,特定,信用,売埋,100,5500,200,20,300,0,0',
  '2026/01/16,2026/01/20,9984,ソフトバンクG,特定,信用,売建,100,6000,300,30,0,0,0',
  '2026/01/20,2026/01/22,9984,ソフトバンクG,特定,信用,買埋,100,5600,300,30,0,250,100',
  '2026/01/21,2026/01/23,9984,ソフトバンクG,特定,信用,現引,100,5400,0,0,0,0,0'
].join('\n');

const rakutenBomBytes = Buffer.concat([Buffer.from([0xef, 0xbb, 0xbf]), Buffer.from(rakutenCsvText, 'utf8')]);
const rakutenRes = core.runTradeLensEngine(new Uint8Array(rakutenBomBytes));
assert.equal(rakutenRes.encoding, 'utf-8-bom');
assert.equal(rakutenRes.processedRows, 6);
assert.equal(rakutenRes.quarantinedRows, 1);
assert.equal(rakutenRes.auditLog[0].reason, 'MARGIN_DELIVERY_MANUAL_REVIEW');
assert.equal(rakutenRes.summary.marginRealizedPnlYen, 117660n); // 29410 + 49260 + 38990

// 3. 米国株外貨決済（約定日為替BigInt邦貨換算 + 欠損/受渡為替隔離）
const usCsvText = [
  '約定日,ティッカー,銘柄名,口座区分,取引,通貨,数量,約定単価(USD),手数料(USD),為替レート,為替種別',
  '2026/02/02,AAPL,Apple Inc.,一般,現物買,USD,10,150.25,4.95,150.50,TRADE_DATE',
  '2026/02/10,AAPL,Apple Inc.,一般,現物売,USD,10,160.00,5.00,152.20,TRADE_DATE',
  '2026/02/12,MSFT,Microsoft,一般,現物売,USD,5,400.00,5.00,--,TRADE_DATE',
  '2026/02/14,NVDA,NVIDIA,一般,現物売,USD,5,130.00,5.00,151.00,SETTLEMENT_ONLY'
].join('\n');

const usRes = core.runTradeLensEngine(Buffer.from(usCsvText, 'utf8'));
assert.equal(usRes.processedRows, 2);
assert.equal(usRes.quarantinedRows, 2);
assert.equal(usRes.summary.spotRealizedPnlYen, 15889n); // 243520 - (226126+744) - 761
assert.deepEqual(
  Array.from(usRes.auditLog, (x) => x.reason),
  ['FX_RATE_MISSING_TRADE_DATE', 'FX_DATE_MISMATCH_SETTLEMENT_ONLY']
);

// 4. 10,000行ベンチマーク（現物＋信用混在）
const benchLines = ['約定日,銘柄,銘柄コード,市場,取引,預り,約定数量,約定単価,手数料/諸経費等,税額,受渡日,受渡金額/決済損益'];
for (let i = 0; i < 5000; i++) {
  const code = 1000 + (i % 50);
  const day = String(1 + (i % 28)).padStart(2, '0');
  const month = String(1 + (Math.floor(i / 28) % 12)).padStart(2, '0');
  const isMargin = i % 2 === 1;
  benchLines.push(`2026/${month}/${day},"銘柄_${code},Inc",${code},東証,${isMargin ? '信用新規買' : '株式現物買'},特定,100,1500,110,11,2026/${month}/${day},150121`);
  benchLines.push(`2026/${month}/${day},"銘柄_${code},Inc",${code},東証,${isMargin ? '信用返済売' : '株式現物売'},特定,100,1550,110,11,2026/${month}/${day},154879`);
}
const benchBytes = Buffer.from(benchLines.join('\n'), 'utf8');
const heapBefore = process.memoryUsage().heapUsed;
const t0 = performance.now();
const benchRes = core.runTradeLensEngine(new Uint8Array(benchBytes));
const elapsedMs = performance.now() - t0;
const heapAfter = process.memoryUsage().heapUsed;

assert.equal(benchRes.processedRows, 10000);
assert.equal(benchRes.quarantinedRows, 0);

console.log(JSON.stringify({
  nodeVersion: process.version,
  tests: {
    sbiCp932SpotPnlYen: sbiRes.summary.spotRealizedPnlYen.toString(),
    rakutenBomMarginPnlYen: rakutenRes.summary.marginRealizedPnlYen.toString(),
    usFxSpotPnlYen: usRes.summary.spotRealizedPnlYen.toString(),
    auditQuarantineVerified: true
  },
  benchmark10k: {
    rows: benchRes.processedRows,
    realizedEvents: benchRes.summary.realizedCount,
    elapsedMs: Number(elapsedMs.toFixed(2)),
    heapUsedBeforeMB: Number((heapBefore / 1024 / 1024).toFixed(2)),
    heapUsedAfterMB: Number((heapAfter / 1024 / 1024).toFixed(2))
  },
  status: 'ALL_PASS'
}, null, 2));
```

### 一次実測ログ（Node.js 実行結果）

```json
{
  "nodeVersion": "v24.20.0",
  "tests": {
    "sbiCp932SpotPnlYen": "31134",
    "rakutenBomMarginPnlYen": "117660",
    "usFxSpotPnlYen": "15889",
    "auditQuarantineVerified": true
  },
  "benchmark10k": {
    "rows": 10000,
    "realizedEvents": 5000,
    "elapsedMs": 141.63,
    "heapUsedBeforeMB": 11.13,
    "heapUsedAfterMB": 20.85
  },
  "status": "ALL_PASS"
}
```

---

## 7. 手元のCSVを30秒で無料診断する・TradeLens Pro との機能境界

### Step 1：手元の証券CSVを30秒で無料ローカル診断する

ご自身の証券口座からダウンロードしたCSVで「CP932 文字化けの有無」「前置メタ行・クォート内カンマ」「Excel 浮動小数点誤差の発生リスク」をブラウザ完結（サーバー送信なし）ですぐに確認できます。

- **CSV文字コード・破損セル無料診断ツール**: https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html
- **TradeLens ローカル集計デモ（ブラウザ体験版）**: https://dev-automation-portfolio.pages.dev/demo_tradelens.html

### Step 2：複数年・複数口座の一括統合と監査出力（TradeLens Pro の機能境界）

> ※本セクションは筆者自身が開発・販売するローカル完結型ソフトウェア（自社製品）の技術比較および案内（PR）です。本記事内に第三者のアフィリエイトリンクやASP広告は一切含みません。

本記事の OSS コアは「単一 CSV の正確なデコード・BigInt 整数円集計・隔離ログ出力」という基礎エンジンに絞っています。複数の証券口座（SBI＋楽天等）や複数年度にまたがるCSVを毎回手作業で結合・検算している個人投資家・マイクロ法人向けに、実務ワークフローを統合した買い切り版 **TradeLens Pro（2,980円・買い切り・外部通信ゼロ）** を提供しています。

| 機能・実務項目 | 本記事 OSS コア（無料） | TradeLens Pro（2,980円・買い切り） |
|---|---|---|
| SBI / 楽天 CSV デコード・BigInt 整数円演算 | 対応 | 対応（複数フォーマット自動統合） |
| 複数証券口座・複数年度 CSV の一括マージ | 単一ファイルのみ | 複数ファイル一括ドラッグ＆ドロップ統合 |
| 銘柄別・戦略別パフォーマンス分析（PF / 最大DD / 勝率） | 未対応（集計値のみ） | 標準搭載（ローカル可視化グラフ付） |
| 確定申告・法人決算突合用の監査CSVエクスポート | JSON コンソール出力のみ | 口座別・隔離理由別の監査証跡レポート出力 |
| 年間集計・突合の想定工数（複数口座・年数百約定） | 手動結合・Excel加工で年間十数時間 | 一括読込・差分抽出で数分へ短縮 |

- **BOOTH で TradeLens Pro（2,980円）を入手する**: https://pepesoft.booth.pm/items/9356809
- **note で TradeLens Pro（2,980円）を入手する**: https://note.com/real_alpaca3176/n/n01cb041edbe5

---

## 8. 法規免責および技術的境界に関する重要事項

- **金融商品取引法に関する免責**: 本記事および掲載コード・関連ツールは、過去に約定済みの取引履歴CSVデータをローカル環境で正規化・集計・検証するための技術解説およびソフトウェア仕様であり、特定の有価証券の売買推奨、投資助言、運用成果や利益の保証を行うものではありません。
- **税理士法に関する免責**: 本記事内の総平均法・建玉管理・為替換算に関する記述はデータ処理上のアルゴリズム解説であり、税理士法上の税務代理、税務書類の作成、または個別の税務相談・税務判断を行うものではありません。確定申告・法人決算における最終的な課税所得計算および端数処理・為替適用区分の判断は、必ず証券会社交付の年間取引報告書、国税庁の公式通達、または顧問税理士・所轄税務署へご確認ください。
- **景品表示法・実測値の透明性**: 本記事に記載したベンチマーク数値は、第6章に公開した検証ハーネスを Node.js 実機で実行した一次実測値であり、実行環境（CPU・Node.js バージョン・CSV行数）により変動します。架空の運用実績や根拠のない収益表現は一切含みません。
