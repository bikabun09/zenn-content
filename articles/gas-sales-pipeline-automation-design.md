---
title: "Google Apps Script 売上集計・請求自動化パイプライン設計：6分制限・排他制御・インボイス端数・PDF冪等発行の完全実装"
emoji: "⚙️"
type: "tech"
topics: ["gas", "googleappsscript", "spreadsheet", "automation", "javascript"]
published: true
---

Google Apps Script（GAS）でスプレッドシート起点の売上集計・月次締め・PDF請求書発行を自動化すると、プロトタイプ段階では問題なく動作しても、本番運用で次の5つの障害に直面します。

1. **6分実行制限による途中停止と再実行時のトリガー累積**
2. **担当者による手動操作と定時バッチの同時実行によるデータ破壊**
3. **インボイス制度の税率別端数計算ミス、および月次締め再実行時の二重計上・後追い行の黙殺**
4. **PDF請求書再発行時の二重送信・版数不整合、および無変更再実行時の不要なシート全書き換え**
5. **セル単位の逐次I/O（`getValue`/`setValue`）による極端な実行時間悪化**

本記事では、これら5つの実務難所をすべて解決する **自己完結型の実動GASコード全文（全補助関数・全5シートの列定義を含む）** と、**記事内コードをそのまま抽出して検証する Node.js モック実機テストの一次ログ** を公開します。

---

## アーキテクチャと5シートの列インデックス仕様

処理責務を「検証（Validation）」「月次締め（Closing）」「PDF請求発行（Invoicing）」の3段パイプラインへ分離し、各工程の入出力を以下の5シートで管理します。配列アクセス時の列ズレを防ぐため、すべてのシートで0始まりの列インデックス定数をコード側で固定します。

| シート名 | 主な役割 | 列構成（0始まりインデックス） |
|---|---|---|
| `RawDeals` | 案件明細の入力元 | `0:deal_id`, `1:billing_month`, `2:client_id`, `3:client_name`, `4:item_name`, `5:qty`, `6:unit_price`, `7:tax_rate`, `8:status`, `9:updated_at` |
| `Quarantine` | 不正行・重複行・締め後追記行の隔離先 | `0:quarantined_at`, `1:source_stage`, `2:source_row`, `3:deal_id`, `4:reason_code`, `5:detail`, `6:raw_payload_json` |
| `MonthlySummary` | 取引先×月別の確定集計台帳 | `0:closing_key`, `1:billing_month`, `2:client_id`, `3:client_name`, `4:subtotal_10`, `5:tax_10`, `6:subtotal_8`, `7:tax_8`, `8:grand_total`, `9:included_deal_ids`, `10:payload_hash`, `11:closed_at` |
| `LockedMonths` | 月次締めロック台帳 | `0:billing_month`, `1:locked_at`, `2:locked_by`, `3:summary_count`, `4:grand_total_sum` |
| `InvoiceLedger` | PDF請求書の版数・ハッシュ管理台帳 | `0:invoice_key`, `1:billing_month`, `2:client_id`, `3:revision`, `4:status`, `5:payload_hash`, `6:pdf_file_id`, `7:pdf_file_name`, `8:issued_at`, `9:superseded_at` |

### 共通定数・シートI/O・UTF-8ハッシュ補助関数

まず、5シートの列定義と共通ユーティリティを定義します。`computeSha256Hex_` では **`Utilities.Charset.UTF_8` を明示指定** します。実GAS環境で第3引数を省略した場合、日本語（マルチバイト文字）を含む取引先名や品目名のダイジェスト生成で文字化け・環境差が発生するため、UTF-8固定は必須です。

```javascript
// @gas-module: 01_schema_and_utils
const PIPELINE_CONFIG = {
  SOFT_LIMIT_MS: 240000, // 6分制限に対し4分で安全中断
  RESUME_DELAY_MS: 60000, // 継続トリガーの再起動待機（1分後）
  LOCK_WAIT_MS: 10000, // LockService最大待機時間（10秒）
  CURSOR_PROP_KEY: 'VALIDATION_CURSOR_ROW',
  VALIDATION_HANDLER: 'runChunkedValidation',
  PDF_MAX_RETRIES: 3,
  PDF_BACKOFF_BASE_MS: 500
};

const SHEETS = {
  RAW_DEALS: 'RawDeals',
  QUARANTINE: 'Quarantine',
  MONTHLY_SUMMARY: 'MonthlySummary',
  LOCKED_MONTHS: 'LockedMonths',
  INVOICE_LEDGER: 'InvoiceLedger'
};

const COL_RAW = {
  DEAL_ID: 0, BILLING_MONTH: 1, CLIENT_ID: 2, CLIENT_NAME: 3, ITEM_NAME: 4,
  QTY: 5, UNIT_PRICE: 6, TAX_RATE: 7, STATUS: 8, UPDATED_AT: 9, COUNT: 10
};

const COL_QUAR = {
  QUARANTINED_AT: 0, SOURCE_STAGE: 1, SOURCE_ROW: 2, DEAL_ID: 3,
  REASON_CODE: 4, DETAIL: 5, RAW_PAYLOAD_JSON: 6, COUNT: 7
};

const COL_SUM = {
  CLOSING_KEY: 0, BILLING_MONTH: 1, CLIENT_ID: 2, CLIENT_NAME: 3,
  SUBTOTAL_10: 4, TAX_10: 5, SUBTOTAL_8: 6, TAX_8: 7, GRAND_TOTAL: 8,
  INCLUDED_DEAL_IDS: 9, PAYLOAD_HASH: 10, CLOSED_AT: 11, COUNT: 12
};

const COL_LOCK = {
  BILLING_MONTH: 0, LOCKED_AT: 1, LOCKED_BY: 2,
  SUMMARY_COUNT: 3, GRAND_TOTAL_SUM: 4, COUNT: 5
};

const COL_LED = {
  INVOICE_KEY: 0, BILLING_MONTH: 1, CLIENT_ID: 2, REVISION: 3, STATUS: 4,
  PAYLOAD_HASH: 5, PDF_FILE_ID: 6, PDF_FILE_NAME: 7, ISSUED_AT: 8,
  SUPERSEDED_AT: 9, COUNT: 10
};

function getSheetOrThrow_(ss, name) {
  const sheet = ss.getSheetByName(name);
  if (!sheet) {
    throw new Error('必須シートが見つかりません: ' + name);
  }
  return sheet;
}

function readBodyValues_(sheet, colCount) {
  const lastRow = sheet.getLastRow();
  if (lastRow <= 1) return [];
  return sheet.getRange(2, 1, lastRow - 1, colCount).getValues();
}

function appendRowsBatch_(sheet, rows, colCount) {
  if (!rows || rows.length === 0) return 0;
  const startRow = sheet.getLastRow() + 1;
  sheet.getRange(startRow, 1, rows.length, colCount).setValues(rows);
  return rows.length;
}

function computeSha256Hex_(text) {
  const bytes = Utilities.computeDigest(
    Utilities.DigestAlgorithm.SHA_256,
    String(text),
    Utilities.Charset.UTF_8
  );
  return bytes
    .map(function (b) {
      return ('0' + (b & 0xff).toString(16)).slice(-2);
    })
    .join('');
}

function nowIso_(options) {
  return options && options.nowIso ? options.nowIso : new Date().toISOString();
}
```

