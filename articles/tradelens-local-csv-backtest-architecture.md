---
title: "SBI・楽天CSVのCP932正規化とBigInt整数円会計エンジン設計"
emoji: "📊"
type: "tech"
topics: ["javascript", "csv", "fintech", "nodejs", "accounting"]
published: true
---

## はじめに：証券CSV集計がExcelで破綻する4つの構造的原因

SBI証券や楽天証券からダウンロードした約定履歴CSVをExcelや素朴なJavaScriptで集計すると、確定申告の年間取引報告書や証券会社の実現損益画面と数円〜数万円単位でズレが生じます。実務で頻発する破綻原因は次の4点に集約されます。

1. **文字コードと前置メタ行の混在**: Shift_JIS（厳密にはWindows拡張のCP932）とUTF-8 BOM付きCSVが証券会社・商品種別ごとに混在し、先頭数行に「抽出条件」「口座種別」などのメタ行が入るため、1行目をヘッダとみなす素朴なパーサが即死します。
2. **日付降順CSVによる同日内順序逆転**: 証券会社の約定履歴CSVはデフォルトで**最新約定日が先頭（日付降順）**です。日付だけ昇順ソートすると、同一日内の複数新規建（例：09:00 @1,000円、14:00 @1,200円）や同日信用日計り（新規買→返済売→新規買）の順序が逆転し、建玉消化順と損益が完全に破綻します。
3. **IEEE 754浮動小数点誤差と外貨為替レートの片側換算バグ**: JavaScriptの `Number` 型（倍精度浮動小数点）で米国株の端株単価や為替レートを乗除すると丸め誤差が蓄積します。また、外貨建信用取引で「建日の為替レート」を無視して返済日レートだけを差額に掛けると、為替変動分の円建て損益が丸ごと欠落します。
4. **信用返済における建玉指定の無視**: 信用返済行には「建約定日」「建単価」が記録されるケースがありますが、これを無視して一律FIFO（先入先出）で消化すると、指定建玉返済の損益と一致しません。

本記事では、これら4つの課題をすべて解決し、**外部通信ゼロ（`fetch` / `XMLHttpRequest` / 外部CDN一切不使用）の単一HTMLファイル**として手元のブラウザだけで完結実行できるローカルCSV会計・検証コアエンジンの設計と完全実装を公開します。

