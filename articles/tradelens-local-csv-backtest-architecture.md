---
title: "証券CSVをローカル完結で検証する整数円バックテスト設計（SBI・楽天対応）"
emoji: "📊"
type: "tech"
topics: ["javascript", "nodejs", "csv", "backtest", "fintech"]
published: true
---

> **【重要・コンプライアンス免責事項】**
> 本記事は、過去の証券約定履歴CSVをローカル環境で集計・検算するためのソフトウェア設計およびデータ処理技術の解説です。金融商品取引法上の投資助言・特定銘柄の売買推奨・将来の利益保証を目的とするものではありません。また、税理士法上の税務代理・個別具体的な税務判断を行うものではありません。確定申告・法人決算における最終的な損益計算および税務処理は、各証券会社が発行する「特定口座年間取引報告書」等の公式帳票と、税理士または所轄税務署の確認に基づいて実施してください。

## はじめに：なぜ証券CSVのExcel集計は「1円単位」で壊れるのか

SBI証券・楽天証券の約定履歴CSVを手元のExcelや簡易Pythonスクリプトで突合した経験がある投資家・個人開発者・マイクロ法人経理担当者なら、以下の破綻パターンに一度は遭遇しています。

1. **文字コードと前置メタ行の罠**：CP932（Shift_JIS拡張）とUTF-8 BOMが混在し、先頭1〜10行に「抽出期間」などのメタ情報が入るため、単純な `split(',')` や UTF-8 固定読込が即座に文字化け・列ズレを起こす。
2. **ヘッダ部分一致の列誤認**：信用取引CSVには「建約定日」「建単価」と「約定日」「約定単価」が同居する。素朴な `header.includes('単価')` は列順次第で `price` を `建単価` に誤バインドし、損益を破壊する。
3. **楽天証券の2列分離と諸経費二重計上**：楽天証券の国内株CSVは「取引区分（現物／信用新規／信用返済）」と「売買区分（買付／売付）」の2列に分かれており、さらに「手数料」「消費税」「金利」「貸株料」「手数料(税込)」が混在するため、単一列前提のパーサでは全行脱落または手数料の二重控除が発生する。
4. **浮動小数点誤差と法定端数処理の不一致**：JavaScript の `Number`（IEEE 754 倍精度浮動小数点）や Excel の丸め誤差に加え、日本の特定口座（所得税法施行令第118条：総平均法に準ずる方法）は**1株あたり平均取得単価の円未満切上げ**を採用するため、単純な比例按分では特定口座年間取引報告書と1円〜数百円のズレが生じる。
5. **降順CSV・信用複数ロット返済・米国株為替基準日ズレ**：降順出力されたCSVをそのまま読むと売却が買付より先に来て残高不足になり、米国株の外貨決済では「約定日の参考為替レート」と税務原則である「受渡日のTTS/TTB」がズレる。

本記事では、**外部通信ゼロ（`fetch` / `XMLHttpRequest` / 外部CDN完全不使用）**かつブラウザ単一HTML／Node.jsの両方でそのまま動作する、**BigInt 8桁固定小数点・整数円演算エンジン**の完全設計と実装コード、さらに **10,000行混在CSV（現物・信用・外貨USD・降順・異常隔離行）の実機ベンチマーク検証ハーネス** をすべて公開します。

