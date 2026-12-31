---
title: "GASで壊れない売上・請求自動化パイプライン設計：6分制限・排他・端数処理・PDF冪等発行"
emoji: "⚙️"
type: "tech"
topics: ["gas", "googleappsscript", "spreadsheet", "automation", "javascript"]
published: true
---

Google Apps Script（GAS）と Google スプレッドシートで売上集計から請求書 PDF 発行までを自動化する現場は多いものの、PoC のまま本番運用に入ると次の 5 箇所で高確率に破綻します。

1. **6分実行時間制限**：行数増加や外部通信（PDF エクスポート・Drive 作成）で途中終了し、未処理行や孤児ファイルが残る
2. **同時編集・二重起動競合**：時間主導トリガーと手動実行が重なり、集計シートや請求書テンプレートを相互破壊する
3. **消費税端数処理と月次締め二重計上**：浮動小数点誤差や未検証行（`PENDING`）の放置により請求金額がズレる
4. **PDF 請求書発行の情報漏洩・二重発行**：`gid` 指定や `flush()` 漏れで全シートが出力されたり、途中エラー後の再実行で同一請求書が重複発行される
5. **逐次セルアクセスによる極端な低速化**：`getValue()` / `setValue()` のループが RPC 回数を爆発させる

本記事では、これら 5 論点を**実 GAS V8 環境の仕様に厳密準拠したコード**で解決する設計パターンと、記事内のコードブロックをそのまま抽出して Node.js 上の厳格モックで検証した一次ログを公開します。

## 全体アーキテクチャとシート構成

本パイプラインは責務を 5 つのシートと 4 つの実行ステージに分離し、各ステージ境界にガード条件と冪等キーを配置します。

| シート名 | 役割 | 主な列構成 |
|---|---|---|
| `RawDeals` | 取引明細の原本 | `deal_id`, `deal_month`, `client_id`, `client_name`, `unit_price`, `qty`, `tax_rate_pct`, `rounding_mode`, `status`, `error_reason` |
| `Quarantine` | 不正行の隔離先 | `quarantined_at`, `raw_row_number`, `deal_id`, `reason`, `raw_snapshot_json` |
| `MonthlySummary` | 月次締め確定テーブル | `closing_month`, `client_id`, `client_name`, `deal_count`, `subtotal`, `tax`, `total`, `status`, `closed_at` |
| `InvoiceTemplate` | 単一請求書 PDF 描画用 | ヘッダ領域 `B2:B8`、金額領域 `E2:E4`、明細領域 `A12:F31`（最大 20 行を毎回固定サイズで上書き） |
| `InvoiceLedger` | PDF 発行台帳（冪等状態） | `idempotency_key`, `target_month`, `client_id`, `revision`, `status`, `file_id`, `file_name`, `issued_at` |

### ステージ間整合性の原則

- **Stage 1（入力検証・異常隔離）**：`RawDeals` の `status` が空欄または `PENDING` の行のみを検証し、`VALIDATED` または `QUARANTINED` へ遷移させます。
- **Stage 2（月次締め集計）**：対象月に `PENDING`（または空欄）行が 1 件でも残存している場合は締め処理を即座に中断し、未検証データの取りこぼしを防ぎます。確定後は `CLOSED` を記録し二重計上を遮断します。
- **Stage 3（PDF 請求書発行・再発行）**：`CLOSED` 済みの取引先に対して 1 社ずつ `InvoiceTemplate` を書き換え、`flush()` の直後に `gid` 指定で PDF 化し、1 社完了ごとに `InvoiceLedger` へ即時永続化します。

---

## 論点1・2：共通設定・LockService 排他制御・再開トリガー管理

スプレッドシート紐づきパイプラインでは、`LockService.getDocumentLock()` で同一ブックへの並列書き込みを直列化します。特に請求書テンプレートシート `InvoiceTemplate` は全取引先で共有する描画バッファであるため、排他制御なしに二重起動すると「A社の宛名にB社の明細が混ざる」重大事故につながります。

また、6分制限に対しては **4分30秒（270,000ms）をソフトリミット** とし、残り 90 秒の余裕をもって安全に状態保存・ワンショット再開トリガー登録を行います。