---

## 難所1：6分実行制限対策（チャンク再開・トリガー累積防止・無変更NO-OP）

GAS の標準実行時間上限は **6分（360秒）** です。大量の案件明細を処理する際、単に時間切れで例外終了させると `RawDeals` の一部だけ更新されて整合性が崩れます。実務では以下の3条件を同時に満たす必要があります。

1. **4分（240秒）のソフトリミットで安全中断し、次回開始行を `PropertiesService` へ保存する**
2. **継続トリガー登録前に既存の同一ハンドラートリガーを全削除し、複数回中断してもトリガーを常時1件以下に保つ**（削除せずに `newTrigger()` を繰り返すとGASのトリガー上限20件に到達し、パイプライン全体が停止します）
3. **対象行（`PENDING`）が0件のときは `setValues()` も `flush()` も呼ばない完全 NO-OP にする**（無変更時のシート全面上書きはスプレッドシートの変更履歴を汚染し、同時編集競合の原因になります）

以下は、行検証関数 `validateDealRow_()` を含む完全実装です。

```javascript
// @gas-module: 03_chunked_validation
function validateDealRow_(row, rowNumber) {
  const dealId = String(row[COL_RAW.DEAL_ID] === null || row[COL_RAW.DEAL_ID] === undefined ? '' : row[COL_RAW.DEAL_ID]).trim();
  const billingMonth = String(row[COL_RAW.BILLING_MONTH] === null || row[COL_RAW.BILLING_MONTH] === undefined ? '' : row[COL_RAW.BILLING_MONTH]).trim();
  const clientId = String(row[COL_RAW.CLIENT_ID] === null || row[COL_RAW.CLIENT_ID] === undefined ? '' : row[COL_RAW.CLIENT_ID]).trim();
  const clientName = String(row[COL_RAW.CLIENT_NAME] === null || row[COL_RAW.CLIENT_NAME] === undefined ? '' : row[COL_RAW.CLIENT_NAME]).trim();
  const itemName = String(row[COL_RAW.ITEM_NAME] === null || row[COL_RAW.ITEM_NAME] === undefined ? '' : row[COL_RAW.ITEM_NAME]).trim();

  if (!dealId || !clientId || !clientName || !itemName) {
    return {
      valid: false,
      reasonCode: 'MISSING_REQUIRED',
      detail: '行' + rowNumber + ': 必須項目(deal_id/client_id/client_name/item_name)が欠損しています'
    };
  }
  if (!/^\d{4}-(0[1-9]|1[0-2])$/.test(billingMonth)) {
    return {
      valid: false,
      reasonCode: 'INVALID_MONTH',
      detail: '行' + rowNumber + ': billing_month形式不正(' + billingMonth + ')'
    };
  }

  const rawQty = row[COL_RAW.QTY];
  const rawPrice = row[COL_RAW.UNIT_PRICE];
  const qty = rawQty === '' || rawQty === null || rawQty === undefined ? NaN : Number(rawQty);
  const unitPrice = rawPrice === '' || rawPrice === null || rawPrice === undefined ? NaN : Number(rawPrice);
  if (!Number.isInteger(qty) || qty <= 0 || !Number.isInteger(unitPrice) || unitPrice < 0) {
    return {
      valid: false,
      reasonCode: 'INVALID_AMOUNT',
      detail: '行' + rowNumber + ': 数量(正整数)または単価(0以上整数)が不正(qty=' + rawQty + ', unit_price=' + rawPrice + ')'
    };
  }

  const rawTax = row[COL_RAW.TAX_RATE];
  const taxRate = rawTax === '' || rawTax === null || rawTax === undefined ? NaN : Number(rawTax);
  const is10 = Math.abs(taxRate - 0.1) < 1e-9;
  const is8 = Math.abs(taxRate - 0.08) < 1e-9;
  if (!is10 && !is8) {
    return {
      valid: false,
      reasonCode: 'INVALID_TAX_RATE',
      detail: '行' + rowNumber + ': 対象外税率(' + rawTax + ')。0.10または0.08のみ許可'
    };
  }
  return {
    valid: true,
    normalized: { dealId: dealId, billingMonth: billingMonth, clientId: clientId, qty: qty, unitPrice: unitPrice, taxRate: is10 ? 0.1 : 0.08 }
  };
}

function runChunkedValidation(options) {
  const opts = options || {};
  return withPipelineLock_('VALIDATION', opts.lockWaitMs, function () {
    const ss = opts.spreadsheet || SpreadsheetApp.getActiveSpreadsheet();
    const rawSheet = getSheetOrThrow_(ss, SHEETS.RAW_DEALS);
    const quarSheet = getSheetOrThrow_(ss, SHEETS.QUARANTINE);
    const props = PropertiesService.getScriptProperties();

    const softLimitMs = typeof opts.softLimitMs === 'number' ? opts.softLimitMs : PIPELINE_CONFIG.SOFT_LIMIT_MS;
    const clock = typeof opts.nowMs === 'function' ? opts.nowMs : function () { return Date.now(); };
    const startMs = clock();
    const timestamp = nowIso_(opts);

    const savedCursor = Number(props.getProperty(PIPELINE_CONFIG.CURSOR_PROP_KEY) || '0');
    const startIdx = Number.isInteger(savedCursor) && savedCursor >= 0 ? savedCursor : 0;
    const rawData = readBodyValues_(rawSheet, COL_RAW.COUNT);

    let rawDirty = false;
    let confirmedCount = 0;
    let quarantinedCount = 0;
    let pausedAtIdx = -1;
    const quarantineRows = [];

    for (let i = startIdx; i < rawData.length; i++) {
      if (i > startIdx && (clock() - startMs) >= softLimitMs) {
        pausedAtIdx = i;
        break;
      }
      const status = String(rawData[i][COL_RAW.STATUS] || '').trim();
      if (status !== 'PENDING') {
        continue;
      }
      const check = validateDealRow_(rawData[i], i + 2);
      if (check.valid) {
        rawData[i][COL_RAW.STATUS] = 'CONFIRMED';
        rawData[i][COL_RAW.UPDATED_AT] = timestamp;
        rawDirty = true;
        confirmedCount++;
      } else {
        rawData[i][COL_RAW.STATUS] = 'QUARANTINED';
        rawData[i][COL_RAW.UPDATED_AT] = timestamp;
        rawDirty = true;
        quarantinedCount++;
        quarantineRows.push([
          timestamp,
          'VALIDATION',
          i + 2,
          String(rawData[i][COL_RAW.DEAL_ID] || ''),
          check.reasonCode,
          check.detail,
          JSON.stringify(rawData[i])
        ]);
      }
    }

    if (rawDirty) {
      rawSheet.getRange(2, 1, rawData.length, COL_RAW.COUNT).setValues(rawData);
    }
    if (quarantineRows.length > 0) {
      appendRowsBatch_(quarSheet, quarantineRows, COL_QUAR.COUNT);
    }
    if (rawDirty || quarantineRows.length > 0) {
      SpreadsheetApp.flush();
    }

    if (pausedAtIdx !== -1) {
      props.setProperty(PIPELINE_CONFIG.CURSOR_PROP_KEY, String(pausedAtIdx));
      const triggerInfo = scheduleResumeTrigger_(PIPELINE_CONFIG.VALIDATION_HANDLER, opts.resumeDelayMs);
      return {
        status: 'PAUSED_FOR_RESUME',
        startIdx: startIdx,
        nextCursor: pausedAtIdx,
        confirmedCount: confirmedCount,
        quarantinedCount: quarantinedCount,
        written: rawDirty || quarantineRows.length > 0,
        triggerInfo: triggerInfo
      };
    }

    props.deleteProperty(PIPELINE_CONFIG.CURSOR_PROP_KEY);
    const cleanedTriggers = cleanupTriggers_(PIPELINE_CONFIG.VALIDATION_HANDLER);
    return {
      status: rawDirty || quarantineRows.length > 0 ? 'COMPLETED' : 'NOOP_NO_PENDING',
      startIdx: startIdx,
      nextCursor: 0,
      confirmedCount: confirmedCount,
      quarantinedCount: quarantinedCount,
      written: rawDirty || quarantineRows.length > 0,
      cleanedTriggers: cleanedTriggers
    };
  });
}
```

