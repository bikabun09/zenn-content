---
title: "GASの6分制限と二重実行を防ぐ：冪等バッチ・LockService・エラー隔離の実装パターン"
emoji: "🛡️"
type: "tech"
topics: ["gas", "googleappsscript", "spreadsheet", "javascript", "automation"]
published: true
---

Google Apps Script（GAS）でスプレッドシートを起点とした定時バッチを運用していると、規模が大きくなったタイミングで次の3つの事故に必ずぶつかります。

1. **6分実行制限による途中終了と二重処理**：途中でタイムアウトし、次回トリガーで先頭から再実行されてメールやAPIが重複送信される
2. **トリガー多重起動による競合**：前回の処理が終わる前に次回トリガーや手動実行が重なり、シート状態が壊れる
3. **1行の不正データによる全件停止**：メールアドレス形式エラーや一時的なHTTP 500が1件出ただけで残り数百行が止まる

本記事では、これらをまとめて防ぐ **「LockService排他制御＋シート基準の冪等キー管理＋行単位エラー隔離＋時間バジェット継続トリガー」** の実装パターンと、Node.jsモック環境での検証結果を解説します。

設定を入力してそのままコピペ／ダウンロードできるブラウザ完結（外部通信ゼロ）の雛形ジェネレータも公開しています。

