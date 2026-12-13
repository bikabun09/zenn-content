---
title: "証券CSVをブラウザ単体・誤差ゼロで集計する設計：CP932判定・同日信用日計り・法定総平均法BigIntエンジン"
emoji: "📊"
type: "tech"
topics: ["javascript", "nodejs", "csv", "bigint", "fintech"]
published: true
---

:::message
**免責事項（必読）**
本記事は、過去の証券取引履歴CSV（SBI証券・楽天証券等）をローカル環境で文字化けなくパースし、整数演算で集計・検証するためのソフトウェア設計解説です。特定の金融商品の売買推奨・投資助言・将来の利益保証を行うものではありません。また、税理士法上の税務代理・税務書類作成・個別具体的な税務判断を提供するものではありません。確定申告や法人決算の最終判断は、証券会社発行の年間取引報告書・国税庁の一次資料および顧問税理士にご確認ください。
:::

## 1. なぜ証券CSVの「Excel集計・雑なパーサ」は実務で破綻するのか

SBI証券や楽天証券からダウンロードできる約定履歴CSVをそのままExcelで開いたり、簡易な `split(',')` や JavaScript の `Number`（IEEE 754倍精度浮動小数点）で集計したりすると、年間取引報告書との突合段階でほぼ確実に数円〜数万円のズレやエラーが発生します。

実務で個人投資家・開発者・マイクロ法人（資産管理会社）が突き当たる壁は、突き詰めると次の **5つの構造的バグ** に集約されます。

1. **CP932（Shift_JIS）とUTF-8 BOMの混在・前置メタ行・RFC 4180破綻**
   証券CSVは冒頭に「対象期間」「抽出条件」などのメタ情報行が数行入り、文字コードは CP932（Shift_JIS）と UTF-8（BOM付き/なし）が口座・商品種別ごとに混在します。さらに銘柄名や備考にクォート内カンマ・改行が含まれると `line.split(',')` は即座に列ズレを起こします。
2. **降順CSVの単純 `reverse()` による「同日内時系列の逆転」**
   SBI証券・楽天証券のCSVは「新しい日付が上（日付降順）」で出力されるのが標準ですが、**同一日付内の複数約定は「上から下へ時系列（朝→昼→引け）」で並ぶケースと逆順で並ぶケースが混在**します。配列全体を安易に `trades.reverse()` すると、日付降順・同日内昇順のCSVで「午前の信用新規建 → 午後の信用返済」の順序が逆転し、返済が先頭に回って「該当建玉なし」の誤エラーや別建玉の誤消込を引き起こします。
3. **「総平均法に準ずる方法」の1円未満切り上げ（所得税法施行令第118条）との乖離**
   単純な総原価の比例配分切捨（管理会計ベース）で計算すると、特定口座の法定計算ルールである **「1株あたり平均取得単価の1円未満切り上げ」** と数円〜数百円単位でズレが生じ、年間取引報告書と1円単位で突合できません。
4. **米国株の小数株（端株・DRIP）と高精度小数（為替・外貨単価）の丸め誤差**
   数量を整数限定（`/^\d+$/`）にすると、米国株の小数株売買や配当再投資（DRIP：`1.2345` 株など）が全件弾かれます。また為替レートや外貨単価（小数第4〜6位）を `Number` で乗算したり無警告で切り捨てたりすると、円換算で丸め誤差が蓄積します。
5. **特定/一般口座の混在・信用建玉の曖昧照合・欠損/取消行の黙殺**
   特定口座と一般口座の取得単価を合算してしまうミス、信用返済時に「建日」と「建単価」の片方一致だけで誤消込するバグ、`"—"` や取消行・現引行を0円扱いで通過させてしまう欠陥は、バックテストと税務突合の双方を破壊します。

本記事では、これら5つの課題を **外部通信ゼロ（`fetch`/XHR/外部CDN一切不使用）の単一JavaScriptエンジン＋オフラインHTML実行器** として解決するアーキテクチャを設計し、Node.js 上での10,000行ベンチマークと1円単位アサーションで実証します。

---

## 2. アーキテクチャ全体像（完全ローカル・5段階パイプライン）

証券CSVには氏名・口座区分・全資産の取引履歴という最高機密の個人情報が含まれます。したがって、**CSVのバイト列を一度も外部サーバーへ送信せず、ローカルメモリ内で完結処理する設計**が大前提です。

処理は以下の5段階パイプラインに分離します。

1. **Byte Decoder（実バイト自動判別）**
   `Uint8Array` の先頭3バイト（`0xEF 0xBB 0xBF`）で UTF-8 BOM を判定し、なければ `TextDecoder('utf-8', { fatal: true })` で厳格検証。不正UTF-8バイト列を検知した時点で `TextDecoder('shift_jis')`（CP932互換）へ自動フォールバックします。
2. **RFC 4180 Scanner & Preamble Skipper**
   クォート内のカンマ・エスケープ二重引用符（`""`）・セル内改行（`\r\n`）を状態機械で正確にパースし、ヘッダ候補キーワード（`約定日`・`銘柄`・`数量`・`単価`等）が3つ以上揃う行をヘッダとして自動特定し、前置メタ行を安全にスキップします。
3. **Normalizer & Quarantine Filter（多列正規化＆異常行隔離）**
   SBI/楽天の国内株・米国株（単一列 `米国株式現物買` や二列結合 `取引区分+売買区分`、現地/国内複合手数料列）を統一スキーマへ正規化します。`"—"` 等の欠損数値、取消・訂正行、現引・現渡行は集計へ混ぜず、`quarantine`（隔離監査ログ）へ行番号・理由コード付きで分離します。
4. **3-Tier Chronological Resolver（降順CSV同日内時系列解決）**
   配列全体の単純反転を廃止し、①時刻列優先ソート → ②日付バケット昇順化 → ③時刻欠落時の非破壊Dry-Run因果整合スコア判定（建玉不足・売越の最小化）により、日付降順・同日内昇順／降順のどちらのCSVでも信用日計りを破綻させません。
5. **Zero-Float BigInt Accounting Engine（法定総平均法＆信用STRICT照合）**
   数量・単価・為替・外貨手数料をすべて $10^6$ スケールの `BigInt` で表現し、外貨換算は $10^{18}$ 中間精度で演算します。現物は所得税法施行令第118条の「1株単価1円未満切り上げ」を標準搭載し、信用は `openDate` と `openPrice` の厳密AND照合で部分返済・空売りを1円単位で確定させます。

---

## 3. 実務エッジケースの厳密設計

### 3.1 降順CSVにおける「同日内時系列」を壊さない3層解決ロジック

多くの自作ツールが踏む最大の罠が「1行目の日付が最終行より新しいから `rows.reverse()` する」という実装です。

たとえば、SBI/楽天の降順CSVで以下の順に行が並んでいたとします（日付は降順、同日内は昇順）。

| CSV行 | 約定日 | 取引 | 数量 | 単価 | 建日 / 建単価 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1行目 | 2026/05/12 | 信用新規買 | 200 | 8,000 | — |
| 2行目 | 2026/05/12 | 信用返済売 | 200 | 8,150 | 2026/05/12 / 8,000 |
| 3行目 | 2026/05/11 | 現物買 | 100 | 900 | — |

ここで配列全体を `reverse()` すると、2026/05/12 の順番が **「2行目（返済売）→ 1行目（新規買）」** に逆転します。結果として返済時点で建玉が存在せず、正当な日計り取引がエラー隔離されます。