---

## 難所2：同時編集競合と `LockService` 排他制御・トリガー回収

経理担当者がカスタムメニューから手動で月次締めを実行した直後に、定時トリガーの検証バッチや請求書発行バッチが重なると、古いスナップショットで `setValues()` が上書きされ、確定済み売上が消滅する事故が起きます。

これを防ぐため、パイプライン全体の全エントリーポイントを **`withPipelineLock_()`** でラップし、以下の3原則を徹底します。

1. **`LockService.getScriptLock()` の `tryLock(waitMs)` で非ブロッキング待機し、取得失敗時は構造化エラー `LOCK_CONTENTION` を返して即座に中断する**（シートへの部分書き込みを一切行わない）
2. **`try ... finally` で例外発生時も含め確実に `lock.releaseLock()` を実行する**（ロック握りっぱなしによる後続バッチ全滅を防ぐ）
3. **継続トリガーは `scheduleResumeTrigger_()` を経由し、登録前に `cleanupTriggers_()` で既存トリガーを必ず掃討する**

```javascript
// @gas-module: 02_lock_and_triggers
function withPipelineLock_(lockKey, waitMs, taskFn) {
  const timeout = typeof waitMs === 'number' ? waitMs : PIPELINE_CONFIG.LOCK_WAIT_MS;
  const lock = LockService.getScriptLock();
  const acquired = lock.tryLock(timeout);
  if (!acquired) {
    return {
      ok: false,
      code: 'LOCK_CONTENTION',
      lockKey: lockKey,
      waitMs: timeout,
      message: '別プロセスがロック保持中のため実行を中止しました'
    };
  }
  try {
    const result = taskFn();
    return { ok: true, code: 'OK', lockKey: lockKey, data: result };
  } finally {
    lock.releaseLock();
  }
}

function cleanupTriggers_(handlerName) {
  const triggers = ScriptApp.getProjectTriggers();
  let deleted = 0;
  for (let i = 0; i < triggers.length; i++) {
    if (triggers[i].getHandlerFunction() === handlerName) {
      ScriptApp.deleteTrigger(triggers[i]);
      deleted++;
    }
  }
  return deleted;
}

function scheduleResumeTrigger_(handlerName, delayMs) {
  const cleaned = cleanupTriggers_(handlerName);
  const wait = typeof delayMs === 'number' ? delayMs : PIPELINE_CONFIG.RESUME_DELAY_MS;
  ScriptApp.newTrigger(handlerName).timeBased().after(wait).create();
  return { cleanedBeforeCreate: cleaned, scheduledAfterMs: wait };
}
```

---

## 難所3：インボイス税率別端数処理と月次締めの二重計上・後追い行隔離

月次締め集計では、経理実務上とくに致命的な3つのバグをコードレベルで塞ぎます。

1. **インボイス制度の税率別端数処理と浮動小数点誤差回避**: 適格請求書では「1請求書あたり税率ごとに1回のみ端数処理」が原則です。明細ごとに `Math.floor(amount * 0.10)` を足し上げると、たとえば334円×3明細で「明細別99円 vs 税率合算100円」の1円ズレが発生します。本設計では取引先×税率ごとに税抜額を合算し、整数演算 `Math.floor((subtotal * ratePercent) / 100)` で IEEE-754 浮動小数点誤差も排除します。
2. **`LockedMonths` の事前検査**: 集計開始前に `LockedMonths` を必ず走査します。対象月がすでに締めロック済みの場合、`LockedMonths` への重複追記を一切行いません。また、締め済み月へ後から紛れ込んだ `CONFIRMED` 行は黙殺せず、`Quarantine` へ `MONTH_ALREADY_LOCKED` として隔離します（後追い行が0件なら完全 NO-OP）。
3. **既計上キー重複行の明示隔離**: 未締め月であっても、すでに `MonthlySummary` に計上済みの `deal_id` や `closing_key`、あるいは同一バッチ内で重複した `deal_id` を検出した場合、`continue` で黙って飛ばさず `Quarantine` へ `DUPLICATE_DEAL_KEY` として隔離し、`RawDeals` のステータスを `QUARANTINED` へ更新します。