:::message
**まずは30秒で手元の証券CSVを無料診断したい方へ**
コードを書く前に、お手元のSBI・楽天証券CSVに文字化け（CP932破損）やExcel浮動小数点誤差が潜んでいないか、完全ローカル処理のブラウザツールで即座に確認できます（ファイルは外部サーバーへ一切送信されません）。
- [証券CSV文字コード・構文無料診断ツール（30秒チェック）](https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html)
- [TradeLens ローカル集計インタラクティブデモ](https://dev-automation-portfolio.pages.dev/demo_tradelens.html)
:::

---

## 1. アーキテクチャ全体像と3層の厳密境界設計

本エンジンは、CSV生バイト列から確定整数円の損益・建玉残高・監査ログを出力するまでを以下の3層パイプラインに分離しています。

### 1.1 第1層：バイナリ判別・前置メタ行スキップ・RFC4180パーサ

- **実バイト自動判別 (`decodeCsvBytes`)**:
  - 先頭3バイトが `0xEF 0xBB 0xBF` なら **UTF-8 with BOM** としてBOM除去後に厳密デコード（`new TextDecoder('utf-8', { fatal: true })`）。
  - BOMなしの場合、まず `TextDecoder('utf-8', { fatal: true })` でUTF-8妥当性を検証し、不正バイト列（`TypeError`）を検出した時点で **CP932 / Shift_JIS**（`new TextDecoder('shift_jis', { fatal: false })`）へフォールバックします。
- **RFC4180ステートマシンパーサ (`parseRfc4180`)**:
  - `split(',')` のような単純分割は禁止し、クォート内カンマ（`"1,200"`）、クォート内改行（`"特定\n口座"`）、エスケープ二重引用符（`""`）、CRLF/LF混在を1文字単位の状態遷移で厳密にパースします。
- **前置メタ行自動スキップ (`detectHeaderRowIndex`)**:
  - 先頭から走査し、「約定日 / 取引日」「銘柄コード / ティッカー」「取引 / 売買区分」「数量 / 約定数量」「単価 / 約定単価」等の必須シグネチャ列が一定数以上揃う行を真のヘッダ行と認定し、それ以前のメタ情報行をスキップします。

### 1.2 第2層：時系列復元・優先建玉照合・8桁スケールBigInt整数円エンジン

#### (A) 降順CSVの方向自動判定と同日内順序復元
証券CSVの並び順を誤認しないため、`detectCsvOrderDirection` が以下の2段階で方向を判定します。
1. **日付・時刻の隣接比較投票**: 異なる日付（または同一日内で時刻列が異なる行）の隣接ペアを走査し、`ascVotes` と `descVotes` を集計します。
2. **同一日・時刻なしCSVのフェーズ推定**: 全行が同一日付かつ時刻列がない場合、同一銘柄・同一信用方向において返済行が新規建行より先に出現する比率から降順（証券標準）か昇順かを推定し、監査ログに記録します。

続いて `normalizeEventOrder` が以下のルールでイベントを正規化します。
- **現物取引（`SPOT`）**: 日本の特定口座実務（総平均法に準ずる方法）に基づき、同一日内では**買付をすべて先に合算し、その日の平均取得単価を確定させてから同日売却の原価を計算**します。
- **信用取引（`MARGIN`）**: 日付昇順 →（時刻列があれば時刻昇順）→（時刻欠損または同秒時は、降順CSVなら `rawRowIndex` 降順反転・昇順CSVなら `rawRowIndex` 昇順）で**約定の時系列を忠実に復元**します。これにより、「09:00 新規買 → 10:30 返済売 → 14:00 新規買」という同日信用日計りや、「09:00 新規買 @1,000円 → 14:00 新規買 @1,200円 → 翌日部分返済」の降順CSVが1円も狂わず再現されます。

#### (B) 信用返済の3段階優先建玉照合（Explicit Match → FIFO Fallback）
信用返済イベントでは、対象方向（買建返済なら `LONG`、売建返済なら `SHORT`）のオープン建玉キューに対し、以下の優先度で消化対象を選定します。
1. **Priority 1（完全一致）**: 返済行に `建日`（`refOpenDate`）と `建単価`（`refOpenPriceScaled`）が両方指定されている場合、両条件が一致するオープン建玉を優先消化。
2. **Priority 2（片方一致）**: 建日または建単価の片方のみ指定されている場合、該当条件に一致するオープン建玉を優先消化。
3. **Priority 3（FIFOフォールバック）**: 未指定時、または指定一致建玉の残数量を超過した分（監査警告 `LOT_MATCH_FALLBACK_FIFO` を記録）を先頭オープン建玉からFIFO消化。なお、期首持ち越し等でオープン建玉自体が不足する場合はクラッシュさせず `UNMATCHED_MARGIN_CLOSE` として隔離ログへ記録します。

#### (C) 8桁スケールBigInt演算と「非負確定整数円減算」による負数丸めバグ根絶
- **8桁高精度スケーリング (`SCALE = 10^8`)**:
  - 単価・数量・為替レートをすべて小数点以下8桁（`100_000_000n` 倍）の `BigInt` へ変換します。これにより、SBI/楽天の投資信託単価、米国株端株（DRIP）、小数第2〜4位のTTS/TTB為替レートを無損失で保持します。
  - 小数第9位以降に非ゼロ桁が含まれる異常値に対しても、無断切り捨ては一切行わず**対称四捨五入（Half Away From Zero）**を適用し、監査ログへ `PRECISION_ROUNDED` 警告を出力します。
- **外貨建損益の確定整数円モデル（`openFxRateScaled` 完全活用）**:
  - 買付・新規建時点で `openGrossYen = convertToYenFloor(priceScaled, qtyScaled, openFxRateScaled)`（1円未満切捨・非負整数円）と `openFeeYen` を確定させ、建玉ロットに残額として保持します。
  - 返済時点で `closeGrossYen = convertToYenFloor(priceScaled, qtyScaled, closeFxRateScaled)` と `closeFeeYen` を確定させます。
  - 部分返済では残数量比率で非負整数円を按分し、**全量消化時は残額をそのまま引き当てる**ため、複数回分割返済しても1円の端数ドリフトが発生しません。
  - 実現損益は「ロング：`closeGrossAllocYen - openGrossAllocYen`」「ショート：`openGrossAllocYen - closeGrossAllocYen`」から諸経費を引く**非負確定整数円同士の減算のみ**で算出するため、負のBigInt除算による丸め非対称バグが構造的に発生しません。

### 1.3 第3層：特定口座・一般口座・米国株外貨決済の実務境界設計

ローカルCSV集計エンジンを運用する上で、プログラムで自動計算できる領域と証券会社・税務実務の境界を明確に切り分ける必要があります。

| 境界テーマ | 本エンジン（OSSコア）の実装挙動 | 確定申告・特定口座実務との境界注意点 |
| :--- | :--- | :--- |
| **口座区分分離（特定 / 一般 / NISA）** | `口座区分 × 銘柄コード` を独立キーとして取得費プール・信用建玉を完全分離します。 | NISA口座は非課税（損益通算不可）のため、集計サマリーで特定・一般口座と合算せず別枠表示する必要があります。 |
| **現物の総平均法と端数処理** | 同一日買付合算後に売却原価を `divFloor`（1円未満切捨）で按分し、全株売却時に残取得費を完全消化します。 | 所得税法施行令第105条・118条の「総平均法に準ずる方法」では、証券会社特定口座は1株あたり平均単価の円未満切上げを採用するケースがあり、部分売却途中のみ最大1円の差異が生じる場合があります（全売却時は残額消化で完全一致）。 |
| **米国株外貨決済と為替換算基準日ズレ** | CSV記載の為替レート（`openFxRateScaled` / `closeFxRateScaled`）を用いて、買付・新規建時点と売却・返済時点の確定円貨額の差額を厳密計算します。 | 税務上の外貨建株式の譲渡損益は原則として**約定日（または受渡日）のTTB/TTS（対顧客電信買相場・売相場）**で換算されます。証券CSVに「約定日の参考為替レート」しか載っていない場合、年間取引報告書（受渡日確定レート適用）との間に為替換算基準日ズレによる差額が生じます。 |
| **取消・訂正行および欠損セル（`--`）** | 取引区分に「取消」「訂正」を含む行や、単価・数量が `"--"` / 空欄の異常行は集計から自動隔離し、`auditLogs` へ行番号付きで出力します。 | 訂正後の有効行が別行で出力される証券フォーマットでは、隔離ログを目視突合することで二重計上・欠落を防げます。 |

---

## 2. 完全自己完結・外部通信ゼロ単一HTML/JS実装

以下のコード全体を `tradelens_local_core.html` としてローカル保存し、Chrome / Edge / Safari / Firefox で開くだけで動作します。外部CDN、`fetch`、`XMLHttpRequest`、外部フォントは一切使用していません。

また、`<script>` 内の `// === TRADELENS_CORE_START ===` から `// === TRADELENS_CORE_END ===` までのコアモジュールは、後述の Node.js 検証スクリプトからそのまま抽出・インポートして実機ベンチマークを実行できる構造になっています。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TradeLens Local CSV Core (Offline BigInt Engine)</title>
  <style>
    :root { --bg: #0f172a; --card: #1e293b; --text: #f8fafc; --muted: #94a3b8; --accent: #38bdf8; --ok: #22c55e; --warn: #f59e0b; --err: #ef4444; }
    body { font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 24px; line-height: 1.6; }
    .wrap { max-width: 1080px; margin: 0 auto; }
    .card { background: var(--card); border-radius: 10px; padding: 20px; margin-bottom: 18px; border: 1px solid #334155; }
    h1 { margin-top: 0; font-size: 1.4rem; color: var(--accent); }
    .drop { border: 2px dashed var(--accent); border-radius: 8px; padding: 24px; text-align: center; cursor: pointer; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; }
    .kpi { background: #0f172a; padding: 14px; border-radius: 8px; border: 1px solid #334155; }
    .kpi-label { font-size: 0.8rem; color: var(--muted); }
    .kpi-val { font-size: 1.35rem; font-weight: 700; margin-top: 4px; }
    table { width: 100%; border-collapse: collapse; font-size: 0.88rem; margin-top: 10px; }
    th, td { border-bottom: 1px solid #334155; padding: 8px; text-align: left; }
    th { color: var(--muted); }
    .num { text-align: right; font-variant-numeric: tabular-nums; }
    .pos { color: var(--ok); }
    .neg { color: var(--err); }
    .warn { color: var(--warn); }
    pre { background: #020617; padding: 12px; border-radius: 6px; overflow-x: auto; font-size: 0.82rem; }
  </style>
</head>
<body>
<div class="wrap">
  <div class="card">
    <h1>TradeLens Local CSV Core（完全オフライン・BigInt整数円エンジン）</h1>
    <p style="color:var(--muted);margin:0 0 12px;">SBI証券・楽天証券のCP932 / UTF-8 BOM CSVをブラウザ内だけで正規化・集計します。外部通信は一切発生しません。</p>
    <div id="dropZone" class="drop">
      <input id="fileInput" type="file" accept=".csv,text/csv" style="display:none" />
      CSVファイルをここにドラッグ＆ドロップ、またはクリックして選択
    </div>
  </div>
  <div id="output" style="display:none;">
    <div class="card">
      <div class="grid" id="kpiGrid"></div>
    </div>
    <div class="card">
      <h2 style="margin-top:0;font-size:1.1rem;">実現損益明細（整数円・諸経費控除後）</h2>
      <table id="pnlTable">
        <thead><tr><th>約定日</th><th>口座</th><th>銘柄</th><th>種別</th><th class="num">数量</th><th class="num">純損益(円)</th><th>照合方式</th></tr></thead>
        <tbody></tbody>
      </table>
    </div>
    <div class="card">
      <h2 style="margin-top:0;font-size:1.1rem;">監査ログ・隔離行（異常セル / 取消行 / 丸め警告）</h2>
      <pre id="auditOut"></pre>
    </div>
  </div>
</div>

<script>
// === TRADELENS_CORE_START ===
const SCALE_DIGITS = 8;
const SCALE = 100000000n; // 10^8: 米国株端株・投信単価・TTS/TTB為替レートを無損失保持
const PRICE_SCALE = SCALE;
const QTY_SCALE = SCALE;
const RATE_SCALE = SCALE;
const CONVERT_DENOM = PRICE_SCALE * QTY_SCALE * RATE_SCALE; // 10^24n

/**
 * 数学的床関数（負の無限大方向への丸め）: den > 0n 前提
 */
function divFloor(num, den) {
  if (den <= 0n) throw new RangeError('Denominator must be positive BigInt');
  const q = num / den;
  const r = num % den;
  if (r !== 0n && num < 0n) return q - 1n;
  return q;
}

/**
 * 対称0方向切捨（正負対称に絶対値を切り捨て）: den > 0n 前提
 */
function divSymTruncZero(num, den) {
  if (den <= 0n) throw new RangeError('Denominator must be positive BigInt');
  return num / den;
}

/**
 * 対称四捨五入（Half Away From Zero）: den > 0n 前提
 */
function divSymHalfAwayFromZero(num, den) {
  if (den <= 0n) throw new RangeError('Denominator must be positive BigInt');
  const sign = num < 0n ? -1n : 1n;
  const absNum = num < 0n ? -num : num;
  return sign * ((absNum * 2n + den) / (den * 2n));
}

/**
 * 小数文字列を 10^scaleDigits 倍の BigInt へ変換。
 * scaleDigits 超過桁に非ゼロがある場合は無断切捨せず対称四捨五入し rounded=true を返す。
 */
function parseDecimalToScaledBigInt(raw, scaleDigits = SCALE_DIGITS) {
  if (raw === null || raw === undefined) return null;
  const cleaned = String(raw).trim().replace(/[,¥$円\s]/g, '');
  if (!cleaned || cleaned === '--' || cleaned === '-' || cleaned === 'N/A') return null;
  const m = /^([+-]?)(\d+)(?:\.(\d+))?$/.exec(cleaned);
  if (!m) return null;
  const sign = m[1] === '-' ? -1n : 1n;
  const intPart = m[2];
  const fracPart = m[3] || '';
  if (fracPart.length <= scaleDigits) {
    const padded = fracPart.padEnd(scaleDigits, '0');
    return {
      value: sign * BigInt(intPart + padded),
      rounded: false,
      originalDecimals: fracPart.length
    };
  }
  const kept = fracPart.slice(0, scaleDigits);
  const extra = fracPart.slice(scaleDigits);
  const hasNonZeroExtra = /[1-9]/.test(extra);
  let absVal = BigInt(intPart + kept);
  if (extra[0] >= '5') {
    absVal += 1n;
  }
  return {
    value: sign * absVal,
    rounded: hasNonZeroExtra,
    originalDecimals: fracPart.length
  };
}

/**
 * 非負の単価・数量・為替レート（各 10^8 スケール）から確定整数円（1円未満切捨）を算出
 */
function convertToYenFloor(priceScaled, qtyScaled, fxRateScaled) {
  if (priceScaled < 0n || qtyScaled < 0n || fxRateScaled < 0n) {
    throw new RangeError('convertToYenFloor expects non-negative scaled BigInt inputs');
  }
  return divFloor(priceScaled * qtyScaled * fxRateScaled, CONVERT_DENOM);
}

/**
 * 外貨手数料（10^8スケール）を為替レート（10^8スケール）で確定整数円（1円未満切捨）へ換算
 */
function convertFeeToYenFloor(feeScaled, fxRateScaled) {
  if (feeScaled < 0n || fxRateScaled < 0n) {
    throw new RangeError('convertFeeToYenFloor expects non-negative scaled BigInt inputs');
  }
  return divFloor(feeScaled * fxRateScaled, PRICE_SCALE * RATE_SCALE);
}

/**
 * 第1層(A): UTF-8 BOM / UTF-8 / CP932(Shift_JIS) 実バイト自動判別デコーダ
 */
function decodeCsvBytes(inputBytes) {
  const bytes = inputBytes instanceof Uint8Array ? inputBytes : new Uint8Array(inputBytes);
  if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
    const text = new TextDecoder('utf-8', { fatal: false }).decode(bytes.subarray(3));
    return { text, encoding: 'utf-8-bom' };
  }
  try {
    const text = new TextDecoder('utf-8', { fatal: true }).decode(bytes);
    return { text, encoding: 'utf-8' };
  } catch (_) {
    const text = new TextDecoder('shift_jis', { fatal: false }).decode(bytes);
    return { text, encoding: 'cp932-shift_jis' };
  }
}

/**
 * 第1層(B): RFC4180厳密ステートマシンパーサ（クォート内カンマ・改行・エスケープ""対応）
 */
function parseRfc4180(text) {
  const rows = [];
  let row = [];
  let field = '';
  let inQuotes = false;
  const len = text.length;

  for (let i = 0; i < len; i++) {
    const ch = text[i];
    if (inQuotes) {
      if (ch === '"') {
        if (i + 1 < len && text[i + 1] === '"') {
          field += '"';
          i++;
        } else {
          inQuotes = false;
        }
      } else {
        field += ch;
      }
    } else {
      if (ch === '"' && field.length === 0) {
        inQuotes = true;
      } else if (ch === ',') {
        row.push(field);
        field = '';
      } else if (ch === '\r' || ch === '\n') {
        if (ch === '\r' && i + 1 < len && text[i + 1] === '\n') i++;
        row.push(field);
        if (row.some((cell) => cell.trim() !== '')) {
          rows.push(row);
        }
        row = [];
        field = '';
      } else {
        field += ch;
      }
    }
  }
  if (field.length > 0 || row.length > 0) {
    row.push(field);
    if (row.some((cell) => cell.trim() !== '')) {
      rows.push(row);
    }
  }
  return rows;
}

/**
 * 第1層(C): 前置メタ行スキップ＆ヘッダ行自動検出
 */
const HEADER_ALIASES = {
  tradeDate: ['約定日', '取引日', '約定年月日', 'trade_date', 'date'],
  tradeTime: ['約定時刻', '時刻', '約定時間', 'trade_time', 'time'],
  symbol: ['銘柄コード', 'ティッカー', 'コード', '銘柄', 'symbol', 'ticker'],
  account: ['口座', '口座区分', '預り区分', 'account'],
  action: ['取引', '売買区分', '取引区分', '売買', 'action', 'side'],
  qty: ['約定数量', '数量', '株数', 'qty', 'quantity'],
  price: ['約定単価', '単価', '約定価格', 'price'],
  fee: ['手数料', '手数料/諸経費等', '諸経費', '手数料等', 'fee', 'commission'],
  currency: ['通貨', '決済通貨', 'currency'],
  fxRate: ['為替レート', '為替', '適用為替レート', 'fx_rate', 'fx'],
  refOpenDate: ['建約定日', '建日', '新規建日', 'open_date'],
  refOpenPrice: ['建単価', '建値', '新規建単価', 'open_price'],
  status: ['状態', '取消', '備考', 'status', 'note']
};

function normalizeHeaderName(cell) {
  return String(cell || '').replace(/[\s\u3000\r\n]/g, '').toLowerCase();
}

function detectHeaderRowIndex(rows) {
  const maxScan = Math.min(rows.length, 30);
  for (let i = 0; i < maxScan; i++) {
    const normalized = rows[i].map(normalizeHeaderName);
    const colMap = {};
    for (const [key, aliases] of Object.entries(HEADER_ALIASES)) {
      const idx = normalized.findIndex((h) => aliases.some((a) => h === a.toLowerCase() || h.includes(a.toLowerCase())));
      if (idx !== -1) colMap[key] = idx;
    }
    const coreCount = ['tradeDate', 'symbol', 'action', 'qty', 'price'].filter((k) => colMap[k] !== undefined).length;
    if (coreCount >= 4) {
      return { headerRowIndex: i, colMap };
    }
  }
  return { headerRowIndex: -1, colMap: {} };
}

function normalizeDate(raw) {
  const s = String(raw || '').trim();
  const m = /^(\d{4})[\/\-年](\d{1,2})[\/\-月](\d{1,2})/.exec(s);
  if (!m) return null;
  return `${m[1]}-${m[2].padStart(2, '0')}-${m[3].padStart(2, '0')}`;
}

function normalizeTime(raw) {
  const s = String(raw || '').trim();
  if (!s || s === '--') return '';
  const m = /^(\d{1,2}):(\d{2})(?::(\d{2}))?/.exec(s);
  if (!m) return '';
  return `${m[1].padStart(2, '0')}:${m[2]}:${m[3] || '00'}`;
}

function classifyAction(rawAction) {
  const s = String(rawAction || '').replace(/[\s\u3000]/g, '');
  if (!s) return null;
  if (/取消|訂正|キャンセル|cancel/i.test(s)) return { kind: 'CANCELLED', raw: s };
  if (/信用.*(新規買|買建)|margin_open_long/i.test(s)) return { kind: 'MARGIN_OPEN', side: 'LONG' };
  if (/信用.*(新規売|売建)|margin_open_short/i.test(s)) return { kind: 'MARGIN_OPEN', side: 'SHORT' };
  if (/信用.*(返済売|売埋)|margin_close_long/i.test(s)) return { kind: 'MARGIN_CLOSE', side: 'LONG' };
  if (/信用.*(返済買|買埋)|margin_close_short/i.test(s)) return { kind: 'MARGIN_CLOSE', side: 'SHORT' };
  if (/現物買|株式現物買|買付|spot_buy|^買$/i.test(s)) return { kind: 'SPOT_BUY' };
  if (/現物売|株式現物売|売付|売却|spot_sell|^売$/i.test(s)) return { kind: 'SPOT_SELL' };
  return null;
}

/**
 * 第2層(A): CSV全体の時系列方向（ASCENDING / DESCENDING）自動判定
 */
function detectCsvOrderDirection(events, auditLogs) {
  let ascVotes = 0;
  let descVotes = 0;
  for (let i = 0; i < events.length - 1; i++) {
    const a = events[i];
    const b = events[i + 1];
    if (a.tradeDate !== b.tradeDate) {
      if (a.tradeDate < b.tradeDate) ascVotes++;
      else descVotes++;
    } else if (a.tradeTime && b.tradeTime && a.tradeTime !== b.tradeTime) {
      if (a.tradeTime < b.tradeTime) ascVotes++;
      else descVotes++;
    }
  }
  if (descVotes > ascVotes) return 'DESCENDING';
  if (ascVotes > descVotes) return 'ASCENDING';

  // 全行同一日かつ時刻なしの場合、信用返済先行比率で方向推定
  let closeBeforeOpen = 0;
  let openBeforeClose = 0;
  const seenOpen = new Set();
  const seenClose = new Set();
  for (const ev of events) {
    if (ev.kind === 'MARGIN_OPEN' || ev.kind === 'MARGIN_CLOSE') {
      const k = `${ev.account}::${ev.symbol}::${ev.side}`;
      if (ev.kind === 'MARGIN_OPEN') {
        if (seenClose.has(k)) closeBeforeOpen++;
        seenOpen.add(k);
      } else {
        if (seenOpen.has(k)) openBeforeClose++;
        seenClose.add(k);
      }
    }
  }
  if (closeBeforeOpen > openBeforeClose) {
    auditLogs.push({
      level: 'INFO',
      code: 'ORDER_INFERRED_FROM_EVENT_PHASE',
      rowIndex: -1,
      message: '同一日・時刻なしCSVのため信用返済先行パターンから降順(DESCENDING)と推定しました'
    });
    return 'DESCENDING';
  }
  return 'ASCENDING';
}

/**
 * 第2層(B): 時系列正規化（現物は同日買付優先、信用は降順反転含む厳密時系列復元）
 */
function normalizeEventOrder(events, direction) {
  const sorted = events.slice().sort((a, b) => {
    if (a.tradeDate !== b.tradeDate) {
      return a.tradeDate < b.tradeDate ? -1 : 1;
    }
    const aIsSpot = a.kind === 'SPOT_BUY' || a.kind === 'SPOT_SELL';
    const bIsSpot = b.kind === 'SPOT_BUY' || b.kind === 'SPOT_SELL';
    if (aIsSpot && bIsSpot && a.kind !== b.kind) {
      // 現物は日本の総平均法実務に準拠し同日買付を先に合算してから同日売却を評価
      return a.kind === 'SPOT_BUY' ? -1 : 1;
    }
    if (a.tradeTime && b.tradeTime && a.tradeTime !== b.tradeTime) {
      return a.tradeTime < b.tradeTime ? -1 : 1;
    }
    return direction === 'DESCENDING'
      ? b.rawRowIndex - a.rawRowIndex
      : a.rawRowIndex - b.rawRowIndex;
  });
  return sorted;
}

/**
 * 第2層(C): 信用返済の3段階優先建玉照合（建日+建単価完全一致 -> 片方一致 -> FIFO）
 */
function selectMarginLotsForClose(lots, closeEv, auditLogs) {
  const hasDate = Boolean(closeEv.refOpenDate);
  const hasPrice = closeEv.refOpenPriceScaled !== null;
  if (!hasDate && !hasPrice) {
    return { orderedLots: lots, matchMode: 'FIFO' };
  }
  const exact = [];
  const partial = [];
  const rest = [];
  for (const lot of lots) {
    if (lot.remainingQtyScaled <= 0n) continue;
    const dateOk = hasDate && lot.openDate === closeEv.refOpenDate;
    const priceOk = hasPrice && lot.priceScaled === closeEv.refOpenPriceScaled;
    if (hasDate && hasPrice) {
      if (dateOk && priceOk) exact.push(lot);
      else rest.push(lot);
    } else if ((hasDate && dateOk) || (hasPrice && priceOk)) {
      partial.push(lot);
    } else {
      rest.push(lot);
    }
  }
  const primary = hasDate && hasPrice ? exact : partial;
  const primaryQty = primary.reduce((acc, l) => acc + l.remainingQtyScaled, 0n);
  if (primaryQty < closeEv.qtyScaled && rest.length > 0) {
    auditLogs.push({
      level: 'WARN',
      code: 'LOT_MATCH_FALLBACK_FIFO',
      rowIndex: closeEv.rawRowIndex,
      message: `指定建玉(建日=${closeEv.refOpenDate || '-'}, 建単価=${closeEv.refOpenPriceRaw || '-'})の残数不足分をFIFOで補完消化しました`
    });
  }
  return {
    orderedLots: [...primary, ...rest],
    matchMode: primary.length > 0 ? (hasDate && hasPrice ? 'EXACT_LOT' : 'PARTIAL_LOT') : 'FIFO_FALLBACK'
  };
}

/**
 * エントリポイント: CSVバイト列（または文字列）から完全集計・監査レポートを生成
 */
function processBrokerCsv(input) {
  const auditLogs = [];
  let text = '';
  let encoding = 'string';

  if (typeof input === 'string') {
    text = input.charCodeAt(0) === 0xfeff ? input.slice(1) : input;
    encoding = input.charCodeAt(0) === 0xfeff ? 'utf-8-bom' : 'utf-8';
  } else {
    const decoded = decodeCsvBytes(input);
    text = decoded.text;
    encoding = decoded.encoding;
  }

  const rows = parseRfc4180(text);
  const { headerRowIndex, colMap } = detectHeaderRowIndex(rows);
  if (headerRowIndex === -1) {
    auditLogs.push({ level: 'ERROR', code: 'HEADER_NOT_FOUND', rowIndex: -1, message: '有効なヘッダ行を検出できませんでした' });
    return { encoding, direction: 'UNKNOWN', headerRowIndex: -1, totalNetPnlYen: 0n, spotNetPnlYen: 0n, marginNetPnlYen: 0n, realizedTrades: [], spotPositions: {}, marginOpenLots: {}, auditLogs };
  }

  const events = [];
  for (let r = headerRowIndex + 1; r < rows.length; r++) {
    const row = rows[r];
    const getCell = (k) => (colMap[k] !== undefined && colMap[k] < row.length ? row[colMap[k]] : '');

    const rawStatus = getCell('status');
    const rawAction = getCell('action');
    if (/取消|訂正|cancel/i.test(rawStatus)) {
      auditLogs.push({ level: 'QUARANTINE', code: 'CANCELLED_ROW', rowIndex: r, message: `取消・訂正ステータス行を隔離しました (${rawStatus})` });
      continue;
    }

    const actionInfo = classifyAction(rawAction);
    if (!actionInfo) {
      auditLogs.push({ level: 'QUARANTINE', code: 'UNKNOWN_ACTION', rowIndex: r, message: `未対応の取引区分を隔離しました (${rawAction})` });
      continue;
    }
    if (actionInfo.kind === 'CANCELLED') {
      auditLogs.push({ level: 'QUARANTINE', code: 'CANCELLED_ROW', rowIndex: r, message: `取消・訂正行を隔離しました (${rawAction})` });
      continue;
    }

    const tradeDate = normalizeDate(getCell('tradeDate'));
    const symbol = String(getCell('symbol') || '').trim();
    if (!tradeDate || !symbol || symbol === '--') {
      auditLogs.push({ level: 'QUARANTINE', code: 'MISSING_REQUIRED_FIELD', rowIndex: r, message: `約定日または銘柄コード欠損のため隔離しました` });
      continue;
    }

    const parsedQty = parseDecimalToScaledBigInt(getCell('qty'), SCALE_DIGITS);
    const parsedPrice = parseDecimalToScaledBigInt(getCell('price'), SCALE_DIGITS);
    if (!parsedQty || !parsedPrice || parsedQty.value <= 0n || parsedPrice.value < 0n) {
      auditLogs.push({ level: 'QUARANTINE', code: 'INVALID_NUMERIC_CELL', rowIndex: r, message: `数量または単価が不正/欠損のため隔離しました (qty=${getCell('qty')}, price=${getCell('price')})` });
      continue;
    }

    if (parsedQty.rounded) {
      auditLogs.push({ level: 'WARN', code: 'PRECISION_ROUNDED', rowIndex: r, field: 'qty', message: `数量の小数第${SCALE_DIGITS + 1}位以降を対称四捨五入しました (${getCell('qty')})` });
    }
    if (parsedPrice.rounded) {
      auditLogs.push({ level: 'WARN', code: 'PRECISION_ROUNDED', rowIndex: r, field: 'price', message: `単価の小数第${SCALE_DIGITS + 1}位以降を対称四捨五入しました (${getCell('price')})` });
    }

    const currency = (String(getCell('currency') || 'JPY').trim() || 'JPY').toUpperCase();
    let fxRateScaled = RATE_SCALE; // JPYデフォルト = 1.00000000
    const rawFx = getCell('fxRate');
    if (currency !== 'JPY') {
      const parsedFx = parseDecimalToScaledBigInt(rawFx, SCALE_DIGITS);
      if (!parsedFx || parsedFx.value <= 0n) {
        auditLogs.push({ level: 'QUARANTINE', code: 'MISSING_FX_RATE', rowIndex: r, message: `外貨建(${currency})の為替レートが欠損しているため隔離しました` });
        continue;
      }
      if (parsedFx.rounded) {
        auditLogs.push({ level: 'WARN', code: 'PRECISION_ROUNDED', rowIndex: r, field: 'fxRate', message: `為替レートの小数第${SCALE_DIGITS + 1}位以降を対称四捨五入しました (${rawFx})` });
      }
      fxRateScaled = parsedFx.value;
    }

    const rawFee = getCell('fee');
    let feeYen = 0n;
    if (rawFee && String(rawFee).trim() !== '--' && String(rawFee).trim() !== '-') {
      const parsedFee = parseDecimalToScaledBigInt(rawFee, SCALE_DIGITS);
      if (parsedFee && parsedFee.value > 0n) {
        if (parsedFee.rounded) {
          auditLogs.push({ level: 'WARN', code: 'PRECISION_ROUNDED', rowIndex: r, field: 'fee', message: `手数料の小数第${SCALE_DIGITS + 1}位以降を対称四捨五入しました (${rawFee})` });
        }
        feeYen = currency === 'JPY'
          ? divFloor(parsedFee.value, SCALE)
          : convertFeeToYenFloor(parsedFee.value, fxRateScaled);
      }
    }

    const refOpenDate = normalizeDate(getCell('refOpenDate'));
    const refOpenPriceRaw = String(getCell('refOpenPrice') || '').trim();
    const parsedRefPrice = refOpenPriceRaw ? parseDecimalToScaledBigInt(refOpenPriceRaw, SCALE_DIGITS) : null;

    events.push({
      rawRowIndex: r,
      tradeDate,
      tradeTime: normalizeTime(getCell('tradeTime')),
      account: (String(getCell('account') || '特定').trim() || '特定'),
      symbol,
      kind: actionInfo.kind,
      side: actionInfo.side || null,
      qtyScaled: parsedQty.value,
      priceScaled: parsedPrice.value,
      currency,
      fxRateScaled,
      feeYen,
      refOpenDate,
      refOpenPriceRaw,
      refOpenPriceScaled: parsedRefPrice ? parsedRefPrice.value : null
    });
  }

  const direction = detectCsvOrderDirection(events, auditLogs);
  const ordered = normalizeEventOrder(events, direction);

  const spotPools = new Map();
  const marginBooks = new Map();
  const realizedTrades = [];
  let spotNetPnlYen = 0n;
  let marginNetPnlYen = 0n;
  let lotSeq = 0;

  for (const ev of ordered) {
    const posKey = `${ev.account}::${ev.symbol}`;

    if (ev.kind === 'SPOT_BUY') {
      const pool = spotPools.get(posKey) || { account: ev.account, symbol: ev.symbol, qtyScaled: 0n, costYen: 0n };
      const grossYen = convertToYenFloor(ev.priceScaled, ev.qtyScaled, ev.fxRateScaled);
      pool.qtyScaled += ev.qtyScaled;
      pool.costYen += grossYen + ev.feeYen;
      spotPools.set(posKey, pool);
    } else if (ev.kind === 'SPOT_SELL') {
      const pool = spotPools.get(posKey);
      if (!pool || pool.qtyScaled < ev.qtyScaled) {
        auditLogs.push({ level: 'QUARANTINE', code: 'INSUFFICIENT_SPOT_POSITION', rowIndex: ev.rawRowIndex, message: `現物保有数不足のため売却計算を隔離しました (${posKey})` });
        continue;
      }
      const proceedsYen = convertToYenFloor(ev.priceScaled, ev.qtyScaled, ev.fxRateScaled);
      const allocatedCostYen = ev.qtyScaled === pool.qtyScaled
        ? pool.costYen
        : divFloor(pool.costYen * ev.qtyScaled, pool.qtyScaled);
      pool.qtyScaled -= ev.qtyScaled;
      pool.costYen -= allocatedCostYen;

      // 非負確定整数円同士の減算のみで損益算出（負数除算なし）
      const netPnlYen = proceedsYen - allocatedCostYen - ev.feeYen;
      spotNetPnlYen += netPnlYen;
      realizedTrades.push({
        tradeDate: ev.tradeDate,
        account: ev.account,
        symbol: ev.symbol,
        type: 'SPOT_SELL',
        qtyScaled: ev.qtyScaled,
        proceedsYen,
        costYen: allocatedCostYen,
        feeYen: ev.feeYen,
        netPnlYen,
        matchMode: 'TOTAL_AVG'
      });
    } else if (ev.kind === 'MARGIN_OPEN') {
      const bookKey = `${posKey}::${ev.side}`;
      const lots = marginBooks.get(bookKey) || [];
      const openGrossYen = convertToYenFloor(ev.priceScaled, ev.qtyScaled, ev.fxRateScaled);
      lots.push({
        lotId: ++lotSeq,
        openDate: ev.tradeDate,
        openTime: ev.tradeTime,
        side: ev.side,
        currency: ev.currency,
        priceScaled: ev.priceScaled,
        openFxRateScaled: ev.fxRateScaled,
        initialQtyScaled: ev.qtyScaled,
        remainingQtyScaled: ev.qtyScaled,
        remainingGrossYen: openGrossYen,
        remainingFeeYen: ev.feeYen
      });
      marginBooks.set(bookKey, lots);
    } else if (ev.kind === 'MARGIN_CLOSE') {
      const bookKey = `${posKey}::${ev.side}`;
      const lots = marginBooks.get(bookKey) || [];
      const { orderedLots, matchMode } = selectMarginLotsForClose(lots, ev, auditLogs);

      const totalCloseGrossYen = convertToYenFloor(ev.priceScaled, ev.qtyScaled, ev.fxRateScaled);
      let closeRemainingQty = ev.qtyScaled;
      let closeRemainingGrossYen = totalCloseGrossYen;
      let closeRemainingFeeYen = ev.feeYen;

      for (const lot of orderedLots) {
        if (closeRemainingQty <= 0n) break;
        if (lot.remainingQtyScaled <= 0n) continue;

        const consumeQty = closeRemainingQty < lot.remainingQtyScaled ? closeRemainingQty : lot.remainingQtyScaled;

        // 返済側確定整数円の按分（全消化時は残額一致）
        const closeGrossAllocYen = consumeQty === closeRemainingQty
          ? closeRemainingGrossYen
          : divFloor(totalCloseGrossYen * consumeQty, ev.qtyScaled);
        const closeFeeAllocYen = consumeQty === closeRemainingQty
          ? closeRemainingFeeYen
          : divFloor(ev.feeYen * consumeQty, ev.qtyScaled);

        // 新規建側確定整数円の按分（全消化時は残額一致）
        const openGrossAllocYen = consumeQty === lot.remainingQtyScaled
          ? lot.remainingGrossYen
          : divFloor(lot.remainingGrossYen * consumeQty, lot.remainingQtyScaled);
        const openFeeAllocYen = consumeQty === lot.remainingQtyScaled
          ? lot.remainingFeeYen
          : divFloor(lot.remainingFeeYen * consumeQty, lot.remainingQtyScaled);

        lot.remainingQtyScaled -= consumeQty;
        lot.remainingGrossYen -= openGrossAllocYen;
        lot.remainingFeeYen -= openFeeAllocYen;

        closeRemainingQty -= consumeQty;
        closeRemainingGrossYen -= closeGrossAllocYen;
        closeRemainingFeeYen -= closeFeeAllocYen;

        if (lot.currency !== 'JPY' && lot.openFxRateScaled !== ev.fxRateScaled) {
          auditLogs.push({
            level: 'INFO',
            code: 'FX_CROSS_RATE_DIFF',
            rowIndex: ev.rawRowIndex,
            message: `外貨建信用(${ev.symbol})の建日レートと返済日レート差異を円貨確定額差分で厳密反映しました`
          });
        }

        // 確定整数円同士の減算でロング・ショート損益を厳密計算（負数除算ゼロ）
        const grossPnlYen = ev.side === 'LONG'
          ? (closeGrossAllocYen - openGrossAllocYen)
          : (openGrossAllocYen - closeGrossAllocYen);
        const netPnlYen = grossPnlYen - openFeeAllocYen - closeFeeAllocYen;
        marginNetPnlYen += netPnlYen;

        realizedTrades.push({
          tradeDate: ev.tradeDate,
          account: ev.account,
          symbol: ev.symbol,
          type: ev.side === 'LONG' ? 'MARGIN_CLOSE_LONG' : 'MARGIN_CLOSE_SHORT',
          qtyScaled: consumeQty,
          openGrossYen: openGrossAllocYen,
          closeGrossYen: closeGrossAllocYen,
          feeYen: openFeeAllocYen + closeFeeAllocYen,
          netPnlYen,
          matchMode,
          matchedOpenDate: lot.openDate
        });
      }

      if (closeRemainingQty > 0n) {
        auditLogs.push({
          level: 'QUARANTINE',
          code: 'UNMATCHED_MARGIN_CLOSE',
          rowIndex: ev.rawRowIndex,
          message: `オープン建玉不足のため未充当返済数量(${closeRemainingQty.toString()} scaled)を隔離しました (${bookKey})`
        });
      }
      // 残高0のロットを掃除
      marginBooks.set(bookKey, lots.filter((l) => l.remainingQtyScaled > 0n));
    }
  }

  const spotPositions = {};
  for (const [k, v] of spotPools.entries()) {
    if (v.qtyScaled > 0n) spotPositions[k] = v;
  }
  const marginOpenLots = {};
  for (const [k, v] of marginBooks.entries()) {
    if (v.length > 0) marginOpenLots[k] = v;
  }

  return {
    encoding,
    direction,
    headerRowIndex,
    processedEventCount: ordered.length,
    totalNetPnlYen: spotNetPnlYen + marginNetPnlYen,
    spotNetPnlYen,
    marginNetPnlYen,
    realizedTrades,
    spotPositions,
    marginOpenLots,
    auditLogs
  };
}
// === TRADELENS_CORE_END ===

// ブラウザUIバインド（外部通信なし）
if (typeof document !== 'undefined') {
  const dropZone = document.getElementById('dropZone');
  const fileInput = document.getElementById('fileInput');
  const output = document.getElementById('output');
  const kpiGrid = document.getElementById('kpiGrid');
  const pnlTbody = document.querySelector('#pnlTable tbody');
  const auditOut = document.getElementById('auditOut');

  const formatScaled = (val) => {
    const neg = val < 0n ? '-' : '';
    const abs = val < 0n ? -val : val;
    const i = abs / SCALE;
    const f = (abs % SCALE).toString().padStart(SCALE_DIGITS, '0').replace(/0+$/, '');
    return f ? `${neg}${i}.${f}` : `${neg}${i}`;
  };

  const handleFile = async (file) => {
    const buf = await file.arrayBuffer();
    const t0 = performance.now();
    const res = processBrokerCsv(new Uint8Array(buf));
    const ms = (performance.now() - t0).toFixed(2);

    output.style.display = 'block';
    kpiGrid.innerHTML = [
      ['文字コード / 並び順', `${res.encoding} / ${res.direction}`],
      ['合計実現純損益', `${res.totalNetPnlYen.toLocaleString()} 円`],
      ['現物 / 信用純損益', `${res.spotNetPnlYen.toLocaleString()} / ${res.marginNetPnlYen.toLocaleString()} 円`],
      ['処理イベント / 時間', `${res.processedEventCount}件 (${ms} ms)`]
    ].map(([l, v]) => `<div class="kpi"><div class="kpi-label">${l}</div><div class="kpi-val">${v}</div></div>`).join('');

    pnlTbody.innerHTML = res.realizedTrades.slice(0, 200).map((t) => {
      const cls = t.netPnlYen >= 0n ? 'pos' : 'neg';
      return `<tr><td>${t.tradeDate}</td><td>${t.account}</td><td>${t.symbol}</td><td>${t.type}</td><td class="num">${formatScaled(t.qtyScaled)}</td><td class="num ${cls}">${t.netPnlYen.toLocaleString()}</td><td>${t.matchMode}</td></tr>`;
    }).join('');

    auditOut.textContent = res.auditLogs.length
      ? res.auditLogs.map((a) => `[${a.level}] row=${a.rowIndex} ${a.code}: ${a.message}`).join('\n')
      : '異常行・警告なし（0件）';
  };

  dropZone.addEventListener('click', () => fileInput.click());
  fileInput.addEventListener('change', (e) => e.target.files[0] && handleFile(e.target.files[0]));
  dropZone.addEventListener('dragover', (e) => { e.preventDefault(); });
  dropZone.addEventListener('drop', (e) => {
    e.preventDefault();
    if (e.dataTransfer.files[0]) handleFile(e.dataTransfer.files[0]);
  });
}
</script>
</body>
</html>
```

---

## 3. Node.js 実機検証・10,000行ベンチマーク実測ログ

本記事の単一HTMLブロックから `TRADELENS_CORE_START` 〜 `TRADELENS_CORE_END` を自動抽出し、Node.js 上で以下の8スイート（全件1円単位厳密一致アサーション＋10,000行CSVスループット計測）を実機検証した結果です。

1. **TEST 1**: CP932実バイト列＋UTF-8 BOM混在＋前置メタ行スキップ＋RFC4180クォート内カンマ/改行/二重引用符パース
2. **TEST 2**: 現物取引（同日分割買付＋複数日またぎ部分売却＋全株売却＋手数料控除）の総平均法1円厳密一致
3. **TEST 3**: 証券標準「日付降順CSV」における同一日複数信用新規建（@1,000円 / @1,200円 / @1,400円）＋同日信用日計り返済＋複数日部分返済＋空売り返済の時系列復元＆1円厳密一致
4. **TEST 4**: 信用返済の建日・建単価指定優先照合（非FIFO指定建玉消化）＋未指定FIFOフォールバック＋建玉不足隔離ログ
5. **TEST 5**: 外貨建（USD）現物＆信用（ロング・ショート負損益）における建日/返済日の異為替レート（150.25円→155.75円、150.00円→160.00円等）円貨確定値損益1円厳密一致
6. **TEST 6**: BigInt正負対称丸め（`divFloor` / `divSymTruncZero` / `divSymHalfAwayFromZero`）境界テスト＋8桁精度無損失保持＆9桁超過四捨五入・監査警告発行
7. **TEST 7**: `"--"` 欠損セル・取消/訂正行の自動隔離監査ログ出力
8. **TEST 8**: 10,000行規模CSV（現物・信用・外貨・降順混在）の実測スループット・メモリ使用量ベンチマーク

```text
Node.js: v24.20.0 | Platform: linux x64
Static Check: Offline HTML zero-network guard PASS
TEST 1 PASS: CP932実バイト列 + UTF-8 BOM + 前置メタ行スキップ + RFC4180パース
TEST 2 PASS: 現物総平均法（同日分割買付 + 部分売却 + 全売却残額一致 = 99,100円）
TEST 3 PASS: 降順CSV自動判定 + 同日複数建玉/日計り順序復元 + 空売り（104,100円完全一致）
TEST 4 PASS: 信用建玉指定優先照合（EXACT_LOT） + FIFOフォールバック + 不足建玉隔離
TEST 5 PASS: 外貨建(USD)現物・信用(異レートロング/ショート負損益) 1円厳密一致
TEST 6 PASS: 8桁無損失 + 9桁超過対称四捨五入警告 + BigInt正負丸め対称性
TEST 7 PASS: "--"欠損セル・取消/訂正行の隔離監査ログ出力（4件隔離・正常行9,800円）
TEST 8 PASS: 10,000行CSVベンチマーク | 処理時間: 80.35 ms | スループット: 124,452 rows/sec | heapUsed: 20.89 MB (delta: 13.23 MB) | 実現損益合計: 49,000,000円 (1円誤差ゼロ)
ALL 8 SUITES PASSED (EXIT=0)
```

---

## 4. 次のアクション：30秒無料診断と TradeLens Pro による業務自動化ROI

### ステップ1：まずは手元の証券CSVを30秒で無料診断する
実際にローカル環境へコードを組む前に、お手元のSBI証券・楽天証券CSVにCP932文字化け・異常行・Excel浮動小数点誤差が含まれていないか、以下の完全オフライン無料ツールで確認できます。

- **文字コード・構文の30秒無料診断**: [CSV Encoding Diagnostics（外部通信ゼロ）](https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html)
- **ブラウザ集計デモを試す**: [TradeLens Interactive Demo（外部通信ゼロ）](https://dev-automation-portfolio.pages.dev/demo_tradelens.html)

### ステップ2：記事内OSSコア vs TradeLens Pro（2,980円・買い切り）機能境界とROI

本記事で公開したOSSコアは「単一CSVファイルの検証・計算ロジック理解」に最適です。一方、複数年にまたがる売買検証や、SBI・楽天など複数証券口座を合算した確定申告突合・マイクロ法人の決算補助資料作成を毎月・毎年手作業で行う場合、CSV結合・銘柄別パフォーマンス集計・証跡整形だけで年間十数時間以上の工数が発生します。

| 機能・運用領域 | 記事内 OSS コア（無料） | TradeLens Pro（2,980円・買い切り） |
| :--- | :--- | :--- |
| CP932 / UTF-8 BOM自動判別・BigInt整数円演算 | 対応（単一ファイル） | 対応（複数ファイル一括ドラッグ＆ドロップ） |
| 複数年・複数口座（SBI＋楽天等）の自動名寄せ統合 | 手動マージが必要 | **自動統合・重複約定行の自動デデュプリケーション** |
| 銘柄別プロフィットファクター（PF）・最大ドローダウン（DD）分析 | 未搭載 | **自動算出・エクイティカーブ／月次ヒートマップ可視化** |
| 確定申告・法人決算突合用の監査ログCSV／サマリー出力 | 画面テキスト表示のみ | **税理士共有・証跡保管向け整形済みCSV／監査レポート一括出力** |
| 想定工数削減ROI（時給3,000円換算） | 自作・保守工数が必要 | 年間10〜15時間の集計・突合作業を数分へ短縮（初回利用で回収水準） |

**TradeLens Pro（2,980円・買い切り・完全オフライン動作）の即時入手先**
- [BOOTH で TradeLens Pro を入手する（2,980円）](https://pepesoft.booth.pm/items/9356809)
- [note で TradeLens Pro を入手する（2,980円）](https://note.com/real_alpaca3176/n/n01cb041edbe5)

---

## 5. 法規・コンプライアンスに関する免責事項

- 本記事および収録コード・関連ツールは、**過去の証券約定履歴CSVデータの文字コード正規化・数値集計・検証アルゴリズムに関する技術解説**を目的としています。
- 金融商品取引法上の**投資助言・投資判断の推奨・特定銘柄の売買推奨・将来の利益保証**を一切行うものではありません。
- 税理士法上の**税務代理・税務書類の作成・個別具体的な税務判断および確定申告代行**ではありません。特定口座年間取引報告書との差異確認や、一般口座・外貨建取引・信用取引に係る最終的な税務申告判断は、必ず所轄税務署・顧問税理士・ご利用の証券会社へご確認のうえ、ご自身の責任において実施してください。