本設計では、まず日付キーでバケット化して日付のみを昇順化します。その上で同一日付内に複数行がある場合は、以下の3層ルールで解決します。

* **Tier 1（時刻列あり）**: `約定日時` または `約定時刻` が全行に揃っていれば、時刻昇順で一意確定。
* **Tier 2（明示モード指定）**: 呼び出し側が `DATE_DESC_INTRADAY_ASC` や `REVERSE_ALL` を指定した場合はそれに従う。
* **Tier 3（`AUTO` 非破壊Dry-Run因果整合判定）**: 時刻がない同日複数行について、前日終了時点の現物残高・信用建玉を複製し、**候補A（ファイル記載順維持）** と **候補B（同日内反転）** を仮想実行して因果違反件数（現物売越・信用建玉不一致）を比較します。違反が少ない方を自動採用し、同点（例：同日に買付のみ2件）の場合は記載順維持を既定とします。

### 3.2 法定「総平均法に準ずる方法」（所得税法施行令第118条）と管理会計の1円差

日本の特定口座における現物株式の取得費計算（所得税法施行令第118条）は、単純な比例配分ではありません。**「取得の都度（同日複数買付は合算）、総取得価額を総株数で割り、1株あたり平均取得単価の1円未満を切り上げる」** という法定端数処理が行われます。

具体例（銘柄 `7203`・特定口座の5約定）で両者の差を確認します。

1. `2026/04/01` 現物買 100株 @ 1,000円（手数料50円）＋ 同日 現物買 200株 @ 1,000円（手数料50円）
   * 同日買付合算: 300株、支出合計 `300,100円`
   * **法定単価 (`STATUTORY_CEIL`)**: `ceil(300,100 / 300) = 1,001円/株`（繰越評価額 `300,300円`）
2. `2026/04/10` 現物売 100株 @ 1,200円（手数料100円 → 受取 `119,900円`）
   * **法定 (`STATUTORY_CEIL`)**: 取得費 `1,001 × 100 = 100,100円` → 実現損益 **`19,800円`**（残200株の繰越評価額 `200,200円`）
   * 参考 (`PROPORTIONAL_FLOOR`): 取得費 `floor(300,100 × 100 / 300) = 100,033円` → 実現損益 `19,867円`
3. `2026/04/20` 現物買 200株 @ 1,100円（手数料150円 → 支出 `220,150円`）
   * **法定 (`STATUTORY_CEIL`)**: `(200,200 + 220,150) / 400 = 420,350 / 400 = 1,050.875` → 切上げ **`1,051円/株`**（繰越評価額 `420,400円`）
4. `2026/05/01` 現物売 400株 @ 1,150円（手数料200円 → 受取 `459,800円`）
   * **法定 (`STATUTORY_CEIL`)**: 取得費 `1,051 × 400 = 420,400円` → 実現損益 **`39,400円`**
   * 参考 (`PROPORTIONAL_FLOOR`): 取得費 `420,217円` → 実現損益 `39,583円`

わずか5約定でも、合計実現損益は **法定 `59,200円` 対 比例切捨 `59,450円`（差額250円）** となります。本エンジンでは `STATUTORY_CEIL` を標準とし、バックテスト用途向けに `PROPORTIONAL_FLOOR` へも切替可能にしています。

### 3.3 特定/一般口座・米国株外貨決済（為替換算基準日ズレ）の実務境界設計

実務で最も事故が多いのが口座区分と外貨決済の境界です。本エンジンでは以下を明示的なデータモデル境界として強制します。

| 境界テーマ | 実務上の罠 | 本エンジンでの設計解 |
| :--- | :--- | :--- |
| **特定口座 vs 一般口座 vs NISA** | 同一銘柄でも口座区分が違えば取得単価・損益通算枠は別計算。 | ポジションキーを `${accountType}::${symbol}` に分離。特定と一般で単価は絶対に混ざらない。 |
| **米国株の小数株・DRIP** | `0.5` 株や `1.2345` 株が整数パーサで落ちる。 | 数量を $10^6$ 固定小数点 `BigInt` 化。国内整数株と米国端株を同一エンジンで無誤差処理。 |
| **小数第5〜7位の為替・単価** | `slice(0, 4)` の無警告切捨てや `Number` 乗算で円換算がズレる。 | 単価・為替・外貨手数料を $10^6$ `BigInt` 化し、最終円換算まで $10^{18}$ 精度を維持。7桁超過時はHalf-Up丸め＋`PRECISION_ROUNDED`監査ログ出力。 |
| **外貨決済の為替基準日ズレ** | 米国株の株式譲渡損益（約定日基準のTTM/TTS/TTB換算）と、外貨のまま保有・後日円転する際の為替差損益（雑所得）は基準日と所得区分が異なる。 | `currency !== 'JPY'` かつ `settlementDate !== tradeDate` の約定に `fxDateGap: true` フラグと `FX_DATE_BASIS_WARNING` 監査ログを付与し、外貨建譲渡損益と雑所得（為替差損益）の境界を可視化。 |

---

## 4. 外部通信ゼロ・単一JSコアエンジン完全実装

以下のコードは外部パッケージ・外部通信を一切使わない純粋な ES Module です（Node.js 18+ およびモダンブラウザの双方でそのまま動作します）。