```javascript
// @gas-module: 04_monthly_closing
function calcTaxFloor_(subtotal, ratePercent) {
  return Math.floor((subtotal * ratePercent) / 100);
}

function runMonthlyClosing(targetMonth, options) {
  if (!/^\d{4}-(0[1-9]|1[0-2])$/.test(String(targetMonth || ''))) {
    throw new Error('targetMonthはYYYY-MM形式で指定してください: ' + targetMonth);
  }
  const opts = options || {};
  return withPipelineLock_('CLOSING', opts.lockWaitMs, function () {
    const ss = opts.spreadsheet || SpreadsheetApp.getActiveSpreadsheet();
    const rawSheet = getSheetOrThrow_(ss, SHEETS.RAW_DEALS);
    const quarSheet = getSheetOrThrow_(ss, SHEETS.QUARANTINE);
    const sumSheet = getSheetOrThrow_(ss, SHEETS.MONTHLY_SUMMARY);
    const lockSheet = getSheetOrThrow_(ss, SHEETS.LOCKED_MONTHS);
    const timestamp = nowIso_(opts);

    const lockData = readBodyValues_(lockSheet, COL_LOCK.COUNT);
    const isMonthLocked = lockData.some(function (r) {
      return String(r[COL_LOCK.BILLING_MONTH]) === targetMonth;
    });

    const rawData = readBodyValues_(rawSheet, COL_RAW.COUNT);
    let rawDirty = false;
    const quarantineRows = [];

    if (isMonthLocked) {
      for (let i = 0; i < rawData.length; i++) {
        if (
          String(rawData[i][COL_RAW.BILLING_MONTH]) === targetMonth &&
          String(rawData[i][COL_RAW.STATUS]) === 'CONFIRMED'
        ) {
          rawData[i][COL_RAW.STATUS] = 'QUARANTINED';
          rawData[i][COL_RAW.UPDATED_AT] = timestamp;
          rawDirty = true;
          quarantineRows.push([
            timestamp,
            'CLOSING',
            i + 2,
            String(rawData[i][COL_RAW.DEAL_ID] || ''),
            'MONTH_ALREADY_LOCKED',
            '締めロック済み月(' + targetMonth + ')への後追いCONFIRMED行を隔離しました',
            JSON.stringify(rawData[i])
          ]);
        }
      }
      if (rawDirty) {
        rawSheet.getRange(2, 1, rawData.length, COL_RAW.COUNT).setValues(rawData);
      }
      if (quarantineRows.length > 0) {
        appendRowsBatch_(quarSheet, quarantineRows, COL_QUAR.COUNT);
      }
      if (rawDirty || quarantineRows.length > 0) {
        SpreadsheetApp.flush();
      }
      return {
        status: quarantineRows.length > 0 ? 'LOCKED_MONTH_QUARANTINED_LATE_ROWS' : 'ALREADY_LOCKED_NOOP',
        targetMonth: targetMonth,
        summaryWritten: 0,
        quarantinedCount: quarantineRows.length,
        lockedRowAppended: false,
        written: rawDirty || quarantineRows.length > 0
      };
    }

    const sumData = readBodyValues_(sumSheet, COL_SUM.COUNT);
    const existingClosingKeys = new Set();
    const existingDealIds = new Set();
    for (let s = 0; s < sumData.length; s++) {
      existingClosingKeys.add(String(sumData[s][COL_SUM.CLOSING_KEY]));
      try {
        const ids = JSON.parse(String(sumData[s][COL_SUM.INCLUDED_DEAL_IDS] || '[]'));
        for (let k = 0; k < ids.length; k++) existingDealIds.add(String(ids[k]));
      } catch (e) {
        // 旧形式カンマ区切りフォールバック
        String(sumData[s][COL_SUM.INCLUDED_DEAL_IDS] || '')
          .split(',')
          .map(function (v) { return v.trim(); })
          .filter(Boolean)
          .forEach(function (v) { existingDealIds.add(v); });
      }
    }

    const seenDealIdsInBatch = new Set();
    const clientBuckets = {};

    for (let i = 0; i < rawData.length; i++) {
      if (
        String(rawData[i][COL_RAW.BILLING_MONTH]) !== targetMonth ||
        String(rawData[i][COL_RAW.STATUS]) !== 'CONFIRMED'
      ) {
        continue;
      }
      const dealId = String(rawData[i][COL_RAW.DEAL_ID]).trim();
      const clientId = String(rawData[i][COL_RAW.CLIENT_ID]).trim();
      const clientName = String(rawData[i][COL_RAW.CLIENT_NAME]).trim();
      const closingKey = targetMonth + '::' + clientId;

      if (existingDealIds.has(dealId) || seenDealIdsInBatch.has(dealId) || existingClosingKeys.has(closingKey)) {
        rawData[i][COL_RAW.STATUS] = 'QUARANTINED';
        rawData[i][COL_RAW.UPDATED_AT] = timestamp;
        rawDirty = true;
        quarantineRows.push([
          timestamp,
          'CLOSING',
          i + 2,
          dealId,
          'DUPLICATE_DEAL_KEY',
          '既計上または重複キーを検出したため隔離しました(deal_id=' + dealId + ', key=' + closingKey + ')',
          JSON.stringify(rawData[i])
        ]);
        continue;
      }

      seenDealIdsInBatch.add(dealId);
      if (!clientBuckets[clientId]) {
        clientBuckets[clientId] = {
          clientId: clientId,
          clientName: clientName,
          subtotal10: 0,
          subtotal8: 0,
          dealIds: [],
          rowIndices: []
        };
      }
      const lineAmount = Number(rawData[i][COL_RAW.QTY]) * Number(rawData[i][COL_RAW.UNIT_PRICE]);
      const taxRate = Number(rawData[i][COL_RAW.TAX_RATE]);
      if (Math.abs(taxRate - 0.1) < 1e-9) {
        clientBuckets[clientId].subtotal10 += lineAmount;
      } else {
        clientBuckets[clientId].subtotal8 += lineAmount;
      }
      clientBuckets[clientId].dealIds.push(dealId);
      clientBuckets[clientId].rowIndices.push(i);
    }

    const clientIds = Object.keys(clientBuckets).sort();
    const summaryRowsToAppend = [];
    let grandTotalSum = 0;

    for (let c = 0; c < clientIds.length; c++) {
      const b = clientBuckets[clientIds[c]];
      const tax10 = calcTaxFloor_(b.subtotal10, 10);
      const tax8 = calcTaxFloor_(b.subtotal8, 8);
      const grandTotal = b.subtotal10 + tax10 + b.subtotal8 + tax8;
      const sortedDealIds = b.dealIds.slice().sort();
      const closingKey = targetMonth + '::' + b.clientId;
      const canonicalPayload = JSON.stringify({
        billingMonth: targetMonth,
        clientId: b.clientId,
        clientName: b.clientName,
        subtotal10: b.subtotal10,
        tax10: tax10,
        subtotal8: b.subtotal8,
        tax8: tax8,
        grandTotal: grandTotal,
        dealIds: sortedDealIds
      });
      const payloadHash = computeSha256Hex_(canonicalPayload);

      summaryRowsToAppend.push([
        closingKey,
        targetMonth,
        b.clientId,
        b.clientName,
        b.subtotal10,
        tax10,
        b.subtotal8,
        tax8,
        grandTotal,
        JSON.stringify(sortedDealIds),
        payloadHash,
        timestamp
      ]);
      grandTotalSum += grandTotal;

      for (let idx = 0; idx < b.rowIndices.length; idx++) {
        const rIdx = b.rowIndices[idx];
        rawData[rIdx][COL_RAW.STATUS] = 'CLOSED';
        rawData[rIdx][COL_RAW.UPDATED_AT] = timestamp;
        rawDirty = true;
      }
    }

    let lockedRowAppended = false;
    if (summaryRowsToAppend.length > 0) {
      appendRowsBatch_(sumSheet, summaryRowsToAppend, COL_SUM.COUNT);
      appendRowsBatch_(
        lockSheet,
        [[targetMonth, timestamp, 'runMonthlyClosing', summaryRowsToAppend.length, grandTotalSum]],
        COL_LOCK.COUNT
      );
      lockedRowAppended = true;
    }
    if (rawDirty) {
      rawSheet.getRange(2, 1, rawData.length, COL_RAW.COUNT).setValues(rawData);
    }
    if (quarantineRows.length > 0) {
      appendRowsBatch_(quarSheet, quarantineRows, COL_QUAR.COUNT);
    }
    if (summaryRowsToAppend.length > 0 || rawDirty || quarantineRows.length > 0) {
      SpreadsheetApp.flush();
    }

    return {
      status: summaryRowsToAppend.length > 0 ? 'CLOSED_AND_LOCKED' : (quarantineRows.length > 0 ? 'ONLY_QUARANTINED' : 'NOOP_NO_TARGET_ROWS'),
      targetMonth: targetMonth,
      summaryWritten: summaryRowsToAppend.length,
      quarantinedCount: quarantineRows.length,
      lockedRowAppended: lockedRowAppended,
      grandTotalSum: grandTotalSum,
      written: summaryRowsToAppend.length > 0 || rawDirty || quarantineRows.length > 0
    };
  });
}
```