```javascript
// [MODULE: 01_config_and_lock]
const CONFIG = {
  SHEETS: {
    RAW_DEALS: 'RawDeals',
    QUARANTINE: 'Quarantine',
    MONTHLY_SUMMARY: 'MonthlySummary',
    INVOICE_TEMPLATE: 'InvoiceTemplate',
    INVOICE_LEDGER: 'InvoiceLedger',
  },
  SOFT_LIMIT_MS: 270000, // 4分30秒（6分上限に対する安全マージン）
  CHUNK_SIZE: 200,
  LOCK_WAIT_MS: 10000,
  MAX_RETRY: 3,
  BASE_BACKOFF_MS: 500,
  PROP_KEYS: {
    VALIDATION_CURSOR: 'PIPELINE_VALIDATION_CURSOR',
    INVOICE_RESUME_STATE: 'PIPELINE_INVOICE_RESUME_STATE',
  },
  INVOICE_FOLDER_ID: 'FOLDER_INVOICES_PROD',
  TEMPLATE_MAX_ITEMS: 20,
};

function withDocumentLock_(taskName, fn) {
  const lock = LockService.getDocumentLock();
  if (!lock.tryLock(CONFIG.LOCK_WAIT_MS)) {
    Logger.log('[LOCK_CONTENTION] ' + taskName + ' skipped');
    return { ok: false, status: 'LOCK_CONTENTION', task: taskName };
  }
  try {
    return fn();
  } finally {
    lock.releaseLock();
  }
}

function scheduleResumeTrigger_(handlerName, delayMs) {
  const triggers = ScriptApp.getProjectTriggers();
  for (let i = 0; i < triggers.length; i++) {
    if (triggers[i].getHandlerFunction() === handlerName) {
      ScriptApp.deleteTrigger(triggers[i]);
    }
  }
  ScriptApp.newTrigger(handlerName).timeBased().after(delayMs).create();
}

function clearResumeTriggers_(handlerName) {
  const triggers = ScriptApp.getProjectTriggers();
  for (let i = 0; i < triggers.length; i++) {
    if (triggers[i].getHandlerFunction() === handlerName) {
      ScriptApp.deleteTrigger(triggers[i]);
    }
  }
}
```

`scheduleResumeTrigger_` は新規作成前に同名ハンドラの既存トリガーを削除するため、連続中断時でも GAS のトリガー上限（プロジェクトあたり 20 個）を枯渇させません。

## 論点3（前半）：整数演算による消費税端数処理と入力バリデーション

JavaScript の IEEE 754 倍精度浮動小数点数で `subtotal * 0.08` や `subtotal * 0.1` を計算すると、二進表現誤差によって端数境界（例：`10.5` が `10.499999999999998` に丸まるケース）で意図しない切り捨てが発生します。

これを根本的に排除するため、金額と税率（`0` / `8` / `10` の整数パーセント）から **整数分子 `subtotal * taxRatePct` を生成し、100 で割った商（`quotient`）と余り（`remainder`）だけで `FLOOR`・`HALF_UP`・`CEIL` を判定** します。また、スプレッドシートの空セルは `Number('') === 0` に暗黙変換されるため、空文字・`null`・`undefined` を明示的に弾きます。

```javascript
// [MODULE: 02_tax_and_validation]
function isBlankCell_(val) {
  return val === '' || val === null || val === undefined;
}

function calculateTaxInteger_(subtotal, taxRatePct, roundingMode) {
  if (!Number.isSafeInteger(subtotal) || subtotal < 0) {
    throw new Error('INVALID_SUBTOTAL: ' + subtotal);
  }
  if (!Number.isSafeInteger(taxRatePct) || taxRatePct < 0 || taxRatePct > 100) {
    throw new Error('INVALID_TAX_RATE: ' + taxRatePct);
  }
  const numerator = subtotal * taxRatePct;
  const quotient = Math.floor(numerator / 100);
  const remainder = numerator % 100;

  switch (roundingMode) {
    case 'FLOOR':
      return quotient;
    case 'HALF_UP':
      return remainder >= 50 ? quotient + 1 : quotient;
    case 'CEIL':
      return remainder > 0 ? quotient + 1 : quotient;
    default:
      throw new Error('INVALID_ROUNDING_MODE: ' + roundingMode);
  }
}

function validateDealRow_(row) {
  const dealId = String(row[0] || '').trim();
  const dealMonth = String(row[1] || '').trim();
  const clientId = String(row[2] || '').trim();
  const clientName = String(row[3] || '').trim();
  const unitPrice = Number(row[4]);
  const qty = Number(row[5]);
  const taxRatePct = Number(row[6]);
  const roundingMode = String(row[7] || 'FLOOR').trim();

  const errors = [];
  if (!dealId) errors.push('MISSING_DEAL_ID');
  if (!/^\d{4}-(0[1-9]|1[0-2])$/.test(dealMonth)) errors.push('INVALID_MONTH');
  if (!clientId) errors.push('MISSING_CLIENT_ID');
  if (!clientName) errors.push('MISSING_CLIENT_NAME');
  if (isBlankCell_(row[4]) || !Number.isSafeInteger(unitPrice) || unitPrice < 0) {
    errors.push('INVALID_UNIT_PRICE');
  }
  if (isBlankCell_(row[5]) || !Number.isSafeInteger(qty) || qty <= 0) {
    errors.push('INVALID_QTY');
  }
  if (isBlankCell_(row[6]) || [0, 8, 10].indexOf(taxRatePct) === -1) {
    errors.push('INVALID_TAX_RATE');
  }
  if (['FLOOR', 'HALF_UP', 'CEIL'].indexOf(roundingMode) === -1) {
    errors.push('INVALID_ROUNDING_MODE');
  }

  if (errors.length > 0) {
    return { valid: false, reason: errors.join('|') };
  }
  const subtotal = unitPrice * qty;
  const tax = calculateTaxInteger_(subtotal, taxRatePct, roundingMode);
  return { valid: true, subtotal: subtotal, tax: tax, total: subtotal + tax };
}
```

## 論点1（実装）：書込範囲最適化とカーソル境界保護を備えたチャンク検証