```js
// === TRADELENS_CORE_START ===
export const QTY_SCALE = 1_000_000n;
export const PRICE_SCALE = 1_000_000n;
export const FX_SCALE = 1_000_000n;
export const SCALE_12 = 1_000_000_000_000n;
export const SCALE_18 = 1_000_000_000_000_000_000n;

export function ceilDiv(n, d) {
  if (d <= 0n) throw new RangeError('Denominator must be positive');
  if (n === 0n) return 0n;
  if (n > 0n) return (n + d - 1n) / d;
  return -((-n) / d);
}

export function divFloor(n, d) {
  if (d <= 0n) throw new RangeError('Denominator must be positive');
  if (n >= 0n) return n / d;
  return -((-n + d - 1n) / d);
}

export function divRoundHalfUp(n, d) {
  if (d <= 0n) throw new RangeError('Denominator must be positive');
  if (n === 0n) return 0n;
  const neg = n < 0n;
  const absN = neg ? -n : n;
  const q = (absN * 2n + d) / (2n * d);
  return neg ? -q : q;
}

export function divByPolicy(n, d, policy = 'FLOOR') {
  if (policy === 'HALF_UP') return divRoundHalfUp(n, d);
  if (policy === 'CEIL') return ceilDiv(n, d);
  return divFloor(n, d);
}

export function formatScaledBigInt(val, scaleDigits = 6) {
  const neg = val < 0n;
  const absStr = (neg ? -val : val).toString().padStart(scaleDigits + 1, '0');
  const intPart = absStr.slice(0, absStr.length - scaleDigits);
  const fracPart = absStr.slice(absStr.length - scaleDigits).replace(/0+$/, '');
  return (neg ? '-' : '') + (fracPart ? `${intPart}.${fracPart}` : intPart);
}

/**
 * 1. 実バイト列からの文字コード自動判別デコーダ（UTF-8 BOM / UTF-8 / CP932(Shift_JIS)）
 */
export function decodeCsvBytes(input) {
  if (typeof input === 'string') {
    const clean = input.charCodeAt(0) === 0xfeff ? input.slice(1) : input;
    return { text: clean, encoding: input.charCodeAt(0) === 0xfeff ? 'utf-8-bom' : 'utf-8' };
  }
  const bytes = input instanceof Uint8Array ? input : new Uint8Array(input);
  if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
    const text = new TextDecoder('utf-8', { fatal: true }).decode(bytes.subarray(3));
    return { text, encoding: 'utf-8-bom' };
  }
  try {
    const text = new TextDecoder('utf-8', { fatal: true }).decode(bytes);
    return { text, encoding: 'utf-8' };
  } catch {
    const text = new TextDecoder('shift_jis', { fatal: false }).decode(bytes);
    return { text, encoding: 'shift_jis' };
  }
}

/**
 * 2. RFC 4180 準拠ステートマシンパーサ（クォート内カンマ・改行・エスケープ完全対応）
 */
export function parseRfc4180Csv(text) {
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
        if (ch === '\n') lineNo++;
        field += ch;
      }
    } else if (ch === '"' && field.length === 0) {
      inQuotes = true;
    } else if (ch === ',') {
      row.push(field);
      field = '';
    } else if (ch === '\r' || ch === '\n') {
      if (ch === '\r' && text[i + 1] === '\n') i++;
      row.push(field);
      field = '';
      if (!(row.length === 1 && row[0].trim() === '')) {
        rows.push({ lineNo: rowStartLine, cells: row });
      }
      row = [];
      lineNo++;
      rowStartLine = lineNo;
    } else {
      field += ch;
    }
  }
  if (field.length > 0 || row.length > 0) {
    row.push(field);
    if (!(row.length === 1 && row[0].trim() === '')) {
      rows.push({ lineNo: rowStartLine, cells: row });
    }
  }
  return rows;
}

/**
 * 3. 無警告切捨て排除・固定小数点BigIntパーサ（超過桁はHalf-Up丸め＋監査記録）
 */
export function parseFixedDecimalBigInt(raw, scaleDigits, ctx = null) {
  if (raw === null || raw === undefined) return { ok: false, reason: 'MISSING_VALUE' };
  const cleaned = String(raw)
    .replace(/[\u3000\s,]/g, '')
    .replace(/^[¥￥$＄]/, '')
    .replace(/(円|株|USD|JPY)$/i, '');

  if (cleaned === '' || /^[-－ー―]+$/.test(cleaned) || /^N\/?A$/i.test(cleaned)) {
    return { ok: false, reason: 'MISSING_VALUE' };
  }
  const m = /^([+-]?)(?:(\d+)(?:\.(\d*))?|\.(\d+))$/.exec(cleaned);
  if (!m) return { ok: false, reason: 'INVALID_NUMERIC_FIELD' };

  const sign = m[1] === '-' ? -1n : 1n;
  const intPart = m[2] || '0';
  const fracPart = m[3] !== undefined ? m[3] : (m[4] || '');
  let absVal;
  let rounded = false;

  if (fracPart.length <= scaleDigits) {
    absVal = BigInt(intPart + fracPart.padEnd(scaleDigits, '0'));
  } else {
    const kept = fracPart.slice(0, scaleDigits);
    const nextDigit = Number(fracPart[scaleDigits]);
    absVal = BigInt(intPart + kept) + (nextDigit >= 5 ? 1n : 0n);
    rounded = true;
  }

  const value = absVal === 0n ? 0n : sign * absVal;
  if (rounded && ctx && ctx.auditLogs && ctx.auditLogs.length < (ctx.maxAuditEntries || 500)) {
    ctx.auditLogs.push({
      code: 'PRECISION_ROUNDED',
      rowNo: ctx.rowNo,
      field: ctx.field,
      raw: String(raw),
      scaleDigits,
      roundedValue: formatScaledBigInt(value, scaleDigits),
    });
  }
  return { ok: true, value, rounded };
}

function parseOptionalNonNegativeBigInt(raw, scaleDigits, ctx) {
  const res = parseFixedDecimalBigInt(raw, scaleDigits, ctx);
  if (!res.ok) {
    return res.reason === 'MISSING_VALUE' ? { ok: true, value: 0n } : res;
  }
  if (res.value < 0n) return { ok: false, reason: 'NEGATIVE_NOT_ALLOWED' };
  return res;
}

function parseDateAndTime(dateRaw, timeRaw = '') {
  const combined = `${String(dateRaw || '').trim()} ${String(timeRaw || '').trim()}`.trim();
  const dm = /(\d{4})[\/\-](\d{1,2})[\/\-](\d{1,2})/.exec(combined);
  if (!dm) return { ok: false, date: null, timeMs: null };
  const date = `${dm[1]}-${dm[2].padStart(2, '0')}-${dm[3].padStart(2, '0')}`;
  const tm = /(\d{1,2}):(\d{2})(?::(\d{2})(?:\.(\d{1,3}))?)?/.exec(combined);
  let timeMs = null;
  if (tm) {
    const h = Number(tm[1]);
    const min = Number(tm[2]);
    const s = Number(tm[3] || 0);
    const ms = Number((tm[4] || '0').padEnd(3, '0'));
    timeMs = ((h * 60 + min) * 60 + s) * 1000 + ms;
  }
  return { ok: true, date, timeMs };
}

function normalizeHeader(h) {
  return String(h || '')
    .replace(/[\u3000\s]/g, '')
    .replace(/[（［\[]/g, '(')
    .replace(/[）］\]]/g, ')');
}

const HEADER_DETECT_KEYWORDS = [
  '約定日', '約定日時', '取引日', '国内約定日',
  '銘柄コード', '銘柄名', 'ティッカー', '銘柄',
  '取引', '取引区分', '売買区分', '数量', '約定数量', '単価', '約定単価',
];

function findHeaderRowIndex(rows) {
  const limit = Math.min(rows.length, 40);
  for (let i = 0; i < limit; i++) {
    const normCells = rows[i].cells.map(normalizeHeader);
    let hits = 0;
    for (const kw of HEADER_DETECT_KEYWORDS) {
      if (normCells.some((c) => c === kw || c.startsWith(kw + '('))) hits++;
    }
    if (hits >= 3) return i;
  }
  return -1;
}

function mapColumns(headerCells) {
  const norm = headerCells.map(normalizeHeader);
  const findOne = (aliases) => {
    for (const a of aliases) {
      const idx = norm.findIndex((c) => c === a || c.startsWith(a + '('));
      if (idx !== -1) return idx;
    }
    return -1;
  };
  const findAll = (aliases) => {
    const out = [];
    norm.forEach((c, idx) => {
      if (aliases.some((a) => c === a || c.startsWith(a + '('))) out.push(idx);
    });
    return out;
  };

  return {
    tradeDate: findOne(['約定日時', '国内約定日', '約定日', '取引日', '現地約定日']),
    tradeTime: findOne(['約定時刻', '取引時刻', '時刻']),
    settlementDate: findOne(['受渡日', '決済日']),
    symbol: findOne(['銘柄コード', 'ティッカー', '銘柄コード/ティッカー', 'コード', '銘柄']),
    name: findOne(['銘柄名', '銘柄']),
    accountType: findOne(['預り区分', '口座区分', '口座', '預り']),
    txType: findOne(['取引', '取引区分', '売買区分', '売買']),
    sideType: findOne(['売買区分', '売買', '信用区分']),
    qty: findOne(['約定数量', '数量', '株数', '約定株数']),
    price: findOne(['約定単価', '単価', '約定価格']),
    currency: findOne(['決済通貨', '通貨', '決済方法']),
    fxRate: findOne(['適用為替レート', '為替レート', '為替']),
    openDate: findOne(['建日', '新規建日', '建玉日']),
    openPrice: findOne(['建単価', '新規建単価', '建値']),
    localFees: findAll(['現地手数料', '現地税金', '現地諸費用']),
    domesticFees: findAll(['手数料', '国内手数料', '手数料/諸経費等', '税金', '税金等', '消費税', '国内消費税']),
    marginExpenses: findAll(['諸経費', '諸費用', '金利', '貸株料', '管理費', '逆日歩', '名義書換料']),
    remarks: findOne(['備考', '状態', 'ステータス', '訂正/取消']),
  };
}

function normalizeAccountType(raw) {
  const s = String(raw || '').trim();
  if (/特定/.test(s)) return 'SPECIFIC';
  if (/一般/.test(s)) return 'GENERAL';
  if (/NISA|ニーサ/i.test(s)) return 'NISA';
  return s || 'SPECIFIC';
}

function normalizeCurrency(raw, symbol, hasFxRate) {
  const s = String(raw || '').trim();
  if (/USD|米ドル|外貨/i.test(s)) return 'USD';
  if (/JPY|円貨|日本円|^円$/i.test(s)) return 'JPY';
  if (hasFxRate && /^[A-Z]{1,6}(?:\.[A-Z])?$/.test(symbol)) return 'USD';
  return 'JPY';
}

function classifyTradeAction(txText, sideText, remarksText) {
  const all = `${txText} ${sideText} ${remarksText}`;
  if (/取消|訂正|キャンセル|CANCEL|CORRECTION/i.test(all)) {
    return { ok: false, reason: 'CANCELLED_OR_CORRECTION_ROW' };
  }
  if (/現引|現渡|品受|品渡/.test(all)) {
    return { ok: false, reason: 'DELIVERY_ACTION_REQUIRES_MANUAL_LINK' };
  }
  const combined = `${txText}${sideText === txText ? '' : sideText}`.replace(/[\u3000\s]/g, '');
  if (/信用.*(新規買|買建)|^(制度|一般)?新規買$/.test(combined)) return { ok: true, action: 'MARGIN_OPEN_LONG' };
  if (/信用.*(返済売|売埋)|^(制度|一般)?返済売$/.test(combined)) return { ok: true, action: 'MARGIN_CLOSE_LONG' };
  if (/信用.*(新規売|売建)|^(制度|一般)?新規売$/.test(combined)) return { ok: true, action: 'MARGIN_OPEN_SHORT' };
  if (/信用.*(返済買|買埋)|^(制度|一般)?返済買$/.test(combined)) return { ok: true, action: 'MARGIN_CLOSE_SHORT' };
  if (/現物買|米国株.*買|買付|配当再投資|DRIP|^BUY$/i.test(combined)) return { ok: true, action: 'SPOT_BUY' };
  if (/現物売|米国株.*売|売却|^SELL$/i.test(combined)) return { ok: true, action: 'SPOT_SELL' };
  return { ok: false, reason: 'UNSUPPORTED_TRADE_TYPE' };
}

/**
 * 4. 降順CSVにおける3層同日内時系列解決（非破壊Dry-Run因果整合スコア）
 */
function cloneSimState(state) {
  const spotQty = new Map(state.spotQty);
  const marginLots = new Map();
  for (const [k, lots] of state.marginLots.entries()) {
    marginLots.set(k, lots.map((l) => ({ ...l })));
  }
  return { spotQty, marginLots };
}

function simulateTradesOnState(trades, state) {
  let violations = 0;
  for (const t of trades) {
    if (t.action === 'SPOT_BUY') {
      const k = `${t.accountType}::${t.symbol}`;
      state.spotQty.set(k, (state.spotQty.get(k) || 0n) + t.qtyUnits);
    } else if (t.action === 'SPOT_SELL') {
      const k = `${t.accountType}::${t.symbol}`;
      const cur = state.spotQty.get(k) || 0n;
      if (cur < t.qtyUnits) {
        violations++;
      } else {
        state.spotQty.set(k, cur - t.qtyUnits);
      }
    } else if (t.action === 'MARGIN_OPEN_LONG' || t.action === 'MARGIN_OPEN_SHORT') {
      const side = t.action === 'MARGIN_OPEN_LONG' ? 'LONG' : 'SHORT';
      const k = `${t.accountType}::${t.symbol}::${side}`;
      const list = state.marginLots.get(k) || [];
      list.push({ openDate: t.tradeDate, openPriceMicros: t.priceMicros, remainingQtyUnits: t.qtyUnits });
      state.marginLots.set(k, list);
    } else if (t.action === 'MARGIN_CLOSE_LONG' || t.action === 'MARGIN_CLOSE_SHORT') {
      const side = t.action === 'MARGIN_CLOSE_LONG' ? 'LONG' : 'SHORT';
      const k = `${t.accountType}::${t.symbol}::${side}`;
      const list = state.marginLots.get(k) || [];
      const matches = list.filter((l) => {
        if (l.remainingQtyUnits <= 0n) return false;
        if (t.openDate && t.openPriceMicros !== null) {
          return l.openDate === t.openDate && l.openPriceMicros === t.openPriceMicros;
        }
        if (t.openDate) return l.openDate === t.openDate;
        if (t.openPriceMicros !== null) return l.openPriceMicros === t.openPriceMicros;
        return true;
      });
      let avail = 0n;
      for (const m of matches) avail += m.remainingQtyUnits;
      if (avail < t.qtyUnits) {
        violations++;
      } else {
        let need = t.qtyUnits;
        for (const m of matches) {
          if (need === 0n) break;
          const take = m.remainingQtyUnits < need ? m.remainingQtyUnits : need;
          m.remainingQtyUnits -= take;
          need -= take;
        }
      }
    }
  }
  return violations;
}

export function resolveTradeOrder(trades, options = {}, auditLogs = []) {
  const orderMode = options.orderMode || 'AUTO';
  const tieBreak = options.intraDayTieBreak || 'FILE_ASC';
  const maxAuditEntries = options.maxAuditEntries || 500;

  const buckets = new Map();
  for (const t of trades) {
    if (!buckets.has(t.tradeDate)) buckets.set(t.tradeDate, []);
    buckets.get(t.tradeDate).push(t);
  }
  const sortedDates = [...buckets.keys()].sort();
  const simState = { spotQty: new Map(), marginLots: new Map() };
  const ordered = [];

  for (const dateStr of sortedDates) {
    const dayTrades = buckets.get(dateStr);
    let chosen;

    if (dayTrades.length === 1) {
      chosen = dayTrades;
      simulateTradesOnState(chosen, simState);
    } else if (dayTrades.every((t) => t.timeMs !== null)) {
      chosen = [...dayTrades].sort((a, b) => (a.timeMs - b.timeMs) || (a.fileRowIndex - b.fileRowIndex));
      simulateTradesOnState(chosen, simState);
    } else if (orderMode === 'CHRONOLOGICAL' || orderMode === 'DATE_DESC_INTRADAY_ASC') {
      chosen = dayTrades;
      simulateTradesOnState(chosen, simState);
    } else if (orderMode === 'REVERSE_ALL') {
      chosen = [...dayTrades].reverse();
      simulateTradesOnState(chosen, simState);
    } else {
      const candA = dayTrades;
      const candB = [...dayTrades].reverse();
      const stateA = cloneSimState(simState);
      const stateB = cloneSimState(simState);
      const vA = simulateTradesOnState(candA, stateA);
      const vB = simulateTradesOnState(candB, stateB);

      let decision;
      if (vA < vB) {
        chosen = candA;
        Object.assign(simState, stateA);
        decision = 'KEEP_FILE_ORDER';
      } else if (vB < vA) {
        chosen = candB;
        Object.assign(simState, stateB);
        decision = 'REVERSE_INTRADAY';
      } else if (tieBreak === 'FILE_DESC') {
        chosen = candB;
        Object.assign(simState, stateB);
        decision = 'TIE_FILE_DESC';
      } else {
        chosen = candA;
        Object.assign(simState, stateA);
        decision = 'TIE_FILE_ASC';
      }
      if (vA !== vB && auditLogs.length < maxAuditEntries) {
        auditLogs.push({
          code: 'INTRADAY_ORDER_RESOLVED',
          tradeDate: dateStr,
          decision,
          violationsKeep: vA,
          violationsReverse: vB,
          rowCount: dayTrades.length,
        });
      }
    }
    for (const t of chosen) ordered.push(t);
  }
  return ordered;
}

/**
 * 5. メイン集計エンジン（法定総平均法・整数円演算・信用STRICT照合・米国株対応）
 */
export function processBrokerCsv(inputBytesOrString, options = {}) {
  const costMethod = options.costMethod || 'STATUTORY_CEIL';
  const marginMatchMode = options.marginMatchMode || 'STRICT';
  const fxRounding = options.fxRounding || 'FLOOR';
  const sameDayBuyAggregation = options.sameDayBuyAggregation !== false;
  const maxAuditEntries = options.maxAuditEntries || 500;

  const { text, encoding } = decodeCsvBytes(inputBytesOrString);
  const rawRows = parseRfc4180Csv(text);
  const headerIdx = findHeaderRowIndex(rawRows);
  if (headerIdx === -1) {
    throw new Error('CSVヘッダ行を検出できませんでした（約定日・銘柄・数量・単価列が必要です）');
  }

  const col = mapColumns(rawRows[headerIdx].cells);
  const quarantine = [];
  const auditLogs = [];
  const parsedTrades = [];
  let fxDateGapCount = 0;

  const getCell = (cells, idx) => (idx >= 0 && idx < cells.length ? cells[idx] : '');
  const sumColumns = (cells, indices, scaleDigits, rowNo, fieldLabel) => {
    let total = 0n;
    for (const idx of indices) {
      const r = parseOptionalNonNegativeBigInt(getCell(cells, idx), scaleDigits, {
        auditLogs, maxAuditEntries, rowNo, field: fieldLabel,
      });
      if (!r.ok) return r;
      total += r.value;
    }
    return { ok: true, value: total };
  };

  for (let i = headerIdx + 1; i < rawRows.length; i++) {
    const { lineNo, cells } = rawRows[i];
    const txRaw = getCell(cells, col.txType).trim();
    const sideRaw = col.sideType >= 0 && col.sideType !== col.txType ? getCell(cells, col.sideType).trim() : '';
    const remarksRaw = getCell(cells, col.remarks).trim();

    const act = classifyTradeAction(txRaw, sideRaw, remarksRaw);
    if (!act.ok) {
      quarantine.push({ rowNo: lineNo, reasonCode: act.reason, rawCells: cells });
      continue;
    }

    const dt = parseDateAndTime(getCell(cells, col.tradeDate), getCell(cells, col.tradeTime));
    if (!dt.ok) {
      quarantine.push({ rowNo: lineNo, reasonCode: 'INVALID_TRADE_DATE', rawCells: cells });
      continue;
    }
    const setDt = parseDateAndTime(getCell(cells, col.settlementDate));
    const settlementDate = setDt.ok ? setDt.date : dt.date;

    const symbol = getCell(cells, col.symbol).trim();
    if (!symbol) {
      quarantine.push({ rowNo: lineNo, reasonCode: 'MISSING_SYMBOL', rawCells: cells });
      continue;
    }

    const qtyRes = parseFixedDecimalBigInt(getCell(cells, col.qty), 6, {
      auditLogs, maxAuditEntries, rowNo: lineNo, field: 'qty',
    });
    const priceRes = parseFixedDecimalBigInt(getCell(cells, col.price), 6, {
      auditLogs, maxAuditEntries, rowNo: lineNo, field: 'price',
    });
    if (!qtyRes.ok || qtyRes.value <= 0n || !priceRes.ok || priceRes.value <= 0n) {
      quarantine.push({ rowNo: lineNo, reasonCode: 'INVALID_NUMERIC_FIELD', rawCells: cells });
      continue;
    }

    const fxRaw = getCell(cells, col.fxRate).trim();
    let fxMicros = 0n;
    let hasFxRate = false;
    if (fxRaw && !/^[-－ー―]+$/.test(fxRaw)) {
      const fxRes = parseFixedDecimalBigInt(fxRaw, 6, {
        auditLogs, maxAuditEntries, rowNo: lineNo, field: 'fxRate',
      });
      if (!fxRes.ok || fxRes.value <= 0n) {
        quarantine.push({ rowNo: lineNo, reasonCode: 'INVALID_FX_RATE', rawCells: cells });
        continue;
      }
      fxMicros = fxRes.value;
      hasFxRate = true;
    }

    const currency = normalizeCurrency(getCell(cells, col.currency), symbol, hasFxRate);
    if (currency !== 'JPY' && fxMicros <= 0n) {
      quarantine.push({ rowNo: lineNo, reasonCode: 'MISSING_FX_RATE', rawCells: cells });
      continue;
    }

    const localFeeRes = sumColumns(cells, col.localFees, 6, lineNo, 'localFee');
    const domFeeRes = sumColumns(cells, col.domesticFees, 0, lineNo, 'domesticFee');
    const marginExpRes = sumColumns(cells, col.marginExpenses, 0, lineNo, 'marginExpense');
    if (!localFeeRes.ok || !domFeeRes.ok || !marginExpRes.ok) {
      quarantine.push({ rowNo: lineNo, reasonCode: 'INVALID_FEE_FIELD', rawCells: cells });
      continue;
    }

    const openDtRaw = getCell(cells, col.openDate).trim();
    const openDt = openDtRaw && !/^[-－ー―]+$/.test(openDtRaw) ? parseDateAndTime(openDtRaw) : { ok: false, date: null };
    const openPrRaw = getCell(cells, col.openPrice).trim();
    let openPriceMicros = null;
    if (openPrRaw && !/^[-－ー―]+$/.test(openPrRaw)) {
      const opRes = parseFixedDecimalBigInt(openPrRaw, 6, {
        auditLogs, maxAuditEntries, rowNo: lineNo, field: 'openPrice',
      });
      if (!opRes.ok || opRes.value <= 0n) {
        quarantine.push({ rowNo: lineNo, reasonCode: 'INVALID_OPEN_PRICE', rawCells: cells });
        continue;
      }
      openPriceMicros = opRes.value;
    }

    const fxDateGap = currency !== 'JPY' && settlementDate !== dt.date;
    if (fxDateGap) {
      fxDateGapCount++;
      if (auditLogs.length < maxAuditEntries) {
        auditLogs.push({
          code: 'FX_DATE_BASIS_WARNING',
          rowNo: lineNo,
          symbol,
          tradeDate: dt.date,
          settlementDate,
          currency,
        });
      }
    }

    parsedTrades.push({
      fileRowIndex: i - headerIdx - 1,
      rowNo: lineNo,
      tradeDate: dt.date,
      timeMs: dt.timeMs,
      settlementDate,
      symbol,
      name: getCell(cells, col.name).trim(),
      accountType: normalizeAccountType(getCell(cells, col.accountType)),
      action: act.action,
      qtyUnits: qtyRes.value,
      priceMicros: priceRes.value,
      currency,
      fxMicros,
      localFeeMicros: localFeeRes.value,
      domesticFeeTaxYen: domFeeRes.value + marginExpRes.value,
      openDate: openDt.ok ? openDt.date : null,
      openPriceMicros,
      fxDateGap,
      rawCells: cells,
    });
  }

  const orderedTrades = resolveTradeOrder(parsedTrades, options, auditLogs);
  const spotPositions = new Map();
  const marginLots = new Map();
  const realizedEvents = [];
  let totalRealizedPnlYen = 0n;
  let seqCounter = 0;
  let runtimeQuarantineCount = 0;

  const getSpotPos = (key) => {
    if (!spotPositions.has(key)) {
      spotPositions.set(key, {
        qtyUnits: 0n,
        avgUnitCostYen: 0n,
        carriedCostYen: 0n,
        rawCostYen: 0n,
        pendingDayBuyDate: null,
        pendingBuyQtyUnits: 0n,
        pendingBuyCostYen: 0n,
      });
    }
    return spotPositions.get(key);
  };

  const flushPendingSpotBuys = (pos) => {
    if (pos.pendingBuyQtyUnits === 0n) return;
    if (costMethod === 'STATUTORY_CEIL') {
      const totalPoolCost = pos.carriedCostYen + pos.pendingBuyCostYen;
      const newQtyUnits = pos.qtyUnits + pos.pendingBuyQtyUnits;
      pos.avgUnitCostYen = ceilDiv(totalPoolCost * QTY_SCALE, newQtyUnits);
      pos.qtyUnits = newQtyUnits;
      pos.carriedCostYen = ceilDiv(pos.avgUnitCostYen * pos.qtyUnits, QTY_SCALE);
    } else {
      pos.rawCostYen += pos.pendingBuyCostYen;
      pos.qtyUnits += pos.pendingBuyQtyUnits;
    }
    pos.pendingDayBuyDate = null;
    pos.pendingBuyQtyUnits = 0n;
    pos.pendingBuyCostYen = 0n;
  };

  for (const t of orderedTrades) {
    seqCounter++;
    if (t.action === 'SPOT_BUY' || t.action === 'SPOT_SELL') {
      const key = `${t.accountType}::${t.symbol}`;
      const pos = getSpotPos(key);

      if (t.action === 'SPOT_BUY') {
        let outlayYen;
        if (t.currency === 'JPY') {
          const grossYen = divByPolicy(t.priceMicros * t.qtyUnits, SCALE_12, fxRounding);
          const localFeeYen = divByPolicy(t.localFeeMicros, PRICE_SCALE, fxRounding);
          outlayYen = grossYen + localFeeYen + t.domesticFeeTaxYen;
        } else {
          const totalForeignScaled12 = t.priceMicros * t.qtyUnits + t.localFeeMicros * QTY_SCALE;
          outlayYen = divByPolicy(totalForeignScaled12 * t.fxMicros, SCALE_18, fxRounding) + t.domesticFeeTaxYen;
        }

        if (sameDayBuyAggregation) {
          if (pos.pendingDayBuyDate !== null && pos.pendingDayBuyDate !== t.tradeDate) {
            flushPendingSpotBuys(pos);
          }
          pos.pendingDayBuyDate = t.tradeDate;
          pos.pendingBuyQtyUnits += t.qtyUnits;
          pos.pendingBuyCostYen += outlayYen;
        } else {
          pos.pendingDayBuyDate = t.tradeDate;
          pos.pendingBuyQtyUnits = t.qtyUnits;
          pos.pendingBuyCostYen = outlayYen;
          flushPendingSpotBuys(pos);
        }
      } else {
        flushPendingSpotBuys(pos);
        if (pos.qtyUnits < t.qtyUnits) {
          quarantine.push({ rowNo: t.rowNo, reasonCode: 'SPOT_SELL_EXCEEDS_HOLDINGS', rawCells: t.rawCells });
          runtimeQuarantineCount++;
          continue;
        }

        let netProceedsYen;
        if (t.currency === 'JPY') {
          const grossYen = divByPolicy(t.priceMicros * t.qtyUnits, SCALE_12, fxRounding);
          const localFeeYen = divByPolicy(t.localFeeMicros, PRICE_SCALE, fxRounding);
          netProceedsYen = grossYen - localFeeYen - t.domesticFeeTaxYen;
        } else {
          const netForeignScaled12 = t.priceMicros * t.qtyUnits - t.localFeeMicros * QTY_SCALE;
          netProceedsYen = divByPolicy(netForeignScaled12 * t.fxMicros, SCALE_18, fxRounding) - t.domesticFeeTaxYen;
        }

        let costBasisYen;
        if (costMethod === 'STATUTORY_CEIL') {
          costBasisYen = ceilDiv(pos.avgUnitCostYen * t.qtyUnits, QTY_SCALE);
          pos.qtyUnits -= t.qtyUnits;
          if (pos.qtyUnits === 0n) {
            pos.carriedCostYen = 0n;
            pos.avgUnitCostYen = 0n;
          } else {
            pos.carriedCostYen = ceilDiv(pos.avgUnitCostYen * pos.qtyUnits, QTY_SCALE);
          }
        } else {
          costBasisYen = pos.qtyUnits === t.qtyUnits
            ? pos.rawCostYen
            : (pos.rawCostYen * t.qtyUnits) / pos.qtyUnits;
          pos.rawCostYen -= costBasisYen;
          pos.qtyUnits -= t.qtyUnits;
        }

        const pnlYen = netProceedsYen - costBasisYen;
        totalRealizedPnlYen += pnlYen;
        realizedEvents.push({
          rowNo: t.rowNo,
          tradeDate: t.tradeDate,
          accountType: t.accountType,
          symbol: t.symbol,
          action: t.action,
          qtyUnits: t.qtyUnits,
          netProceedsYen,
          costBasisYen,
          realizedPnlYen: pnlYen,
        });
      }
    } else if (t.action === 'MARGIN_OPEN_LONG' || t.action === 'MARGIN_OPEN_SHORT') {
      const side = t.action === 'MARGIN_OPEN_LONG' ? 'LONG' : 'SHORT';
      const key = `${t.accountType}::${t.symbol}::${side}`;
      if (!marginLots.has(key)) marginLots.set(key, []);
      marginLots.get(key).push({
        seq: seqCounter,
        openDate: t.tradeDate,
        openPriceMicros: t.priceMicros,
        remainingQtyUnits: t.qtyUnits,
        remainingOpenFeeYen: t.domesticFeeTaxYen,
      });
    } else if (t.action === 'MARGIN_CLOSE_LONG' || t.action === 'MARGIN_CLOSE_SHORT') {
      const side = t.action === 'MARGIN_CLOSE_LONG' ? 'LONG' : 'SHORT';
      const key = `${t.accountType}::${t.symbol}::${side}`;
      const allLots = (marginLots.get(key) || []).filter((l) => l.remainingQtyUnits > 0n);

      const hasOpenDate = t.openDate !== null;
      const hasOpenPrice = t.openPriceMicros !== null;
      let candidates = allLots.filter((l) => {
        if (hasOpenDate && hasOpenPrice) {
          return l.openDate === t.openDate && l.openPriceMicros === t.openPriceMicros;
        }
        if (hasOpenDate) return l.openDate === t.openDate;
        if (hasOpenPrice) return l.openPriceMicros === t.openPriceMicros;
        return true;
      });

      let availQty = candidates.reduce((acc, l) => acc + l.remainingQtyUnits, 0n);
      if (availQty < t.qtyUnits) {
        if ((hasOpenDate || hasOpenPrice) && marginMatchMode === 'STRICT') {
          quarantine.push({ rowNo: t.rowNo, reasonCode: 'UNMATCHED_MARGIN_CLOSE_STRICT_LOT', rawCells: t.rawCells });
          runtimeQuarantineCount++;
          continue;
        }
        if (marginMatchMode === 'FIFO_FALLBACK') {
          const allAvail = allLots.reduce((acc, l) => acc + l.remainingQtyUnits, 0n);
          if (allAvail >= t.qtyUnits) {
            candidates = allLots;
            if (auditLogs.length < maxAuditEntries) {
              auditLogs.push({ code: 'MARGIN_LOT_FALLBACK_WARNING', rowNo: t.rowNo, symbol: t.symbol });
            }
          } else {
            quarantine.push({ rowNo: t.rowNo, reasonCode: 'UNMATCHED_MARGIN_CLOSE_NO_PRIOR_LOT', rawCells: t.rawCells });
            runtimeQuarantineCount++;
            continue;
          }
        } else {
          quarantine.push({ rowNo: t.rowNo, reasonCode: 'UNMATCHED_MARGIN_CLOSE_NO_PRIOR_LOT', rawCells: t.rawCells });
          runtimeQuarantineCount++;
          continue;
        }
      }

      let needQty = t.qtyUnits;
      let sumGrossYen = 0n;
      let sumAllocOpenFeeYen = 0n;

      for (const lot of candidates) {
        if (needQty === 0n) break;
        const takeQty = lot.remainingQtyUnits < needQty ? lot.remainingQtyUnits : needQty;
        const allocOpenFee = takeQty === lot.remainingQtyUnits
          ? lot.remainingOpenFeeYen
          : (lot.remainingOpenFeeYen * takeQty) / lot.remainingQtyUnits;
        const priceDiff = side === 'LONG'
          ? (t.priceMicros - lot.openPriceMicros)
          : (lot.openPriceMicros - t.priceMicros);
        const grossYen = divByPolicy(priceDiff * takeQty, SCALE_12, fxRounding);

        lot.remainingQtyUnits -= takeQty;
        lot.remainingOpenFeeYen -= allocOpenFee;
        needQty -= takeQty;
        sumGrossYen += grossYen;
        sumAllocOpenFeeYen += allocOpenFee;
      }

      const pnlYen = sumGrossYen - sumAllocOpenFeeYen - t.domesticFeeTaxYen;
      totalRealizedPnlYen += pnlYen;
      realizedEvents.push({
        rowNo: t.rowNo,
        tradeDate: t.tradeDate,
        accountType: t.accountType,
        symbol: t.symbol,
        action: t.action,
        qtyUnits: t.qtyUnits,
        grossYen: sumGrossYen,
        allocatedOpenFeeYen: sumAllocOpenFeeYen,
        closeFeeAndExpenseYen: t.domesticFeeTaxYen,
        realizedPnlYen: pnlYen,
      });
    }
  }

  for (const pos of spotPositions.values()) flushPendingSpotBuys(pos);

  const openMarginLots = [];
  for (const [key, lots] of marginLots.entries()) {
    for (const lot of lots) {
      if (lot.remainingQtyUnits > 0n) openMarginLots.push({ key, ...lot });
    }
  }

  return {
    encoding,
    skippedPreambleRows: headerIdx,
    costMethod,
    totalInputDataRows: rawRows.length - headerIdx - 1,
    processedTradeCount: orderedTrades.length - runtimeQuarantineCount,
    realizedEventCount: realizedEvents.length,
    totalRealizedPnlYen,
    realizedEvents,
    spotPositions,
    openMarginLots,
    quarantine,
    auditLogs,
    fxDateGapCount,
  };
}
// === TRADELENS_CORE_END ===
```