---

## 難所4：PDF請求書再発行の冪等性・版数管理・指数バックオフ

請求書発行バッチは、ネットワークの一時エラー（HTTP 429 / 503）や金額修正後の再実行が日常的に発生します。ここで「同じ明細なら何もしない（完全 NO-OP）」「明細が変わった場合のみ新版を発行し旧版を `SUPERSEDED` へ遷移させる」冪等制御を組み込みます。

特に重要な実装ポイントは以下の3点です。

1. **完全 NO-OP 保証**: 全件が `SKIPPED_IDEMPOTENT` の場合、`ledgerDirty === false` かつ `rowsToAppend.length === 0` となるため、`ledSheet.setValues()` も `SpreadsheetApp.flush()` も一切実行しません。
2. **PDF生成成功後にのみ旧版を `SUPERSEDED` 化**: `renderInvoicePdfWithBackoff_()` が一時エラーで最終失敗しても、既存の `ACTIVE` 版が壊れない安全順序を採用します。
3. **指数バックオフ付きリトライ**: Google Spreadsheet の PDF エクスポートエンドポイントは短時間の連続アクセスで HTTP 429 や 503 を返すため、`baseMs * 2^attempt + jitter` でリトライし、HTTP 400/403 などの恒久エラーは即座に失敗させます。