- 無料ツール：[GAS 冪等バッチ＆LockService・エラー隔離 雛形ジェネレータ](https://dev-automation-portfolio.pages.dev/gas_batch_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=gas_idempotent)

## 設計の全体像（4つの防衛線）

| 防衛線 | 対象リスク | 実装方針 |
|---|---|---|
| 排他制御 | 多重起動・競合 | `LockService.getScriptLock()` の `tryLock` と `finally` での確実な `releaseLock` |
| 冪等性 | 途中中断後の二重実行・重複行 | シート全行を1回で読込し、`status === "DONE"` の `idempotency_key` を `Set` 化 |
| エラー隔離 | 1件失敗による全件停止 | 1レコードごとに `try/catch`、`retry_count` 加算、上限到達行は `DEAD_LETTER` 化 |
| 実行時間管理 | 6分タイムアウト | 安全上限（例：240秒）または件数上限で中断し、一括保存後に単発の継続トリガーを作成 |

### なぜ `PropertiesService` ではなくシート基準で冪等キーを持つのか

冪等キーの保存先として `PropertiesService` を使う実装も見かけますが、GASの `PropertiesService` には **1プロパティ9KB・全体500KB** という容量制限があります。数千行規模のバッチでは早晩上限に当たります。

一方、処理対象シート自体に `idempotency_key` と `status` 列を持たせ、開始時に `getDataRange().getValues()` を1回だけ呼んで既処理キーをインメモリ `Set` へ展開する方式であれば、追加のストレージ上限を気にせず、**「前回実行済みの行」と「同一シート内に誤って混入した重複キー行」の両方** を1パスで抑止できます。

## 検証済み実装コード（GAS V8）

シート側に `idempotency_key` / `status` / `retry_count` / `updated_at` / `last_error` の5列を用意して動作させる基本構成です。

```javascript
const BATCH_CONFIG = {
  HANDLER_NAME: "runIdempotentBatch",
  SHEET_NAME: "BatchQueue",
  ERROR_SHEET_NAME: "ErrorLog",
  HEADER_ROWS: 1,
  COLS: {
    KEY: "idempotency_key",
    STATUS: "status",
    RETRY: "retry_count",
    UPDATED: "updated_at",
    ERROR: "last_error"
  },
  LOCK_TYPE: "script",
  LOCK_TIMEOUT_MS: 10000,
  MAX_RUNTIME_MS: 240000,
  BATCH_LIMIT: 100,
  MAX_RETRIES: 3,
  ENABLE_RESUME_TRIGGER: true,
  RESUME_DELAY_MIN: 1,
  DRY_RUN_DEFAULT: false
};

function runIdempotentBatch(options) {
  const startMs = Date.now();
  const opts = options || {};
  const dryRun = opts.dryRun !== undefined ? Boolean(opts.dryRun) : BATCH_CONFIG.DRY_RUN_DEFAULT;
  const runId = Utilities.getUuid().slice(0, 8);
  const lock = BATCH_CONFIG.LOCK_TYPE === "document"
    ? LockService.getDocumentLock()
    : LockService.getScriptLock();

  if (!lock.tryLock(BATCH_CONFIG.LOCK_TIMEOUT_MS)) {
    Logger.log(JSON.stringify({ event: "LOCK_SKIPPED", runId: runId }));
    return { status: "LOCKED_SKIPPED", runId: runId, elapsedMs: Date.now() - startMs };
  }

  const stats = {
    processed: 0, succeeded: 0, failed: 0, deadLettered: 0,
    skippedDone: 0, skippedDuplicate: 0, skippedMaxRetry: 0, hasMore: false
  };
  let dirty = false;
  const errorLogs = [];
  let ss = null;
  let sheet = null;
  let allValues = null;

  try {
    ss = SpreadsheetApp.getActiveSpreadsheet();
    sheet = ss.getSheetByName(BATCH_CONFIG.SHEET_NAME);
    if (!sheet) throw new Error("Sheet not found: " + BATCH_CONFIG.SHEET_NAME);

    allValues = sheet.getDataRange().getValues();
    if (allValues.length <= BATCH_CONFIG.HEADER_ROWS) {
      return Object.assign({ status: "EMPTY", runId: runId, elapsedMs: Date.now() - startMs }, stats);
    }

    const headers = allValues[BATCH_CONFIG.HEADER_ROWS - 1].map(h => String(h).trim());
    const idx = resolveColumnIndexes_(headers, BATCH_CONFIG.COLS);

    // 1. 既処理 DONE キーを Set 化（同一シート内の重複キーも抑止）
    const doneKeys = new Set();
    for (let r = BATCH_CONFIG.HEADER_ROWS; r < allValues.length; r++) {
      const k = String(allValues[r][idx.KEY] == null ? "" : allValues[r][idx.KEY]).trim();
      const st = String(allValues[r][idx.STATUS] == null ? "" : allValues[r][idx.STATUS]).trim().toUpperCase();
      if (k && st === "DONE") doneKeys.add(k);
    }

    // 2. 行ループ（バジェット監視・重複抑止・行単位エラー隔離）
    for (let r = BATCH_CONFIG.HEADER_ROWS; r < allValues.length; r++) {
      const row = allValues[r];
      const key = String(row[idx.KEY] == null ? "" : row[idx.KEY]).trim();
      const status = String(row[idx.STATUS] == null ? "" : row[idx.STATUS]).trim().toUpperCase();
      const retryCount = parseInt(row[idx.RETRY], 10) || 0;

      if (status === "DONE") { stats.skippedDone++; continue; }
      if (status === "SKIPPED_DUP") { stats.skippedDuplicate++; continue; }
      if (status === "DEAD_LETTER" || (status === "ERROR" && retryCount >= BATCH_CONFIG.MAX_RETRIES)) {
        if (status !== "DEAD_LETTER" && !dryRun) {
          row[idx.STATUS] = "DEAD_LETTER";
          row[idx.UPDATED] = nowIso_();
          dirty = true;
        }
        stats.skippedMaxRetry++;
        continue;
      }

      if (stats.processed >= BATCH_CONFIG.BATCH_LIMIT || (Date.now() - startMs) >= BATCH_CONFIG.MAX_RUNTIME_MS) {
        stats.hasMore = true;
        break;
      }

      if (!key) {
        if (!dryRun) {
          row[idx.STATUS] = "DEAD_LETTER";
          row[idx.UPDATED] = nowIso_();
          row[idx.ERROR] = "EMPTY_IDEMPOTENCY_KEY";
          errorLogs.push([nowIso_(), runId, r + 1, "", retryCount, "EMPTY_IDEMPOTENCY_KEY"]);
          dirty = true;
        }
        stats.failed++;
        stats.deadLettered++;
        continue;
      }

      if (doneKeys.has(key)) {
        if (!dryRun) {
          row[idx.STATUS] = "SKIPPED_DUP";
          row[idx.UPDATED] = nowIso_();
          row[idx.ERROR] = "DUPLICATE_KEY_ALREADY_DONE";
          dirty = true;
        }
        stats.skippedDuplicate++;
        continue;
      }

      const record = buildRecord_(headers, row, r + 1);
      stats.processed++;
      try {
        if (!dryRun) processRecord_(record, BATCH_CONFIG);
        doneKeys.add(key);
        if (!dryRun) {
          row[idx.STATUS] = "DONE";
          row[idx.UPDATED] = nowIso_();
          row[idx.ERROR] = "";
          dirty = true;
        }
        stats.succeeded++;
      } catch (err) {
        const nextRetry = retryCount + 1;
        const isDead = nextRetry >= BATCH_CONFIG.MAX_RETRIES;
        const errMsg = truncateError_(err);
        if (!dryRun) {
          row[idx.RETRY] = nextRetry;
          row[idx.STATUS] = isDead ? "DEAD_LETTER" : "ERROR";
          row[idx.UPDATED] = nowIso_();
          row[idx.ERROR] = errMsg;
          errorLogs.push([nowIso_(), runId, r + 1, key, nextRetry, errMsg]);
          dirty = true;
        }
        stats.failed++;
        if (isDead) stats.deadLettered++;
      }
    }

    return Object.assign({
      status: stats.hasMore ? "PARTIAL_RESUMING" : "COMPLETED",
      runId: runId,
      dryRun: dryRun,
      elapsedMs: Date.now() - startMs
    }, stats);
  } finally {
    try {
      if (dirty && !dryRun && sheet && allValues && allValues.length > 0) {
        sheet.getRange(1, 1, allValues.length, allValues[0].length).setValues(allValues);
      }
      if (!dryRun && ss && errorLogs.length > 0) {
        appendErrorLogs_(ss, BATCH_CONFIG.ERROR_SHEET_NAME, errorLogs);
      }
      if (BATCH_CONFIG.ENABLE_RESUME_TRIGGER && !dryRun) {
        clearResumeTriggers_(BATCH_CONFIG.HANDLER_NAME);
        if (stats.hasMore) scheduleResumeTrigger_(BATCH_CONFIG.HANDLER_NAME, BATCH_CONFIG.RESUME_DELAY_MIN);
      }
    } finally {
      lock.releaseLock();
    }
  }
}
```

### 実装上の3つの注意点

1. **一括I/OでRPC回数を削減する**：行ごとに `getRange().setValue()` を呼ぶと1,000行×4列で数千回のAPI呼び出しが発生し、それだけで6分制限に近づきます。配列上で更新し、`finally` 内で1回の `setValues()` にまとめる構造にしています。
2. **`lock.releaseLock()` の二重保護**：シート書き戻しやトリガー操作自体が例外を投げた場合でもロックが残留しないよう、`finally` ブロックをネストして確実に解放しています。
3. **外部API連携時の厳密な冪等性**：外部API送信成功直後にシート保存前で異常終了するケースに備える場合、API側がサポートしていればリクエストヘッダに `Idempotency-Key` として同じキーを渡す運用を併用するのが安全です。

## Node.js モック環境での検証・1,000行計測結果

生成されたコードについて、`SpreadsheetApp` / `LockService` / `ScriptApp` をモックした Node.js（VM）テストハーネスで以下を自動検証しました。

### 機能テスト結果

- **冪等性・重複抑止（初回＋再実行）**：既処理 `DONE` 行のスキップ、同一シート内重複キーの `SKIPPED_DUP` 化、2回目再実行時に失敗修正行のみが再処理されることを確認（PASS）
- **エラー隔離・DEAD_LETTER遷移**：例外発生行の `ERROR` 記録および `retry_count >= MAX_RETRIES` 行の `DEAD_LETTER` 隔離、`ErrorLog` シートへの一括追記を確認（PASS）
- **ロック競合**：`tryLock() === false` 時に `LOCKED_SKIPPED` で即終了し、シート読込および `releaseLock()` を呼ばないことを確認（PASS）
- **上限中断・継続トリガー**：上限到達時に `PARTIAL_RESUMING` を返し、処理済み行を保存した上で継続トリガーが1件だけ作成されることを確認（PASS）

### 1,000行バッチ（内訳：既処理200・正常700・重複50・エラー50）の実測値

※以下はローカル Node.js モック環境での計測値です（実GAS環境では外部APIや `SpreadsheetApp` の通信レイテンシが加算されます）。

| 計測項目 | 実測値 |
|---|---|
| 対象データ行数 | 1,000 行 |
| 正常完了（succeeded） | 700 行 |
| エラー隔離（failedIsolated） | 50 行 |
| 既処理スキップ（skippedDone） | 200 行 |
| 重複キー抑止（skippedDuplicate） | 50 行 |
| `getValues()` 呼び出し回数 | 1 回 |
| `setValues()` 呼び出し回数（データシート＋ErrorLog新規作成＆追記） | 3 回 |
| ローカルモック処理時間 | 6.75 ms |

素朴なセル単位書き込み（1,000行×4列＝最大4,000回の `setValue`）と比較して、シートI/O回数を一括処理の数回へ圧縮できています。

## 雛形ジェネレータと関連リソース

シート名・列名・リトライ上限・処理プリセット（汎用／Webhook／メール送信／シート同期）に合わせてコードを自動生成できる無料ツールを公開しています。ブラウザ内のJavaScriptのみで完結し、入力値が外部へ送信されることはありません。

- **無料ジェネレータ（通信ゼロ・単一HTML）**：[GAS 冪等バッチ＆LockService・エラー隔離 雛形ジェネレータ](https://dev-automation-portfolio.pages.dev/gas_batch_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=gas_idempotent)

実務向けのGAS自動化設計メモやテンプレート構成をまとめて確認したい場合は、以下の書籍・記事・配布物も参考にしてください。

- **Zenn 本（全6章・第1〜2章無料公開／2,400円）**：[GAS業務自動化実務ハンドブック](https://zenn.dev/bikabun06/books/gas-production-automation-handbook?utm_source=zenn&utm_medium=article&utm_campaign=gas_idempotent)（6分制限突破・`LockService`・べき等キー・指数バックオフ＆DLQ・`doPost` Webhook署名検証・監視＆復旧Runbookを Node.js 23/23 PASS 実測コード付きで体系化）
- **note 実践解説**：[スプレッドシート自動化・GAS運用設計メモ](https://note.com/real_alpaca3176/n/nf7fc2b345c18?utm_source=zenn&utm_medium=article&utm_campaign=gas_idempotent)
- **BOOTH テンプレート配布**：[GAS業務自動化テンプレート集](https://pepesoft.booth.pm/items/9356837?utm_source=zenn&utm_medium=article&utm_campaign=gas_idempotent)

## 運用チェックリスト（導入後の小ワザ）

- **スタンドアロンGASで使う場合**：`SpreadsheetApp.getActiveSpreadsheet()` を `SpreadsheetApp.openById(SHEET_ID)` に置き換えてください。
- **`DEAD_LETTER` 行を再投入したい場合**：元データの不備を修正したうえで、`status` を `PENDING`、`retry_count` を `0` に戻せば次回バッチで再処理されます。
- **初回導入時は `Dry-Run` から**：`runIdempotentBatch({ dryRun: true })` でログ上の対象件数・重複件数を確認してから本番トリガーを登録すると安全です。


:::message
**無料ブラウザ生成ツール・買い切りテンプレート（アフィリエイトなし）**
- [GAS doPost HMAC署名検証＆DLQ雛形ジェネレーター（無料）](https://dev-automation-portfolio.pages.dev/gas_webhook_hmac_dlq_generator_ja?utm_source=zenn&utm_medium=article_cta&utm_campaign=gas_hmac_gen)
- [GAS営業自動化テンプレート（BOOTH 9356837・¥3,980）](https://pepesoft.booth.pm/items/9356837?utm_source=zenn&utm_medium=article_cta&utm_campaign=booth_9356837)
:::