---

## 5. 単一ファイル完結・オフラインHTML実行器（外部通信ゼロ）

上記のコア関数をそのままインライン埋め込みした単一HTMLファイルとして保存すれば、ネットワークを遮断したPC上のブラウザで証券CSVをドラッグ＆ドロップし、実現損益・法定平均取得単価・隔離監査ログを即時検証できます（外部CDN・API通信ゼロ）。

```html
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>TradeLens Core Offline Verifier（外部通信ゼロ）</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 960px; margin: 24px auto; padding: 0 16px; color: #111; }
    .box { border: 1px solid #cbd5e1; border-radius: 8px; padding: 16px; margin: 16px 0; background: #f8fafc; }
    pre { background: #0f172a; color: #e2e8f0; padding: 12px; border-radius: 6px; overflow: auto; font-size: 13px; }
    label { margin-right: 16px; font-weight: 600; }
  </style>
</head>
<body>
  <h1>証券CSVローカル集計コア（外部通信ゼロ検証UI）</h1>
  <p>選択したCSVは <code>FileReader.readAsArrayBuffer</code> でブラウザ内メモリのみに読込み、外部送信は一切行いません。</p>
  <div class="box">
    <input id="csvFile" type="file" accept=".csv,text/csv" />
    <label>原価法:
      <select id="costMethod">
        <option value="STATUTORY_CEIL">法定：総平均法に準ずる方法（1株単価1円未満切上げ）</option>
        <option value="PROPORTIONAL_FLOOR">管理会計：総原価比例切捨</option>
      </select>
    </label>
  </div>
  <pre id="out">CSVファイルを選択すると、文字コード判定・実現損益（円）・隔離監査ログを表示します。</pre>
  <script type="module">
    // 運用時は第4章の processBrokerCsv / formatScaledBigInt を同一ファイル内またはローカル相対パス ./tradelens-core.mjs から読込む
    import { processBrokerCsv, formatScaledBigInt } from './tradelens-core.mjs';

    const fileInput = document.getElementById('csvFile');
    const modeSelect = document.getElementById('costMethod');
    const out = document.getElementById('out');
    let lastBuffer = null;

    function render() {
      if (!lastBuffer) return;
      const t0 = performance.now();
      const res = processBrokerCsv(new Uint8Array(lastBuffer), { costMethod: modeSelect.value });
      const elapsedMs = (performance.now() - t0).toFixed(2);
      const summary = {
        encoding: res.encoding,
        costMethod: res.costMethod,
        elapsedMs,
        totalInputDataRows: res.totalInputDataRows,
        processedTradeCount: res.processedTradeCount,
        totalRealizedPnlYen: res.totalRealizedPnlYen.toString() + ' JPY',
        openMarginLots: res.openMarginLots.length,
        quarantinedRows: res.quarantine.length,
        fxDateGapCount: res.fxDateGapCount,
        auditLogsSample: res.auditLogs.slice(0, 10),
        quarantineSample: res.quarantine.slice(0, 10),
        spotHoldings: [...res.spotPositions.entries()]
          .filter(([, p]) => p.qtyUnits > 0n)
          .map(([k, p]) => ({
            key: k,
            qty: formatScaledBigInt(p.qtyUnits, 6),
            avgUnitCostYen: p.avgUnitCostYen.toString(),
          })),
      };
      out.textContent = JSON.stringify(summary, null, 2);
    }

    fileInput.addEventListener('change', (ev) => {
      const file = ev.target.files && ev.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => { lastBuffer = reader.result; render(); };
      reader.readAsArrayBuffer(file);
    });
    modeSelect.addEventListener('change', render);
  </script>
</body>
</html>
```