```javascript
// @gas-module: 05_idempotent_invoice
function renderInvoicePdfWithBackoff_(invoiceSpec, options) {
  const opts = options || {};
  const maxRetries = typeof opts.maxRetries === 'number' ? opts.maxRetries : PIPELINE_CONFIG.PDF_MAX_RETRIES;
  const baseMs = typeof opts.backoffBaseMs === 'number' ? opts.backoffBaseMs : PIPELINE_CONFIG.PDF_BACKOFF_BASE_MS;
  const jitterFn = typeof opts.jitterFn === 'function' ? opts.jitterFn : function () { return Math.floor(Math.random() * 100); };
  const folderId = opts.outputFolderId || 'ROOT_INVOICE_FOLDER';

  const exportUrl =
    'https://docs.google.com/spreadsheets/d/' +
    encodeURIComponent(invoiceSpec.spreadsheetId) +
    '/export?format=pdf&portrait=true&fitw=true&gridlines=false&sheetnames=false&key=' +
    encodeURIComponent(invoiceSpec.invoiceKey) +
    '&rev=' +
    invoiceSpec.revision;

  const fetchParams = {
    method: 'get',
    headers: { Authorization: 'Bearer ' + ScriptApp.getOAuthToken() },
    muteHttpExceptions: true
  };

  const retryLog = [];
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    const res = UrlFetchApp.fetch(exportUrl, fetchParams);
    const code = res.getResponseCode();
    if (code === 200) {
      const blob = res.getBlob().setName(invoiceSpec.fileName);
      const file = DriveApp.getFolderById(folderId).createFile(blob);
      return {
        fileId: file.getId(),
        fileName: file.getName(),
        attempts: attempt + 1,
        retryLog: retryLog
      };
    }

    const isRetryable = code === 429 || (code >= 500 && code <= 504);
    if (!isRetryable || attempt === maxRetries) {
      throw new Error(
        'PDF出力失敗(invoiceKey=' + invoiceSpec.invoiceKey + ', status=' + code + ', attempts=' + (attempt + 1) + ')'
      );
    }

    const delayMs = baseMs * Math.pow(2, attempt) + jitterFn(attempt);
    retryLog.push({ attempt: attempt + 1, statusCode: code, sleepMs: delayMs });
    Utilities.sleep(delayMs);
  }
  throw new Error('PDF出力リトライ上限到達');
}

function issueInvoicesIdempotent(targetMonth, options) {
  const opts = options || {};
  return withPipelineLock_('INVOICE', opts.lockWaitMs, function () {
    const ss = opts.spreadsheet || SpreadsheetApp.getActiveSpreadsheet();
    const sumSheet = getSheetOrThrow_(ss, SHEETS.MONTHLY_SUMMARY);
    const ledSheet = getSheetOrThrow_(ss, SHEETS.INVOICE_LEDGER);
    const timestamp = nowIso_(opts);

    const sumData = readBodyValues_(sumSheet, COL_SUM.COUNT);
    const ledData = readBodyValues_(ledSheet, COL_LED.COUNT);

    const activeIdxByKey = {};
    for (let i = 0; i < ledData.length; i++) {
      if (String(ledData[i][COL_LED.STATUS]) === 'ACTIVE') {
        activeIdxByKey[String(ledData[i][COL_LED.INVOICE_KEY])] = i;
      }
    }

    let ledgerDirty = false;
    const rowsToAppend = [];
    const results = [];

    for (let i = 0; i < sumData.length; i++) {
      const row = sumData[i];
      if (String(row[COL_SUM.BILLING_MONTH]) !== targetMonth) {
        continue;
      }
      const invoiceKey = String(row[COL_SUM.CLOSING_KEY]);
      const clientId = String(row[COL_SUM.CLIENT_ID]);
      const canonicalPayload = JSON.stringify({
        billingMonth: targetMonth,
        clientId: clientId,
        clientName: String(row[COL_SUM.CLIENT_NAME]),
        subtotal10: Number(row[COL_SUM.SUBTOTAL_10]),
        tax10: Number(row[COL_SUM.TAX_10]),
        subtotal8: Number(row[COL_SUM.SUBTOTAL_8]),
        tax8: Number(row[COL_SUM.TAX_8]),
        grandTotal: Number(row[COL_SUM.GRAND_TOTAL]),
        dealIds: JSON.parse(String(row[COL_SUM.INCLUDED_DEAL_IDS] || '[]'))
      });
      const currentHash = computeSha256Hex_(canonicalPayload);

      const hasActive = Object.prototype.hasOwnProperty.call(activeIdxByKey, invoiceKey);
      if (hasActive) {
        const activeIdx = activeIdxByKey[invoiceKey];
        const prevHash = String(ledData[activeIdx][COL_LED.PAYLOAD_HASH]);
        const prevRev = Number(ledData[activeIdx][COL_LED.REVISION]);

        if (prevHash === currentHash) {
          results.push({
            invoiceKey: invoiceKey,
            action: 'SKIPPED_IDEMPOTENT',
            revision: prevRev,
            fileId: String(ledData[activeIdx][COL_LED.PDF_FILE_ID]),
            payloadHash: currentHash
          });
          continue;
        }

        const nextRev = prevRev + 1;
        const fileName = 'INV_' + targetMonth + '_' + clientId + '_R' + nextRev + '.pdf';
        const pdf = renderInvoicePdfWithBackoff_(
          { spreadsheetId: ss.getId(), invoiceKey: invoiceKey, revision: nextRev, fileName: fileName },
          opts
        );

        ledData[activeIdx][COL_LED.STATUS] = 'SUPERSEDED';
        ledData[activeIdx][COL_LED.SUPERSEDED_AT] = timestamp;
        ledgerDirty = true;

        rowsToAppend.push([
          invoiceKey, targetMonth, clientId, nextRev, 'ACTIVE',
          currentHash, pdf.fileId, pdf.fileName, timestamp, ''
        ]);
        results.push({
          invoiceKey: invoiceKey,
          action: 'REISSUED_NEW_REVISION',
          prevRevision: prevRev,
          revision: nextRev,
          fileId: pdf.fileId,
          fileName: pdf.fileName,
          payloadHash: currentHash,
          retryLog: pdf.retryLog
        });
      } else {
        const nextRev = 1;
        const fileName = 'INV_' + targetMonth + '_' + clientId + '_R1.pdf';
        const pdf = renderInvoicePdfWithBackoff_(
          { spreadsheetId: ss.getId(), invoiceKey: invoiceKey, revision: nextRev, fileName: fileName },
          opts
        );

        rowsToAppend.push([
          invoiceKey, targetMonth, clientId, nextRev, 'ACTIVE',
          currentHash, pdf.fileId, pdf.fileName, timestamp, ''
        ]);
        results.push({
          invoiceKey: invoiceKey,
          action: 'ISSUED_NEW',
          revision: 1,
          fileId: pdf.fileId,
          fileName: pdf.fileName,
          payloadHash: currentHash,
          retryLog: pdf.retryLog
        });
      }
    }

    if (ledgerDirty) {
      ledSheet.getRange(2, 1, ledData.length, COL_LED.COUNT).setValues(ledData);
    }
    if (rowsToAppend.length > 0) {
      appendRowsBatch_(ledSheet, rowsToAppend, COL_LED.COUNT);
    }
    if (ledgerDirty || rowsToAppend.length > 0) {
      SpreadsheetApp.flush();
    }

    return {
      targetMonth: targetMonth,
      results: results,
      ledgerUpdated: ledgerDirty,
      rowsAppended: rowsToAppend.length,
      strictNoOp: !ledgerDirty && rowsToAppend.length === 0
    };
  });
}
```

---

## 難所5：GAS V8 一括配列処理の高速化ベンチマーク

GAS V8 ランタイム自体の計算速度は高速ですが、スプレッドシートサービスへの呼び出し（`getValue()` / `setValue()`）は1回ごとに内部RPC通信が発生します。`1,000行 × 10列` の読み書きをセル単位でループすると **20,000回のRPC** が発生する一方、`getValues()` + メモリ上配列変換 + `setValues()` にまとめると **わずか2回のRPC（99.99%削減）** で完了します。