:::message
**手元の証券CSVを30秒で無料診断したい方へ**
コードを書く前に、ご自身のSBI／楽天CSVに「CP932文字化け」「前置メタ行」「Excel浮動小数点誤差」が潜んでいるか今すぐローカルブラウザ内で確認できます（ファイルは外部サーバーへ一切送信されません）。
- [証券CSV 文字コード・構造 30秒無料診断ツール](https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html)
- [TradeLens ローカル集計デモ（ブラウザ完結）](https://dev-automation-portfolio.pages.dev/demo_tradelens.html)
:::

---

## 1. アーキテクチャ設計と実務境界の整理

### 1.1 処理パイプライン全体像

本エンジンは、生バイト列の入力から監査ログ付きの1円単位損益レポート生成までを、副作用のない決定論的パイプラインとして設計しています。

| ステージ | 責務 | 解決する実務課題 |
|---|---|---|
| 1. 実バイト判別デコード | UTF-8 BOM (`EF BB BF`) → Strict UTF-8 → CP932 (`shift_jis`) の順で自動判別 | 文字化け・Windows-31J機種依存文字（`①`・`㈱`等）の破損防止 |
| 2. RFC4180状態機械パース | クォート内カンマ・改行・`""` エスケープ保持＋物理行番号記録 | 銘柄名・備考欄のカンマや改行による列ズレ防止 |
| 3. 2パス排他ヘッダ解決 | Pass 1 完全一致優先 → Pass 2 除外語句付き部分一致＋`usedCols` Set 排他割当 | `建約定日`/`建単価` と `約定日`/`約定単価` の列誤認根絶 |
| 4. 取引種別・諸経費正規化 | 楽天2列結合（取引区分＋売買区分）、諸経費排他合算、取消/欠損/現渡の隔離 | 楽天CSV読込失敗・税込/税抜二重加算・異常行混入の防止 |
| 5. 降順復元＆同日優先ソート | 降順CSVの実行順序復元＋同日内「現物買→信用新規→現物売→信用返済」整列 | 降順CSVでの残高破綻防止・同日買付合算の法定準拠 |
| 6. BigInt整数円会計エンジン | 8桁固定小数点 (`10^8`)、施行令118条切上げ総平均法、2フェーズ信用建玉消込 | 浮動小数点誤差ゼロ・建玉不足時の金額重複防止・1円単位一致 |
| 7. 実務境界監査ログ出力 | 特定/一般口座横断、外貨決済の為替基準日ズレ、未照合建玉を構造化出力 | 確定申告突合・税理士共有時の検証可能性（監査証跡）担保 |

### 1.2 日本の特定口座（所得税法施行令第118条）と実務境界の設計判断

実務で最も突合差異を生みやすい3つの境界条件について、本エンジンでは曖昧な回避をせず明示的にモデル化しています。

| 境界領域 | 実務上の落とし穴 | 本エンジンの設計仕様 |
|---|---|---|
| **現物売却の総平均法端数処理** | 証券会社の特定口座は所得税法施行令第118条に基づき「1株平均取得単価を円未満切上げ」して売却原価を算出する。切捨比例按分では部分売却時に差異が出る。 | デフォルトを `STATUTORY_CEIL_UNIT`（1株平均取得単価切上げ×売却株数、全株売却時は残簿価一致、同日買付先合算）とし、検算用に `EXACT_PRORATA_FLOOR` への切替も提供。 |
| **特定口座と一般口座の混在** | 証券会社の特定口座年間取引報告書は特定口座のみで計算される一方、確定申告で同一銘柄を特定・一般の両口座で売却した場合は合算総平均法の確認が必要。 | 内部簿価プールを `${account}::${symbol}` で分離して特定口座報告書と1円一致させつつ、同一銘柄の複数口座取引を検知して `CROSS_ACCOUNT_SAME_SYMBOL` 監査警告を自動出力。 |
| **米国株の外貨決済・為替基準日ズレ** | 証券CSVには約定日の参考為替レートのみが出力される（または `"--"` で欠落する）ケースが多いが、外貨決済の税務換算は原則「受渡日のTTS（買付）／TTB（売却）」。 | `currency !== 'JPY'` で為替欠損なら `MISSING_FX_RATE` として隔離（`fxRate=1` の危険な補完を禁止）。外貨決済かつ `fxBasisDate !== settlementDate` なら `FX_BASIS_DATE_DRIFT` 監査ログを出力。 |

---

## 2. 外部通信ゼロの単一JSコア＆ローカルHTML完全実装

### 2.1 コアエンジン全文（`tradelens-core.mjs`）

以下のコードは外部パッケージ・外部CDN・ネットワークAPIを一切使用せず、Node.js（18以上）およびモダンブラウザの双方でそのまま動作します。第3章の検証ハーネスはこのコードブロック（`TRADELENS_CORE_START`〜`TRADELENS_CORE_END`）を直接抽出して実機テストを実行します。

```js
// === TRADELENS_CORE_START ===
export const SCALE = 100_000_000n;
const SCALE_SQ = SCALE * SCALE;
const SCALE_CU = SCALE * SCALE * SCALE;

export const COST_BASIS_MODE = Object.freeze({
  STATUTORY_CEIL_UNIT: 'STATUTORY_CEIL_UNIT',
  EXACT_PRORATA_FLOOR: 'EXACT_PRORATA_FLOOR',
});

const MISSING_MARKERS = new Set([
  '', '-', '--', '---', '－', '―', 'ー', 'n/a', 'na', 'null', 'undefined', '*', 'なし',
]);

export function isMissingCell(raw) {
  if (raw === null || raw === undefined) return true;
  const s = String(raw).trim().toLowerCase();
  return MISSING_MARKERS.has(s);
}

export function divFloorPos(num, den) {
  if (den <= 0n) throw new Error('Denominator must be positive');
  if (num < 0n) throw new Error('Numerator must be non-negative');
  return num / den;
}

export function divCeilPos(num, den) {
  if (den <= 0n) throw new Error('Denominator must be positive');
  if (num < 0n) throw new Error('Numerator must be non-negative');
  if (num === 0n) return 0n;
  return (num + den - 1n) / den;
}

export function parseDecimalToScaledBigInt(raw) {
  if (isMissingCell(raw)) return { status: 'MISSING', value: null };
  let s = String(raw).trim();
  let neg = false;
  if (s.startsWith('(') && s.endsWith(')')) {
    neg = true;
    s = s.slice(1, -1).trim();
  }
  s = s
    .replace(/[\u3000\s,¥￥$円株口]/g, '')
    .replace(/[＋]/g, '+')
    .replace(/[－−]/g, '-');
  if (s.startsWith('+')) {
    s = s.slice(1);
  } else if (s.startsWith('-')) {
    neg = !neg;
    s = s.slice(1);
  }
  const m = /^(\d+)(?:\.(\d+))?$/.exec(s);
  if (!m) return { status: 'INVALID', value: null };

  const intPart = m[1];
  const fracPart = m[2] || '';
  let scaledMag;
  if (fracPart.length <= 8) {
    const padded = fracPart.padEnd(8, '0');
    scaledMag = BigInt(intPart + padded);
  } else {
    const kept = fracPart.slice(0, 8);
    const roundDigit = fracPart[8];
    scaledMag = BigInt(intPart + kept) + (roundDigit >= '5' ? 1n : 0n);
  }
  const value = neg && scaledMag !== 0n ? -scaledMag : scaledMag;
  return { status: 'OK', value };
}

export function decodeCsvBytes(input) {
  const bytes = input instanceof Uint8Array
    ? input
    : input instanceof ArrayBuffer
      ? new Uint8Array(input)
      : new TextEncoder().encode(String(input));

  if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
    const text = new TextDecoder('utf-8', { fatal: true }).decode(bytes.subarray(3));
    return { encoding: 'utf-8-bom', text, replacementCount: 0 };
  }
  try {
    const text = new TextDecoder('utf-8', { fatal: true }).decode(bytes);
    return { encoding: 'utf-8', text, replacementCount: 0 };
  } catch {
    const text = new TextDecoder('shift_jis', { fatal: false }).decode(bytes);
    let replacementCount = 0;
    for (let i = 0; i < text.length; i++) {
      if (text.charCodeAt(i) === 0xfffd) replacementCount++;
    }
    return { encoding: 'cp932', text, replacementCount };
  }
}

export function parseCsvRfc4180(text) {
  const rows = [];
  let fields = [];
  let cur = '';
  let inQuotes = false;
  let lineNo = 1;
  let recordStartLine = 1;

  for (let i = 0; i < text.length; i++) {
    const ch = text[i];
    if (inQuotes) {
      if (ch === '"') {
        if (text[i + 1] === '"') {
          cur += '"';
          i++;
        } else {
          inQuotes = false;
        }
      } else {
        if (ch === '\r' && text[i + 1] === '\n') {
          cur += '\n';
          i++;
          lineNo++;
        } else if (ch === '\n' || ch === '\r') {
          cur += '\n';
          lineNo++;
        } else {
          cur += ch;
        }
      }
    } else {
      if (ch === '"' && cur.length === 0) {
        inQuotes = true;
      } else if (ch === ',') {
        fields.push(cur);
        cur = '';
      } else if (ch === '\r' || ch === '\n') {
        if (ch === '\r' && text[i + 1] === '\n') i++;
        fields.push(cur);
        if (!(fields.length === 1 && fields[0].trim() === '')) {
          rows.push({ rawLineNo: recordStartLine, fields });
        }
        fields = [];
        cur = '';
        lineNo++;
        recordStartLine = lineNo;
      } else {
        cur += ch;
      }
    }
  }
  if (cur.length > 0 || fields.length > 0) {
    fields.push(cur);
    if (!(fields.length === 1 && fields[0].trim() === '')) {
      rows.push({ rawLineNo: recordStartLine, fields });
    }
  }
  return rows;
}

function normalizeHeaderCell(raw) {
  return String(raw || '')
    .replace(/^\uFEFF/, '')
    .normalize('NFKC')
    .replace(/[\u3000\s\r\n]+/g, '')
    .trim();
}

const HEADER_SPECS = [
  { key: 'refOpenDate', exact: ['建約定日', '建日', '新規約定日', '新規建日', '返済元建日', 'open_date', 'ref_open_date'], sub: ['建約定日', '建日'], exclude: [] },
  { key: 'refOpenPrice', exact: ['建単価', '建値', '新規建単価', '新規約定単価', '返済元建単価', 'open_price', 'ref_open_price'], sub: ['建単価', '建値'], exclude: [] },
  { key: 'refLotId', exact: ['建玉番号', '建玉ID', '新規約定番号', '建約定番号', 'lot_id', 'ref_lot_id'], sub: ['建玉番号', '建玉ID'], exclude: [] },
  { key: 'feeAllIn', exact: ['手数料/諸経費等', '諸費用合計', '費用合計', '手数料諸経費等', 'fee_all_in'], sub: ['手数料/諸経費', '諸費用合計'], exclude: [] },
  { key: 'commissionTaxIncl', exact: ['手数料(税込)', '税込手数料', '手数料合計', 'commission_tax_incl', 'fee_total'], sub: ['手数料(税込)', '税込手数料'], exclude: [] },
  { key: 'feeTax', exact: ['消費税', '手数料消費税', '消費税[円]', '消費税等', 'fee_tax'], sub: ['消費税'], exclude: ['税込'] },
  { key: 'interestFee', exact: ['金利', '買方金利', '金利[円]', '金利・貸株料', '金利/貸株料', 'interest_fee', 'margin_interest'], sub: ['金利'], exclude: [] },
  { key: 'stockLendingFee', exact: ['貸株料', '逆日歩', '品貸料', '貸株料[円]', 'lending_fee'], sub: ['貸株料', '逆日歩'], exclude: [] },
  { key: 'otherExpenses', exact: ['諸経費', '諸費用', '管理費', '事務管理費', '名義書換料', 'その他費用', 'other_fee'], sub: ['諸経費', '諸費用', '管理費'], exclude: ['合計'] },
  { key: 'feeBase', exact: ['手数料', '委託手数料', '売買手数料', '手数料(税抜)', '手数料[円]', 'fee_base', 'fee'], sub: ['手数料'], exclude: ['税込', '合計', '消費', '諸経費'] },
  { key: 'tradeCategory', exact: ['取引区分', '信用区分', '取引種別', 'trade_category'], sub: ['取引区分'], exclude: ['売買・取引'] },
  { key: 'side', exact: ['売買区分', '売買', '売買種別', 'side'], sub: ['売買区分'], exclude: [] },
  { key: 'action', exact: ['取引', '売買・取引区分', '取引内容', '売買取引区分', 'action'], sub: ['取引内容', '売買・取引'], exclude: [] },
  { key: 'fxBasisDate', exact: ['為替基準日', '換算基準日', 'fx_basis_date', 'fx_date'], sub: ['為替基準日', '換算基準日'], exclude: [] },
  { key: 'settlementDate', exact: ['受渡日', '国内受渡日', 'settlement_date'], sub: ['受渡日'], exclude: [] },
  { key: 'tradeDate', exact: ['約定日', '国内約定日', '現地約定日', '取引日', '約定日時', 'trade_date', 'date'], sub: ['約定日', '取引日'], exclude: ['建', '受渡', '為替', '基準'] },
  { key: 'tradeTime', exact: ['約定時刻', '約定時間', '時刻', 'trade_time', 'time'], sub: ['約定時刻', '約定時間'], exclude: [] },
  { key: 'symbol', exact: ['銘柄コード', 'コード', 'ティッカー', '銘柄', 'symbol', 'ticker', 'code'], sub: ['銘柄コード', 'ティッカー'], exclude: ['名'] },
  { key: 'symbolName', exact: ['銘柄名', '銘柄名称', 'symbol_name'], sub: ['銘柄名'], exclude: [] },
  { key: 'account', exact: ['口座', '口座区分', '預り区分', '口座種別', '預り', 'account'], sub: ['口座', '預り'], exclude: [] },
  { key: 'qty', exact: ['約定数量', '数量', '約定株数', '株数', '数量[株]', '数量(株)', 'qty', 'quantity'], sub: ['数量', '株数'], exclude: ['残', '可能'] },
  { key: 'price', exact: ['約定単価', '単価', '約定価格', '約定単価[円]', '約定単価(円)', '約定単価[USドル]', 'price'], sub: ['約定単価', '単価'], exclude: ['建', '平均', '評価', '参考'] },
  { key: 'grossAmount', exact: ['約定代金', '受渡金額', '受渡金額/決済損益', '受渡金額[円]', '約定金額', 'gross_amount', 'amount'], sub: ['約定代金', '受渡金額'], exclude: [] },
  { key: 'currency', exact: ['通貨', '決済通貨', '建通貨', 'currency'], sub: ['通貨'], exclude: [] },
  { key: 'fxRate', exact: ['為替レート', '適用為替レート', '約定為替レート', '為替', 'fx_rate', 'fx'], sub: ['為替レート', '為替'], exclude: ['基準日'] },
  { key: 'settlementMethod', exact: ['決済方法', '外貨決済区分', 'settlement_method'], sub: ['決済方法'], exclude: [] },
  { key: 'status', exact: ['状態', 'ステータス', '約定状態', '取消区分', '備考', 'status', 'note'], sub: ['状態', 'ステータス', '取消'], exclude: [] },
];

export function detectHeaderRowIndex(rows) {
  const limit = Math.min(rows.length, 30);
  let best = null;

  for (let r = 0; r < limit; r++) {
    const normHeaders = rows[r].fields.map(normalizeHeaderCell);
    const colMap = {};
    const usedCols = new Set();

    // Pass 1: Strict exact match with exclusive column reservation
    for (const spec of HEADER_SPECS) {
      for (const alias of spec.exact) {
        const aliasLower = alias.toLowerCase();
        const idx = normHeaders.findIndex((h, c) => !usedCols.has(c) && h.toLowerCase() === aliasLower);
        if (idx !== -1) {
          colMap[spec.key] = idx;
          usedCols.add(idx);
          break;
        }
      }
    }

    // Pass 2: Constrained substring fallback with negative exclusion & usedCols guard
    for (const spec of HEADER_SPECS) {
      if (colMap[spec.key] !== undefined) continue;
      for (const sub of spec.sub) {
        const subLower = sub.toLowerCase();
        const idx = normHeaders.findIndex((h, c) => {
          if (usedCols.has(c)) return false;
          const hLower = h.toLowerCase();
          if (!hLower.includes(subLower)) return false;
          return !spec.exclude.some((ex) => hLower.includes(ex.toLowerCase()));
        });
        if (idx !== -1) {
          colMap[spec.key] = idx;
          usedCols.add(idx);
          break;
        }
      }
    }

    const hasDate = colMap.tradeDate !== undefined || colMap.settlementDate !== undefined;
    const hasCore = hasDate && colMap.symbol !== undefined && colMap.qty !== undefined && colMap.price !== undefined;
    const hasAction = colMap.action !== undefined || (colMap.tradeCategory !== undefined && colMap.side !== undefined) || colMap.side !== undefined;

    if (hasCore && hasAction) {
      const score = Object.keys(colMap).length;
      if (!best || score > best.score) {
        best = { headerRowIndex: r, headerRawLineNo: rows[r].rawLineNo, colMap, score };
      }
    }
  }
  return best;
}

export function parseDateAndTime(rawDate, rawTime) {
  if (isMissingCell(rawDate)) return { date: null, time: '' };
  const s = String(rawDate).trim().replace(/[年月]/g, '-').replace(/日/g, '');
  let m = /^(\d{4})[\/.\-](\d{1,2})[\/.\-](\d{1,2})(?:[T\s]+(\d{1,2}:\d{2}(?::\d{2})?))?/.exec(s);
  if (!m) {
    const compact = /^(\d{4})(\d{2})(\d{2})$/.exec(s);
    if (compact) m = [s, compact[1], compact[2], compact[3], ''];
  }
  if (!m) return { date: null, time: '' };

  const y = Number(m[1]);
  const mo = Number(m[2]);
  const d = Number(m[3]);
  const dt = new Date(Date.UTC(y, mo - 1, d));
  if (dt.getUTCFullYear() !== y || dt.getUTCMonth() !== mo - 1 || dt.getUTCDate() !== d) {
    return { date: null, time: '' };
  }
  const date = `${String(y).padStart(4, '0')}-${String(mo).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
  let time = !isMissingCell(rawTime) ? String(rawTime).trim() : (m[4] || '');
  if (time && /^\d:\d{2}/.test(time)) time = '0' + time;
  return { date, time };
}

export function normalizeAction(actionRaw, tradeCategoryRaw, sideRaw, statusRaw) {
  const act = isMissingCell(actionRaw) ? '' : String(actionRaw).normalize('NFKC').trim();
  const cat = isMissingCell(tradeCategoryRaw) ? '' : String(tradeCategoryRaw).normalize('NFKC').trim();
  const side = isMissingCell(sideRaw) ? '' : String(sideRaw).normalize('NFKC').trim();
  const st = isMissingCell(statusRaw) ? '' : String(statusRaw).normalize('NFKC').trim();
  const combined = `${act} ${cat} ${side} ${st}`.trim();

  if (/取消|訂正|失効|エラー|CANCEL|VOID|REVERSAL/i.test(st) || /取消|訂正|失効|CANCEL|VOID/i.test(`${act} ${cat}`)) {
    return 'CANCEL_OR_CORRECTION';
  }
  if (/現渡|現引/.test(combined)) {
    return 'UNSUPPORTED_PHYSICAL_DELIVERY';
  }

  // Rakuten 2-column split resolution (取引区分 + 売買区分)
  if (cat && side) {
    const isMargin = /信用|制度|一般信用|一日信用|MARGIN/i.test(cat);
    const isSpot = /現物|SPOT/i.test(cat);
    const isClose = /返済|決済|埋|CLOSE/i.test(cat) || /返済|埋/.test(side);
    const isOpen = /新規|建|OPEN/i.test(cat) || /建/.test(side);
    const isBuy = /買|BUY/i.test(side);
    const isSell = /売|SELL/i.test(side);

    if (isMargin) {
      if (isClose && isSell) return 'MARGIN_CLOSE_LONG';
      if (isClose && isBuy) return 'MARGIN_CLOSE_SHORT';
      if (isOpen && isBuy) return 'MARGIN_OPEN_LONG';
      if (isOpen && isSell) return 'MARGIN_OPEN_SHORT';
    }
    if (isSpot) {
      if (isBuy) return 'SPOT_BUY';
      if (isSell) return 'SPOT_SELL';
    }
  }

  // SBI single-column & generic canonical resolution
  const merged = `${act}${cat}${side}`.replace(/\s+/g, '');
  if (/信用返済売|信用売埋|返済売|売埋|MARGIN_CLOSE_LONG/i.test(merged)) return 'MARGIN_CLOSE_LONG';
  if (/信用返済買|信用買埋|返済買|買埋|MARGIN_CLOSE_SHORT/i.test(merged)) return 'MARGIN_CLOSE_SHORT';
  if (/信用新規買|制度信用新規買|一般信用新規買|新規買建|買建|MARGIN_OPEN_LONG/i.test(merged)) return 'MARGIN_OPEN_LONG';
  if (/信用新規売|制度信用新規売|一般信用新規売|新規売建|売建|MARGIN_OPEN_SHORT/i.test(merged)) return 'MARGIN_OPEN_SHORT';
  if (/株式現物買|現物買付|現物買|SPOT_BUY|^買付?$/i.test(merged)) return 'SPOT_BUY';
  if (/株式現物売|現物売付|現物売|SPOT_SELL|^売付?$/i.test(merged)) return 'SPOT_SELL';

  return 'UNKNOWN_ACTION';
}

const ACTION_PHASE_PRIORITY = Object.freeze({
  SPOT_BUY: 1,
  MARGIN_OPEN_LONG: 2,
  MARGIN_OPEN_SHORT: 2,
  SPOT_SELL: 3,
  MARGIN_CLOSE_LONG: 4,
  MARGIN_CLOSE_SHORT: 4,
});

function readCell(fields, idx) {
  return idx === undefined || idx >= fields.length ? '' : fields[idx];
}

function parseFeeScaled(fields, colMap, rawLineNo, warnings) {
  const parseOpt = (key) => {
    const raw = readCell(fields, colMap[key]);
    const res = parseDecimalToScaledBigInt(raw);
    if (res.status === 'INVALID') {
      warnings.push({ code: 'INVALID_FEE_CELL', rawLineNo, field: key, raw });
      return { present: false, value: 0n };
    }
    return { present: res.status === 'OK', value: res.status === 'OK' ? res.value : 0n };
  };

  const allIn = parseOpt('feeAllIn');
  const taxIncl = parseOpt('commissionTaxIncl');
  const base = parseOpt('feeBase');
  const tax = parseOpt('feeTax');
  const interest = parseOpt('interestFee');
  const lending = parseOpt('stockLendingFee');
  const other = parseOpt('otherExpenses');

  if (allIn.present) {
    if (base.value !== 0n || tax.value !== 0n || interest.value !== 0n || lending.value !== 0n || other.value !== 0n) {
      warnings.push({ code: 'FEE_DOUBLE_COUNT_GUARDED', rawLineNo, message: 'feeAllIn present; component fee columns excluded' });
    }
    return allIn.value;
  }
  if (taxIncl.present) {
    if (base.value !== 0n || tax.value !== 0n) {
      warnings.push({ code: 'FEE_DOUBLE_COUNT_GUARDED', rawLineNo, message: 'commissionTaxIncl present; feeBase/feeTax excluded' });
    }
    return taxIncl.value + interest.value + lending.value + other.value;
  }
  return base.value + tax.value + interest.value + lending.value + other.value;
}

export function runBacktestEngine(csvInput, options = {}) {
  const costBasisMode = options.costBasisMode || COST_BASIS_MODE.STATUTORY_CEIL_UNIT;
  const decoded = decodeCsvBytes(csvInput);
  const rows = parseCsvRfc4180(decoded.text);
  const headerInfo = detectHeaderRowIndex(rows);

  if (!headerInfo) {
    throw new Error('HEADER_NOT_FOUND: Required brokerage CSV columns could not be detected');
  }

  const { headerRowIndex, headerRawLineNo, colMap } = headerInfo;
  const anomalies = [];
  const auditWarnings = [];
  const rawEvents = [];
  const symbolAccounts = new Map();

  for (let i = headerRowIndex + 1; i < rows.length; i++) {
    const { rawLineNo, fields } = rows[i];
    const actionRaw = readCell(fields, colMap.action);
    const tradeCategoryRaw = readCell(fields, colMap.tradeCategory);
    const sideRaw = readCell(fields, colMap.side);
    const statusRaw = readCell(fields, colMap.status);

    const action = normalizeAction(actionRaw, tradeCategoryRaw, sideRaw, statusRaw);
    if (action === 'CANCEL_OR_CORRECTION' || action === 'UNSUPPORTED_PHYSICAL_DELIVERY' || action === 'UNKNOWN_ACTION') {
      anomalies.push({ code: action, rawLineNo, actionRaw, tradeCategoryRaw, sideRaw, statusRaw });
      continue;
    }

    const tradeDateRaw = readCell(fields, colMap.tradeDate !== undefined ? colMap.tradeDate : colMap.settlementDate);
    const tradeTimeRaw = readCell(fields, colMap.tradeTime);
    const { date: tradeDate, time: tradeTime } = parseDateAndTime(tradeDateRaw, tradeTimeRaw);
    if (!tradeDate) {
      anomalies.push({ code: 'INVALID_DATE', rawLineNo, raw: tradeDateRaw });
      continue;
    }

    const { date: settlementDate } = parseDateAndTime(readCell(fields, colMap.settlementDate), '');
    const { date: fxBasisDate } = parseDateAndTime(readCell(fields, colMap.fxBasisDate), '');
    const symbolRaw = readCell(fields, colMap.symbol);
    if (isMissingCell(symbolRaw)) {
      anomalies.push({ code: 'MISSING_REQUIRED_VALUE', rawLineNo, field: 'symbol' });
      continue;
    }
    const symbol = String(symbolRaw).trim().toUpperCase();
    const symbolName = String(readCell(fields, colMap.symbolName) || '').trim();
    const accountRaw = readCell(fields, colMap.account);
    const account = isMissingCell(accountRaw) ? '未指定' : String(accountRaw).trim();

    const qtyRes = parseDecimalToScaledBigInt(readCell(fields, colMap.qty));
    const priceRes = parseDecimalToScaledBigInt(readCell(fields, colMap.price));
    if (qtyRes.status !== 'OK' || priceRes.status !== 'OK' || qtyRes.value <= 0n || priceRes.value < 0n) {
      anomalies.push({
        code: qtyRes.status === 'MISSING' || priceRes.status === 'MISSING' ? 'MISSING_REQUIRED_VALUE' : 'INVALID_NUMERIC_VALUE',
        rawLineNo,
        qtyRaw: readCell(fields, colMap.qty),
        priceRaw: readCell(fields, colMap.price),
      });
      continue;
    }

    const currencyRaw = readCell(fields, colMap.currency);
    const currency = isMissingCell(currencyRaw) ? 'JPY' : String(currencyRaw).trim().toUpperCase();
    let fxScaled = SCALE;
    if (currency !== 'JPY') {
      const fxRes = parseDecimalToScaledBigInt(readCell(fields, colMap.fxRate));
      if (fxRes.status !== 'OK' || fxRes.value <= 0n) {
        anomalies.push({ code: 'MISSING_FX_RATE', rawLineNo, currency, fxRaw: readCell(fields, colMap.fxRate) });
        continue;
      }
      fxScaled = fxRes.value;
      const settlementMethod = String(readCell(fields, colMap.settlementMethod) || '').trim();
      const effectiveBasis = fxBasisDate || tradeDate;
      if ((/外貨/.test(settlementMethod) || fxBasisDate) && settlementDate && effectiveBasis !== settlementDate) {
        auditWarnings.push({
          code: 'FX_BASIS_DATE_DRIFT',
          rawLineNo,
          symbol,
          currency,
          tradeDate,
          settlementDate,
          fxBasisDate: effectiveBasis,
        });
      }
    }

    const refLotIdRaw = readCell(fields, colMap.refLotId);
    const refLotId = isMissingCell(refLotIdRaw) ? null : String(refLotIdRaw).trim();
    const { date: refOpenDate } = parseDateAndTime(readCell(fields, colMap.refOpenDate), '');
    const refOpenPriceRaw = readCell(fields, colMap.refOpenPrice);
    let refOpenPriceScaled = null;
    if (!isMissingCell(refOpenPriceRaw)) {
      const refPriceRes = parseDecimalToScaledBigInt(refOpenPriceRaw);
      if (refPriceRes.status === 'OK') {
        refOpenPriceScaled = refPriceRes.value;
      } else {
        auditWarnings.push({ code: 'INVALID_REF_OPEN_PRICE', rawLineNo, raw: refOpenPriceRaw });
      }
    }

    const feeScaled = parseFeeScaled(fields, colMap, rawLineNo, auditWarnings);
    const grossYen = (qtyRes.value * priceRes.value * fxScaled) / SCALE_CU;
    const feeYen = (feeScaled * fxScaled) / SCALE_SQ;

    if (!symbolAccounts.has(symbol)) symbolAccounts.set(symbol, new Set());
    symbolAccounts.get(symbol).add(account);

    rawEvents.push({
      originalIdx: rawEvents.length,
      rawLineNo,
      tradeDate,
      tradeTime,
      settlementDate,
      symbol,
      symbolName,
      account,
      action,
      qtyScaled: qtyRes.value,
      priceScaled: priceRes.value,
      currency,
      fxScaled,
      grossYen,
      feeYen,
      refLotId,
      refOpenDate,
      refOpenPriceScaled,
    });
  }

  for (const [symbol, acctSet] of symbolAccounts.entries()) {
    if (acctSet.size > 1) {
      auditWarnings.push({
        code: 'CROSS_ACCOUNT_SAME_SYMBOL',
        symbol,
        accounts: Array.from(acctSet).sort(),
      });
    }
  }

  // Detect descending CSV order and restore chronological intra-day sequence
  let ascTransitions = 0;
  let descTransitions = 0;
  for (let i = 1; i < rawEvents.length; i++) {
    if (rawEvents[i].tradeDate > rawEvents[i - 1].tradeDate) ascTransitions++;
    else if (rawEvents[i].tradeDate < rawEvents[i - 1].tradeDate) descTransitions++;
  }
  const detectedDescendingOrder = descTransitions > ascTransitions;
  const totalValid = rawEvents.length;
  for (let i = 0; i < totalValid; i++) {
    rawEvents[i].chronoSeq = detectedDescendingOrder ? totalValid - 1 - i : i;
  }

  rawEvents.sort((a, b) => {
    if (a.tradeDate !== b.tradeDate) return a.tradeDate < b.tradeDate ? -1 : 1;
    const pa = ACTION_PHASE_PRIORITY[a.action];
    const pb = ACTION_PHASE_PRIORITY[b.action];
    if (pa !== pb) return pa - pb;
    if (a.tradeTime && b.tradeTime && a.tradeTime !== b.tradeTime) {
      return a.tradeTime < b.tradeTime ? -1 : 1;
    }
    return a.chronoSeq - b.chronoSeq;
  });

  const spotPools = new Map();
  const marginLots = new Map();
  const realizedTrades = [];
  let totalRealizedPnlYen = 0n;
  let totalFeesYen = 0n;
  let nextSyntheticLotSeq = 1;

  for (const ev of rawEvents) {
    const poolKey = `${ev.account}::${ev.symbol}`;
    totalFeesYen += ev.feeYen;

    if (ev.action === 'SPOT_BUY') {
      let pool = spotPools.get(poolKey);
      if (!pool) {
        pool = { account: ev.account, symbol: ev.symbol, qtyScaled: 0n, costYen: 0n };
        spotPools.set(poolKey, pool);
      }
      pool.qtyScaled += ev.qtyScaled;
      pool.costYen += ev.grossYen + ev.feeYen;
    } else if (ev.action === 'SPOT_SELL') {
      const pool = spotPools.get(poolKey);
      if (!pool || pool.qtyScaled < ev.qtyScaled) {
        anomalies.push({
          code: 'INSUFFICIENT_SPOT_POSITION',
          rawLineNo: ev.rawLineNo,
          symbol: ev.symbol,
          account: ev.account,
          requestedQtyScaled: ev.qtyScaled,
          availableQtyScaled: pool ? pool.qtyScaled : 0n,
        });
        continue;
      }

      let costBasisYen;
      if (ev.qtyScaled === pool.qtyScaled) {
        costBasisYen = pool.costYen;
      } else if (costBasisMode === COST_BASIS_MODE.STATUTORY_CEIL_UNIT) {
        const avgUnitCostYen = divCeilPos(pool.costYen * SCALE, pool.qtyScaled);
        const rawCostBasis = divFloorPos(avgUnitCostYen * ev.qtyScaled, SCALE);
        if (rawCostBasis > pool.costYen) {
          costBasisYen = pool.costYen;
          auditWarnings.push({ code: 'STATUTORY_COST_CLAMPED', rawLineNo: ev.rawLineNo, symbol: ev.symbol });
        } else {
          costBasisYen = rawCostBasis;
        }
      } else {
        costBasisYen = divFloorPos(pool.costYen * ev.qtyScaled, pool.qtyScaled);
      }

      pool.qtyScaled -= ev.qtyScaled;
      pool.costYen -= costBasisYen;
      const realizedPnlYen = ev.grossYen - ev.feeYen - costBasisYen;
      totalRealizedPnlYen += realizedPnlYen;
      realizedTrades.push({
        type: 'SPOT',
        rawLineNo: ev.rawLineNo,
        tradeDate: ev.tradeDate,
        account: ev.account,
        symbol: ev.symbol,
        qtyScaled: ev.qtyScaled,
        grossYen: ev.grossYen,
        costBasisYen,
        feeYen: ev.feeYen,
        realizedPnlYen,
      });
    } else if (ev.action === 'MARGIN_OPEN_LONG' || ev.action === 'MARGIN_OPEN_SHORT') {
      const side = ev.action === 'MARGIN_OPEN_LONG' ? 'LONG' : 'SHORT';
      const lotKey = `${poolKey}::${side}`;
      if (!marginLots.has(lotKey)) marginLots.set(lotKey, []);
      marginLots.get(lotKey).push({
        lotId: ev.refLotId || `SYNTH-${nextSyntheticLotSeq++}`,
        openDate: ev.tradeDate,
        openPriceScaled: ev.priceScaled,
        chronoSeq: ev.chronoSeq,
        remainingQtyScaled: ev.qtyScaled,
        remainingGrossYen: ev.grossYen,
        remainingOpenFeeYen: ev.feeYen,
      });
    } else if (ev.action === 'MARGIN_CLOSE_LONG' || ev.action === 'MARGIN_CLOSE_SHORT') {
      const side = ev.action === 'MARGIN_CLOSE_LONG' ? 'LONG' : 'SHORT';
      const lotKey = `${poolKey}::${side}`;
      const lots = marginLots.get(lotKey) || [];

      // 3-stage priority lot ordering: (1) refLotId -> (2) refOpenDate/refOpenPrice -> (3) FIFO
      const activeLots = lots.filter((l) => l.remainingQtyScaled > 0n);
      const priorityScore = (lot) => {
        if (ev.refLotId && lot.lotId === ev.refLotId) return 1;
        const dateOk = ev.refOpenDate && lot.openDate === ev.refOpenDate;
        const priceOk = ev.refOpenPriceScaled !== null && lot.openPriceScaled === ev.refOpenPriceScaled;
        if (ev.refOpenDate && ev.refOpenPriceScaled !== null && dateOk && priceOk) return 2;
        if ((ev.refOpenDate && !ev.refOpenPriceScaled && dateOk) || (!ev.refOpenDate && ev.refOpenPriceScaled !== null && priceOk)) return 2;
        return 3;
      };
      activeLots.sort((a, b) => {
        const sa = priorityScore(a);
        const sb = priorityScore(b);
        if (sa !== sb) return sa - sb;
        if (a.openDate !== b.openDate) return a.openDate < b.openDate ? -1 : 1;
        return a.chronoSeq - b.chronoSeq;
      });

      // Phase 1: Build match plan and isolate unmatched quantity before any monetary allocation
      const plan = [];
      let needQty = ev.qtyScaled;
      let matchedTotalQty = 0n;
      for (const lot of activeLots) {
        if (needQty <= 0n) break;
        const consumeQty = lot.remainingQtyScaled < needQty ? lot.remainingQtyScaled : needQty;
        plan.push({ lot, consumeQty });
        needQty -= consumeQty;
        matchedTotalQty += consumeQty;
      }

      if (needQty > 0n) {
        anomalies.push({
          code: 'INSUFFICIENT_MARGIN_LOT',
          rawLineNo: ev.rawLineNo,
          symbol: ev.symbol,
          account: ev.account,
          side,
          requestedQtyScaled: ev.qtyScaled,
          matchedQtyScaled: matchedTotalQty,
          unmatchedQtyScaled: needQty,
        });
      }
      if (matchedTotalQty === 0n) continue;

      const matchedCloseGrossYen = needQty === 0n
        ? ev.grossYen
        : divFloorPos(ev.grossYen * matchedTotalQty, ev.qtyScaled);
      const matchedCloseFeeYen = needQty === 0n
        ? ev.feeYen
        : divFloorPos(ev.feeYen * matchedTotalQty, ev.qtyScaled);

      // Phase 2: Exact residual allocation across matched plan (zero duplication, zero drift)
      let remPlanQty = matchedTotalQty;
      let remCloseGross = matchedCloseGrossYen;
      let remCloseFee = matchedCloseFeeYen;

      for (const { lot, consumeQty } of plan) {
        const isLastInPlan = consumeQty === remPlanQty;
        const allocCloseGrossYen = isLastInPlan
          ? remCloseGross
          : divFloorPos(remCloseGross * consumeQty, remPlanQty);
        const allocCloseFeeYen = isLastInPlan
          ? remCloseFee
          : divFloorPos(remCloseFee * consumeQty, remPlanQty);
        remPlanQty -= consumeQty;
        remCloseGross -= allocCloseGrossYen;
        remCloseFee -= allocCloseFeeYen;

        const isFullLot = consumeQty === lot.remainingQtyScaled;
        const allocOpenGrossYen = isFullLot
          ? lot.remainingGrossYen
          : divFloorPos(lot.remainingGrossYen * consumeQty, lot.remainingQtyScaled);
        const allocOpenFeeYen = isFullLot
          ? lot.remainingOpenFeeYen
          : divFloorPos(lot.remainingOpenFeeYen * consumeQty, lot.remainingQtyScaled);

        lot.remainingQtyScaled -= consumeQty;
        lot.remainingGrossYen -= allocOpenGrossYen;
        lot.remainingOpenFeeYen -= allocOpenFeeYen;

        const rawDiff = side === 'LONG'
          ? allocCloseGrossYen - allocOpenGrossYen
          : allocOpenGrossYen - allocCloseGrossYen;
        const realizedPnlYen = rawDiff - allocOpenFeeYen - allocCloseFeeYen;
        totalRealizedPnlYen += realizedPnlYen;

        realizedTrades.push({
          type: side === 'LONG' ? 'MARGIN_LONG' : 'MARGIN_SHORT',
          rawLineNo: ev.rawLineNo,
          tradeDate: ev.tradeDate,
          account: ev.account,
          symbol: ev.symbol,
          lotId: lot.lotId,
          qtyScaled: consumeQty,
          openGrossYen: allocOpenGrossYen,
          closeGrossYen: allocCloseGrossYen,
          openFeeYen: allocOpenFeeYen,
          closeFeeYen: allocCloseFeeYen,
          realizedPnlYen,
        });
      }
    }
  }

  let openSpotPositions = 0;
  for (const p of spotPools.values()) {
    if (p.qtyScaled > 0n) openSpotPositions++;
  }
  let openMarginLots = 0;
  for (const list of marginLots.values()) {
    for (const lot of list) {
      if (lot.remainingQtyScaled > 0n) openMarginLots++;
    }
  }

  return {
    meta: {
      detectedEncoding: decoded.encoding,
      replacementCount: decoded.replacementCount,
      headerRowIndex,
      headerRawLineNo,
      colMap,
      costBasisMode,
      detectedDescendingOrder,
      totalDataRows: rows.length - (headerRowIndex + 1),
      processedValidRows: rawEvents.length,
      isolatedRows: anomalies.length,
      openSpotPositions,
      openMarginLots,
    },
    summary: {
      totalRealizedPnlYen,
      totalFeesYen,
      realizedTradeCount: realizedTrades.length,
    },
    realizedTrades,
    anomalies,
    auditWarnings,
  };
}
// === TRADELENS_CORE_END ===
```

### 2.2 外部通信ゼロ・単一HTMLローカル実行ラッパ（`tradelens-local.html`）

CSP（`default-src 'none'`）で一切の外部通信をブラウザレベルで遮断した上で、上記 `tradelens-core.mjs` と同一フォルダ（または `<script type="module">` 内へインライン展開）で即座に手元CSVを検証できます。

```html
<!-- === TRADELENS_HTML_START === -->
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' 'unsafe-inline'; style-src 'unsafe-inline';" />
  <title>TradeLens Local CSV Verifier (Offline)</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 900px; margin: 24px auto; padding: 0 16px; line-height: 1.6; }
    .box { border: 2px dashed #64748b; padding: 20px; border-radius: 8px; margin-bottom: 16px; }
    pre { background: #0f172a; color: #e2e8f0; padding: 14px; border-radius: 6px; overflow-x: auto; font-size: 13px; }
  </style>
</head>
<body>
  <h1>TradeLens ローカル完結 CSV 検算器（外部通信ゼロ）</h1>
  <div class="box">
    <label>証券約定履歴CSV（CP932 / UTF-8 BOM対応）: <input id="csvFile" type="file" accept=".csv,text/csv" /></label>
    <label style="margin-left:12px;">
      原価計算方式:
      <select id="mode">
        <option value="STATUTORY_CEIL_UNIT">特定口座標準（施行令118条・1株平均切上げ）</option>
        <option value="EXACT_PRORATA_FLOOR">簿価比例按分（円未満切捨）</option>
      </select>
    </label>
  </div>
  <pre id="out">CSVファイルを選択すると、ブラウザのメモリ内のみで解析・検算します。</pre>
  <script type="module">
    import { runBacktestEngine } from './tradelens-core.mjs';
    const fileEl = document.getElementById('csvFile');
    const modeEl = document.getElementById('mode');
    const outEl = document.getElementById('out');
    let lastBytes = null;

    function render() {
      if (!lastBytes) return;
      const res = runBacktestEngine(lastBytes, { costBasisMode: modeEl.value });
      outEl.textContent = JSON.stringify(res, (_, v) => typeof v === 'bigint' ? v.toString() : v, 2);
    }

    fileEl.addEventListener('change', async (e) => {
      const f = e.target.files && e.target.files[0];
      if (!f) return;
      lastBytes = new Uint8Array(await f.arrayBuffer());
      render();
    });
    modeEl.addEventListener('change', render);
  </script>
</body>
</html>
<!-- === TRADELENS_HTML_END === -->
```

---

## 3. 実機再現テスト＆10,000行混在ベンチマーク検証

### 3.1 記事単体から再現できる検証ハーネス（`verify_tradelens.mjs`）

以下のスクリプトを保存して `node verify_tradelens.mjs <本記事.mdのパス>` を実行するだけで、記事本文中のコードブロックからコアエンジンとHTMLを自動抽出し、**TEST 1〜TEST 8（1円単位厳密一致＋10,000行混在ベンチマーク）** を外部パッケージゼロで再現できます。

```js
import fs from 'node:fs';
import path from 'node:path';
import assert from 'node:assert/strict';
import { performance } from 'node:perf_hooks';

const mdPath = process.argv[2] || path.resolve(process.cwd(), 'articles/tradelens-local-csv-backtest-architecture.md');
const mdText = fs.readFileSync(mdPath, 'utf8');

function extractBetween(text, startMarker, endMarker) {
  const s = text.indexOf(startMarker);
  const e = text.indexOf(endMarker);
  assert.ok(s !== -1 && e !== -1 && e > s, `Marker not found: ${startMarker}`);
  return text.slice(s, e + endMarker.length);
}

const coreSource = extractBetween(mdText, '// === TRADELENS_CORE_START ===', '// === TRADELENS_CORE_END ===');
const htmlSource = extractBetween(mdText, '<!-- === TRADELENS_HTML_START === -->', '<!-- === TRADELENS_HTML_END === -->');

const coreUrl = 'data:text/javascript;base64,' + Buffer.from(coreSource, 'utf8').toString('base64');
const { runBacktestEngine, COST_BASIS_MODE, SCALE } = await import(coreUrl);

// Zero-dependency deterministic CP932 (Windows-31J) encoder built from Node ICU TextDecoder('shift_jis')
function buildCp932Encoder() {
  const dec = new TextDecoder('shift_jis', { fatal: false });
  const map = new Map();
  const leadRanges = [[0x81, 0x9f], [0xe0, 0xfc]];
  const buf2 = new Uint8Array(2);
  for (const [ls, le] of leadRanges) {
    for (let b1 = ls; b1 <= le; b1++) {
      for (let b2 = 0x40; b2 <= 0xfc; b2++) {
        if (b2 === 0x7f) continue;
        buf2[0] = b1;
        buf2[1] = b2;
        const ch = dec.decode(buf2);
        if (ch.length === 1 && ch !== '\uFFFD' && !map.has(ch)) {
          map.set(ch, [b1, b2]);
        }
      }
    }
  }
  const buf1 = new Uint8Array(1);
  for (let b = 0xa1; b <= 0xdf; b++) {
    buf1[0] = b;
    const ch = dec.decode(buf1);
    if (ch.length === 1 && !map.has(ch)) map.set(ch, [b]);
  }
  return function encodeCp932(str) {
    const out = [];
    for (const ch of str) {
      const code = ch.charCodeAt(0);
      if (code < 0x80) {
        out.push(code);
      } else {
        const pair = map.get(ch);
        if (!pair) throw new Error(`Unencodable CP932 char: ${ch}`);
        for (const byte of pair) out.push(byte);
      }
    }
    return new Uint8Array(out);
  };
}

const encodeCp932 = buildCp932Encoder();

// TEST 1: CP932 raw bytes + UTF-8 BOM + Pre-header skip + RFC4180 multiline quoted CSV
{
  const toyotaBytes = encodeCp932('トヨタ①');
  assert.deepEqual(Array.from(toyotaBytes), [0x83, 0x67, 0x83, 0x88, 0x83, 0x5e, 0x87, 0x40], 'CP932 byte check');

  const csv1 = [
    '約定履歴一覧',
    '抽出期間,"2026/01/01 - 2026/12/31"',
    '',
    '約定日,銘柄コード,銘柄名,口座,取引,約定数量,約定単価,手数料/諸経費等',
    '2026/01/10,7203,"トヨタ自動車, ""国内①""\n本社",特定,株式現物買,100,2500,110',
    '2026/01/20,7203,"トヨタ自動車, ""国内①""\n本社",特定,株式現物売,100,2700,110',
  ].join('\r\n');

  const cp932Res = runBacktestEngine(encodeCp932(csv1));
  assert.equal(cp932Res.meta.detectedEncoding, 'cp932');
  assert.equal(cp932Res.meta.headerRowIndex, 2);
  assert.equal(cp932Res.meta.headerRawLineNo, 4);
  assert.equal(cp932Res.summary.totalRealizedPnlYen, 19780n);

  const utf8Body = Buffer.from(csv1, 'utf8');
  const bomBytes = new Uint8Array(3 + utf8Body.length);
  bomBytes.set([0xef, 0xbb, 0xbf], 0);
  bomBytes.set(utf8Body, 3);
  const bomRes = runBacktestEngine(bomBytes);
  assert.equal(bomRes.meta.detectedEncoding, 'utf-8-bom');
  assert.equal(bomRes.summary.totalRealizedPnlYen, 19780n);
  console.log('[PASS] TEST 1: CP932実バイト列・UTF-8 BOM・前置メタ行スキップ・RFC4180多行クォート (PnL=19,780円)');
}

// TEST 2: Header collision defense + Rakuten 2-column split + Multi-fee double-count guard
{
  const csv2a = [
    '建約定日,建単価,約定日,約定単価,銘柄コード,口座区分,取引区分,売買区分,数量,手数料,消費税,金利,貸株料',
    '--,--,2026/02/01,1000,9984,特定,信用新規,買付,200,100,10,0,0',
    '2026/02/01,1000,2026/02/10,1150,9984,特定,信用返済,売付,200,100,10,350,0',
  ].join('\n');
  const res2a = runBacktestEngine(csv2a);
  assert.equal(res2a.meta.colMap.refOpenDate, 0);
  assert.equal(res2a.meta.colMap.refOpenPrice, 1);
  assert.equal(res2a.meta.colMap.tradeDate, 2);
  assert.equal(res2a.meta.colMap.price, 3);
  assert.equal(res2a.anomalies.length, 0);
  assert.equal(res2a.auditWarnings.length, 0);
  assert.equal(res2a.summary.totalRealizedPnlYen, 29430n);

  const csv2b = [
    '約定日,銘柄コード,口座,取引区分,売買区分,数量,約定単価,手数料(税込),手数料,消費税,金利,貸株料',
    '2026/02/01,9984,特定,信用新規,売付,100,2000,110,100,10,0,0',
    '2026/02/05,9984,特定,信用返済,買付,100,1800,110,100,10,0,240',
  ].join('\n');
  const res2b = runBacktestEngine(csv2b);
  assert.equal(res2b.summary.totalRealizedPnlYen, 19540n);
  assert.ok(res2b.auditWarnings.some((w) => w.code === 'FEE_DOUBLE_COUNT_GUARDED'));
  console.log('[PASS] TEST 2: 列誤認排他防御・楽天2列結合・諸経費二重加算防止 (Long=29,430円 / Short=19,540円)');
}

// TEST 3: Statutory moving average (所得税法施行令第118条) vs Prorata floor
{
  const csv3 = [
    '約定日,銘柄コード,口座,取引,数量,約定単価,手数料',
    '2026/03/01,6758,特定,現物買,100,1000,110',
    '2026/03/01,6758,特定,現物買,200,1050,220',
    '2026/03/01,6758,特定,現物売,100,1200,110',
    '2026/03/15,6758,特定,現物売,200,1100,220',
  ].join('\n');

  const statRes = runBacktestEngine(csv3, { costBasisMode: COST_BASIS_MODE.STATUTORY_CEIL_UNIT });
  assert.equal(statRes.realizedTrades[0].costBasisYen, 103500n);
  assert.equal(statRes.realizedTrades[0].realizedPnlYen, 16390n);
  assert.equal(statRes.realizedTrades[1].costBasisYen, 206830n);
  assert.equal(statRes.realizedTrades[1].realizedPnlYen, 12950n);
  assert.equal(statRes.summary.totalRealizedPnlYen, 29340n);

  const floorRes = runBacktestEngine(csv3, { costBasisMode: COST_BASIS_MODE.EXACT_PRORATA_FLOOR });
  assert.equal(floorRes.realizedTrades[0].costBasisYen, 103443n);
  assert.equal(floorRes.realizedTrades[0].realizedPnlYen, 16447n);
  assert.equal(floorRes.summary.totalRealizedPnlYen, 29340n);
  console.log('[PASS] TEST 3: 法定総平均法（施行令118条切上げ: 103,500円）vs 按分切捨（103,443円）・通算損益完全一致 (29,340円)');
}

// TEST 4: Margin multi-lot spanning partial close + Short close + Insufficient margin lot guard
{
  const csv4a = [
    '約定日,銘柄コード,口座,取引,数量,約定単価,手数料,建玉番号,建約定日,建単価',
    '2026/04/01,8035,特定,信用新規買,100,1000,100,LOT-A,--,--',
    '2026/04/02,8035,特定,信用新規買,200,1100,200,LOT-B,--,--',
    '2026/04/05,8035,特定,信用返済売,50,1200,50,LOT-B,--,--',
    '2026/04/06,8035,特定,信用返済売,150,1250,150,--,--,--',
    '2026/04/10,8035,特定,信用新規売,100,1300,100,LOT-S1,--,--',
    '2026/04/12,8035,特定,信用返済買,60,1200,60,--,2026/04/10,1300',
  ].join('\n');
  const res4a = runBacktestEngine(csv4a);
  assert.equal(res4a.realizedTrades.length, 4);
  assert.equal(res4a.realizedTrades[0].realizedPnlYen, 4900n);
  assert.equal(res4a.realizedTrades[1].realizedPnlYen, 24800n);
  assert.equal(res4a.realizedTrades[2].realizedPnlYen, 7400n);
  assert.equal(res4a.realizedTrades[3].realizedPnlYen, 5880n);
  assert.equal(res4a.summary.totalRealizedPnlYen, 42980n);
  assert.equal(res4a.meta.openMarginLots, 2);

  const csv4b = [
    '約定日,銘柄コード,口座,取引,数量,約定単価,手数料',
    '2026/04/01,8035,特定,信用新規買,100,1000,100',
    '2026/04/02,8035,特定,信用返済売,300,1200,300',
  ].join('\n');
  const res4b = runBacktestEngine(csv4b);
  assert.equal(res4b.summary.totalRealizedPnlYen, 19800n);
  assert.equal(res4b.anomalies.length, 1);
  assert.equal(res4b.anomalies[0].code, 'INSUFFICIENT_MARGIN_LOT');
  assert.equal(res4b.anomalies[0].unmatchedQtyScaled, 200n * SCALE);
  console.log('[PASS] TEST 4: 信用複数ロット部分返済・空売り・3段階照合 (42,980円) ＋ 建玉不足時金額重複ゼロ防御 (19,800円)');
}

// TEST 5: Descending CSV chronological restoration
{
  const csv5 = [
    '約定日,銘柄コード,口座,取引,数量,約定単価,手数料',
    '2026/03/15,6758,特定,現物売,200,1100,220',
    '2026/03/01,6758,特定,現物売,100,1200,110',
    '2026/03/01,6758,特定,現物買,200,1050,220',
    '2026/03/01,6758,特定,現物買,100,1000,110',
  ].join('\n');
  const res5 = runBacktestEngine(csv5);
  assert.equal(res5.meta.detectedDescendingOrder, true);
  assert.equal(res5.summary.totalRealizedPnlYen, 29340n);
  console.log('[PASS] TEST 5: 降順CSV順序復元＆同日買付先合算一致 (PnL=29,340円)');
}

// TEST 6: Anomalies, Cross-account boundary, and USD FX basis date drift
{
  const csv6 = [
    '約定日,受渡日,為替基準日,決済方法,銘柄コード,口座,取引,数量,約定単価,手数料,通貨,為替レート,状態',
    '2026/05/01,2026/05/05,2026/05/01,外貨決済,AAPL,特定,現物買,10,150.25,5,USD,150.50,約定済',
    '2026/05/10,2026/05/14,2026/05/10,外貨決済,AAPL,特定,現物売,10,160.00,5,USD,155.00,約定済',
    '2026/05/11,2026/05/15,2026/05/11,外貨決済,AAPL,特定,現物買,5,162.00,0,USD,--,約定済',
    '2026/05/12,2026/05/14,--,円貨決済,7203,特定,現物買,100,2500,100,JPY,1,約定済',
    '2026/05/13,2026/05/15,--,円貨決済,7203,一般,現物買,100,2600,100,JPY,1,約定済',
    '2026/05/14,2026/05/16,--,円貨決済,7203,特定,現物売,--,2700,100,JPY,1,約定済',
    '2026/05/15,2026/05/17,--,円貨決済,7203,特定,現物売,100,2700,100,JPY,1,取消済',
    '2026/05/16,2026/05/18,--,円貨決済,7203,特定,現渡,100,2700,0,JPY,1,約定済',
  ].join('\n');
  const res6 = runBacktestEngine(csv6);
  assert.equal(res6.summary.totalRealizedPnlYen, 20347n);
  const anomCodes = res6.anomalies.map((a) => a.code).sort();
  assert.deepEqual(anomCodes, ['CANCEL_OR_CORRECTION', 'MISSING_FX_RATE', 'MISSING_REQUIRED_VALUE', 'UNSUPPORTED_PHYSICAL_DELIVERY']);
  assert.equal(res6.auditWarnings.filter((w) => w.code === 'FX_BASIS_DATE_DRIFT').length, 2);
  assert.equal(res6.auditWarnings.filter((w) => w.code === 'CROSS_ACCOUNT_SAME_SYMBOL').length, 1);
  console.log('[PASS] TEST 6: 欠損/取消/現渡隔離・特定一般横断検知・米国株USD為替基準日ズレ監査 (AAPL PnL=20,347円)');
}

// TEST 7: Zero external network static audit
{
  const combined = coreSource + '\n' + htmlSource;
  assert.equal(/\b(fetch|XMLHttpRequest|WebSocket|EventSource|sendBeacon)\b/.test(combined), false);
  assert.equal(/https?:\/\//i.test(combined), false);
  console.log('[PASS] TEST 7: 外部通信API・外部CDN参照ゼロ静的監査');
}

// TEST 8: 10,000-row mixed benchmark (Spot + Margin Long/Partial/Short + Foreign USD + Descending + Anomalies)
{
  const header = '約定日,受渡日,為替基準日,決済方法,銘柄コード,口座区分,取引区分,売買区分,数量,約定単価,手数料,消費税,金利,貸株料,通貨,為替レート,状態';
  const ascRows = [];
  const baseMs = Date.UTC(2024, 0, 1);
  const fmt = (ms) => {
    const d = new Date(ms);
    return `${d.getUTCFullYear()}/${String(d.getUTCMonth() + 1).padStart(2, '0')}/${String(d.getUTCDate()).padStart(2, '0')}`;
  };

  for (let b = 0; b < 1000; b++) {
    const td = fmt(baseMs + b * 86400000);
    const sd = fmt(baseMs + (b + 2) * 86400000);
    ascRows.push(`${td},${sd},--,円貨決済,7203,特定,現物,買付,100,2000,100,10,0,0,JPY,1,約定済`);
    ascRows.push(`${td},${sd},--,円貨決済,7203,特定,現物,売付,100,2100,100,10,0,0,JPY,1,約定済`);
    ascRows.push(`${td},${sd},--,円貨決済,9984,特定,信用新規,買付,200,1000,100,10,0,0,JPY,1,約定済`);
    ascRows.push(`${td},${sd},--,円貨決済,9984,特定,信用返済,売付,100,1100,50,5,100,0,JPY,1,約定済`);
    ascRows.push(`${td},${sd},--,円貨決済,9984,特定,信用返済,売付,100,1150,50,5,120,0,JPY,1,約定済`);
    ascRows.push(`${td},${sd},--,円貨決済,6758,特定,信用新規,売付,100,1500,100,10,0,0,JPY,1,約定済`);
    ascRows.push(`${td},${sd},--,円貨決済,6758,特定,信用返済,買付,100,1400,100,10,0,150,JPY,1,約定済`);
    ascRows.push(`${td},${sd},${td},外貨決済,AAPL,特定,現物,買付,10,150.00,2.00,0,0,0,USD,150.25,約定済`);
    ascRows.push(`${td},${sd},${td},外貨決済,AAPL,特定,現物,売付,10,155.00,2.00,0,0,0,USD,152.75,約定済`);
    if (b % 2 === 0) {
      ascRows.push(`${td},${sd},--,円貨決済,7203,特定,現物,売付,100,2100,100,10,0,0,JPY,1,取消済`);
    } else {
      ascRows.push(`${td},${sd},--,円貨決済,7203,特定,現物,売付,--,2100,100,10,0,0,JPY,1,約定済`);
    }
  }

  // Reverse into descending order (10,000 data rows)
  const descCsv = ['約定履歴（10,000行混在ベンチマーク）', header, ...ascRows.reverse()].join('\n');
  const csvBytes = Buffer.from(descCsv, 'utf8');

  const memBefore = process.memoryUsage().heapUsed;
  const t0 = performance.now();
  const benchRes = runBacktestEngine(csvBytes);
  const elapsedMs = performance.now() - t0;
  const memAfter = process.memoryUsage().heapUsed;

  assert.equal(benchRes.meta.totalDataRows, 10000);
  assert.equal(benchRes.meta.detectedDescendingOrder, true);
  assert.equal(benchRes.meta.processedValidRows, 9000);
  assert.equal(benchRes.meta.isolatedRows, 1000);
  assert.equal(benchRes.meta.openSpotPositions, 0);
  assert.equal(benchRes.meta.openMarginLots, 0);
  assert.equal(benchRes.auditWarnings.filter((w) => w.code === 'FX_BASIS_DATE_DRIFT').length, 2000);
  assert.equal(benchRes.summary.totalRealizedPnlYen, 54752000n);

  const rowsPerSec = Math.round(10000 / (elapsedMs / 1000));
  const heapUsedMb = (memAfter / (1024 * 1024)).toFixed(2);
  const heapDeltaMb = ((memAfter - memBefore) / (1024 * 1024)).toFixed(2);
  console.log(
    `[PASS] TEST 8: 10,000行混在ベンチマーク（現物JPY 2,000＋信用JPY 5,000＋外貨USD 2,000＋隔離1,000・降順）\n` +
    `       PnL=54,752,000円(1円厳密一致) | elapsed=${elapsedMs.toFixed(2)}ms | throughput=${rowsPerSec.toLocaleString('en-US')} rows/sec | heapUsed=${heapUsedMb}MB (delta=${heapDeltaMb}MB) | node=${process.version}`
  );
}
console.log('ALL 8 TESTS PASSED (EXIT=0)');
```

### 3.2 検証条件の内訳（TEST 8：10,000行混在データ）

| 内訳カテゴリ | 行数 | 検証内容 |
|---|---|---|
| 国内現物（SBI／楽天形式・JPY） | 2,000行 | 買付＋売却、手数料＋消費税合算、施行令118条総平均法 |
| 国内信用（ロング部分返済＋空売り・JPY） | 5,000行 | 新規買建→50%部分返済×2回（金利控除）、新規売建→買埋返済（貸株料控除） |
| 米国株外貨決済（USD） | 2,000行 | 適用為替レート乗算・円未満切捨・`FX_BASIS_DATE_DRIFT` 監査2,000件検知 |
| 異常・取消隔離行 | 1,000行 | `取消済` 500行＋数量 `"--"` 500行の自動隔離（損益計算へ一切混入させない） |
| **合計（降順CSV入力）** | **10,000行** | 降順復元後の通算実現損益が理論期待値 **54,752,000円** と1円単位一致 |

### 3.3 Node.js 実機検証ログ（一次実測値）

```text
[PASS] TEST 1: CP932実バイト列・UTF-8 BOM・前置メタ行スキップ・RFC4180多行クォート (PnL=19,780円)
[PASS] TEST 2: 列誤認排他防御・楽天2列結合・諸経費二重加算防止 (Long=29,430円 / Short=19,540円)
[PASS] TEST 3: 法定総平均法（施行令118条切上げ: 103,500円）vs 按分切捨（103,443円）・通算損益完全一致 (29,340円)
[PASS] TEST 4: 信用複数ロット部分返済・空売り・3段階照合 (42,980円) ＋ 建玉不足時金額重複ゼロ防御 (19,800円)
[PASS] TEST 5: 降順CSV順序復元＆同日買付先合算一致 (PnL=29,340円)
[PASS] TEST 6: 欠損/取消/現渡隔離・特定一般横断検知・米国株USD為替基準日ズレ監査 (AAPL PnL=20,347円)
[PASS] TEST 7: 外部通信API・外部CDN参照ゼロ静的監査
[PASS] TEST 8: 10,000行混在ベンチマーク（現物JPY 2,000＋信用JPY 5,000＋外貨USD 2,000＋隔離1,000・降順）
       PnL=54,752,000円(1円厳密一致) | elapsed=188.61ms | throughput=53,019 rows/sec | heapUsed=31.78MB (delta=21.16MB) | node=v24.20.0
ALL 8 TESTS PASSED (EXIT=0)
```

---

## 4. 次のアクション：無料診断から実務運用（TradeLens Pro）への2段階ステップ

### ステップ1：まずは手元の証券CSVを30秒で無料診断する（登録不要・ローカル完結）

ご自身のSBI証券・楽天証券CSVに文字化け、前置メタ行、Excel浮動小数点誤差、欠損セルが潜んでいないか、ブラウザ完結の無料ツールで即座にチェックできます。入力データは端末メモリ内のみで処理され、外部サーバーへ送信されません。

* **[証券CSV 文字コード・構造 30秒無料診断ツール](https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html)**：CP932／UTF-8 BOM判別、前置メタ行の位置、クォート崩れや `"--"` 欠損行を30秒で可視化
* **[TradeLens ローカル集計デモ（ブラウザ完結）](https://dev-automation-portfolio.pages.dev/demo_tradelens.html)**：手元のCSVをドラッグ＆ドロップし、整数円演算による損益集計フローをそのまま体感

### ステップ2：記事内OSSコアと TradeLens Pro（買い切り 2,980円）の機能境界とROI比較

本記事で公開したOSSコアは「単一CSVの厳密な整数円計算エンジン」の学習・自社検証に最適です。一方、複数年度・複数証券口座を横断した実務分析や確定申告前の突合監査までを一気に自動化したい場合、買い切り版 **TradeLens Pro（2,980円・追加月額課金なし）** との機能境界は以下の通りです。

| 比較項目 | 本記事内 OSS コア（無料） | TradeLens Pro（買い切り 2,980円） |
|---|---|---|
| CP932／UTF-8 BOM 自動判別・RFC4180パース | 対応 | 対応（複数CSV一括ドロップ＋重複約定自動排除） |
| SBI／楽天 現物・信用 整数円演算（施行令118条準拠） | 対応（単一ファイル単位） | 対応（**複数年・複数口座一括統合**＋年度跨ぎ建玉引継ぎ） |
| 銘柄別・戦略別パフォーマンス分析 | 集計JSONのみ | **銘柄別プロフィットファクター（PF）・最大ドローダウン（DD）・勝率・リスクリワード自動可視化** |
| 確定申告・法人決算 突合用監査出力 | コンソール／簡易JSON | **異常行隔離レポート・口座横断アラート・為替基準日ズレ一覧をCSV/HTML帳票出力** |
| 外部通信ゼロ（オフライン完全動作） | 対応 | 対応（ローカル単一アプリ完結・機密資産データの外部流出ゼロ） |
| 想定工数削減（ROI目安） | 自作カスタマイズ・保守が必要 | 毎年のCSV整形・Excel手作業突合・銘柄別検証にかかる**年間十数時間の工数削減**（買い切り2,980円で初年度回収） |

* **[BOOTH で TradeLens Pro（2,980円）を今すぐ入手する](https://pepesoft.booth.pm/items/9356809)**
* **[note で TradeLens Pro（2,980円）の詳細確認・購入へ進む](https://note.com/real_alpaca3176/n/n01cb041edbe5)**

---

## おわりに

証券CSVの集計は「一見すると単純な四則演算」に見えますが、実戦投入すると **CP932実バイト・前置メタ行・列名の部分一致衝突・楽天2列分離・諸経費二重加算・施行令118条切上げ・信用複数ロット返済と建玉不足・外貨為替基準日ズレ** という8つの地雷が連鎖します。

まずは本記事のテストハーネスと無料診断ツールで手元のCSV品質を確認し、複数年・複数口座の本格的な検証・確定申告突合を時短したい段階で TradeLens Pro を導入する構成が、開発者・専業投資家・マイクロ法人にとって最も低リスクかつ費用対効果の高い運用ルートです。