---

## 6. Node.js 実機検証（1円単位アサーション＆10,000行ベンチマーク一次実測ログ）

本記事内の第4章コード（`TRADELENS_CORE_START`〜`TRADELENS_CORE_END`）をそのまま抽出し、ローカル環境の Node.js で以下の6項目を一括検証しました（すべて `EXIT=0`）。

1. **CP932（Shift_JIS）実バイト列＋UTF-8 BOM混在デコード＆RFC 4180クォート内カンマ/改行パース**
2. **法定「総平均法に準ずる方法」（所得税法施行令第118条）1円単位厳密一致アサーション**（法定 `59,200円` 対 比例切捨 `59,450円` の250円差を同時検証）
3. **降順CSVの同日内時系列解決テスト**（日付降順・同日内昇順の信用日計り／日付降順・同日内降順の自動反転／時刻列優先／信用STRICT照合での建単価不一致拒否隔離）
4. **米国株小数株（DRIP `1.2345`株）＋小数第7位為替Half-Up丸め（`PRECISION_ROUNDED`監査出力）＋特定/一般口座完全分離＋為替基準日ズレ警告**
5. **`"--"` 欠損セル・取消訂正行・現引行の隔離監査ログ出力**
6. **10,000行規模CSV実測スループット＆ヒープ使用量ベンチマーク**