チャンク処理でよくある 2 つの実装ミスを事前に潰しています。

- **全行書き戻しの排除**：200 行のチャンクを更新するためだけに `rawData` 全行を `setValues` で上書きすると、API 負荷が増えるだけでなく、担当者が別行を編集していた場合の衝突リスクが高まります。本実装では **当該チャンクの `status`・`error_reason` の 2 列だけ（`getRange(2 + cursor, 9, chunkLen, 2)`）** をピンポイントに書き戻します。
- **中断中の行削除・先頭挿入に対するカーソル境界保護**：一時停止中にオペレーターが行を削除して `cursor >= totalRows` になったり、カーソルより手前に新規 `PENDING` 行が追加された場合でも、末尾到達後に先頭から全行の `PENDING` 残存をスイープするため、1 行も取りこぼしません。

```javascript
// [MODULE: 03_chunked_validation]
function isPendingStatus_(statusVal) {
  const s = String(statusVal || '').trim();
  return s === '' || s === 'PENDING';
}

function findFirstPendingIndex_(rows, fromIdx) {
  const start = Math.max(0, fromIdx);
  for (let i = start; i < rows.length; i++) {
    if (isPendingStatus_(rows[i][8])) {
      return i;
    }
  }
  return -1;
}

function runChunkedValidation() {
  return withDocumentLock_('runChunkedValidation', function () {
    const startMs = Date.now();
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const rawSheet = ss.getSheetByName(CONFIG.SHEETS.RAW_DEALS);
    const quarantineSheet = ss.getSheetByName(CONFIG.SHEETS.QUARANTINE);
    const props = PropertiesService.getScriptProperties();

    const lastRow = rawSheet.getLastRow();
    if (lastRow <= 1) {
      props.deleteProperty(CONFIG.PROP_KEYS.VALIDATION_CURSOR);
      clearResumeTriggers_('runChunkedValidation');
      return { ok: true, status: 'COMPLETED', processed: 0, quarantined: 0 };
    }

    const totalRows = lastRow - 1;
    const rawValues = rawSheet.getRange(2, 1, totalRows, 10).getValues();
    let cursor = Number(props.getProperty(CONFIG.PROP_KEYS.VALIDATION_CURSOR) || '0');
    if (!Number.isInteger(cursor) || cursor < 0 || cursor >= totalRows) {
      cursor = 0;
    }
    let nextPending = findFirstPendingIndex_(rawValues, cursor);
    if (nextPending === -1) {
      nextPending = findFirstPendingIndex_(rawValues, 0);
    }
    if (nextPending === -1) {
      props.deleteProperty(CONFIG.PROP_KEYS.VALIDATION_CURSOR);
      clearResumeTriggers_('runChunkedValidation');
      return { ok: true, status: 'COMPLETED', processed: 0, quarantined: 0 };
    }
    cursor = nextPending;

    let processed = 0;
    let quarantined = 0;

    while (cursor !== -1) {
      if (Date.now() - startMs >= CONFIG.SOFT_LIMIT_MS) {
        props.setProperty(CONFIG.PROP_KEYS.VALIDATION_CURSOR, String(cursor));
        scheduleResumeTrigger_('runChunkedValidation', 60000);
        return {
          ok: true,
          status: 'PAUSED_SOFT_LIMIT',
          nextCursor: cursor,
          processed: processed,
          quarantined: quarantined,
        };
      }

      const endIdx = Math.min(cursor + CONFIG.CHUNK_SIZE, totalRows);
      const statusUpdates = [];
      const chunkQuarantine = [];
      const nowIso = new Date().toISOString();

      for (let i = cursor; i < endIdx; i++) {
        if (isPendingStatus_(rawValues[i][8])) {
          const res = validateDealRow_(rawValues[i]);
          if (res.valid) {
            rawValues[i][8] = 'VALIDATED';
            rawValues[i][9] = '';
          } else {
            rawValues[i][8] = 'QUARANTINED';
            rawValues[i][9] = res.reason;
            chunkQuarantine.push([
              nowIso,
              i + 2,
              String(rawValues[i][0] || ''),
              res.reason,
              JSON.stringify(rawValues[i].slice(0, 8)),
            ]);
            quarantined++;
          }
          processed++;
        }
        statusUpdates.push([rawValues[i][8], rawValues[i][9]]);
      }

      // 当該チャンクの status / error_reason 2列のみをピンポイント書込
      rawSheet.getRange(2 + cursor, 9, endIdx - cursor, 2).setValues(statusUpdates);
      if (chunkQuarantine.length > 0) {
        const qStart = Math.max(quarantineSheet.getLastRow() + 1, 2);
        quarantineSheet.getRange(qStart, 1, chunkQuarantine.length, 5).setValues(chunkQuarantine);
      }
      SpreadsheetApp.flush();

      let nextIdx = findFirstPendingIndex_(rawValues, endIdx);
      if (nextIdx === -1) {
        nextIdx = findFirstPendingIndex_(rawValues, 0);
      }
      if (nextIdx === -1) {
        props.deleteProperty(CONFIG.PROP_KEYS.VALIDATION_CURSOR);
        clearResumeTriggers_('runChunkedValidation');
        return { ok: true, status: 'COMPLETED', processed: processed, quarantined: quarantined };
      }
      cursor = nextIdx;
      props.setProperty(CONFIG.PROP_KEYS.VALIDATION_CURSOR, String(cursor));
    }
  });
}
```