以下は、実GAS環境でもローカルモックでも同一ロジックで計測できるベンチマーク関数です。

```javascript
// @gas-module: 06_benchmark
function benchmarkBatchVsSequential_(sheet, rowCount, colCount, options) {
  const opts = options || {};
  const simulatedRpcMs = typeof opts.simulatedRpcMs === 'number' ? opts.simulatedRpcMs : 0;

  // 1. 逐次セルI/O計測（アンチパターン）
  const seqStart = Date.now();
  let seqCalls = 0;
  for (let r = 2; r < 2 + rowCount; r++) {
    for (let c = 1; c <= colCount; c++) {
      const val = sheet.getRange(r, c).getValue();
      seqCalls++;
      sheet.getRange(r, c).setValue(val);
      seqCalls++;
    }
  }
  const seqCpuMs = Date.now() - seqStart;
  const seqModeledMs = Number((seqCpuMs + seqCalls * simulatedRpcMs).toFixed(2));

  // 2. 配列一括I/O計測（推奨パターン）
  const batchStart = Date.now();
  let batchCalls = 0;
  const matrix = sheet.getRange(2, 1, rowCount, colCount).getValues();
  batchCalls++;
  for (let r = 0; r < matrix.length; r++) {
    for (let c = 0; c < matrix[r].length; c++) {
      matrix[r][c] = matrix[r][c];
    }
  }
  sheet.getRange(2, 1, rowCount, colCount).setValues(matrix);
  batchCalls++;
  const batchCpuMs = Date.now() - batchStart;
  const batchModeledMs = Number((batchCpuMs + batchCalls * simulatedRpcMs).toFixed(2));

  return {
    rowCount: rowCount,
    colCount: colCount,
    simulatedRpcMsPerCall: simulatedRpcMs,
    sequential: { rpcCalls: seqCalls, cpuElapsedMs: seqCpuMs, modeledTotalMs: seqModeledMs },
    batch: { rpcCalls: batchCalls, cpuElapsedMs: batchCpuMs, modeledTotalMs: batchModeledMs },
    rpcReductionPct: Number((((seqCalls - batchCalls) / seqCalls) * 100).toFixed(4)),
    modeledSpeedupRatio: batchModeledMs > 0 ? Number((seqModeledMs / batchModeledMs).toFixed(1)) : null
  };
}
```

---

## Node.js モック実機検証と一次実測ログ

本記事のコードに「未定義関数」「論理バグ」「NO-OP違反」が一切ないことを保証するため、Zennリポジトリ外のローカル検証スクリプト（`/tmp/verify_gas_pipeline.js`）を構築し、**この記事の Markdown ファイル自体から `// @gas-module:` ブロック6個を自動抽出して Node.js の `node:vm` 上で実機実行**しました。

モック環境では以下の厳格な不変条件（Invariants）を監視しています。

* `Utilities.computeDigest` に `Utilities.Charset.UTF_8` が渡されない場合は即座にテスト失敗
* 全シート操作の `readCalls` / `writeCalls` / `flushCalls` をカウントし、NO-OPケースで厳密に `0` を検証
* `ScriptApp` のアクティブトリガー数を常時追跡し、複数回チャンク中断時も上限1件・完了時0件を検証
* ベンチマークは `1,000行 × 10列` に対し、CPU実測時間に加えて GAS RPC 1往復あたり `1.0ms` を仮定したモック往復時間（`modeledTotalMs`）と正確なRPC呼び出し回数を併記

### 実機実行の一次出力ログ