```text
=== TRADELENS ROUND 3 VERIFICATION SUMMARY (EXIT=0) ===
Node.js Version        : v24.20.0
Article Lines          : 1083 lines (Zenn slug/frontmatter/URL/zero-network PASS)
Test 1 (CP932+BOM+RFC) : PASS (encoding=shift_jis/utf-8-bom, PnL=19690 JPY)
Test 2 (Statutory Ceil): PASS (STATUTORY_CEIL=59200 JPY vs PROPORTIONAL_FLOOR=59450 JPY, diff=250 JPY)
Test 3 (Desc Intraday) : PASS (3A=108850 JPY, 3B=29850 JPY, 3C=9900 JPY, 3D strict-reject=1)
Test 4 (US DRIP+FX 7d) : PASS (PnL=1234 JPY, avgUnitCost=28677 JPY, fxDateGapCount=3)
Test 5 (Quarantine)    : PASS (quarantined=3 [MISSING/CANCEL/DELIVERY])
Test 6 (10,000-row CP932 Benchmark):
  Input Rows           : 10000 rows (processed=9900, quarantined=100)
  Elapsed Time         : 169.43 ms (59,020 rows/sec)
  Memory (heapUsed)    : 47.19 MB (delta 11.87 MB)
  Total Realized PnL   : 9261000 JPY
```