## 論点3（後半）：ステージ間ガード付き月次締め集計と二重計上防止

月次締め処理 `runMonthlyClosing(targetMonth)` では、次の 3 つの整合性ルールを強制します。

1. **月次確定ロックによる二重計上防止**：`MonthlySummary` に当該月の `CLOSED` レコードが既に存在すれば即座に `ALREADY_CLOSED` を返して終了します。
2. **ステージ間ガード（未検証行の誤ロック防止）**：対象月に `PENDING` または空欄ステータスの行が 1 件でも残っていれば、締め処理を拒否して `BLOCKED_PENDING_ROWS` を返します（`MonthlySummary` には一切書き込みません）。
3. **インボイス制度準拠の税率別一括端数処理**：取引先ごと・税率ごと（0% / 8% / 10%）に税抜小計を合算し、税率ごとに 1 回だけ `calculateTaxInteger_` を適用します。

```javascript
// [MODULE: 04_monthly_closing]
function runMonthlyClosing(targetMonth) {
  return withDocumentLock_('runMonthlyClosing', function () {
    if (!/^\d{4}-(0[1-9]|1[0-2])$/.test(String(targetMonth || ''))) {
      return { ok: false, status: 'INVALID_TARGET_MONTH', targetMonth: targetMonth };
    }

    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const rawSheet = ss.getSheetByName(CONFIG.SHEETS.RAW_DEALS);
    const summarySheet = ss.getSheetByName(CONFIG.SHEETS.MONTHLY_SUMMARY);

    const summaryLastRow = summarySheet.getLastRow();
    if (summaryLastRow > 1) {
      const existing = summarySheet.getRange(2, 1, summaryLastRow - 1, 9).getValues();
      for (let i = 0; i < existing.length; i++) {
        if (String(existing[i][0]) === targetMonth && String(existing[i][7]) === 'CLOSED') {
          return { ok: true, status: 'ALREADY_CLOSED', targetMonth: targetMonth };
        }
      }
    }

    const rawLastRow = rawSheet.getLastRow();
    if (rawLastRow <= 1) {
      return { ok: false, status: 'NO_VALIDATED_DEALS', targetMonth: targetMonth };
    }
    const rawValues = rawSheet.getRange(2, 1, rawLastRow - 1, 10).getValues();

    let pendingCount = 0;
    const byClient = {};

    for (let i = 0; i < rawValues.length; i++) {
      const row = rawValues[i];
      if (String(row[1]).trim() !== targetMonth) continue;

      const status = String(row[8] || '').trim();
      if (status === '' || status === 'PENDING') {
        pendingCount++;
        continue;
      }
      if (status !== 'VALIDATED') continue;

      const clientId = String(row[2]).trim();
      const clientName = String(row[3]).trim();
      const subtotal = Number(row[4]) * Number(row[5]);
      const taxRatePct = Number(row[6]);
      const roundingMode = String(row[7] || 'FLOOR').trim();

      if (!byClient[clientId]) {
        byClient[clientId] = {
          clientId: clientId,
          clientName: clientName,
          dealCount: 0,
          roundingMode: roundingMode,
          subtotalsByRate: {},
        };
      }
      byClient[clientId].dealCount++;
      byClient[clientId].subtotalsByRate[taxRatePct] =
        (byClient[clientId].subtotalsByRate[taxRatePct] || 0) + subtotal;
    }

    // ステージ間ガード：対象月に未検証行が1件でもあれば締めロックを拒否
    if (pendingCount > 0) {
      Logger.log('[STAGE_GUARD] Blocked closing for ' + targetMonth + ': pending=' + pendingCount);
      return {
        ok: false,
        status: 'BLOCKED_PENDING_ROWS',
        targetMonth: targetMonth,
        pendingCount: pendingCount,
      };
    }

    const clientIds = Object.keys(byClient).sort();
    if (clientIds.length === 0) {
      return { ok: false, status: 'NO_VALIDATED_DEALS', targetMonth: targetMonth };
    }

    const closedAt = new Date().toISOString();
    const summaryRows = [];
    for (let c = 0; c < clientIds.length; c++) {
      const entry = byClient[clientIds[c]];
      let totalSubtotal = 0;
      let totalTax = 0;
      const rates = Object.keys(entry.subtotalsByRate).map(Number).sort(function (a, b) {
        return a - b;
      });
      for (let r = 0; r < rates.length; r++) {
        const rate = rates[r];
        const rateSub = entry.subtotalsByRate[rate];
        totalSubtotal += rateSub;
        totalTax += calculateTaxInteger_(rateSub, rate, entry.roundingMode);
      }
      summaryRows.push([
        targetMonth,
        entry.clientId,
        entry.clientName,
        entry.dealCount,
        totalSubtotal,
        totalTax,
        totalSubtotal + totalTax,
        'CLOSED',
        closedAt,
      ]);
    }

    const startRow = Math.max(summarySheet.getLastRow() + 1, 2);
    summarySheet.getRange(startRow, 1, summaryRows.length, 9).setValues(summaryRows);
    SpreadsheetApp.flush();

    return {
      ok: true,
      status: 'CLOSED',
      targetMonth: targetMonth,
      clientCount: summaryRows.length,
    };
  });
}
```

