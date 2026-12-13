---
title: "証券CSVの罠を完全攻略：外部通信ゼロ・BigInt整数円で組む現物/信用・米国株損益検証エンジン設計"
emoji: "🧮"
type: "tech"
topics: ["javascript", "csv", "fintech", "architecture", "algorithm"]
published: true
---

証券会社の約定履歴CSVをExcelや簡易スクリプトで集計しようとして、「文字化け」「1円〜数円のズレ」「信用日計りの建玉不整合」「米国株USD単価の円誤認」に直面した経験はないでしょうか。

個人投資家・システムトレーダー・資産管理マイクロ法人にとって、証券CSVは最も身近な一次データでありながら、実務レベルで正確に解析するには**文字コード・パーサ仕様・浮動小数点誤差・税務境界**の4つの地雷をすべて踏み抜かずに通過する必要があります。

本記事では、**外部通信ゼロ（`fetch` / `XHR` / 外部CDN完全不使用）・単一HTMLファイル完結**で動作するローカル損益検証エンジンの完全実装と、その正確性・10,000行スループットを Node.js 実機で証明する検証ハーネスをすべて公開します。

---

## 1. なぜ証券CSVの自作集計・Excel集計は破綻するのか

SBI証券や楽天証券など国内主要ネット証券から出力される約定履歴CSVには、一般的なCSVパーサやExcel標準読み込みを破綻させる実務固有の仕様が複数存在します。

1. **文字コードと前置メタ行の混在**
   * 国内証券CSVは **CP932（Shift_JIS / Windows-31J）** と **UTF-8 BOM付き** が混在します。さらにファイル先頭には「約定履歴照会」「抽出条件」といったメタデータ行が数行〜十数行挿入されており、1行目をヘッダと仮定するパーサは即座に失敗します。
2. **RFC 4180 クォート内カンマ・改行と複合ヘッダ**
   * 銘柄名や備考欄にカンマや改行が含まれる場合、単純な `line.split(',')` は列ズレを起こします。また「手数料/諸経費等」と「手数料消費税」のように部分一致で衝突する複合ヘッダも多く、排他的な列マッピングが不可欠です。
3. **楽天2列分離と標準「日付降順（時刻列なし）」**
   * 楽天証券CSVは「取引区分（現物/信用）」と「売買区分（買付/売付/買建/売埋等）」の2列に分かれています。さらにSBI・楽天の標準出力は**最新日付が上の「降順」かつ約定時刻列なし**であるため、そのまま上から処理すると同日信用日計りで「返済が新規より先に出現して建玉不足エラー」になります。
4. **IEEE 754 浮動小数点誤差と BigInt 除算の正負非対称性**
   * JavaScript の `Number` や Excel の内部表現では `0.1 + 0.2 !== 0.3` 型の微小誤差が累積します。一方で、単純に `BigInt` へ置き換えても `/` 演算子は**ゼロ方向切り捨て**であるため、利益（正）は切り捨て・損失（負）は損失縮小（切り上げ）という非対称バイアスが生じます。
5. **米国株外貨決済における為替換算基準日ズレ**
   * 米国株の外貨決済CSVでは、約定日の為替レートで円換算した取得価額・譲渡収入と、受渡日レートに基づく円貨受渡金額との間に**為替基準日ズレ**が発生します。通貨列や為替レートを無視して外貨単価をそのまま円として扱う実装は実務上致命的です。

---

## 2. 外部通信ゼロ・単一HTML完全インライン実装（`tradelens-local.html`）

以下のHTMLファイルをローカルに保存してブラウザで開くだけで、証券CSVをPC内メモリのみで解析できます。外部ネットワーク通信・外部CDN・外部モジュール `import` は一切含みません。