```text
=== GAS PIPELINE VERIFICATION (SOURCE-SYNCED FROM ZENN ARTICLE) ===
{"articlePath":"/home/hiro/carbon-neon-orchestrator/work/zenn_content/articles/gas-sales-pipeline-automation-design.md","extractedModules":["01_schema_and_utils","03_chunked_validation","02_lock_and_triggers","04_monthly_closing","05_idempotent_invoice","06_benchmark"],"nodeVersion":"v24.20.0"}

[T1] CHUNKED_VALIDATION_AND_QUARANTINE
{
  "chunkRuns": [
    {
      "run": 1,
      "status": "PAUSED_FOR_RESUME",
      "startIdx": 0,
      "nextCursor": 3,
      "confirmed": 3,
      "quarantined": 0,
      "activeTriggers": 1
    },
    {
      "run": 2,
      "status": "PAUSED_FOR_RESUME",
      "startIdx": 3,
      "nextCursor": 6,
      "confirmed": 3,
      "quarantined": 0,
      "activeTriggers": 1
    },
    {
      "run": 3,
      "status": "PAUSED_FOR_RESUME",
      "startIdx": 6,
      "nextCursor": 9,
      "confirmed": 0,
      "quarantined": 3,
      "activeTriggers": 1
    },
    {
      "run": 4,
      "status": "COMPLETED",
      "startIdx": 9,
      "nextCursor": 0,
      "confirmed": 0,
      "quarantined": 1,
      "activeTriggers": 0
    }
  ],
  "noopMetrics": {
    "status": "NOOP_NO_PENDING",
    "writeCalls": 0,
    "flushCalls": 0
  },
  "quarantinedRows": [
    {
      "source_row": 8,
      "deal_id": "",
      "reason_code": "MISSING_REQUIRED",
      "detail": "行8: 必須項目(deal_id/client_id/client_name/item_name)が欠損しています"
    },
    {
      "source_row": 9,
      "deal_id": "D-11-ERR2",
      "reason_code": "INVALID_MONTH",
      "detail": "行9: billing_month形式不正(2026/11)"
    },
    {
      "source_row": 10,
      "deal_id": "D-11-ERR3",
      "reason_code": "INVALID_AMOUNT",
      "detail": "行10: 数量(正整数)または単価(0以上整数)が不正(qty=-2, unit_price=1000)"
    },
    {
      "source_row": 11,
      "deal_id": "D-11-ERR4",
      "reason_code": "INVALID_TAX_RATE",
      "detail": "行11: 対象外税率(0.05)。0.10または0.08のみ許可"
    }
  ]
}

[T2] LOCK_SERVICE_CONTENTION_AND_RECOVERY
{
  "contendedResult": {
    "ok": false,
    "code": "LOCK_CONTENTION",
    "lockKey": "CLOSING",
    "waitMs": 5000,
    "message": "別プロセスがロック保持中のため実行を中止しました"
  },
  "writeCallsDuringContention": 0,
  "afterCrashLockHeld": false,
  "recoveryResult": {
    "ok": true,
    "code": "OK",
    "lockKey": "TEST_RECOVER",
    "data": "RECOVERED_OK"
  }
}

[T3] TAX_ROUNDING_AND_MONTHLY_CLOSING
{
  "taxBoundaryChecks": {
    "10pct_9yen": 0,
    "10pct_10yen": 1,
    "8pct_124yen": 9,
    "8pct_125yen": 10,
    "10pct_1002yen_agg_vs_line": {
      "aggregateTax": 100,
      "naivePerLineTax": 99
    },
    "8pct_240yen_agg_vs_line": {
      "aggregateTax": 19,
      "naivePerLineTax": 18
    }
  },
  "novSummaries": [
    {
      "closing_key": "2026-11::C-001",
      "client_name": "株式会社アルファ",
      "subtotal_10": 1002,
      "tax_10": 100,
      "subtotal_8": 240,
      "tax_8": 19,
      "grand_total": 1361
    },
    {
      "closing_key": "2026-11::C-002",
      "client_name": "有限会社ベータ",
      "subtotal_10": 0,
      "tax_10": 0,
      "subtotal_8": 125,
      "tax_8": 10,
      "grand_total": 135
    }
  ],
  "lockedMonthsCount": 2,
  "lockedReRunNoOp": {
    "status": "ALREADY_LOCKED_NOOP",
    "writeCalls": 0,
    "flushCalls": 0
  },
  "closingQuarantines": [
    {
      "deal_id": "D-11-LATE",
      "reason_code": "MONTH_ALREADY_LOCKED",
      "detail": "締めロック済み月(2026-11)への後追いCONFIRMED行を隔離しました"
    },
    {
      "deal_id": "D-11-001",
      "reason_code": "DUPLICATE_DEAL_KEY",
      "detail": "既計上または重複キーを検出したため隔離しました(deal_id=D-11-001, key=2026-12::C-001)"
    }
  ]
}

[T4] IDEMPOTENT_INVOICE_AND_LEDGER_TRANSITION
{
  "utf8DigestVerified": {
    "sample": "株式会社アルファ::保守運用費::2026-11",
    "sha256Prefix": "ae019c179fe2bfb5",
    "utf8CheckedCalls": 10
  },
  "firstRunBackoffLog": [
    {
      "attempt": 1,
      "statusCode": 429,
      "sleepMs": 200
    },
    {
      "attempt": 2,
      "statusCode": 503,
      "sleepMs": 410
    }
  ],
  "secondRunStrictNoOp": {
    "strictNoOp": true,
    "writeCalls": 0,
    "flushCalls": 0,
    "pdfFetchCalls": 0
  },
  "thirdRunActions": [
    {
      "invoiceKey": "2026-11::C-001",
      "action": "REISSUED_NEW_REVISION",
      "revision": 2
    },
    {
      "invoiceKey": "2026-11::C-002",
      "action": "SKIPPED_IDEMPOTENT",
      "revision": 1
    }
  ],
  "invoiceLedgerFinal": [
    {
      "invoice_key": "2026-11::C-001",
      "revision": "R1",
      "status": "SUPERSEDED",
      "payload_hash_prefix": "f31c92c2a297",
      "pdf_file_name": "INV_2026-11_C-001_R1.pdf",
      "issued_at": "2026-12-13T03:10:00Z",
      "superseded_at": "2026-12-13T03:12:00Z"
    },
    {
      "invoice_key": "2026-11::C-002",
      "revision": "R1",
      "status": "ACTIVE",
      "payload_hash_prefix": "4a4d58395f03",
      "pdf_file_name": "INV_2026-11_C-002_R1.pdf",
      "issued_at": "2026-12-13T03:10:00Z",
      "superseded_at": ""
    },
    {
      "invoice_key": "2026-11::C-001",
      "revision": "R2",
      "status": "ACTIVE",
      "payload_hash_prefix": "8d2f92f9ebdd",
      "pdf_file_name": "INV_2026-11_C-001_R2.pdf",
      "issued_at": "2026-12-13T03:12:00Z",
      "superseded_at": ""
    }
  ]
}

[T5] BATCH_VS_SEQUENTIAL_BENCHMARK (1000x10, MOCK_RPC=1.0ms/call)
{
  "rowCount": 1000,
  "colCount": 10,
  "simulatedRpcMsPerCall": 1,
  "sequential": {
    "rpcCalls": 20000,
    "cpuElapsedMs": 4,
    "modeledTotalMs": 20004
  },
  "batch": {
    "rpcCalls": 2,
    "cpuElapsedMs": 2,
    "modeledTotalMs": 4
  },
  "rpcReductionPct": 99.99,
  "modeledSpeedupRatio": 5001
}

=== ALL 5 TEST SUITES PASSED (0 ERRORS) ===
```

---

## 実務導入・テンプレート活用に向けた関連リソース

本記事で解説した5シート構成・排他制御・端数計算・冪等PDF発行をそのまま業務へ展開したい方向けに、用途別の関連リソースを用意しています。

* **無料ブラウザツール（インストール不要・通信ゼロ）**:
  配列一括処理コードの雛形や列インデックス定数をブラウザ上だけで即座に生成できるジェネレーターを公開しています。まずは既存シートの高速化検証から試したい場合に活用できます。
  → [GAS Batch Code Generator（無料ツール）](https://dev-automation-portfolio.pages.dev/gas_batch_generator.html)

* **そのまま導入できる実務テンプレート（BOOTH）**:
  本記事の5シート設計・設定ファイル・テストデータ・運用マニュアルを一式にまとめた導入用テンプレートを配布しています。ゼロからシート設計とテストを組み立てる工数を短縮したい法人・実務担当者向けです。
  → [GAS 売上集計・請求自動化テンプレート（BOOTH）](https://pepesoft.booth.pm/items/9356837)

* **設計背景と運用チェックリストの解説（note）**:
  現場導入時につまずきやすい権限設計（Drive共有ドライブの扱い）、月次締め解除時の監査ログ運用、担当者引き継ぎの勘所を補足記事としてまとめています。
  → [GAS請求自動化パイプラインの導入・運用ガイド（note）](https://note.com/real_alpaca3176/n/nf7fc2b345c18)