## 論点4：実 GAS 仕様準拠の単一シート PDF 出力と耐障害・冪等発行

Google スプレッドシートの PDF エクスポートエンドポイント（`/spreadsheets/d/<ID>/export`）を本番運用する際、次の 4 点を 1 つでも欠くと情報漏洩や二重発行が発生します。

1. **対象 1 社分のテンプレート展開と残骸クリア**：`InvoiceTemplate` の明細領域（20 行固定）を毎回空文字でパディング上書きし、直前に出力した別顧客の余剰明細が混入するのを防ぎます。
2. **`UrlFetchApp.fetch()` 直前の `SpreadsheetApp.flush()`**：GAS のスプレッドシート変更はバッファリングされるため、`flush()` を省くとエクスポートサーバーが書き換え前の旧スナップショットを PDF 化してしまいます。
3. **`&gid=<templateSheet.getSheetId()>` の必須指定**：`gid` を指定しないとブック内の全シート（`RawDeals`・`Quarantine`・`MonthlySummary` を含む全顧客台帳）が 1 本の PDF に結合されて流出します。また、仕様外の独自クエリパラメータは一切付与しません。
4. **1 社ごとの即時台帳永続化・ソフトリミット中断・Drive 孤児ファイル救済**：外部 HTTP 通信と Drive 作成を伴う連続発行こそ 6 分制限や途中エラーに最も遭遇します。1 社発行するたびに `InvoiceLedger` へ即時書込＋`flush()` を行い、さらに Drive 作成直後〜台帳書込直前のクラッシュに備えて決定論的ファイル名（`INV_<YYYY-MM>_<clientId>_rev<N>.pdf`）での既存ファイル照合を組み込みます。