---

## 7. 次のアクション：30秒の無料診断から、確定申告・実戦分析の完全自動化へ

### Step 1：手元の証券CSVを30秒で無料診断する（完全ローカル実行・登録不要）

まずはご自身のSBI証券・楽天証券のCSVファイルが「文字化け」「Excel浮動小数点誤差」「欠損・取消行」をどれだけ含んでいるかを、ブラウザ内ローカル処理で今すぐ診断できます。

* **無料ツール①：証券CSV 文字コード・列構造・文字化け診断ツール**
  手元の証券CSVで文字化け・CP932/BOM判定・SBI/楽天の列欠損を30秒で無料診断する
  → https://dev-automation-portfolio.pages.dev/csv_encoding_diagnostics.html
* **無料ツール②：TradeLens デモ版（ローカルCSV集計・浮動小数点誤差検証）**
  サンプルデータまたは手元のCSVで、Excel浮動小数点誤差や損益集計の挙動をブラウザ単体で即確認する
  → https://dev-automation-portfolio.pages.dev/demo_tradelens.html

### Step 2：複数年・複数口座・銘柄別PF/DD分析まで一括自動化したい方へ（TradeLens Pro）

本記事で公開したOSSコアは「単一CSVファイルの正確なパーサ＆BigInt法定集計エンジン」に特化しています。一方で、毎年の確定申告突合や複数口座（SBI＋楽天・特定＋一般・国内＋米国）を横断したトレード改善サイクルを回す実務では、**ファイル統合・銘柄別プロフィットファクター（PF）／最大ドローダウン（DD）分析・年間取引報告書との突合用監査レポート出力**の運用工数が年間十数時間単位で発生します。

