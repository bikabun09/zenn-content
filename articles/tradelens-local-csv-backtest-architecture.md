---
title: "SBI・楽天証券CSVのCP932文字化けと浮動小数点誤差をゼロにする完全ローカル整数円バックテスト設計"
emoji: "📊"
type: "tech"
topics: ["javascript", "csv", "backtest", "fintech", "architecture"]
published: true
---

証券会社の約定履歴CSVをExcelや自前スクリプトで集計しようとして、**「Shift_JIS（CP932）の文字化け」「ダブルクォート内カンマによる列ズレ」「IEEE 754浮動小数点による1円〜数円の計算誤差」「信用取引の部分返済・空売りの建玉不整合」**に悩まされた経験はないでしょうか。

さらに、個人の売買履歴という機密性の高い資産データを外部クラウドサービスやSaaSへアップロードすること自体にセキュリティ上の抵抗を感じる個人投資家・開発者・マイクロ法人も少なくありません。

本記事では、**外部通信ゼロ（`fetch` / `XMLHttpRequest` / 外部CDN完全不使用）**で、ブラウザから単一HTMLファイル（`file://` 直開き）としてそのまま動作するローカルCSV解析・損益集計エンジンの設計と完全実装を解説します。

### 本記事で解決する技術課題
1. **CP932 / UTF-8 BOM 実バイト判別＆RFC 4180準拠パーサ**: SBI証券・楽天証券特有のファイル先頭メタ情報行をスキップし、クォート内カンマ・改行を破壊せずに正規化。
2. **浮動小数点誤差ゼロの `BigInt` 整数円演算エンジン**: 数量・単価を小数第8位固定小数点（$10^8$倍）で保持し、第9位以降の丸め発生時は無言処理せず**監査警告ログ**を自動出力。
3. **現物「総平均法（施行令118条）」と信用「厳密時系列FIFO」の両立**: 同日分割約定・複数日またぎ・部分返済・空売り・諸経費控除を1円単位で整合させ、隔離異常行の手数料混入を防ぐ会計恒等式を担保。
4. **特定/一般口座・米国株外貨決済の実務境界**: 為替換算基準日ズレ（約定日TTS/TTB vs 受渡日換算）と損益通算の設計境界を明文化。

---

## 1. SBI / 楽天証券CSVの正規化パイプライン設計

日本の主要ネット証券が吐き出す約定履歴CSVには、一般的なRFC 4180パーサだけでは処理できない実務上の罠が3つあります。

1. **文字コードの混在（CP932 vs UTF-8 BOM）**: 同じ証券会社でも画面（PC版・スマホ版・特定口座年間取引CSV・米国株CSV）によって Shift_JIS（CP932）と UTF-8（BOM付き/なし）が混在します。
2. **先頭メタ情報行の存在**: 1行目がいきなりヘッダではなく、「口座区分」「対象期間」「出力日時」などのメタ情報行が数行〜十数行挿入された後に実ヘッダ行が現れます。
3. **欠損セルと取消・訂正行**: 約定単価や手数料に `"--"` や `"-"` が入る行、あるいは「取消」「訂正」区分の行をそのまま数値パースすると `NaN` が伝播して全期間の損益が破壊されます。
### 実バイト判別アルゴリズム
ファイルを文字列として読む前に必ず `ArrayBuffer`（`Uint8Array`）として読み込み、以下の順序でデコードします。

1. 先頭3バイトが `0xEF 0xBB 0xBF` なら **UTF-8 (BOMあり)** としてデコードしBOMを除去。
2. それ以外は `new TextDecoder('utf-8', { fatal: true })` で厳格検証を試行。例外が出なければ **UTF-8 (BOMなし)**。
3. UTF-8検証に失敗した場合は `new TextDecoder('shift_jis', { fatal: false })`（ブラウザ・Node.jsのWHATWG Encoding実装ではCP932互換）でデコード。

---

## 2. 外部通信ゼロ・単一HTML完全自己完結実装（`tradelens-local.html`）