```javascript
// [MODULE: 05_idempotent_invoice]
function populateInvoiceTemplate_(templateSheet, payload) {
  const headerValues = [
    [payload.invoiceNo],
    [payload.issueDate],
    [payload.targetMonth],
    [payload.clientId],
    [payload.clientName],
    ['rev' + payload.revision],
    ['ISSUED'],
  ];
  const amountValues = [
    [payload.subtotal],
    [payload.tax],
    [payload.total],
  ];
  const lineMatrix = [];
  for (let i = 0; i < CONFIG.TEMPLATE_MAX_ITEMS; i++) {
    if (i < payload.lines.length) {
      const ln = payload.lines[i];
      lineMatrix.push([ln.dealId, ln.unitPrice, ln.qty, ln.taxRatePct, ln.subtotal, ln.roundingMode]);
    } else {
      lineMatrix.push(['', '', '', '', '', '']);
    }
  }

  templateSheet.getRange(2, 2, 7, 1).setValues(headerValues);
  templateSheet.getRange(2, 5, 3, 1).setValues(amountValues);
  templateSheet.getRange(12, 1, CONFIG.TEMPLATE_MAX_ITEMS, 6).setValues(lineMatrix);
  // 必須：PDFエクスポートサーバーへ最新のセル状態を確定反映させる
  SpreadsheetApp.flush();
}

function renderInvoicePdfWithBackoff_(ss, templateSheet, payload, fileName) {
  populateInvoiceTemplate_(templateSheet, payload);

  const exportUrl =
    'https://docs.google.com/spreadsheets/d/' +
    encodeURIComponent(ss.getId()) +
    '/export?' +
    [
      'format=pdf',
      'gid=' + encodeURIComponent(String(templateSheet.getSheetId())),
      'size=A4',
      'portrait=true',
      'fitw=true',
      'sheetnames=false',
      'printtitle=false',
      'pagenumbers=false',
      'gridlines=false',
      'fzr=false',
    ].join('&');

  const options = {
    method: 'get',
    headers: { Authorization: 'Bearer ' + ScriptApp.getOAuthToken() },
    muteHttpExceptions: true,
  };

  for (let attempt = 0; attempt <= CONFIG.MAX_RETRY; attempt++) {
    const res = UrlFetchApp.fetch(exportUrl, options);
    const code = res.getResponseCode();
    if (code === 200) {
      return res.getBlob().setName(fileName);
    }
    if ((code === 429 || code >= 500) && attempt < CONFIG.MAX_RETRY) {
      Utilities.sleep(CONFIG.BASE_BACKOFF_MS * Math.pow(2, attempt));
      continue;
    }
    throw new Error('PDF_EXPORT_FAILED: HTTP_' + code);
  }
  throw new Error('PDF_EXPORT_RETRY_EXHAUSTED');
}

function issueInvoicesIdempotent(targetMonth, revision) {
  const rev = Number(revision || 1);
  return withDocumentLock_('issueInvoicesIdempotent', function () {
    const startMs = Date.now();
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const summarySheet = ss.getSheetByName(CONFIG.SHEETS.MONTHLY_SUMMARY);
    const rawSheet = ss.getSheetByName(CONFIG.SHEETS.RAW_DEALS);
    const templateSheet = ss.getSheetByName(CONFIG.SHEETS.INVOICE_TEMPLATE);
    const ledgerSheet = ss.getSheetByName(CONFIG.SHEETS.INVOICE_LEDGER);
    const props = PropertiesService.getScriptProperties();

    const summaryLastRow = summarySheet.getLastRow();
    if (summaryLastRow <= 1) {
      return { ok: false, status: 'MONTH_NOT_CLOSED', targetMonth: targetMonth };
    }
    const summaryRows = summarySheet.getRange(2, 1, summaryLastRow - 1, 9).getValues();
    const closedClients = [];
    for (let i = 0; i < summaryRows.length; i++) {
      if (String(summaryRows[i][0]) === targetMonth && String(summaryRows[i][7]) === 'CLOSED') {
        closedClients.push({
          clientId: String(summaryRows[i][1]),
          clientName: String(summaryRows[i][2]),
          subtotal: Number(summaryRows[i][4]),
          tax: Number(summaryRows[i][5]),
          total: Number(summaryRows[i][6]),
        });
      }
    }
    if (closedClients.length === 0) {
      return { ok: false, status: 'MONTH_NOT_CLOSED', targetMonth: targetMonth };
    }

    const linesByClient = {};
    const rawLastRow = rawSheet.getLastRow();
    if (rawLastRow > 1) {
      const rawRows = rawSheet.getRange(2, 1, rawLastRow - 1, 10).getValues();
      for (let i = 0; i < rawRows.length; i++) {
        if (String(rawRows[i][1]).trim() === targetMonth && String(rawRows[i][8]).trim() === 'VALIDATED') {
          const cid = String(rawRows[i][2]).trim();
          if (!linesByClient[cid]) linesByClient[cid] = [];
          linesByClient[cid].push({
            dealId: String(rawRows[i][0]),
            unitPrice: Number(rawRows[i][4]),
            qty: Number(rawRows[i][5]),
            taxRatePct: Number(rawRows[i][6]),
            subtotal: Number(rawRows[i][4]) * Number(rawRows[i][5]),
            roundingMode: String(rawRows[i][7] || 'FLOOR'),
          });
        }
      }
    }

    const ledgerByKey = {};
    const activeByClientMonth = {};
    const ledgerLastRow = ledgerSheet.getLastRow();
    if (ledgerLastRow > 1) {
      const ledgerRows = ledgerSheet.getRange(2, 1, ledgerLastRow - 1, 8).getValues();
      for (let i = 0; i < ledgerRows.length; i++) {
        const key = String(ledgerRows[i][0]);
        const cmKey = String(ledgerRows[i][1]) + '::' + String(ledgerRows[i][2]);
        const entry = {
          rowNumber: i + 2,
          revision: Number(ledgerRows[i][3]),
          status: String(ledgerRows[i][4]),
          fileId: String(ledgerRows[i][5]),
        };
        ledgerByKey[key] = entry;
        if (!activeByClientMonth[cmKey]) activeByClientMonth[cmKey] = [];
        activeByClientMonth[cmKey].push(entry);
      }
    }

    const folder = DriveApp.getFolderById(CONFIG.INVOICE_FOLDER_ID);
    let nextLedgerRow = Math.max(ledgerLastRow + 1, 2);
    let issuedCount = 0;
    let skippedCount = 0;
    let reconciledCount = 0;

    for (let i = 0; i < closedClients.length; i++) {
      const client = closedClients[i];
      const idemKey = targetMonth + '::' + client.clientId + '::rev' + rev;
      if (ledgerByKey[idemKey] && ledgerByKey[idemKey].status === 'ISSUED') {
        skippedCount++;
        continue;
      }

      // 6分制限ソフトリミット判定：超過時は未処理残を残して安全中断・再開予約
      if (Date.now() - startMs >= CONFIG.SOFT_LIMIT_MS) {
        props.setProperty(
          CONFIG.PROP_KEYS.INVOICE_RESUME_STATE,
          JSON.stringify({ targetMonth: targetMonth, revision: rev })
        );
        scheduleResumeTrigger_('resumeInvoiceIssuance', 60000);
        return {
          ok: true,
          status: 'PAUSED_SOFT_LIMIT',
          targetMonth: targetMonth,
          revision: rev,
          issuedCount: issuedCount,
          skippedCount: skippedCount,
          reconciledCount: reconciledCount,
          remainingCount: closedClients.length - i,
        };
      }

      const fileName = 'INV_' + targetMonth + '_' + client.clientId + '_rev' + rev + '.pdf';
      const existingIter = folder.getFilesByName(fileName);
      let file;

      if (existingIter.hasNext()) {
        // Drive作成済・台帳未記帳の孤児ファイルを救済し二重生成を防ぐ
        file = existingIter.next();
        reconciledCount++;
      } else {
        const issueDate = new Date().toISOString().slice(0, 10);
        const payload = {
          invoiceNo: 'INV-' + targetMonth.replace('-', '') + '-' + client.clientId + '-R' + rev,
          issueDate: issueDate,
          targetMonth: targetMonth,
          clientId: client.clientId,
          clientName: client.clientName,
          revision: rev,
          subtotal: client.subtotal,
          tax: client.tax,
          total: client.total,
          lines: linesByClient[client.clientId] || [],
        };
        const blob = renderInvoicePdfWithBackoff_(ss, templateSheet, payload, fileName);
        file = folder.createFile(blob);
      }

      // 旧版がある場合は即時 SUPERSEDED へ更新
      const cmKey = targetMonth + '::' + client.clientId;
      const prevList = activeByClientMonth[cmKey] || [];
      for (let p = 0; p < prevList.length; p++) {
        if (prevList[p].status === 'ISSUED' && prevList[p].revision < rev) {
          ledgerSheet.getRange(prevList[p].rowNumber, 5).setValue('SUPERSEDED');
          prevList[p].status = 'SUPERSEDED';
        }
      }

      // 1社完了ごとに即時永続化＋flush（後続社エラー・時間切れでも台帳を失わない）
      const ledgerRow = [
        idemKey,
        targetMonth,
        client.clientId,
        rev,
        'ISSUED',
        file.getId(),
        fileName,
        new Date().toISOString(),
      ];
      ledgerSheet.getRange(nextLedgerRow, 1, 1, 8).setValues([ledgerRow]);
      SpreadsheetApp.flush();

      const committed = { rowNumber: nextLedgerRow, revision: rev, status: 'ISSUED', fileId: file.getId() };
      ledgerByKey[idemKey] = committed;
      if (!activeByClientMonth[cmKey]) activeByClientMonth[cmKey] = [];
      activeByClientMonth[cmKey].push(committed);
      nextLedgerRow++;
      issuedCount++;
    }

    props.deleteProperty(CONFIG.PROP_KEYS.INVOICE_RESUME_STATE);
    clearResumeTriggers_('resumeInvoiceIssuance');
    return {
      ok: true,
      status: 'COMPLETED',
      targetMonth: targetMonth,
      revision: rev,
      issuedCount: issuedCount,
      skippedCount: skippedCount,
      reconciledCount: reconciledCount,
    };
  });
}

function resumeInvoiceIssuance() {
  const raw = PropertiesService.getScriptProperties().getProperty(CONFIG.PROP_KEYS.INVOICE_RESUME_STATE);
  if (!raw) return { ok: true, status: 'NOTHING_TO_RESUME' };
  const state = JSON.parse(raw);
  return issueInvoicesIdempotent(state.targetMonth, state.revision);
}
```