| 機能・実務要件 | 本記事のOSSコア（無料） | TradeLens Pro（買い切り 2,980円） |
| :--- | :--- | :--- |
| CP932/UTF-8自動判別・RFC 4180・BigInt法定集計 | 対応（単一CSV） | 対応（完全ローカル実行・外部送信ゼロ） |
| 複数年・複数証券（SBI＋楽天）CSVの一括マージ＆重複排除 | 各自実装が必要 | **標準搭載（ドラッグ＆ドロップ一括統合）** |
| 銘柄別・期間別・ロング/ショート別の勝率 / PF / 最大DD分析 | 非対応 | **標準搭載（弱点パターン・手数料負け銘柄を自動抽出）** |
| 確定申告・年間取引報告書突合用の監査CSV/レポート一括出力 | JSONログのみ | **標準搭載（隔離行・端数差・口座別サマリをワンクリック出力）** |
| 想定工数削減ROI（複数口座・年数百約定の投資家/マイクロ法人） | 自作・保守工数あり | **手作業突合＋Excel修正の年間十数時間を短縮（買い切り2,980円）** |

* **TradeLens Pro（2,980円・買い切り版）をBOOTHで即時ダウンロードする**
  → https://pepesoft.booth.pm/items/9356809
* **TradeLens Pro の詳細機能・開発背景・導入手順を note で読む**
  → https://note.com/real_alpaca3176/n/n01cb041edbe5

---

## 8. 法規コンプライアンスと利用上の注意

* 本記事および掲載コードは、過去に約定済みの取引履歴CSVデータを正確に集計・検証するための技術解説であり、金融商品取引法上の投資助言・代理業、特定銘柄の売買推奨、将来の投資成果・利益保証を一切行いません。
* 掲載している法定総平均法（所得税法施行令第118条準拠）の計算ロジックは一般的な法令解釈に基づく参考実装であり、税理士法上の税務代理・税務書類作成・個別具体的な税務相談ではありません。株式分割・併合・移管・公開買付・配当調整金等の特殊コーポレートアクションを含む最終的な税額計算は、必ず証券会社交付の年間取引報告書および税理士・所轄税務署の一次情報に基づいて確定してください。
* 本記事内のベンチマーク数値は記載環境におけるNode.js実機計測の一次データであり、サンプル取引数値はアルゴリズム検証用の仮想データです。