コア計算ロジックは `<script id="tradelens-engine">` 内にDOM非依存の純粋JavaScriptとして分離しているため、第5章の Node.js 検証ハーネスからそのまま抽出・単体テストできます。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TradeLens OSS Core - ローカル証券CSV損益検証エンジン（外部通信ゼロ）</title>
  <style>
    :root { --bg: #0f172a; --card: #1e293b; --text: #f8fafc; --muted: #94a3b8; --accent: #38bdf8; --ok: #22c55e; --warn: #f59e0b; --err: #ef4444; }
    body { font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 24px; line-height: 1.6; }
    .wrap { max-width: 1080px; margin: 0 auto; }
    .card { background: var(--card); border-radius: 10px; padding: 20px; margin-bottom: 18px; border: 1px solid #334155; }
    h1 { font-size: 1.4rem; margin: 0 0 8px; }
    .badge { display: inline-block; padding: 2px 10px; border-radius: 999px; font-size: 0.8rem; background: #0c4a6e; color: var(--accent); margin-right: 8px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 12px; }
    .kpi { background: #0f172a; padding: 14px; border-radius: 8px; border: 1px solid #334155; }
    .kpi .label { font-size: 0.8rem; color: var(--muted); }
    .kpi .val { font-size: 1.25rem; font-weight: 700; margin-top: 4px; font-variant-numeric: tabular-nums; }
    table { width: 100%; border-collapse: collapse; font-size: 0.88rem; }
    th, td { padding: 8px 10px; border-bottom: 1px solid #334155; text-align: left; }
    th { color: var(--muted); }
    .ok { color: var(--ok); } .warn { color: var(--warn); } .err { color: var(--err); }
    textarea { width: 100%; height: 96px; background: #0f172a; color: var(--text); border: 1px solid #475569; border-radius: 6px; padding: 8px; font-family: monospace; }
    button { background: var(--accent); color: #0f172a; border: none; padding: 10px 18px; border-radius: 6px; font-weight: 700; cursor: pointer; }
  </style>
</head>
<body>
<div class="wrap">
  <div class="card">
    <span class="badge">Zero Network / Local Only</span>
    <span class="badge">BigInt Exact Yen</span>
    <span class="badge">SBI / Rakuten / US Stock FX</span>
    <h1>TradeLens OSS Core — ローカル証券CSV損益検証エンジン</h1>
    <p style="color:var(--muted);margin:6px 0 0;">すべてのCSV解析・BigInt整数演算はブラウザ内メモリのみで完結し、外部サーバーへの送信は一切行いません。</p>
  </div>
  <div class="card">
    <label for="csvFile"><strong>1. 証券CSVファイルを選択（CP932 / UTF-8 BOM 自動判別）</strong></label><br /><br />
    <input type="file" id="csvFile" accept=".csv,.txt" />
    <p style="color:var(--muted);font-size:0.85rem;margin:12px 0 4px;">任意：約定日為替レート外部注入JSON（CSVに為替レート列がない米国株外貨決済用）</p>
    <textarea id="fxJson" placeholder='{"2026-05-10":{"USD":"150.25"}}'></textarea><br /><br />
    <button id="runBtn" type="button">ローカル検証を実行</button>
  </div>
  <div id="output" class="card" style="display:none;"></div>
</div>

<script id="tradelens-engine">
(function (root) {
  'use strict';

  const SCALE = 100000000n; // 10^8 (8 decimal places)
  const SCALE_SQ = SCALE * SCALE; // 10^16
  const SCALE_CUBE = SCALE_SQ * SCALE; // 10^24

  // --- 1. 対称丸め・床・天井 BigInt 演算ヘルパー ---
  function divHalfAwayFromZero(num, den) {
    if (den === 0n) throw new RangeError('Division by zero');
    let n = num;
    let d = den;
    if (d < 0n) { n = -n; d = -d; }
    const sign = n < 0n ? -1n : 1n;
    const absN = n < 0n ? -n : n;
    const q = (absN * 2n + d) / (d * 2n);
    return sign * q;
  }

  function divFloorBigInt(num, den) {
    if (den === 0n) throw new RangeError('Division by zero');
    let n = num;
    let d = den;
    if (d < 0n) { n = -n; d = -d; }
    const q = n / d;
    const r = n % d;
    return (r !== 0n && n < 0n) ? (q - 1n) : q;
  }

  function divCeilBigInt(num, den) {
    if (den === 0n) throw new RangeError('Division by zero');
    let n = num;
    let d = den;
    if (d < 0n) { n = -n; d = -d; }
    const q = n / d;
    const r = n % d;
    return (r !== 0n && n > 0n) ? (q + 1n) : q;
  }

  function absBigInt(v) {
    return v < 0n ? -v : v;
  }

  // --- 2. 文字列・数値パーサ（浮動小数点不使用） ---
  function normText(s) {
    return String(s == null ? '' : s).normalize('NFKC').trim();
  }

  function parseDecimalToScaledBigInt(raw) {
    const s0 = normText(raw);
    if (!s0 || /^(--|-|―|－|n\/a|null|undefined)$/i.test(s0)) {
      return { ok: false, reason: 'EMPTY_OR_PLACEHOLDER' };
    }
    const cleaned = s0.replace(/[,¥￥$円株口\s]/g, '');
    const m = /^([+-])?(\d+)(?:\.(\d+))?$/.exec(cleaned);
    if (!m) return { ok: false, reason: 'INVALID_FORMAT' };

    const neg = m[1] === '-';
    let intPart = BigInt(m[2]);
    const frac = m[3] || '';
    let fracScaled = 0n;
    let precisionRounded = false;

    if (frac.length <= 8) {
      fracScaled = BigInt(frac.padEnd(8, '0'));
    } else {
      let baseFrac = BigInt(frac.slice(0, 8));
      const d9 = Number(frac[8]);
      const hasNonZeroTail = /[1-9]/.test(frac.slice(8));
      if (d9 >= 5) baseFrac += 1n;
      if (baseFrac === SCALE) {
        intPart += 1n;
        baseFrac = 0n;
      }
      fracScaled = baseFrac;
      precisionRounded = hasNonZeroTail;
    }
    const absVal = intPart * SCALE + fracScaled;
    const value = neg ? -absVal : absVal;
    return { ok: true, value, precisionRounded, hasFraction: /[1-9]/.test(frac) };
  }

  function parseYenToBigInt(raw) {
    const parsed = parseDecimalToScaledBigInt(raw);
    if (!parsed.ok) return parsed;
    const yen = divHalfAwayFromZero(parsed.value, SCALE);
    const subYenRounded = (parsed.value % SCALE) !== 0n;
    return {
      ok: true,
      value: yen,
      precisionRounded: parsed.precisionRounded || subYenRounded
    };
  }

  function parseDateKey(raw) {
    const s = normText(raw);
    const m = /^(\d{4})[\/\-.](\d{1,2})[\/\-.](\d{1,2})/.exec(s);
    if (!m) return null;
    const y = Number(m[1]);
    const mo = Number(m[2]);
    const d = Number(m[3]);
    if (mo < 1 || mo > 12 || d < 1 || d > 31) return null;
    const iso = `${m[1]}-${String(mo).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
    return { key: y * 10000 + mo * 100 + d, iso };
  }

  function parseTimeKey(raw) {
    const s = normText(raw);
    if (!s || /^(--|-)$/.test(s)) return null;
    const m = /^(\d{1,2}):(\d{2})(?::(\d{2}))?/.exec(s);
    if (!m) return null;
    return Number(m[1]) * 10000 + Number(m[2]) * 100 + Number(m[3] || 0);
  }

  // --- 3. CP932 / UTF-8 BOM 自動デコード ---
  function decodeCsvBytes(input) {
    if (typeof input === 'string') {
      const hasBom = input.charCodeAt(0) === 0xFEFF;
      return { text: hasBom ? input.slice(1) : input, encoding: hasBom ? 'UTF-8-BOM' : 'UTF-8' };
    }
    const bytes = input instanceof Uint8Array ? input : new Uint8Array(input);
    if (bytes.length >= 3 && bytes[0] === 0xEF && bytes[1] === 0xBB && bytes[2] === 0xBF) {
      const text = new TextDecoder('utf-8', { fatal: true }).decode(bytes.subarray(3));
      return { text, encoding: 'UTF-8-BOM' };
    }
    try {
      const text = new TextDecoder('utf-8', { fatal: true }).decode(bytes);
      return { text, encoding: 'UTF-8' };
    } catch (_) {
      const text = new TextDecoder('shift_jis', { fatal: false }).decode(bytes);
      return { text, encoding: 'CP932/Shift_JIS' };
    }
  }

  // --- 4. RFC 4180 状態機械パーサ ---
  function parseRfc4180(text) {
    const rows = [];
    let row = [];
    let field = '';
    let inQuotes = false;
    let lineNo = 1;
    let rowStartLine = 1;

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
          if (ch === '\r' && text[i + 1] === '\n') {
            field += '\n';
            i++;
            lineNo++;
          } else if (ch === '\n' || ch === '\r') {
            field += '\n';
            lineNo++;
          } else {
            field += ch;
          }
        }
      } else {
        if (ch === '"') {
          inQuotes = true;
        } else if (ch === ',') {
          row.push(field);
          field = '';
        } else if (ch === '\r' || ch === '\n') {
          if (ch === '\r' && text[i + 1] === '\n') i++;
          row.push(field);
          if (!(row.length === 1 && row[0] === '')) {
            rows.push({ lineNo: rowStartLine, cells: row });
          }
          row = [];
          field = '';
          lineNo++;
          rowStartLine = lineNo;
        } else {
          field += ch;
        }
      }
    }
    if (field.length > 0 || row.length > 0) {
      row.push(field);
      if (!(row.length === 1 && row[0] === '')) {
        rows.push({ lineNo: rowStartLine, cells: row });
      }
    }
    return rows;
  }

  // --- 5. 前置メタ行スキップ & 排他列マッピング（used Set 管理） ---
  const COLUMN_SPECS = [
    { key: 'date', exact: ['約定日', '取引日', 'date', 'tradedate'], includes: ['約定日', '取引日'], excludes: ['受渡', '決済', '新規建', '期限'] },
    { key: 'settleDate', exact: ['受渡日', '決済日', 'settledate'], includes: ['受渡日', '決済日'], excludes: [] },
    { key: 'time', exact: ['約定時刻', '時刻', '時間', 'time'], includes: ['時刻'], excludes: [] },
    { key: 'symbol', exact: ['銘柄コード', 'ティッカー', 'コード', 'symbol', 'ticker'], includes: ['銘柄コード', 'ティッカー'], excludes: ['銘柄名'] },
    { key: 'symbolName', exact: ['銘柄名', '銘柄', 'name'], includes: ['銘柄名'], excludes: ['コード'] },
    { key: 'accountType', exact: ['口座区分', '預り区分', '預り', '口座', 'account', 'accounttype'], includes: ['口座', '預り'], excludes: [] },
    { key: 'tradeClass', exact: ['取引区分', '信用区分', '取引', 'tradeclass'], includes: ['取引区分', '信用区分'], excludes: ['取引日', '取引金額', '取引種類'] },
    { key: 'side', exact: ['売買区分', '売買', '取引種類', 'side', 'action'], includes: ['売買', '取引種類'], excludes: [] },
    { key: 'qty', exact: ['約定数量', '数量', '株数', '約定株数', 'qty', 'quantity'], includes: ['数量', '株数'], excludes: ['残', '未'] },
    { key: 'price', exact: ['約定単価', '単価', '約定価格', 'price'], includes: ['約定単価', '単価', '約定価格'], excludes: ['平均', '建単価'] },
    { key: 'currency', exact: ['通貨', '決済通貨', '取引通貨', 'currency', 'ccy'], includes: ['通貨'], excludes: [] },
    { key: 'settleFxRate', exact: ['受渡日為替レート', '受渡為替レート', 'settlefxrate'], includes: ['受渡日為替', '受渡為替'], excludes: [] },
    { key: 'fxRate', exact: ['約定日為替レート', '適用為替レート', '為替レート', '換算レート', 'fxrate', 'fx'], includes: ['為替レート', '換算レート'], excludes: ['受渡'] },
    { key: 'settleYen', exact: ['受渡金額(円)', '円貨受渡金額', '受渡金額/決済損益', '受渡金額', '精算金額(円)', 'settleyen'], includes: ['受渡金額', '精算金額'], excludes: ['外貨'] },
    { key: 'feeTax', exact: ['手数料消費税', '消費税', 'tax', 'feetax'], includes: ['消費税'], excludes: ['譲渡', '源泉', '住民'] },
    { key: 'fee', exact: ['手数料/諸経費等', '委託手数料', '手数料', 'fee', 'commission'], includes: ['手数料'], excludes: ['消費税'] },
    { key: 'interest', exact: ['金利', '買方金利', '売方金利', 'interest'], includes: ['金利'], excludes: [] },
    { key: 'otherCost', exact: ['貸株料', '品貸料', '逆日歩', '諸費用', '諸経費', '管理費', 'othercost'], includes: ['貸株料', '品貸料', '逆日歩', '諸費用', '諸経費'], excludes: ['手数料'] },
    { key: 'status', exact: ['状態', 'ステータス', '備考', '訂正取消', 'status'], includes: ['状態', 'ステータス', '備考', '取消'], excludes: [] }
  ];

  function findHeaderRow(rows) {
    const limit = Math.min(rows.length, 60);
    for (let r = 0; r < limit; r++) {
      const normCells = rows[r].cells.map(c => normText(c).replace(/\s+/g, '').toLowerCase());
      const used = new Set();
      const map = {};

      // Pass 1: 厳密一致優先
      for (const spec of COLUMN_SPECS) {
        for (let i = 0; i < normCells.length; i++) {
          if (used.has(i)) continue;
          if (spec.exact.includes(normCells[i])) {
            map[spec.key] = i;
            used.add(i);
            break;
          }
        }
      }
      // Pass 2: 除外ガード付き部分一致
      for (const spec of COLUMN_SPECS) {
        if (map[spec.key] !== undefined) continue;
        for (let i = 0; i < normCells.length; i++) {
          if (used.has(i)) continue;
          const cell = normCells[i];
          if (!cell) continue;
          const hitInc = spec.includes.some(tok => cell.includes(tok));
          const hitExc = spec.excludes.some(tok => cell.includes(tok));
          if (hitInc && !hitExc) {
            map[spec.key] = i;
            used.add(i);
            break;
          }
        }
      }
      // フォールバック：銘柄コード列がなく銘柄列のみの場合
      if (map.symbol === undefined && map.symbolName !== undefined) {
        map.symbol = map.symbolName;
      }

      const valid =
        map.date !== undefined &&
        map.symbol !== undefined &&
        map.qty !== undefined &&
        map.price !== undefined &&
        (map.tradeClass !== undefined || map.side !== undefined);

      if (valid) {
        return { headerIndex: r, headerLineNo: rows[r].lineNo, map, headers: rows[r].cells };
      }
    }
    return null;
  }

  // --- 6. 口座区分・取引区分（SBI1列 & 楽天2列合成）判定 ---
  function normalizeAccountBucket(raw) {
    const s = normText(raw).toLowerCase();
    if (!s) return 'UNKNOWN';
    if (/(nisa|ニーサ|つみたて|成長投資)/.test(s)) return 'NISA';
    if (/(特定|specific)/.test(s)) return 'SPECIFIC';
    if (/(一般|general)/.test(s)) return 'GENERAL';
    return 'UNKNOWN';
  }

  function normalizeCurrency(raw) {
    const s = normText(raw).toUpperCase();
    if (!s || s === '円' || s === 'JPY' || s === '￥' || s === '¥') return 'JPY';
    if (s === 'USD' || s === 'US$' || s === '$' || s === '米ドル' || s === 'ドル') return 'USD';
    return s;
  }

  function classifyAction(tradeClassRaw, sideRaw, statusRaw) {
    const tc = normText(tradeClassRaw).toLowerCase();
    const sd = normText(sideRaw).toLowerCase();
    const st = normText(statusRaw).toLowerCase();
    const combined = (tc + ' ' + sd).trim();

    if (/(取消|キャンセル|訂正前|失効|cancel|void)/.test(st) || /(取消|キャンセル|訂正前|失効)/.test(combined)) {
      return 'CANCELLED';
    }
    if (/(現引|現渡|入庫|出庫|分割|配当)/.test(combined)) {
      return 'UNSUPPORTED';
    }

    const isMargin = /(信用|制度|一般信用|日計|買建|売建|買埋|売埋|新規|返済|margin|short|cover)/.test(combined);
    const dirTarget = /(買|売|buy|sell|long|short|cover)/.test(sd) ? sd : combined;

    if (isMargin) {
      const isClose = /(返済|売埋|買埋|埋|決済|close|cover)/.test(combined);
      if (isClose) {
        if (/(買埋|返済買|返済\(買\)|買|buy|cover)/.test(dirTarget)) return 'MARGIN_CLOSE_SHORT';
        if (/(売埋|返済売|返済\(売\)|売|sell)/.test(dirTarget)) return 'MARGIN_CLOSE_LONG';
        return 'UNSUPPORTED';
      }
      if (/(売建|新規売|空売|売|sell|short)/.test(dirTarget)) return 'MARGIN_OPEN_SHORT';
      if (/(買建|新規買|買|buy|long)/.test(dirTarget)) return 'MARGIN_OPEN_LONG';
      return 'UNSUPPORTED';
    }

    if (/(売|sell|売却)/.test(dirTarget) && !/(買|buy)/.test(dirTarget)) return 'SPOT_SELL';
    if (/(買|buy|購入)/.test(dirTarget) && !/(売|sell)/.test(dirTarget)) return 'SPOT_BUY';
    return 'UNSUPPORTED';
  }

  // --- 7. 証券CSV降順自動検知 & 時系列順序正規化 ---
  function countCausalShortfalls(list) {
    const spotBal = new Map();
    const marginLong = new Map();
    const marginShort = new Map();
    let shortfalls = 0;

    for (const ev of list) {
      const k = `${ev.accountBucket}::${ev.symbol}`;
      if (ev.action === 'SPOT_BUY') {
        spotBal.set(k, (spotBal.get(k) || 0n) + ev.qtyScaled);
      } else if (ev.action === 'SPOT_SELL') {
        const cur = spotBal.get(k) || 0n;
        if (ev.qtyScaled > cur) shortfalls++;
        spotBal.set(k, cur > ev.qtyScaled ? cur - ev.qtyScaled : 0n);
      } else if (ev.action === 'MARGIN_OPEN_LONG') {
        marginLong.set(k, (marginLong.get(k) || 0n) + ev.qtyScaled);
      } else if (ev.action === 'MARGIN_CLOSE_LONG') {
        const cur = marginLong.get(k) || 0n;
        if (ev.qtyScaled > cur) shortfalls++;
        marginLong.set(k, cur > ev.qtyScaled ? cur - ev.qtyScaled : 0n);
      } else if (ev.action === 'MARGIN_OPEN_SHORT') {
        marginShort.set(k, (marginShort.get(k) || 0n) + ev.qtyScaled);
      } else if (ev.action === 'MARGIN_CLOSE_SHORT') {
        const cur = marginShort.get(k) || 0n;
        if (ev.qtyScaled > cur) shortfalls++;
        marginShort.set(k, cur > ev.qtyScaled ? cur - ev.qtyScaled : 0n);
      }
    }
    return shortfalls;
  }

  function normalizeChronologicalOrder(events) {
    let ascPairs = 0;
    let descPairs = 0;
    for (let i = 0; i < events.length - 1; i++) {
      if (events[i].dateKey < events[i + 1].dateKey) ascPairs++;
      else if (events[i].dateKey > events[i + 1].dateKey) descPairs++;
    }

    let detectedOrder = 'ASC';
    if (descPairs > ascPairs) {
      detectedOrder = 'DESC';
    } else if (ascPairs > descPairs) {
      detectedOrder = 'ASC';
    } else if (events.length >= 2) {
      const fwdErr = countCausalShortfalls(events);
      const revErr = countCausalShortfalls([...events].reverse());
      if (revErr < fwdErr) detectedOrder = 'DESC_INFERRED_CAUSAL';
    }

    const isDesc = detectedOrder.startsWith('DESC');
    const total = events.length;
    for (let i = 0; i < total; i++) {
      events[i].seq = isDesc ? (total - 1 - i) : i;
    }

    events.sort((a, b) => {
      if (a.dateKey !== b.dateKey) return a.dateKey - b.dateKey;
      if (a.timeKey !== null && b.timeKey !== null && a.timeKey !== b.timeKey) {
        return a.timeKey - b.timeKey;
      }
      return a.seq - b.seq;
    });

    return detectedOrder;
  }

  // --- 8. メイン検証エンジン ---
  function runTradeLensEngine(csvInput, options) {
    const opts = options || {};
    const fxRatesByDate = opts.fxRatesByDate || {};
    const decoded = decodeCsvBytes(csvInput);
    const rows = parseRfc4180(decoded.text);
    const headerInfo = findHeaderRow(rows);

    if (!headerInfo) {
      throw new Error('HEADER_NOT_FOUND: 有効な証券CSVヘッダ行を検出できませんでした。');
    }

    const map = headerInfo.map;
    const auditLog = [];
    const validEvents = [];

    let totalInputFeeYen = 0n;
    let capitalizedBuyFeeYen = 0n;
    let realizedGrossPnlYen = 0n;
    let realizedExpenseYen = 0n;
    let realizedNetPnlYen = 0n;
    let excludedFeeYen = 0n;

    function getCell(cells, key) {
      const idx = map[key];
      return idx === undefined ? '' : (cells[idx] || '');
    }

    function parseOptionalFeeScaled(cells) {
      const keys = ['fee', 'feeTax', 'interest', 'otherCost'];
      let sumScaled = 0n;
      let anyRounded = false;
      for (const k of keys) {
        if (map[k] === undefined) continue;
        const raw = getCell(cells, k);
        if (!normText(raw) || /^(--|-|―|－)$/.test(normText(raw))) continue;
        const p = parseDecimalToScaledBigInt(raw);
        if (!p.ok) return { ok: false, field: k, raw };
        sumScaled += absBigInt(p.value);
        if (p.precisionRounded) anyRounded = true;
      }
      return { ok: true, valueScaled: sumScaled, precisionRounded: anyRounded };
    }

    const dataRows = rows.slice(headerInfo.headerIndex + 1);

    for (let idx = 0; idx < dataRows.length; idx++) {
      const r = dataRows[idx];
      const cells = r.cells;
      const lineNo = r.lineNo;

      // フッタ・合計行・空行スキップ
      if (cells.every(c => !normText(c))) continue;
      if (/^(合計|小計|総計|total)/i.test(normText(cells[0]))) continue;

      const currency = normalizeCurrency(getCell(cells, 'currency'));
      const feeParsed = parseOptionalFeeScaled(cells);

      // 円貨CSVの場合は隔離行の手数料保全追跡のため円貨手数料を先行計算
      const preliminaryJpyFee = (currency === 'JPY' && feeParsed.ok)
        ? divHalfAwayFromZero(feeParsed.valueScaled, SCALE)
        : 0n;

      const dateObj = parseDateKey(getCell(cells, 'date'));
      if (!dateObj) {
        totalInputFeeYen += preliminaryJpyFee;
        excludedFeeYen += preliminaryJpyFee;
        auditLog.push({ lineNo, severity: 'QUARANTINED', code: 'INVALID_DATE', detail: getCell(cells, 'date'), excludedFeeYen: preliminaryJpyFee });
        continue;
      }

      const action = classifyAction(getCell(cells, 'tradeClass'), getCell(cells, 'side'), getCell(cells, 'status'));
      if (action === 'CANCELLED') {
        totalInputFeeYen += preliminaryJpyFee;
        excludedFeeYen += preliminaryJpyFee;
        auditLog.push({ lineNo, severity: 'QUARANTINED', code: 'CANCELLED_OR_CORRECTION', detail: getCell(cells, 'status') || getCell(cells, 'tradeClass'), excludedFeeYen: preliminaryJpyFee });
        continue;
      }
      if (action === 'UNSUPPORTED') {
        totalInputFeeYen += preliminaryJpyFee;
        excludedFeeYen += preliminaryJpyFee;
        auditLog.push({ lineNo, severity: 'QUARANTINED', code: 'UNSUPPORTED_ACTION', detail: `${getCell(cells, 'tradeClass')}/${getCell(cells, 'side')}`, excludedFeeYen: preliminaryJpyFee });
        continue;
      }

      const symbol = normText(getCell(cells, 'symbol'));
      if (!symbol || /^(--|-)$/.test(symbol)) {
        totalInputFeeYen += preliminaryJpyFee;
        excludedFeeYen += preliminaryJpyFee;
        auditLog.push({ lineNo, severity: 'QUARANTINED', code: 'MISSING_SYMBOL', detail: symbol, excludedFeeYen: preliminaryJpyFee });
        continue;
      }

      const qtyP = parseDecimalToScaledBigInt(getCell(cells, 'qty'));
      const priceP = parseDecimalToScaledBigInt(getCell(cells, 'price'));
      if (!qtyP.ok || qtyP.value <= 0n || !priceP.ok || priceP.value < 0n || !feeParsed.ok) {
        totalInputFeeYen += preliminaryJpyFee;
        excludedFeeYen += preliminaryJpyFee;
        auditLog.push({
          lineNo,
          severity: 'QUARANTINED',
          code: 'INVALID_NUMERIC_CELL',
          detail: `qty=${getCell(cells, 'qty')}, price=${getCell(cells, 'price')}`,
          excludedFeeYen: preliminaryJpyFee
        });
        continue;
      }

      if (qtyP.precisionRounded || priceP.precisionRounded || feeParsed.precisionRounded) {
        auditLog.push({
          lineNo,
          severity: 'WARNING',
          code: 'PRECISION_ROUNDED',
          detail: `小数第9位超過または小数円を対称丸めしました (symbol=${symbol})`
        });
      }

      const accountBucket = normalizeAccountBucket(getCell(cells, 'accountType'));
      if (accountBucket === 'NISA') {
        auditLog.push({
          lineNo,
          severity: 'INFO',
          code: 'NISA_NON_TAXABLE_INFO',
          detail: `NISA口座取引は特定/一般口座と分離集計されます (symbol=${symbol})`
        });
      }

      const settleDateObj = parseDateKey(getCell(cells, 'settleDate'));
      const settleYenP = map.settleYen !== undefined ? parseYenToBigInt(getCell(cells, 'settleYen')) : { ok: false };

      let grossYen = 0n;
      let unitPriceYenScaled = priceP.value;
      let feeYen = 0n;

      if (currency === 'JPY') {
        grossYen = divHalfAwayFromZero(qtyP.value * priceP.value, SCALE_SQ);
        feeYen = divHalfAwayFromZero(feeParsed.valueScaled, SCALE);
        if ((feeParsed.valueScaled % SCALE) !== 0n) {
          auditLog.push({ lineNo, severity: 'WARNING', code: 'PRECISION_ROUNDED', detail: '小数円手数料を対称丸めしました' });
        }
      } else {
        // 米国株など外貨決済の BigInt 整数円換算
        const rowFxP = map.fxRate !== undefined ? parseDecimalToScaledBigInt(getCell(cells, 'fxRate')) : { ok: false };
        const extFxRaw = fxRatesByDate[dateObj.iso] && fxRatesByDate[dateObj.iso][currency];
        const extFxP = extFxRaw != null ? parseDecimalToScaledBigInt(String(extFxRaw)) : { ok: false };

        let tradeFxScaled = null;
        if (rowFxP.ok && rowFxP.value > 0n) {
          tradeFxScaled = rowFxP.value;
        } else if (extFxP.ok && extFxP.value > 0n) {
          tradeFxScaled = extFxP.value;
        }

        if (tradeFxScaled === null) {
          auditLog.push({
            lineNo,
            severity: 'QUARANTINED',
            code: 'MISSING_FX_RATE',
            detail: `外貨(${currency})取引に約定日為替レートがありません (date=${dateObj.iso}, symbol=${symbol})`,
            excludedFeeYen: 0n
          });
          continue;
        }

        // 単一ステップ3乗スケール乗算＋対称丸め（中間丸め誤差ゼロ）
        grossYen = divHalfAwayFromZero(qtyP.value * priceP.value * tradeFxScaled, SCALE_CUBE);
        unitPriceYenScaled = divHalfAwayFromZero(priceP.value * tradeFxScaled, SCALE);
        feeYen = divHalfAwayFromZero(feeParsed.valueScaled * tradeFxScaled, SCALE_SQ);

        // 為替基準日ズレ監査（受渡日為替レート列との比較）
        if (map.settleFxRate !== undefined) {
          const settleFxP = parseDecimalToScaledBigInt(getCell(cells, 'settleFxRate'));
          if (settleFxP.ok && settleFxP.value > 0n && settleFxP.value !== tradeFxScaled) {
            const settleBasisGrossYen = divHalfAwayFromZero(qtyP.value * priceP.value * settleFxP.value, SCALE_CUBE);
            const driftYen = settleBasisGrossYen - grossYen;
            if (driftYen !== 0n) {
              auditLog.push({
                lineNo,
                severity: 'WARNING',
                code: 'FX_BASIS_DATE_DRIFT',
                detail: `約定日(${dateObj.iso})換算=${grossYen}円 vs 受渡日(${settleDateObj ? settleDateObj.iso : '-'})換算=${settleBasisGrossYen}円 (差額=${driftYen}円)`,
                driftYen
              });
            }
          }
        }

        // 証券会社出力の円貨受渡金額との乖離チェック
        if (settleYenP.ok) {
          const isBuySide = action === 'SPOT_BUY' || action === 'MARGIN_OPEN_LONG' || action === 'MARGIN_CLOSE_SHORT';
          const expectedSettleYen = isBuySide ? (grossYen + feeYen) : (grossYen - feeYen);
          const settleDriftYen = absBigInt(settleYenP.value) - absBigInt(expectedSettleYen);
          if (absBigInt(settleDriftYen) > 1n) {
            auditLog.push({
              lineNo,
              severity: 'WARNING',
              code: 'FX_SETTLE_YEN_DRIFT',
              detail: `約定日理論受渡額=${expectedSettleYen}円 vs CSV円貨受渡額=${settleYenP.value}円 (乖離=${settleDriftYen}円)`,
              driftYen: settleDriftYen
            });
          }
        }
      }

      totalInputFeeYen += feeYen;
      validEvents.push({
        lineNo,
        dateKey: dateObj.key,
        dateIso: dateObj.iso,
        timeKey: parseTimeKey(getCell(cells, 'time')),
        accountBucket,
        symbol,
        currency,
        action,
        qtyScaled: qtyP.value,
        unitPriceYenScaled,
        grossYen,
        feeYen,
        seq: idx
      });
    }

    const detectedOrder = normalizeChronologicalOrder(validEvents);

    // 口座区分 × 銘柄ごとの状態管理
    const spotPools = new Map();   // key -> { qtyScaled, totalCostYen }
    const marginLongLots = new Map();  // key -> [{ qtyScaled, openUnitPriceYenScaled, remainingOpenFeeYen }]
    const marginShortLots = new Map(); // key -> [{ qtyScaled, openUnitPriceYenScaled, remainingOpenFeeYen }]
    const realizedTrades = [];

    for (const ev of validEvents) {
      const poolKey = `${ev.accountBucket}::${ev.symbol}`;

      if (ev.action === 'SPOT_BUY') {
        const pos = spotPools.get(poolKey) || { qtyScaled: 0n, totalCostYen: 0n };
        pos.qtyScaled += ev.qtyScaled;
        pos.totalCostYen += (ev.grossYen + ev.feeYen);
        capitalizedBuyFeeYen += ev.feeYen;
        spotPools.set(poolKey, pos);
      } else if (ev.action === 'SPOT_SELL') {
        const pos = spotPools.get(poolKey) || { qtyScaled: 0n, totalCostYen: 0n };
        if (pos.qtyScaled <= 0n) {
          excludedFeeYen += ev.feeYen;
          auditLog.push({ lineNo: ev.lineNo, severity: 'QUARANTINED', code: 'INSUFFICIENT_SPOT_POSITION', detail: `${poolKey} 残高0のため売却隔離`, excludedFeeYen: ev.feeYen });
          continue;
        }
        let matchQty = ev.qtyScaled;
        let appliedSellFee = ev.feeYen;
        let matchProceedsYen = ev.grossYen;

        if (ev.qtyScaled > pos.qtyScaled) {
          matchQty = pos.qtyScaled;
          appliedSellFee = divHalfAwayFromZero(ev.feeYen * matchQty, ev.qtyScaled);
          const unmatchFee = ev.feeYen - appliedSellFee;
          excludedFeeYen += unmatchFee;
          matchProceedsYen = divHalfAwayFromZero(ev.grossYen * matchQty, ev.qtyScaled);
          auditLog.push({
            lineNo: ev.lineNo,
            severity: 'QUARANTINED',
            code: 'PARTIAL_UNMATCHED_CLOSE',
            detail: `${poolKey} 売却要求超過分を隔離 (未照合手数料=${unmatchFee}円除外)`,
            excludedFeeYen: unmatchFee
          });
        }

        // 所得税法施行令118条準拠：1株当たり取得単価1円未満切り上げ（全量売却時は残存取得原価全額を充当し端数残滓ゼロ）
        let allocCostYen;
        if (matchQty === pos.qtyScaled) {
          allocCostYen = pos.totalCostYen;
        } else {
          const avgUnitCostCeilYen = divCeilBigInt(pos.totalCostYen * SCALE, pos.qtyScaled);
          const calcCost = divHalfAwayFromZero(avgUnitCostCeilYen * matchQty, SCALE);
          allocCostYen = calcCost > pos.totalCostYen ? pos.totalCostYen : calcCost;
        }

        pos.qtyScaled -= matchQty;
        pos.totalCostYen -= allocCostYen;
        spotPools.set(poolKey, pos);

        const grossPnl = matchProceedsYen - allocCostYen;
        const netPnl = grossPnl - appliedSellFee;
        realizedGrossPnlYen += grossPnl;
        realizedExpenseYen += appliedSellFee;
        realizedNetPnlYen += netPnl;
        realizedTrades.push({ lineNo: ev.lineNo, date: ev.dateIso, accountBucket: ev.accountBucket, symbol: ev.symbol, type: 'SPOT', grossPnl, expense: appliedSellFee, netPnl });
      } else if (ev.action === 'MARGIN_OPEN_LONG' || ev.action === 'MARGIN_OPEN_SHORT') {
        const book = ev.action === 'MARGIN_OPEN_LONG' ? marginLongLots : marginShortLots;
        const lots = book.get(poolKey) || [];
        lots.push({
          qtyScaled: ev.qtyScaled,
          openUnitPriceYenScaled: ev.unitPriceYenScaled,
          remainingOpenFeeYen: ev.feeYen
        });
        book.set(poolKey, lots);
      } else if (ev.action === 'MARGIN_CLOSE_LONG' || ev.action === 'MARGIN_CLOSE_SHORT') {
        const isLongClose = ev.action === 'MARGIN_CLOSE_LONG';
        const book = isLongClose ? marginLongLots : marginShortLots;
        const lots = book.get(poolKey) || [];
        let availQty = 0n;
        for (const l of lots) availQty += l.qtyScaled;

        if (availQty <= 0n) {
          excludedFeeYen += ev.feeYen;
          auditLog.push({ lineNo: ev.lineNo, severity: 'QUARANTINED', code: 'INSUFFICIENT_MARGIN_LOT', detail: `${poolKey} 建玉残0のため返済隔離`, excludedFeeYen: ev.feeYen });
          continue;
        }

        let targetQty = ev.qtyScaled;
        let appliedCloseFee = ev.feeYen;
        if (ev.qtyScaled > availQty) {
          targetQty = availQty;
          appliedCloseFee = divHalfAwayFromZero(ev.feeYen * targetQty, ev.qtyScaled);
          const unmatchFee = ev.feeYen - appliedCloseFee;
          excludedFeeYen += unmatchFee;
          auditLog.push({
            lineNo: ev.lineNo,
            severity: 'QUARANTINED',
            code: 'PARTIAL_UNMATCHED_CLOSE',
            detail: `${poolKey} 信用返済超過分を隔離 (未照合手数料=${unmatchFee}円除外)`,
            excludedFeeYen: unmatchFee
          });
        }

        let remToClose = targetQty;
        let tradeGrossPnl = 0n;
        let allocOpenFeeTotal = 0n;

        while (remToClose > 0n && lots.length > 0) {
          const lot = lots[0];
          const takeQty = remToClose < lot.qtyScaled ? remToClose : lot.qtyScaled;
          const priceDiff = isLongClose
            ? (ev.unitPriceYenScaled - lot.openUnitPriceYenScaled)
            : (lot.openUnitPriceYenScaled - ev.unitPriceYenScaled);

          // 正負完全対称丸め（利益・損失の方向性バイアスを排除）
          tradeGrossPnl += divHalfAwayFromZero(priceDiff * takeQty, SCALE_SQ);

          let allocOpenFee;
          if (takeQty === lot.qtyScaled) {
            allocOpenFee = lot.remainingOpenFeeYen;
          } else {
            allocOpenFee = divHalfAwayFromZero(lot.remainingOpenFeeYen * takeQty, lot.qtyScaled);
            if (allocOpenFee > lot.remainingOpenFeeYen) allocOpenFee = lot.remainingOpenFeeYen;
          }
          allocOpenFeeTotal += allocOpenFee;
          lot.qtyScaled -= takeQty;
          lot.remainingOpenFeeYen -= allocOpenFee;
          remToClose -= takeQty;
          if (lot.qtyScaled === 0n) lots.shift();
        }
        book.set(poolKey, lots);

        const totalExpense = allocOpenFeeTotal + appliedCloseFee;
        const netPnl = tradeGrossPnl - totalExpense;
        realizedGrossPnlYen += tradeGrossPnl;
        realizedExpenseYen += totalExpense;
        realizedNetPnlYen += netPnl;
        realizedTrades.push({ lineNo: ev.lineNo, date: ev.dateIso, accountBucket: ev.accountBucket, symbol: ev.symbol, type: isLongClose ? 'MARGIN_LONG' : 'MARGIN_SHORT', grossPnl: tradeGrossPnl, expense: totalExpense, netPnl });
      }
    }

    // 未決済信用建玉に繰延された新規手数料を集計
    let openMarginDeferredFeeYen = 0n;
    for (const lots of marginLongLots.values()) {
      for (const l of lots) openMarginDeferredFeeYen += l.remainingOpenFeeYen;
    }
    for (const lots of marginShortLots.values()) {
      for (const l of lots) openMarginDeferredFeeYen += l.remainingOpenFeeYen;
    }

    const pnlIdentityOk = realizedNetPnlYen === (realizedGrossPnlYen - realizedExpenseYen);
    const feeConservationOk = totalInputFeeYen === (capitalizedBuyFeeYen + realizedExpenseYen + openMarginDeferredFeeYen + excludedFeeYen);

    return {
      meta: {
        encoding: decoded.encoding,
        headerLineNo: headerInfo.headerLineNo,
        detectedOrder,
        totalDataRows: dataRows.length,
        processedEvents: validEvents.length,
        quarantinedCount: auditLog.filter(a => a.severity === 'QUARANTINED').length,
        warningCount: auditLog.filter(a => a.severity === 'WARNING').length
      },
      summary: {
        realizedGrossPnlYen,
        realizedExpenseYen,
        realizedNetPnlYen,
        totalInputFeeYen,
        capitalizedBuyFeeYen,
        openMarginDeferredFeeYen,
        excludedFeeYen,
        pnlIdentityOk,
        feeConservationOk
      },
      realizedTrades,
      auditLog
    };
  }

  root.TradeLensCore = {
    SCALE,
    divHalfAwayFromZero,
    divFloorBigInt,
    divCeilBigInt,
    decodeCsvBytes,
    parseRfc4180,
    findHeaderRow,
    classifyAction,
    parseDecimalToScaledBigInt,
    parseYenToBigInt,
    runTradeLensEngine
  };
})(typeof globalThis !== 'undefined' ? globalThis : window);
</script>

<script id="tradelens-ui">
(function () {
  if (typeof document === 'undefined') return;
  const runBtn = document.getElementById('runBtn');
  const csvFile = document.getElementById('csvFile');
  const fxJson = document.getElementById('fxJson');
  const output = document.getElementById('output');

  function esc(s) {
    return String(s).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
  }
  function fmtYen(v) {
    return v.toLocaleString('ja-JP') + ' 円';
  }

  runBtn.addEventListener('click', async () => {
    const file = csvFile.files && csvFile.files[0];
    if (!file) { alert('CSVファイルを選択してください。'); return; }
    let fxRatesByDate = {};
    if (fxJson.value.trim()) {
      try { fxRatesByDate = JSON.parse(fxJson.value); }
      catch (e) { alert('為替レートJSONの構文が不正です: ' + e.message); return; }
    }
    const buf = await file.arrayBuffer();
    const res = globalThis.TradeLensCore.runTradeLensEngine(new Uint8Array(buf), { fxRatesByDate });
    const s = res.summary;
    const m = res.meta;
    output.style.display = 'block';
    output.innerHTML = `
      <div class="grid">
        <div class="kpi"><div class="label">検出エンコード / 並び順</div><div class="val">${esc(m.encoding)} / ${esc(m.detectedOrder)}</div></div>
        <div class="kpi"><div class="label">実現総損益（諸費用前）</div><div class="val">${fmtYen(s.realizedGrossPnlYen)}</div></div>
        <div class="kpi"><div class="label">実現諸費用（売却・信用）</div><div class="val">${fmtYen(s.realizedExpenseYen)}</div></div>
        <div class="kpi"><div class="label">実現純損益（1円単位厳密）</div><div class="val">${fmtYen(s.realizedNetPnlYen)}</div></div>
      </div>
      <p style="margin-top:14px;">
        会計恒等式チェック：
        損益整合 <strong class="${s.pnlIdentityOk ? 'ok' : 'err'}">${s.pnlIdentityOk ? 'PASS' : 'FAIL'}</strong> ／
        手数料保全 <strong class="${s.feeConservationOk ? 'ok' : 'err'}">${s.feeConservationOk ? 'PASS' : 'FAIL'}</strong>
        （隔離・未照合除外手数料: ${fmtYen(s.excludedFeeYen)} ／ 未決済信用繰延手数料: ${fmtYen(s.openMarginDeferredFeeYen)}）
      </p>
      <h3>監査ログ（${res.auditLog.length} 件）</h3>
      <table><thead><tr><th>行</th><th>種別</th><th>コード</th><th>詳細</th></tr></thead><tbody>
        ${res.auditLog.slice(0, 50).map(a => `<tr><td>${a.lineNo}</td><td class="${a.severity === 'QUARANTINED' ? 'err' : 'warn'}">${esc(a.severity)}</td><td>${esc(a.code)}</td><td>${esc(a.detail)}</td></tr>`).join('') || '<tr><td colspan="4">異常・警告なし</td></tr>'}
      </tbody></table>
    `;
  });
})();
</script>
</body>
</html>
```

---

## 3. コアアルゴリズムの設計詳解（実CSV破綻と丸めバイアスの根絶）

### 3.1 排他列マッピング（`used` Set）と楽天2列合成判定
SBI証券CSVの `手数料/諸経費等` と `手数料消費税` のように、部分文字列が重複するヘッダを安全に分離するため、2段階の排他マッピングを採用しています。

1. **Pass 1（正規化完全一致）**: 全角半角・空白を正規化した見出しと完全一致する列を先に確定し、`used` Set に列番号を登録します。
2. **Pass 2（`excludes` ガード付き部分一致）**: 未割当列のみを対象とし、たとえば `feeTax`（消費税）を `fee`（手数料）より優先評価した上で、`fee` 側には `excludes: ['消費税']`、`otherCost` 側には `excludes: ['手数料']` を設けます。
3. **2列合成判定**: 楽天証券CSVの `取引区分`（現物 / 信用 / 制度信用 / 一般信用）と `売買区分`（買付 / 売付 / 買建 / 売建 / 売埋 / 買埋）を結合評価し、`返済 / 埋`（決済側）を新規側より先に判定することで、「信用返済売」を空売り新規建と誤認するバグを防ぎます。

### 3.2 降順CSV自動検知と信用同日日計りの整合
国内証券CSVの標準である「最新行が上（降順）・時刻列なし」に対して、以下の2段構えで時系列を復元します。

* **複数日CSV**: 連続するデータ行の `dateKey` 増減ペアを集計し、`descPairs` が `ascPairs` を上回れば降順と判定して元の行順 `seq` を反転します。
* **単一日CSV**: 日付だけでは昇順/降順を判別できないため、正順・逆順それぞれで軽量な建玉残シミュレーションを実行し、建玉不足（shortfall）が少なくなる方向を自動選択します。これにより、時刻列のない同日信用日計り（`売埋` が `買建` より上に出現）でも誤隔離を起こさず正確に消込できます。

### 3.3 対称 BigInt 丸めと二重会計恒等式
JavaScript の `BigInt` 除算 `/` はゼロ方向へ丸められるため、利益 `+2.5円` は `+2円`（過小）、損失 `-2.5円` は `-2円`（損失の過小評価＝利益方向への歪み）という非対称誤差を生みます。本エンジンでは `divHalfAwayFromZero` により正負完全対称な四捨五入を保証しつつ、現物の取得単価按分には所得税法施行令118条に沿った1株当たり1円未満切り上げ（`divCeilBigInt`）および全量売却時の残存原価全額充当を適用しています。

さらに、隔離行や部分未照合行の手数料が実現損益へ混入する事故を防ぐため、すべての実行結果に対して以下の2つの恒等式を検証します。

* **損益恒等式**: `realizedNetPnlYen === realizedGrossPnlYen - realizedExpenseYen`
* **手数料保全恒等式**: `totalInputFeeYen === capitalizedBuyFeeYen + realizedExpenseYen + openMarginDeferredFeeYen + excludedFeeYen`

---

## 4. 特定/一般口座・米国株外貨決済（為替基準日ズレ）の実務境界設計

| 境界テーマ | 実務上の落とし穴 | 本エンジンの実装仕様 |
|---|---|---|
| **特定口座 / 一般口座の分離** | 同一銘柄を特定口座と一般口座の両方で保有しているのに取得単価を合算してしまう | 内部キーを `${accountBucket}::${symbol}` に分離し、口座区分ごとに独立して総平均法・信用FIFOを管理 |
| **NISA口座の混入** | 課税口座の損益通算対象へNISA売買損益を合算してしまう | `accountBucket = 'NISA'` として独立集計し、`NISA_NON_TAXABLE_INFO` 監査通知を自動出力 |
| **米国株 外貨単価の円換算** | USD単価をそのまま円として加算、または浮動小数点で `qty * price * fx` を途中丸めする | `qtyScaled * priceScaled * tradeFxScaled` を `10^24`（`SCALE_CUBE`）一括 BigInt 乗算してから対称丸め |
| **為替換算基準日ズレ** | 税務上の約定日レート換算額と、証券会社出力の受渡日レート換算額・円貨受渡金額が乖離する | 約定日レート換算を主計算としつつ、受渡日レート列や円貨受渡金額列との差額円を計算し `FX_BASIS_DATE_DRIFT` / `FX_SETTLE_YEN_DRIFT` を監査出力 |
| **為替レート欠損** | 外貨決済CSVに為替レート列がない状態でそのまま0円やドル額で計算してしまう | 外部注入テーブル（`options.fxRatesByDate`）も未登録の場合は即座に `MISSING_FX_RATE` 隔離し、誤計算を完全遮断 |

---

## 5. 単体再現可能な Node.js 検証ハーネスと一次実測ログ

読者が本記事のHTMLコード単体から検証結果をそのまま再現できるよう、記事内 `<script id="tradelens-engine">` を直接抽出してサンドボックス検証する Node.js ハーネス全文を収録します。

### 5.1 検証ハーネス（`verify-tradelens.mjs`）

```javascript
import fs from 'node:fs';
import vm from 'node:vm';
import assert from 'node:assert/strict';
import { performance } from 'node:perf_hooks';

const mdPath = process.argv[2] || './tradelens-local-csv-backtest-architecture.md';
const mdText = fs.readFileSync(mdPath, 'utf8');

// 1. 記事内HTMLから <script id="tradelens-engine"> を直接抽出
const htmlMatch = /```html\n([\s\S]*?)\n```/.exec(mdText);
assert.ok(htmlMatch, '記事内にHTMLコードブロックが見つかりません');
const htmlSource = htmlMatch[1];

// 外部通信ゼロの静的監査（fetch / XHR / WebSocket / 外部CDN URL 禁止）
assert.equal(/\bfetch\s*\(/.test(htmlSource), false, 'fetch() の使用が検出されました');
assert.equal(/\bXMLHttpRequest\b/.test(htmlSource), false, 'XMLHttpRequest の使用が検出されました');
assert.equal(/\bWebSocket\b/.test(htmlSource), false, 'WebSocket の使用が検出されました');
assert.equal(/<(script|link)[^>]+https?:\/\//i.test(htmlSource), false, '外部CDN読み込みが検出されました');

const engineMatch = /<script id="tradelens-engine">([\s\S]*?)<\/script>/.exec(htmlSource);
assert.ok(engineMatch, '<script id="tradelens-engine"> が見つかりません');

// クリーンなVMサンドボックスで評価（DOM非依存を実証）
const sandbox = { TextDecoder, BigInt, Uint8Array, ArrayBuffer, Map, Set, Number, String, RegExp, Error, RangeError, Math };
sandbox.globalThis = sandbox;
vm.runInNewContext(engineMatch[1], sandbox);
const Core = sandbox.TradeLensCore;
assert.ok(Core && typeof Core.runTradeLensEngine === 'function', 'TradeLensCore の初期化に失敗しました');

// 2. Test 1: CP932実バイト列 + UTF-8 BOM + RFC4180（クォート内カンマ・改行）検証
const cp932Bytes = new Uint8Array([
  150, 241, 146, 232, 147, 250, 44, 150, 193, 149, 191, 131, 82, 129, 91, 131, 104, 44, 150, 193, 149, 191, 150, 188, 44, 140, 251, 141, 192, 139, 230, 149, 170, 44, 142, 230, 136, 248, 139, 230, 149, 170, 44, 148, 132, 148, 131, 139, 230, 149, 170, 44, 150, 241, 146, 232, 144, 148, 151, 202, 44, 150, 241, 146, 232, 146, 80, 137, 191, 44, 142, 232, 144, 148, 151, 191, 44, 143, 193, 148, 239, 144, 197, 13, 10,
  50, 48, 50, 54, 47, 48, 53, 47, 49, 48, 44, 55, 50, 48, 51, 44, 34, 131, 103, 131, 136, 131, 94, 142, 169, 147, 174, 142, 212, 44, 32, 150, 123, 142, 208, 10, 147, 193, 139, 76, 142, 150, 141, 128, 34, 44, 147, 193, 146, 232, 44, 140, 187, 149, 168, 44, 148, 131, 149, 116, 44, 49, 48, 48, 44, 51, 48, 48, 48, 44, 49, 48, 48, 44, 49, 48, 13, 10
]);
const decCp932 = Core.decodeCsvBytes(cp932Bytes);
assert.equal(decCp932.encoding, 'CP932/Shift_JIS', 'CP932自動判別失敗');
const resCp932 = Core.runTradeLensEngine(cp932Bytes);
assert.equal(resCp932.meta.processedEvents, 1, 'CP932＋RFC4180改行入り行のパース失敗');
assert.equal(resCp932.summary.capitalizedBuyFeeYen, 110n, 'CP932行の手数料集計不一致');

const utf8BomCsv = new Uint8Array([
  0xEF, 0xBB, 0xBF,
  ...Buffer.from('約定履歴照会\n抽出期間,2026/05/01-2026/05/31\n\n約定日,銘柄コード,口座区分,取引,数量,単価,手数料/諸経費等,手数料消費税\n2026/05/10,7203,特定,現物買,100,3000,100,10\n', 'utf8')
]);
const resBom = Core.runTradeLensEngine(utf8BomCsv);
assert.equal(resBom.meta.encoding, 'UTF-8-BOM', 'UTF-8 BOM判別失敗');
assert.equal(resBom.meta.headerLineNo, 4, '前置メタ行スキップ行番号不一致');
assert.equal(resBom.summary.capitalizedBuyFeeYen, 110n, 'SBI複合ヘッダ排他割当失敗');

// 3. Test 2: 楽天2列分離 + 降順CSV（時刻列なし）+ 同日分割 + 複数日部分返済 + 空売り + 手数料控除（手計算1円厳密一致）
const rakutenCombinedCsv = [
  '楽天証券 約定履歴CSV',
  '出力日時,2026/05/20',
  '約定日,銘柄コード,銘柄名,口座区分,取引区分,売買区分,約定数量,約定単価,手数料,消費税,貸株料',
  // Scenario A (現物 7203 降順)
  '2026/05/12,7203,トヨタ,特定,現物,売付,200,3200,200,20,0',
  '2026/05/11,7203,トヨタ,特定,現物,売付,100,3150,100,10,0',
  '2026/05/10,7203,トヨタ,特定,現物,買付,200,3050,150,15,0',
  '2026/05/10,7203,トヨタ,特定,現物,買付,100,3000,100,10,0',
  // Scenario B (信用 6758 買建日計り＋部分返済 / 9984 空売り 降順)
  '2026/05/14,9984,ソフトバンクG,特定,信用,買埋,100,8200,100,10,50',
  '2026/05/12,9984,ソフトバンクG,特定,信用,売建,100,8000,100,10,0',
  '2026/05/12,6758,ソニーG,特定,信用,売埋,200,13200,200,20,80',
  '2026/05/10,6758,ソニーG,特定,信用,売埋,100,13100,100,10,0',
  '2026/05/10,6758,ソニーG,特定,信用,買建,100,13000,100,10,0',
  '2026/05/08,6758,ソニーG,特定,信用,買建,300,12800,300,30,0'
].join('\r\n');

const resRakuten = Core.runTradeLensEngine(Buffer.from(rakutenCombinedCsv, 'utf8'));
assert.equal(resRakuten.meta.detectedOrder, 'DESC', '降順CSV自動検知失敗');
assert.equal(resRakuten.meta.quarantinedCount, 0, '正常行が誤隔離されました');
// Scenario A (Gross 44,725 / Exp 330 / Net 44,395) + Scenario B (Gross 90,000 / Exp 1,010 / Net 88,990)
assert.equal(resRakuten.summary.realizedGrossPnlYen, 134725n, '実現総損益1円不一致');
assert.equal(resRakuten.summary.realizedExpenseYen, 1340n, '実現諸費用1円不一致');
assert.equal(resRakuten.summary.realizedNetPnlYen, 133385n, '実現純損益1円不一致');
assert.equal(resRakuten.summary.capitalizedBuyFeeYen, 275n, '現物買付手数料原価算入不一致');
assert.equal(resRakuten.summary.openMarginDeferredFeeYen, 110n, '未決済信用繰延手数料不一致');
assert.equal(resRakuten.summary.pnlIdentityOk, true, '損益恒等式FAIL');
assert.equal(resRakuten.summary.feeConservationOk, true, '手数料保全恒等式FAIL');

// 4. Test 3: 単一日降順（時刻列なし）信用日計りの因果推論復元
const singleDayDescCsv = [
  '約定日,銘柄コード,口座区分,取引区分,売買区分,約定数量,約定単価,手数料',
  '2026/05/10,8306,特定,信用,売埋,100,1520,100',
  '2026/05/10,8306,特定,信用,買建,100,1500,100'
].join('\n');
const resSingleDay = Core.runTradeLensEngine(Buffer.from(singleDayDescCsv, 'utf8'));
assert.equal(resSingleDay.meta.detectedOrder, 'DESC_INFERRED_CAUSAL', '単一日降順の因果推論失敗');
assert.equal(resSingleDay.summary.realizedNetPnlYen, 1800n, '単一日信用日計り純損益不一致');

// 5. Test 4: 米国株外貨決済（USD×約定日FX・為替基準日ズレ警告・為替欠損隔離）
const usStockCsv = [
  '約定日,受渡日,ティッカー,口座区分,取引区分,売買区分,数量,約定単価,通貨,約定日為替レート,受渡日為替レート,手数料',
  '2026/05/10,2026/05/12,AAPL,特定,現物,買付,10,200.50,USD,150.25,151.00,10.00',
  '2026/05/15,2026/05/19,AAPL,特定,現物,売付,10,210.00,USD,152.00,152.00,10.00',
  '2026/05/16,2026/05/20,MSFT,一般,現物,買付,5,420.00,USD,--,--,5.00'
].join('\n');
const resUs = Core.runTradeLensEngine(Buffer.from(usStockCsv, 'utf8'));
assert.equal(resUs.summary.realizedGrossPnlYen, 16446n, '米国株総損益不一致');
assert.equal(resUs.summary.realizedExpenseYen, 1520n, '米国株売却手数料不一致');
assert.equal(resUs.summary.realizedNetPnlYen, 14926n, '米国株純損益不一致');
assert.ok(resUs.auditLog.some(a => a.code === 'FX_BASIS_DATE_DRIFT' && a.driftYen === 1504n), '為替基準日ズレ警告欠落');
assert.ok(resUs.auditLog.some(a => a.code === 'MISSING_FX_RATE'), '為替レート欠損隔離欠落');

// 6. Test 5: BigInt 正負対称丸め・床/天井・欠損セル・取消行・部分未照合手数料除外・小数第9位警告
assert.equal(Core.divHalfAwayFromZero(5n, 2n), 3n);
assert.equal(Core.divHalfAwayFromZero(-5n, 2n), -3n);
assert.equal(Core.divFloorBigInt(-5n, 2n), -3n);
assert.equal(Core.divCeilBigInt(5n, 2n), 3n);

const edgeCsv = [
  '約定日,銘柄コード,口座区分,取引区分,売買区分,数量,約定単価,手数料,備考',
  '2026/05/01,7203,特定,信用,買建,1,1000.0,0,',
  '2026/05/02,7203,特定,信用,売埋,1,1000.5,0,',
  '2026/05/03,7203,特定,信用,買建,1,1000.5,0,',
  '2026/05/04,7203,特定,信用,売埋,1,1000.0,0,',
  '2026/05/05,7203,特定,現物,買付,0.123456789,1000,10,',
  '2026/05/06,7203,特定,現物,買付,--,1000,200,',
  '2026/05/07,7203,特定,現物,買付,100,1000,500,取消',
  '2026/05/08,9984,特定,信用,買建,100,5000,100,',
  '2026/05/09,9984,特定,信用,売埋,150,5100,300,'
].join('\n');
const resEdge = Core.runTradeLensEngine(Buffer.from(edgeCsv, 'utf8'));
assert.equal(resEdge.realizedTrades[0].grossPnl, 1n, '+0.5円対称丸め失敗');
assert.equal(resEdge.realizedTrades[1].grossPnl, -1n, '-0.5円対称丸め失敗');
assert.ok(resEdge.auditLog.some(a => a.code === 'PRECISION_ROUNDED'), '小数第9位超過警告欠落');
assert.ok(resEdge.auditLog.some(a => a.code === 'INVALID_NUMERIC_CELL'), '-- 欠損隔離欠落');
assert.ok(resEdge.auditLog.some(a => a.code === 'CANCELLED_OR_CORRECTION'), '取消行隔離欠落');
assert.ok(resEdge.auditLog.some(a => a.code === 'PARTIAL_UNMATCHED_CLOSE' && a.excludedFeeYen === 100n), '部分未照合手数料除外失敗');
assert.equal(resEdge.summary.excludedFeeYen, 800n, '隔離・未照合手数料合計不一致 (200+500+100)');
assert.equal(resEdge.summary.pnlIdentityOk, true, 'エッジケース損益恒等式FAIL');
assert.equal(resEdge.summary.feeConservationOk, true, 'エッジケース手数料保全恒等式FAIL');

// 7. Test 6: 10,000行規模CSV実測ベンチマーク
const benchLines = ['約定日,銘柄コード,口座区分,取引区分,売買区分,数量,約定単価,手数料,消費税'];
for (let i = 0; i < 5000; i++) {
  const sym = 1000 + (i % 50);
  const day = String(1 + (i % 28)).padStart(2, '0');
  const mo = String(1 + (Math.floor(i / 500) % 12)).padStart(2, '0');
  const isMargin = (i % 2 === 0);
  if (isMargin) {
    benchLines.push(`2026/${mo}/${day},${sym},特定,信用,買建,100,${2000 + (i % 300)},100,10`);
    benchLines.push(`2026/${mo}/${day},${sym},特定,信用,売埋,100,${2050 + (i % 300)},100,10`);
  } else {
    benchLines.push(`2026/${mo}/${day},${sym},特定,現物,買付,100,${1500 + (i % 200)},100,10`);
    benchLines.push(`2026/${mo}/${day},${sym},特定,現物,売付,100,${1540 + (i % 200)},100,10`);
  }
}
const benchBuf = Buffer.from(benchLines.join('\n'), 'utf8');
const t0 = performance.now();
const benchRes = Core.runTradeLensEngine(benchBuf);
const elapsedMs = performance.now() - t0;
const heapMb = process.memoryUsage().heapUsed / (1024 * 1024);

assert.equal(benchRes.meta.processedEvents, 10000, '10,000行全件処理失敗');
assert.equal(benchRes.meta.quarantinedCount, 0, '10,000行ベンチマークで誤隔離発生');
assert.equal(benchRes.summary.pnlIdentityOk, true, '10,000行損益恒等式FAIL');
assert.equal(benchRes.summary.feeConservationOk, true, '10,000行手数料保全恒等式FAIL');

console.log('=== TradeLens OSS Core Verification PASS (EXIT=0) ===');
console.log(`Static Zero-Network Audit : PASS (fetch/XHR/WS/External CDN = 0)`);
console.log(`Test 1 (CP932 + UTF8-BOM) : PASS (encoding=${decCp932.encoding} / ${resBom.meta.encoding})`);
console.log(`Test 2 (Rakuten 2-Col DESC): PASS (netPnl=${resRakuten.summary.realizedNetPnlYen} JPY, deferredFee=${resRakuten.summary.openMarginDeferredFeeYen} JPY)`);
console.log(`Test 3 (Single-Day Causal): PASS (order=${resSingleDay.meta.detectedOrder}, netPnl=${resSingleDay.summary.realizedNetPnlYen} JPY)`);
console.log(`Test 4 (US Stock FX Drift): PASS (netPnl=${resUs.summary.realizedNetPnlYen} JPY, driftDetected=1504 JPY)`);
console.log(`Test 5 (Symmetry & Audit) : PASS (excludedFee=${resEdge.summary.excludedFeeYen} JPY, identities=PASS)`);
console.log(`Test 6 (10,000-Row Bench) : PASS (rows=10000, elapsed=${elapsedMs.toFixed(2)} ms, throughput=${Math.round(10000 / (elapsedMs / 1000)).toLocaleString('en-US')} rows/s, heapUsed=${heapMb.toFixed(2)} MB)`);
```

### 5.2 Node.js 実機検証・10,000行ベンチマーク一次実測ログ

```text
=== TradeLens OSS Core Verification PASS (EXIT=0) ===
Static Zero-Network Audit : PASS (fetch/XHR/WS/External CDN = 0)
Test 1 (CP932 + UTF8-BOM) : PASS (encoding=CP932/Shift_JIS / UTF-8-BOM)
Test 2 (Rakuten 2-Col DESC): PASS (netPnl=133385 JPY, deferredFee=110 JPY)
Test 3 (Single-Day Causal): PASS (order=DESC_INFERRED_CAUSAL, netPnl=1800 JPY)
Test 4 (US Stock FX Drift): PASS (netPnl=14926 JPY, driftDetected=1504 JPY)
Test 5 (Symmetry & Audit) : PASS (excludedFee=800 JPY, identities=PASS)
Test 6 (10,000-Row Bench) : PASS (rows=10000, elapsed=162.23 ms, throughput=61,642 rows/s, heapUsed=25.24 MB)
```

---

## 6. 次のアクション：30秒の無料診断から複数口座・確定申告突合の実務運用へ

### Step 1：手元の証券CSVを30秒で無料診断する（登録不要・完全ローカル処理）

まずはお手元のSBI証券・楽天証券CSVで「文字化け」「前置メタ行」「Excel浮動小数点誤差」「欠損セル」が潜んでいないか、ブラウザ完結の無料ツール2件で確認できます（ファイルが外部サーバーへ送信されることはありません）。

* **文字コード・改行・クォート異常を30秒診断**: [CSV Encoding Diagnostics（無料・ローカル実行）](https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html)
* **損益・建玉・監査ログをブラウザで即試用**: [TradeLens Live Demo（無料・ローカル実行）](https://dev-automation-portfolio.pages.dev/demo_tradelens.html)

### Step 2：複数年・複数口座の一括統合と確定申告突合を自動化する（TradeLens Pro）

本記事で公開した OSS Core は単一CSVの計算原理と監査ロジックを学ぶためのコア実装です。実務で**複数年のCSV・複数証券口座（SBI＋楽天＋米国株）を一括統合し、銘柄別プロフィットファクター（PF）・最大ドローダウン（DD）・確定申告突合用の監査レポート出力**まで自動化したい場合は、買い切り版の **TradeLens Pro（2,980円・税込）** を提供しています。

| 機能・実務要件 | 記事内 OSS Core（無料） | TradeLens Pro（2,980円 買い切り） |
|---|---|---|
| 外部通信ゼロ・ローカル完結実行 | 対応 | 対応 |
| CP932 / UTF-8 BOM・SBI/楽天2列・降順自動復元 | 対応 | 対応（主要証券プリセット拡充） |
| BigInt 整数円・総平均法・信用FIFO・米国株FX監査 | 対応（単一CSV） | 対応（複数年・複数口座一括統合） |
| 銘柄別 PF / 勝率 / リスクリワード / 最大DD分析 | 非対応 | 対応（期間・口座フィルタ付き） |
| 確定申告・マイクロ法人経理突合用 監査CSV/PDF出力 | 非対応 | 対応（年間取引報告書との差額一覧付き） |
| 年間想定工数削減（手作業突合・Excel保守比） | 基礎検証のみ | 年間十数時間の集計・検算工数を削減 |

* **BOOTH で即時入手する（2,980円・買い切り）**: [TradeLens Pro（BOOTH公式ページ）](https://pepesoft.booth.pm/items/9356809)
* **詳細仕様を確認して note で購入する（2,980円）**: [TradeLens Pro 解説・購入ページ（note）](https://note.com/real_alpaca3176/n/n01cb041edbe5)

---

## 7. コンプライアンスおよび免責事項

* 本記事および収録コードは、過去の約定履歴CSVファイルを用いた**データ正規化・整数演算・集計検証に関するソフトウェア工学上の技術解説**であり、金融商品取引法上の投資助言・代理業、特定銘柄の売買推奨、または将来の運用成果・利益を保証するものではありません。
* 本記事内の総平均法・取得単価端数処理・為替換算基準日に関する記載は一般的な会計・計算ロジックの設計例であり、**税理士法上の税務代理・税務書類作成・個別具体的な税務判断を提供するものではありません**。実際の確定申告や法人決算においては、各証券会社が交付する年間取引報告書および所轄税務署・顧問税理士の判断を優先してください。
* 本記事に掲載したベンチマーク数値は、第5章の検証ハーネスを Node.js 環境で実行した一次実測値であり、実行端末のCPU・メモリ・CSV行数により変動します。