## 論点5：GAS V8 一括配列処理の高速化ベンチマーク（実演算＋出力一致検証）

`getValue()` / `setValue()` の逐次ループと `getValues()` / `setValues()` の一括配列処理を比較する際、単なるコピーではなく **1,000 行分の小計・整数消費税端数処理・合計・ステータス確定の実演算** を行い、両者の全セル出力が 1 円の誤差もなく完全一致することまで自動検証します。

```javascript
// [MODULE: 06_batch_benchmark]
function runSequentialCalc_(sheet, rowCount) {
  for (let r = 2; r < 2 + rowCount; r++) {
    const unitPrice = Number(sheet.getRange(r, 2).getValue());
    const qty = Number(sheet.getRange(r, 3).getValue());
    const taxRatePct = Number(sheet.getRange(r, 4).getValue());
    const roundingMode = String(sheet.getRange(r, 5).getValue());

    const subtotal = unitPrice * qty;
    const tax = calculateTaxInteger_(subtotal, taxRatePct, roundingMode);
    const total = subtotal + tax;

    sheet.getRange(r, 6).setValue(subtotal);
    sheet.getRange(r, 7).setValue(tax);
    sheet.getRange(r, 8).setValue(total);
    sheet.getRange(r, 9).setValue('COMPUTED');
  }
}

function runBatchCalc_(sheet, rowCount) {
  const inputs = sheet.getRange(2, 2, rowCount, 4).getValues();
  const outputs = new Array(rowCount);
  for (let i = 0; i < rowCount; i++) {
    const unitPrice = Number(inputs[i][0]);
    const qty = Number(inputs[i][1]);
    const taxRatePct = Number(inputs[i][2]);
    const roundingMode = String(inputs[i][3]);

    const subtotal = unitPrice * qty;
    const tax = calculateTaxInteger_(subtotal, taxRatePct, roundingMode);
    outputs[i] = [subtotal, tax, subtotal + tax, 'COMPUTED'];
  }
  sheet.getRange(2, 6, rowCount, 4).setValues(outputs);
}

function benchmarkBatchVsSequential_(seqSheet, batchSheet, rowCount) {
  const t0 = Date.now();
  runSequentialCalc_(seqSheet, rowCount);
  const seqMs = Date.now() - t0;

  const t1 = Date.now();
  runBatchCalc_(batchSheet, rowCount);
  const batchMs = Date.now() - t1;

  const seqOut = seqSheet.getRange(2, 6, rowCount, 4).getValues();
  const batchOut = batchSheet.getRange(2, 6, rowCount, 4).getValues();
  let outputMatch = seqOut.length === batchOut.length;

  for (let r = 0; r < rowCount && outputMatch; r++) {
    for (let c = 0; c < 4; c++) {
      if (seqOut[r][c] !== batchOut[r][c]) {
        outputMatch = false;
        throw new Error('BENCHMARK_OUTPUT_MISMATCH at row=' + r + ', col=' + c);
      }
    }
  }

  return {
    rowCount: rowCount,
    seqElapsedMs: seqMs,
    batchElapsedMs: batchMs,
    outputMatch: outputMatch,
    sampleFirstRow: batchOut[0],
    sampleLastRow: batchOut[rowCount - 1],
  };
}
```