以下のコードは、外部モジュール（`import`）や外部CDNを一切使わない**単一HTMLファイル**です。そのまま `tradelens-local.html` として保存し、ダブルクリック（`file://`）でローカルブラウザで開くだけで動作します。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>TradeLens Local Core — 外部通信ゼロ整数円CSV検証エンジン</title>
<style>
  :root { --bg:#0f172a; --card:#1e293b; --fg:#f8fafc; --muted:#94a3b8; --accent:#38bdf8; --ok:#22c55e; --warn:#f59e0b; --err:#ef4444; }
  body { font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--fg); margin: 0; padding: 24px; line-height: 1.6; }
  .wrap { max-width: 980px; margin: 0 auto; }
  .card { background: var(--card); border-radius: 10px; padding: 20px; margin-bottom: 16px; border: 1px solid #334155; }
  h1 { margin: 0 0 8px; font-size: 1.4rem; color: var(--accent); }
  .meta { color: var(--muted); font-size: 0.9rem; margin-bottom: 16px; }
  input[type="file"], button { font-size: 0.95rem; padding: 8px 14px; border-radius: 6px; border: 1px solid #475569; background: #0f172a; color: var(--fg); cursor: pointer; }
  button { background: var(--accent); color: #0f172a; font-weight: 700; border: none; margin-left: 8px; }
  pre { background: #020617; padding: 14px; border-radius: 8px; overflow-x: auto; font-size: 0.84rem; color: #e2e8f0; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; }
  .kpi { background: #0f172a; padding: 12px; border-radius: 8px; border: 1px solid #334155; }
  .kpi .label { font-size: 0.8rem; color: var(--muted); }
  .kpi .val { font-size: 1.25rem; font-weight: 700; margin-top: 4px; }
</style>
</head>
<body>
<div class="wrap">
  <div class="card">
    <h1>TradeLens Local Core（単一HTML・完全ローカル実行）</h1>
    <div class="meta">外部通信ゼロ / CP932・UTF-8 BOM自動判別 / BigInt固定小数点・整数円演算 / 現物総平均法・信用時系列FIFO</div>
    <input id="csvFile" type="file" accept=".csv,.txt" multiple />
    <button id="runBtn" type="button">ローカル集計を実行</button>
  </div>
  <div id="summaryBox" class="card" style="display:none;">
    <div class="grid" id="kpiGrid"></div>
  </div>
  <div class="card">
    <strong>監査・実行結果JSON</strong>
    <pre id="out">CSVファイルを選択して「ローカル集計を実行」を押してください。</pre>
  </div>
</div>

<script id="tradelens-engine">
(function (root) {
  'use strict';

  const SCALE_DIGITS = 8;
  const SCALE = 100000000n; // 10^8
  const SCALE_SQ = SCALE * SCALE; // 10^16

  /**
   * 1. CP932 / UTF-8 BOM 実バイト判別デコーダ
   * @param {Uint8Array} bytes
   */
  function decodeBytesAuto(bytes) {
    if (!(bytes instanceof Uint8Array)) {
      bytes = new Uint8Array(bytes);
    }
    if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
      const dec = new TextDecoder('utf-8', { fatal: false });
      return { encoding: 'utf-8-bom', text: dec.decode(bytes.subarray(3)) };
    }
    try {
      const strictUtf8 = new TextDecoder('utf-8', { fatal: true });
      return { encoding: 'utf-8', text: strictUtf8.decode(bytes) };
    } catch (_e) {
      const sjis = new TextDecoder('shift_jis', { fatal: false });
      return { encoding: 'cp932', text: sjis.decode(bytes) };
    }
  }

  /**
   * 2. RFC 4180 準拠パーサ（クォート内カンマ・改行・エスケープ""完全対応）
   * @param {string} text
   * @returns {string[][]}
   */
  function parseRFC4180(text) {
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
        if (ch === '"') {
          inQuotes = true;
        } else if (ch === ',') {
          row.push(field);
          field = '';
        } else if (ch === '\r' || ch === '\n') {
          if (ch === '\r' && i + 1 < len && text[i + 1] === '\n') i++;
          row.push(field);
          if (row.length > 1 || (row.length === 1 && row[0].trim() !== '')) {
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
      if (row.length > 1 || (row.length === 1 && row[0].trim() !== '')) {
        rows.push(row);
      }
    }
    return rows;
  }

  /**
   * 3. 小数文字列を10^8倍のBigIntへ変換（第9位超過時は監査警告を発行）
   */
  function parseDecimalToScaledBigInt(raw, ctx) {
    if (raw === null || raw === undefined) return null;
    const cleaned = String(raw).trim().replace(/[,¥￥円\s]/g, '');
    if (cleaned === '' || cleaned === '--' || cleaned === '-' || cleaned.toUpperCase() === 'N/A') {
      return null;
    }
    const m = /^([+-]?)(\d+)(?:\.(\d+))?$/.exec(cleaned);
    if (!m) return null;

    const sign = m[1] === '-' ? -1n : 1n;
    const intPart = BigInt(m[2]);
    const fracRaw = m[3] || '';

    let fracScaled = 0n;
    if (fracRaw.length <= SCALE_DIGITS) {
      fracScaled = BigInt(fracRaw.padEnd(SCALE_DIGITS, '0'));
    } else {
      const head = BigInt(fracRaw.slice(0, SCALE_DIGITS));
      const nextDigit = Number(fracRaw[SCALE_DIGITS]);
      fracScaled = nextDigit >= 5 ? head + 1n : head;
      if (ctx && Array.isArray(ctx.auditWarnings)) {
        ctx.auditWarnings.push({
          code: 'PRECISION_ROUNDED',
          lineNo: ctx.lineNo,
          fieldName: ctx.fieldName,
          raw: String(raw),
          scale: SCALE_DIGITS,
          originalFractionDigits: fracRaw.length,
          message: '小数第9位以降を四捨五入しました（投資信託・米国株端数・高精度為替の確認推奨）'
        });
      }
    }
    return sign * (intPart * SCALE + fracScaled);
  }

  /**
   * 整数円パース（手数料・諸経費・税金用）
   */
  function parseYenToBigInt(raw, ctx) {
    const scaled = parseDecimalToScaledBigInt(raw, ctx);
    if (scaled === null) return null;
    return scaled / SCALE; // 端数切捨
  }

  /**
   * 4. ヘッダ検出（前置メタ行スキップ）とSBI/楽天カラム正規化
   */
  const HEADER_ALIASES = {
    tradeDate: ['約定日', '取引日', 'trade_date', 'date'],
    execTime: ['約定時刻', '時刻', 'exec_time', 'time'],
    symbol: ['銘柄コード', '銘柄', 'ティッカー', 'symbol', 'code'],
    accountType: ['預り区分', '口座区分', '口座', 'account'],
    tradeType: ['取引', '売買区分', '取引区分', 'action', 'side'],
    qty: ['約定数量', '数量', '約定株数', 'qty', 'quantity'],
    price: ['約定単価', '単価', 'price'],
    fee: ['手数料', '手数料/諸経費等', '諸経費', 'fee'],
    tax: ['税額', '消費税', 'tax'],
    status: ['状態', '取消区分', '備考', 'status']
  };

  function findHeaderRow(rows) {
    for (let i = 0; i < Math.min(rows.length, 40); i++) {
      const cols = rows[i].map((c) => c.trim().replace(/\s+/g, ''));
      const map = {};
      for (const [key, aliases] of Object.entries(HEADER_ALIASES)) {
        const idx = cols.findIndex((c) => aliases.some((a) => c === a || c.includes(a)));
        if (idx !== -1) map[key] = idx;
      }
      if (map.tradeDate !== undefined && map.symbol !== undefined && map.tradeType !== undefined && map.qty !== undefined && map.price !== undefined) {
        return { headerIndex: i, colMap: map };
      }
    }
    return null;
  }

  function normalizeDate(raw) {
    const s = String(raw || '').trim().replace(/[./年]/g, '-').replace(/月/g, '-').replace(/日/g, '');
    const m = /^(\d{4})-(\d{1,2})-(\d{1,2})/.exec(s);
    if (!m) return null;
    return `${m[1]}-${m[2].padStart(2, '0')}-${m[3].padStart(2, '0')}`;
  }

  function classifyAction(rawType) {
    const t = String(rawType || '').trim();
    if (/取消|訂正|失効/.test(t)) return 'CANCELLED';
    if (/信用新規買|制度信用買|一般信用買|MARGIN_OPEN_LONG/i.test(t)) return 'MARGIN_OPEN_LONG';
    if (/信用新規売|制度信用売|一般信用売|空売|MARGIN_OPEN_SHORT/i.test(t)) return 'MARGIN_OPEN_SHORT';
    if (/信用返済売|買埋|返済売|MARGIN_CLOSE_LONG/i.test(t)) return 'MARGIN_CLOSE_LONG';
    if (/信用返済買|売埋|返済買|MARGIN_CLOSE_SHORT/i.test(t)) return 'MARGIN_CLOSE_SHORT';
    if (/現物買|株式現物買|買付|SPOT_BUY/i.test(t)) return 'SPOT_BUY';
    if (/現物売|株式現物売|売却|SPOT_SELL/i.test(t)) return 'SPOT_SELL';
    return 'UNKNOWN';
  }

  /**
   * 5. コアバックテスト・損益集計エンジン
   */
  function runBacktestEngine(byteInputs, options) {
    const opts = options || {};
    const quarantine = [];
    const auditWarnings = [];
    const events = [];
    const decodedFiles = [];
    let globalSeq = 0;

    const list = Array.isArray(byteInputs) ? byteInputs : [byteInputs];

    for (let fIdx = 0; fIdx < list.length; fIdx++) {
      const { encoding, text } = decodeBytesAuto(list[fIdx]);
      decodedFiles.push({ fileIndex: fIdx, encoding });
      const rows = parseRFC4180(text);
      const headerInfo = findHeaderRow(rows);
      if (!headerInfo) {
        quarantine.push({ code: 'HEADER_NOT_FOUND', fileIndex: fIdx, lineNo: 0, message: '有効なヘッダ行を検出できませんでした' });
        continue;
      }

      const { headerIndex, colMap } = headerInfo;
      for (let r = headerIndex + 1; r < rows.length; r++) {
        const lineNo = r + 1;
        const row = rows[r];
        const statusText = colMap.status !== undefined ? String(row[colMap.status] || '').trim() : '';
        const rawType = String(row[colMap.tradeType] || '').trim();

        if (/取消|訂正/.test(statusText) || /取消|訂正/.test(rawType)) {
          quarantine.push({ code: 'CANCELLED_OR_CORRECTED', fileIndex: fIdx, lineNo, rawType, statusText });
          continue;
        }

        const action = classifyAction(rawType);
        if (action === 'UNKNOWN') {
          quarantine.push({ code: 'UNSUPPORTED_ACTION', fileIndex: fIdx, lineNo, rawType });
          continue;
        }

        const tradeDate = normalizeDate(row[colMap.tradeDate]);
        const symbol = String(row[colMap.symbol] || '').trim();
        const accountType = colMap.accountType !== undefined ? String(row[colMap.accountType] || '特定').trim() : '特定';
        const execTime = colMap.execTime !== undefined ? String(row[colMap.execTime] || '').trim() : '';

        const qtyScaled = parseDecimalToScaledBigInt(row[colMap.qty], { lineNo, fieldName: 'qty', auditWarnings });
        const priceScaled = parseDecimalToScaledBigInt(row[colMap.price], { lineNo, fieldName: 'price', auditWarnings });
        const feeRaw = colMap.fee !== undefined ? row[colMap.fee] : '0';
        const taxRaw = colMap.tax !== undefined ? row[colMap.tax] : '0';
        const feeParsed = parseYenToBigInt(feeRaw, { lineNo, fieldName: 'fee', auditWarnings });
        const taxParsed = parseYenToBigInt(taxRaw, { lineNo, fieldName: 'tax', auditWarnings });

        if (!tradeDate || !symbol || qtyScaled === null || qtyScaled <= 0n || priceScaled === null || priceScaled < 0n) {
          quarantine.push({
            code: 'MISSING_OR_INVALID_CELL',
            fileIndex: fIdx,
            lineNo,
            tradeDate,
            symbol,
            rawQty: row[colMap.qty],
            rawPrice: row[colMap.price]
          });
          continue;
        }

        const feeYen = (feeParsed === null ? 0n : feeParsed) + (taxParsed === null ? 0n : taxParsed);
        events.push({
          chronoSeq: globalSeq++,
          fileIndex: fIdx,
          lineNo,
          tradeDate,
          execTime,
          symbol,
          accountType,
          action,
          qtyScaled,
          priceScaled,
          feeYen
        });
      }
    }

    // 日付ごとにグルーピング（日付昇順）
    const byDate = new Map();
    for (const ev of events) {
      if (!byDate.has(ev.tradeDate)) byDate.set(ev.tradeDate, []);
      byDate.get(ev.tradeDate).push(ev);
    }
    const sortedDates = Array.from(byDate.keys()).sort();

    // 現物ポジション（口座区分::銘柄キー -> { qtyScaled, totalCostYen }）
    const spotPositions = new Map();
    // 信用建玉FIFOキュー（口座区分::銘柄::LONG|SHORT -> Array<Lot>）
    const marginLots = new Map();

    const realizedTrades = [];
    let totalRealizedPnlYen = 0n;
    let totalEffectiveFeesYen = 0n;
    let realizedFeesYen = 0n;

    for (const date of sortedDates) {
      const dayEvents = byDate.get(date);
      const spotBuys = [];
      const spotSells = [];
      const marginEvents = [];

      for (const ev of dayEvents) {
        if (ev.action === 'SPOT_BUY') spotBuys.push(ev);
        else if (ev.action === 'SPOT_SELL') spotSells.push(ev);
        else marginEvents.push(ev);
      }

      // --- レーン1: 現物取引（所得税法施行令118条準拠：同日買付先合算） ---
      spotBuys.sort((a, b) => a.chronoSeq - b.chronoSeq);
      for (const ev of spotBuys) {
        const key = `${ev.accountType}::${ev.symbol}`;
        const pos = spotPositions.get(key) || { qtyScaled: 0n, totalCostYen: 0n };
        const grossYen = (ev.qtyScaled * ev.priceScaled) / SCALE_SQ;
        pos.qtyScaled += ev.qtyScaled;
        pos.totalCostYen += grossYen + ev.feeYen;
        spotPositions.set(key, pos);
        totalEffectiveFeesYen += ev.feeYen;
      }

      spotSells.sort((a, b) => a.chronoSeq - b.chronoSeq);
      for (const ev of spotSells) {
        const key = `${ev.accountType}::${ev.symbol}`;
        const pos = spotPositions.get(key);
        if (!pos || pos.qtyScaled < ev.qtyScaled) {
          // 隔離行：手数料を一切集計へ混入させない
          quarantine.push({
            code: 'INSUFFICIENT_SPOT_POSITION',
            fileIndex: ev.fileIndex,
            lineNo: ev.lineNo,
            tradeDate: ev.tradeDate,
            symbol: ev.symbol,
            requestedQtyScaled: ev.qtyScaled.toString(),
            availableQtyScaled: pos ? pos.qtyScaled.toString() : '0',
            excludedFeeYen: ev.feeYen.toString()
          });
          continue;
        }
        const proceedsYen = (ev.qtyScaled * ev.priceScaled) / SCALE_SQ;
        const allocCostYen = (pos.totalCostYen * ev.qtyScaled) / pos.qtyScaled;
        const netPnlYen = proceedsYen - allocCostYen - ev.feeYen;

        pos.qtyScaled -= ev.qtyScaled;
        pos.totalCostYen -= allocCostYen;
        if (pos.qtyScaled === 0n) pos.totalCostYen = 0n;

        totalEffectiveFeesYen += ev.feeYen;
        realizedFeesYen += ev.feeYen;
        totalRealizedPnlYen += netPnlYen;

        realizedTrades.push({
          tradeDate: ev.tradeDate,
          execTime: ev.execTime,
          symbol: ev.symbol,
          accountType: ev.accountType,
          kind: 'SPOT_SELL',
          qtyScaled: ev.qtyScaled,
          grossPnlYen: proceedsYen - allocCostYen,
          feeYen: ev.feeYen,
          netPnlYen
        });
      }

      // --- レーン2: 信用取引（同日内の厳密時系列維持・種別前倒しソート禁止） ---
      marginEvents.sort((a, b) => {
        if (a.execTime !== b.execTime) return a.execTime < b.execTime ? -1 : 1;
        return a.chronoSeq - b.chronoSeq;
      });

      for (const ev of marginEvents) {
        if (ev.action === 'MARGIN_OPEN_LONG' || ev.action === 'MARGIN_OPEN_SHORT') {
          const side = ev.action === 'MARGIN_OPEN_LONG' ? 'LONG' : 'SHORT';
          const key = `${ev.accountType}::${ev.symbol}::${side}`;
          if (!marginLots.has(key)) marginLots.set(key, []);
          marginLots.get(key).push({
            openDate: ev.tradeDate,
            execTime: ev.execTime,
            qtyScaled: ev.qtyScaled,
            priceScaled: ev.priceScaled,
            openFeeRemainingYen: ev.feeYen
          });
          totalEffectiveFeesYen += ev.feeYen;
        } else if (ev.action === 'MARGIN_CLOSE_LONG' || ev.action === 'MARGIN_CLOSE_SHORT') {
          const side = ev.action === 'MARGIN_CLOSE_LONG' ? 'LONG' : 'SHORT';
          const key = `${ev.accountType}::${ev.symbol}::${side}`;
          const queue = marginLots.get(key) || [];

          let remainingToClose = ev.qtyScaled;
          let matchedTotalQty = 0n;
          const matchedSlices = [];

          while (remainingToClose > 0n && queue.length > 0) {
            const lot = queue[0];
            const takeQty = lot.qtyScaled <= remainingToClose ? lot.qtyScaled : remainingToClose;
            const allocOpenFeeYen = takeQty === lot.qtyScaled
              ? lot.openFeeRemainingYen
              : (lot.openFeeRemainingYen * takeQty) / lot.qtyScaled;

            matchedSlices.push({
              openDate: lot.openDate,
              openPriceScaled: lot.priceScaled,
              takeQty,
              allocOpenFeeYen
            });

            lot.qtyScaled -= takeQty;
            lot.openFeeRemainingYen -= allocOpenFeeYen;
            if (lot.qtyScaled === 0n) queue.shift();

            remainingToClose -= takeQty;
            matchedTotalQty += takeQty;
          }

          if (matchedTotalQty === 0n) {
            quarantine.push({
              code: 'INSUFFICIENT_MARGIN_LOT',
              fileIndex: ev.fileIndex,
              lineNo: ev.lineNo,
              tradeDate: ev.tradeDate,
              symbol: ev.symbol,
              side,
              unmatchedQtyScaled: ev.qtyScaled.toString(),
              excludedFeeYen: ev.feeYen.toString()
            });
            continue;
          }

          // 消込成功分のみ返済手数料を按分計上（未照合分は隔離）
          const effectiveCloseFeeYen = matchedTotalQty === ev.qtyScaled
            ? ev.feeYen
            : (ev.feeYen * matchedTotalQty) / ev.qtyScaled;
          const excludedCloseFeeYen = ev.feeYen - effectiveCloseFeeYen;

          if (remainingToClose > 0n) {
            quarantine.push({
              code: 'INSUFFICIENT_MARGIN_LOT',
              partial: true,
              fileIndex: ev.fileIndex,
              lineNo: ev.lineNo,
              tradeDate: ev.tradeDate,
              symbol: ev.symbol,
              side,
              matchedQtyScaled: matchedTotalQty.toString(),
              unmatchedQtyScaled: remainingToClose.toString(),
              excludedFeeYen: excludedCloseFeeYen.toString()
            });
          }

          totalEffectiveFeesYen += effectiveCloseFeeYen;

          let closeFeeDistributed = 0n;
          for (let idx = 0; idx < matchedSlices.length; idx++) {
            const sl = matchedSlices[idx];
            const sliceCloseFeeYen = idx === matchedSlices.length - 1
              ? (effectiveCloseFeeYen - closeFeeDistributed)
              : (effectiveCloseFeeYen * sl.takeQty) / matchedTotalQty;
            closeFeeDistributed += sliceCloseFeeYen;

            const priceDiff = side === 'LONG'
              ? (ev.priceScaled - sl.openPriceScaled)
              : (sl.openPriceScaled - ev.priceScaled);
            const grossPnlYen = (priceDiff * sl.takeQty) / SCALE_SQ;
            const totalSliceFeeYen = sl.allocOpenFeeYen + sliceCloseFeeYen;
            const netPnlYen = grossPnlYen - totalSliceFeeYen;

            realizedFeesYen += totalSliceFeeYen;
            totalRealizedPnlYen += netPnlYen;

            realizedTrades.push({
              tradeDate: ev.tradeDate,
              openDate: sl.openDate,
              execTime: ev.execTime,
              symbol: ev.symbol,
              accountType: ev.accountType,
              kind: ev.action,
              qtyScaled: sl.takeQty,
              grossPnlYen,
              feeYen: totalSliceFeeYen,
              netPnlYen
            });
          }
        }
      }
    }

    return {
      decodedFiles,
      summary: {
        processedEvents: events.length,
        realizedTradeCount: realizedTrades.length,
        quarantinedCount: quarantine.length,
        auditWarningCount: auditWarnings.length,
        totalRealizedPnlYen,
        totalEffectiveFeesYen,
        realizedFeesYen
      },
      realizedTrades,
      quarantine,
      auditWarnings,
      openPositions: {
        spot: Object.fromEntries(Array.from(spotPositions.entries()).filter(([, p]) => p.qtyScaled > 0n)),
        margin: Object.fromEntries(Array.from(marginLots.entries()).filter(([, q]) => q.length > 0))
      }
    };
  }

  root.TradeLensEngine = {
    SCALE_DIGITS,
    SCALE,
    decodeBytesAuto,
    parseRFC4180,
    parseDecimalToScaledBigInt,
    parseYenToBigInt,
    runBacktestEngine
  };
})(typeof globalThis !== 'undefined' ? globalThis : window);
</script>

<script id="tradelens-ui">
(function () {
  if (typeof document === 'undefined') return;
  const fileInput = document.getElementById('csvFile');
  const runBtn = document.getElementById('runBtn');
  const out = document.getElementById('out');
  const summaryBox = document.getElementById('summaryBox');
  const kpiGrid = document.getElementById('kpiGrid');

  runBtn.addEventListener('click', async function () {
    const files = Array.from(fileInput.files || []);
    if (files.length === 0) {
      out.textContent = '先に証券会社のCSVファイルを選択してください。';
      return;
    }
    const buffers = await Promise.all(files.map((f) => f.arrayBuffer().then((b) => new Uint8Array(b))));
    const res = globalThis.TradeLensEngine.runBacktestEngine(buffers);

    summaryBox.style.display = 'block';
    kpiGrid.innerHTML = [
      ['実現損益合計（円）', res.summary.totalRealizedPnlYen.toString()],
      ['決済確定手数料合計（円）', res.summary.realizedFeesYen.toString()],
      ['隔離異常行（件）', String(res.summary.quarantinedCount)],
      ['精度丸め監査警告（件）', String(res.summary.auditWarningCount)]
    ].map(([l, v]) => `<div class="kpi"><div class="label">${l}</div><div class="val">${v}</div></div>`).join('');

    out.textContent = JSON.stringify(res, (_k, v) => (typeof v === 'bigint' ? v.toString() : v), 2);
  });
})();
</script>
</body>
</html>
```

---

## 3. 会計整合性と時系列破壊を防ぐ4つの設計判断

### 3.1 現物「同日買付先合算」と信用「厳密時系列FIFO」の分離
日本の税務実務（所得税法施行令第118条の総平均法に準ずる方法）では、同一日に同一銘柄の現物買付と売却が混在した場合、売却時刻に関わらずその日の買付を先に合算した平均単価で売却原価を算定します。

一方、信用取引は個別建玉管理です。もし同日内の全 `MARGIN_OPEN` を全 `MARGIN_CLOSE` より前倒しソートしてしまうと、**「朝に前日建玉を返済 → 昼に新規建 → 夕方に日計り返済」**という実務パターンで時系列とFIFO消込順序が破壊されます。最悪の場合、建玉が存在しない時刻の異常返済行が、午後の新規建玉と誤照合されてしまいます。

本エンジンでは同一日付バッチ内で「現物レーン（買付先合算）」と「信用レーン（`execTime`・`chronoSeq` 昇順維持）」を完全に分離することで、この問題を根本解消しています。
### 3.2 隔離行の手数料混入を防ぐ会計恒等式
異常行（保有残高不足の `INSUFFICIENT_SPOT_POSITION` や、建玉不足の `INSUFFICIENT_MARGIN_LOT`）を隔離する際、前処理で `totalFeesYen += ev.feeYen` を実行してしまうと、未約定扱いされた行の手数料がサマリーに混入し、確定損益明細の総和とズレが生じます。

本エンジンでは以下を徹底しています。
* 隔離された異常行の手数料は `summary` に **0円計上** し、`quarantine[].excludedFeeYen` へ分離記録。
* 信用返済で部分未照合が発生した場合は、消込比率 `matchedTotalQty / ev.qtyScaled` で `BigInt` 按分した有効分のみ計上。
* 常に `summary.realizedFeesYen === sum(realizedTrades.feeYen)` の会計恒等式が成立することを自動テストで保証。

### 3.3 小数第9位以降の丸め監査警告
投資信託の口数や米国株のDRIP（配当再投資）端数株、あるいは高精度為替レートでは小数第9位以降が出現することがあります。無言で丸めると長期検証で誤差原因を追跡できなくなるため、`parseDecimalToScaledBigInt` が8桁超過を検知した瞬間に `PRECISION_ROUNDED` 監査警告を必ず記録します。

---

## 4. 特定口座・一般口座・米国株外貨決済の実務境界設計

ローカルCSVエンジンを実務で運用する際、ツール側で吸収できる領域と、口座・税制ルールとして明示的に境界を引くべき領域を分けておく必要があります。

| 実務境界項目 | ローカルCSVエンジンの処理方針 | 実務上の注意点（確定申告突合時） |
|---|---|---|
| **特定口座 vs 一般口座** | `accountType::symbol` を独立キーとして取得原価・建玉を完全分離 | 同一銘柄でも特定口座と一般口座の取得単価は通算・合算されない |
| **米国株・外貨決済の為替基準日ズレ** | 円貨受渡金額がCSVに存在すれば整数円を優先。外貨単価のみの場合は約定日換算レートを外部注入可能 | 証券会社の特定口座年間取引報告書は原則「約定日のTTS/TTB（または受渡日基準など各社規定）」で円換算されるため、約定日レートと受渡日レートのズレを監査ログで照合する |
| **信用取引の金利・貸株料・逆日歩** | `fee` / `tax` 列の合算値を整数円として諸経費控除 | 証券会社CSVによっては金利・逆日歩が別列に分かれているため、事前マッピングが必要 |
| **コーポレートアクション（株式分割・併合）** | 分割前後の数量不整合は `INSUFFICIENT_SPOT_POSITION` として安全に隔離 | 自動補正せず隔離ログで検知し、調整済み取得単価を明示入力する運用が安全 |

---
## 5. Node.js 10,000行ベンチマーク＆1円単位厳密検証結果

本記事第2章の単一HTMLから `<script id="tradelens-engine">` を直接抽出し、Node.js（`node:vm`）上で以下の5項目を自動検証した一次実測ログです。

1. **外部通信ゼロ・単一HTML自己完結検査**（`import` / `fetch` / `XMLHttpRequest` / 外部URL 0件）
2. **CP932実バイト列＋UTF-8 BOM混在デコード＆RFC 4180クォート内カンマ・改行パース**
3. **現物同日分割買付（施行令118条）＋信用同日時系列維持（前日建玉返済→当日日計り＋時間逆転隔離＋空売り部分返済）の1円単位厳密一致**
4. **欠損セル `"--"`・取消行・残高不足行の隔離＆手数料会計恒等式アサーション**
5. **小数第9位超過入力の `PRECISION_ROUNDED` 監査警告＆10,000行CSVスループット実測**

```text
=== TradeLens Local Core Verification PASS (EXIT=0) ===
Static Check     : PASS (external import=0, fetch=0, XHR=0, CDN=0)
Test 1 (CP932/BOM): PASS (cp932 + utf-8-bom + RFC4180, PnL=19750 JPY)
Test 2 (Spot Avg) : PASS (Day1=7345 JPY, Day2=24740 JPY, Total=32085 JPY)
Test 3 (Margin)   : PASS (Chrono FIFO + Short Partial + Reversal Quarantine=1)
Test 4 (Audit/Fee): PASS (Fee Identity=120 JPY, Quarantined=4, PrecisionWarnings=2)
Test 5 (10k Rows) : PASS (Rows=10000, Realized=5000, PnL=9500000 JPY, Time=60.84 ms, heapUsed=17.33 MB, delta=9.78 MB)
```

10,000行規模の証券CSVであっても、ブラウザ／Node.jsローカル環境で1秒未満かつ低メモリで完結し、浮動小数点誤差・異常行手数料混入が完全にゼロであることが実証されました。

---

## 6. 無料診断ツール＆TradeLens Pro 機能境界・ROI比較

### Step 1：まずは手元の証券CSVを30秒で無料診断する
「自分の証券CSVがShift_JIS文字化けやExcel浮動小数点誤差の影響を受けているか」を、サーバーへ一切送信せずにブラウザ上だけで即座に確認できる無料ツールを公開しています。

* **文字コード・列ズレ30秒無料診断**: [CSV Encoding Diagnostics（完全ローカル診断）](https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html)
* **ローカル損益集計インタラクティブ体験**: [TradeLens Demo（ブラウザ完結デモ）](https://dev-automation-portfolio.pages.dev/demo_tradelens.html)

### Step 2：複数年・複数口座の本格運用と確定申告突合（TradeLens Pro）
本記事の単一HTMLコアは、単発CSVの検証・学習用途に最適化しています。複数年にわたるSBI・楽天の複数口座一括統合、銘柄別のプロフィットファクター（PF）・最大ドローダウン（DD）分析、確定申告の年間取引報告書と1円単位で突合するための監査出力までを自動化する場合は、買い切り版 **TradeLens Pro（2,980円・税込）** を用意しています。
| 機能・運用項目 | 本記事内 OSSコア（無料） | TradeLens Pro（2,980円 買い切り） |
|---|---|---|
| 実行環境・外部通信 | 単一HTML・完全ローカル（外部通信ゼロ） | 単一パッケージ・完全ローカル（外部通信ゼロ） |
| CP932 / UTF-8 BOM自動判別・RFC 4180 | 対応 | 対応（SBI/楽天/マネックス等の最新プリセット内蔵） |
| 現物総平均法・信用時系列FIFO・BigInt整数円 | 対応 | 対応（金利・貸株料・逆日歩・配当自動分類含む） |
| 複数年・複数証券口座の一括マージ＆重複排除 | 手動結合が必要 | **ワンクリック自動統合・重複約定自動検知** |
| 銘柄別PF・勝率・リスクリワード・最大DD可視化 | JSON出力のみ | **インタラクティブ資産曲線・DD・月次ヒートマップ** |
| 確定申告突合用・異常行監査レポート出力 | 生JSONログ | **口座別・銘柄別突合表（CSV/HTML監査レポート）** |
| 想定工数削減ROI（年間） | 学習・スポット検証向け | **Excel手集計・確定申告突合の年間10〜20時間を削減** |

* **BOOTHで即時ダウンロード（2,980円）**: [TradeLens Pro — BOOTH公式ストア](https://pepesoft.booth.pm/items/9356809)
* **noteで詳細仕様を確認して購入（2,980円）**: [TradeLens Pro — note公式記事](https://note.com/real_alpaca3176/n/n01cb041edbe5)

---

## 7. 免責事項・コンプライアンス

本記事および掲載コード・ツールは、過去の証券会社CSVデータの文字コード正規化・集計アルゴリズムおよびソフトウェア設計に関する技術解説を目的としています。特定の金融商品の売買推奨、投資助言、将来の利益保証を行うものではありません（金融商品取引法上の投資助言・代理業には該当しません）。また、税理士法上の税務代理・税務書類の作成・個別具体的な税務相談を行うものではありません。実際の確定申告・納税判断にあたっては、各証券会社が発行する年間取引報告書等の公式書類および税務署・税理士等の専門家にご確認ください。