## Node.js 記事コード自動抽出・一次検証ログ

本記事に掲載した 6 モジュール（`01_config_and_lock` 〜 `06_batch_benchmark`）は、マークダウンから直接抽出して Node.js 上の GAS モック環境（`/tmp/verify_gas_pipeline.js`）で全 11 ケースの自動テストを通過しています。

### 検証ログ（一次実測出力）

```text
[PASS] T01_TAX_BOUNDARIES: FLOOR/HALF_UP/CEIL境界値と空セル異常を全件検証
[PASS] T02_QUARANTINE: 正常1件VALIDATED・不正1件QUARANTINED隔離を確認
[PASS] T03_T04_CHUNK_CURSOR_GUARD: チャンク2列限定書込(200行)と行減少後カーソル折り返し回収を確認
[PASS] T05_LOCK_CONTENTION: LockService競合時に安全スキップを確認
[PASS] T06_T07_STAGE_GUARD_AND_CLOSING: PENDING残存ブロック・税率別一括端数(1104+110=1214)・二重計上防止を確認
[PASS] T08_T09_T10_PDF_SPEC_FAULT_IDEMPOTENT: gid/flush順序・残骸クリア・2社目障害保全・ソフトリミット再開・孤児救済・rev2改定を確認
[PASS] T11_BENCHMARK_EQUIVALENCE: rows=1000, seqCalls=8000, batchCalls=2 (-99.975%), seqMs=6.2ms, batchMs=3.82ms, outputMatch=true

=== SUMMARY: ALL 7 SUITES PASSED (Node v24.20.0) ===
```

※ベンチマークの実行時間は Node.js モック上の純粋なラッパー実行値です。実 GAS 環境では Google Sheets API 呼び出し 1 回ごとに数十ミリ秒の RPC 往復遅延が加算されるため、API 呼び出し回数 **8,000 回 → 2 回（99.975% 削減）** の差がそのまま数分単位の所要時間差となって現れます。

---

## 本番導入をさらに短縮するための関連リソース

本記事の設計パターンを自分のスプレッドシート構成へ素早く適用したい場合、以下のツール・テンプレートを段階的に活用できます。

- **バッチ分割・トリガー設計の試算（無料ツール）**
  行数・1 チャンクあたりの処理時間・安全マージンから、6 分制限に収まるチャンクサイズと再開トリガー骨格をブラウザ上で生成できます。
  [GAS バッチ処理ジェネレーター（無料・外部通信なし）](https://dev-automation-portfolio.pages.dev/gas_batch_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=gas_sales_pipeline)

- **Zenn 本（全6章・第1〜2章無料公開／2,400円）**
  本記事の排他・冪等・チャンク再開に加え、`PropertiesService` チェックポイント・サーキットブレーカー・指数バックオフ＆DLQ 安全リプレイ・`doPost` HMAC-SHA256 署名検証・サイレント障害監視＆復旧 Runbook までを Node.js 23/23 PASS の実測コード付きで 1 本の本番アーキテクチャとして体系化しています。
  [GAS業務自動化実務ハンドブック（Zenn）](https://zenn.dev/bikabun06/books/gas-production-automation-handbook?utm_source=zenn&utm_medium=article&utm_campaign=gas_sales_pipeline)

- **実務テンプレート一式（BOOTH）**
  `RawDeals` / `Quarantine` / `MonthlySummary` / `InvoiceTemplate` / `InvoiceLedger` のシート構成・排他制御・端数処理・PDF 冪等発行を統合した導入テンプレートを公開しています。
  [GAS 売上・請求自動化パイプライン 実務テンプレート（BOOTH）](https://pepesoft.booth.pm/items/9356837?utm_source=zenn&utm_medium=article&utm_campaign=gas_sales_pipeline)

- **運用設計・導入チェックリスト解説（note）**
  権限設計・エラー通知・月次締めオペレーションの分担など、社内展開時に躓きやすい運用面のポイントをまとめています。
  [スプレッドシート×GAS 請求自動化を社内運用に乗せる設計ガイド（note）](https://note.com/real_alpaca3176/n/nf7fc2b345c18?utm_source=zenn&utm_medium=article&utm_campaign=gas_sales_pipeline)


:::message
**無料ブラウザ生成ツール・買い切りテンプレート（アフィリエイトなし）**
- [GAS doPost HMAC署名検証＆DLQ雛形ジェネレーター（無料）](https://dev-automation-portfolio.pages.dev/gas_webhook_hmac_dlq_generator_ja?utm_source=zenn&utm_medium=article_cta&utm_campaign=gas_hmac_gen)
- [GAS営業自動化テンプレート（BOOTH 9356837・¥3,980）](https://pepesoft.booth.pm/items/9356837?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9356837)
:::
