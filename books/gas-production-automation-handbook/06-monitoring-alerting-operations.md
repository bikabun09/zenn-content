---
title: "第6章 構造化ログ・サイレント障害検知・アラート運用と障害復旧Runbook"
free: false
---

# 第6章 構造化ログ・サイレント障害検知・アラート運用と障害復旧Runbook

第 2 章〜第 5 章で、排他制御・べき等性・時間バジェット分割再開・指数バックオフ＆DLQ・Webhook 署名検証までを組み上げました。しかし、本番運用の現場で最も頻繁に発生するトラブルは、コードのバグそのものよりも**「いつの間にかトリガーが止まっていて数日後に業務部門から指摘される（サイレント障害）」**と**「外部障害のたびに毎分通知が飛び続けて誰もアラートを見なくなる（通知嵐 / Alert Fatigue）」**の 2 つです。

本章では、個人から少人数チームでも無理なく維持できる観測性・監視・復旧体制を、`examples/gas_advanced_patterns.mjs` の実装と Node.js 実測ログをもとに標準化します。

---

## 6.1 1 実行 1 レコードの構造化実行ログと障害隔離

GAS 標準の「実行数」画面や Cloud Logging は調査に有用ですが、保持期間や一覧集計に制約があります。そこで本番運用では、**`console.log(JSON.stringify(entry))` による標準出力**と、**スプレッドシート内 `ExecutionLog` シートへの 1 実行 1 行サマリー追記**を併用します。

### `ExecutionLog` シート必須メトリクス定義表

| 列名 | 型 | 記録内容 | 監視・分析での用途 |
|---|---|---|---|
| `executedAt` | ISO-8601 文字列 | 実行完了時刻（UTC） | 日次ダイジェスト集計・時系列追跡 |
| `batchId` | `string` | バッチ識別子（分割再開時は継承） | DLQ シートの `batch_id` との突合 |
| `triggerType` | `string` | `SCHEDULED` / `RESUME` / `MANUAL` | 手動実行や再開連鎖の切り分け |
| `status` | `string` | `COMPLETED` / `PAUSED_TIME_BUDGET` / `LOCK_CONTENTION` / `ABORTED_*` | 異常終了・競合頻度の定量監視 |
| `processed` / `skippedDone` / `skippedDuplicate` | `integer` | 処理成功件数・既処理スキップ・重複排除件数 | 処理量推移と重複異常の検知 |
| `deadLettered` | `integer` | 当該実行で DLQ 隔離された件数 | DLQ 急増アラートのトリガ |
| `elapsedMs` | `integer` | 実行所要時間（ms） | 安全時間上限（240 秒）接近トレンドの監視 |
| `resumeCount` / `scheduledResume` | `integer` / `boolean` | 連続再開回数・継続トリガー登録有無 | 6 分制限圧迫の早期検知 |
| `errorSummary` | `string` | 異常時の要約メッセージ（秘匿情報なし） | 一次切り分けの即時判断 |

### ログ肥大化防止（ローテーション）とログ障害隔離

スプレッドシートには 1,000 万セルの上限があるため、`ExecutionLog` を無制限に追記し続けると数か月〜1 年でシート読み込みが極端に重くなります。また、ログシートへの書き込み自体が一時エラーを起こしたときに、業務本体の完了結果や `releaseLock()` を壊してはなりません。

`examples/gas_advanced_patterns.mjs` の `appendExecutionLogSafely()` は、**独立した `try/catch` でログ失敗を完全隔離しつつ、上限行数（例：1,000 行）を超過した古い行を自動ローテーション**します。

```javascript
export function appendExecutionLogSafely(logStore, entry, options = {}) {
  const { maxRows = 1000 } = options;
  try {
    if (typeof logStore.appendRow === "function") {
      logStore.appendRow(entry);
    } else if (Array.isArray(logStore.rows)) {
      logStore.rows.push(entry);
    } else {
      throw new Error("Invalid logStore");
    }

    let rotatedCount = 0;
    if (Array.isArray(logStore.rows) && logStore.rows.length > maxRows) {
      rotatedCount = logStore.rows.length - maxRows;
      logStore.rows.splice(0, rotatedCount);
    }
    return { ok: true, rotatedCount, error: null };
  } catch (err) {
    return { ok: false, rotatedCount: 0, error: err.message };
  }
}
```

---

### 観測性・デッドマン監視・通知スロットリング構成図

```text
[本番バッチ実行 (runAdvancedBatch)]
   ├── 完了時 (COMPLETED) ─▶ PropertiesService: LAST_HEALTHY_RUN_AT 更新
   └── 全終了パス ─────────▶ appendExecutionLogSafely() (独立try/catch + maxRowsローテーション)
                                 ├── console.log(JSON) (Cloud Logging)
                                 └── ExecutionLogシート (1実行1行) ──▶ [日次ダイジェスト集計]

[軽量ヘルスチェック (runHealthCheckMonitor / 1時間毎)]
   ├── LAST_HEALTHY_RUN_AT 遅延 ──▶ SILENT_FAILURE_DETECTED
   ├── BATCH_CHECKPOINT_V1 滞留 ──▶ STALE_CHECKPOINT_DETECTED
   └── MailApp残量低下 ───────────▶ LOW_MAIL_QUOTA_WARNING
                                         │
                                         ▼
                       [sendThrottledAlert (30分クールダウン)]
                          ├── 期間内再発 ─▶ 送信抑制 (suppressedCount++)
                          └── 初回/期間外 ─▶ Slack Webhook送信 ──(失敗)──▶ MailAppフォールバック
```

---

## 6.2 サイレント障害（トリガー停止・滞留 CP・クォータ枯渇）の検知設計

トリガーの自動無効化、実行アカウントの OAuth 失効、あるいは `MailApp` / `UrlFetchApp` の日次クォータ枯渇が起きると、バッチ内部の `catch` 節すら呼ばれず無音で止まります。このサイレント障害を捕捉するのが**デッドマン監視（ハートビート検査）**です。

### 3 つの監視シグナルと検知基準

| シグナルコード | 重要度 | 検知条件 | 想定される根本原因 |
|---|---|---|---|
| `SILENT_FAILURE_DETECTED` | `CRITICAL` | `clock.now() - LAST_HEALTHY_RUN_AT > maxHealthyGapMs`（例：定時間隔 × 2 + 余裕分） | 定時トリガー消失・OAuth 失効・実行時間クォータ枯渇 |
| `STALE_CHECKPOINT_DETECTED` | `HIGH` | `BATCH_CHECKPOINT_V1` が存在し、`clock.now() - updatedAt > maxCheckpointAgeMs`（例：30 分） | サーキットブレーカー停止放置・継続トリガー発火失敗 |
| `LOW_MAIL_QUOTA_WARNING` | `WARNING` | `MailApp.getRemainingDailyQuota() < minMailQuota`（例：20 通） | 配信件数急増・ループ異常によるクォータ枯渇前兆 |

本処理が `COMPLETED` で正常完了した直後に `recordHealthyHeartbeat(props, clock.now())` で最終正常時刻を更新し、別の軽量監視トリガー（例：1 時間ごと）または外部監視から `evaluateSystemHealth()` を実行することで、無音停止を数十分〜数時間以内に確実に検知できます。

---

### デッドマン監視の実装（`examples/gas_advanced_patterns.mjs` より抜粋）

```javascript
export function evaluateSystemHealth({
  properties,
  clock,
  heartbeatKey = "LAST_HEALTHY_RUN_AT",
  maxHealthyGapMs = 60 * 60 * 1000,
  checkpointKey = "BATCH_CHECKPOINT_V1",
  maxCheckpointAgeMs = 30 * 60 * 1000,
  remainingMailQuota = null,
  minMailQuota = 20,
}) {
  const nowMs = clock.now();
  const alerts = [];

  const lastHealthyRaw = properties.getProperty(heartbeatKey);
  if (!lastHealthyRaw || nowMs - Number(lastHealthyRaw) > maxHealthyGapMs) {
    alerts.push({
      code: "SILENT_FAILURE_DETECTED",
      severity: "CRITICAL",
      message: lastHealthyRaw
        ? `Last healthy run exceeded threshold (${nowMs - Number(lastHealthyRaw)}ms > ${maxHealthyGapMs}ms)`
        : "No healthy heartbeat recorded yet",
    });
  }

  const cpRaw = properties.getProperty(checkpointKey);
  if (cpRaw) {
    try {
      const cp = JSON.parse(cpRaw);
      const ageMs = nowMs - Number(cp.updatedAt || 0);
      if (ageMs > maxCheckpointAgeMs) {
        alerts.push({
          code: "STALE_CHECKPOINT_DETECTED",
          severity: "HIGH",
          message: `Checkpoint "${checkpointKey}" stale for ${ageMs}ms (> ${maxCheckpointAgeMs}ms) at nextIndex=${cp.nextIndex}`,
        });
      }
    } catch {
      alerts.push({
        code: "CORRUPTED_CHECKPOINT_DETECTED",
        severity: "CRITICAL",
        message: `Checkpoint "${checkpointKey}" contains invalid JSON`,
      });
    }
  }

  if (typeof remainingMailQuota === "number" && remainingMailQuota < minMailQuota) {
    alerts.push({
      code: "LOW_MAIL_QUOTA_WARNING",
      severity: "WARNING",
      message: `Remaining daily mail quota low (${remainingMailQuota} < ${minMailQuota})`,
    });
  }

  return { healthy: alerts.length === 0, checkedAt: nowMs, alerts };
}
```

---

## 6.3 アラート通知のスロットリング（重複抑制）と日次ダイジェスト

外部 API が 2 時間障害を起こしたとき、5 分間隔のトリガーが毎回 Slack へ通知すると 24 通の同一アラートが飛び、運用者がチャネルをミュートする原因になります。

### 通知設計の 2 段階分離とクールダウン制御

| 通知種別 | 対象イベント | 送信ポリシー |
|---|---|---|
| **即時アラート**（Slack Webhook 等） | サーキットブレーカー停止、サイレント障害検知、401 フェイルファスト、Webhook 署名失敗スパイク | **エラー種別キー（`ALERT_COOLDOWN::<alertKey>`）ごとに 30〜60 分クールダウン**。期間内の再発は送信せず `suppressedCount` のみ加算し、クールダウン明けの再発報に「直前期間の抑制件数」を添えて通知 |
| **日次ダイジェスト**（1 日 1 回定時） | `ExecutionLog` の対象日集計（総実行回数・処理件数・DLQ 件数・ロック競合回数・最大 `elapsedMs`） | 正常運用時も 1 日 1 通の定時サマリーで稼働証明と性能劣化トレンドを可視化 |

さらに、`sendThrottledAlert()` では**主通知チャネル（Slack Webhook 等）が 500 エラーやタイムアウトで失敗した際に、`fallbackNotifier`（`MailApp.sendEmail` 等）へ自動切替するフォールバック**を組み込んでいます。

### 本番 GAS 向け監視・通知エントリポイント例

```javascript
/** 1時間ごとの軽量ヘルスチェック用トリガー関数 */
function runHealthCheckMonitor() {
  const props = PropertiesService.getScriptProperties();
  const clock = { now: () => Date.now() };
  const health = evaluateSystemHealth({
    properties: props,
    clock,
    maxHealthyGapMs: 60 * 60 * 1000,
    maxCheckpointAgeMs: 30 * 60 * 1000,
    remainingMailQuota: MailApp.getRemainingDailyQuota(),
    minMailQuota: 20,
  });

  if (!health.healthy) {
    for (const alert of health.alerts) {
      sendThrottledAlert({
        alertKey: alert.code,
        severity: alert.severity,
        message: alert.message,
        properties: props,
        clock,
        notifier: (payload) => postSlackAlert_(payload),
        fallbackNotifier: (payload) => sendFallbackMail_(payload),
        cooldownMs: 30 * 60 * 1000,
      });
    }
  }
}
```

---

```javascript
/** 本番 GAS 用: Slack Incoming Webhook 送信（muteHttpExceptions 必須） */
function postSlackAlert_(payload) {
  const webhookUrl = PropertiesService.getScriptProperties().getProperty("ALERT_SLACK_WEBHOOK_URL");
  if (!webhookUrl) {
    throw new Error("ALERT_SLACK_WEBHOOK_URL is not configured");
  }
  const text = [
    `[${payload.severity}] ${payload.alertKey}`,
    payload.message,
    payload.previouslySuppressed > 0
      ? `(直前クールダウン期間中の抑制件数: ${payload.previouslySuppressed} 件)`
      : "",
  ]
    .filter(Boolean)
    .join("\n");

  const resp = UrlFetchApp.fetch(webhookUrl, {
    method: "post",
    contentType: "application/json",
    muteHttpExceptions: true,
    payload: JSON.stringify({ text }),
  });
  if (resp.getResponseCode() < 200 || resp.getResponseCode() >= 300) {
    throw new Error(`Slack webhook failed: HTTP ${resp.getResponseCode()}`);
  }
}

/** 本番 GAS 用: 主通知失敗時のメールフォールバック送信 */
function sendFallbackMail_(payload) {
  const to = PropertiesService.getScriptProperties().getProperty("ALERT_FALLBACK_EMAIL");
  if (!to || MailApp.getRemainingDailyQuota() <= 0) {
    throw new Error("Fallback email unavailable or mail quota exhausted");
  }
  MailApp.sendEmail({
    to,
    subject: `[GAS Alert Fallback][${payload.severity}] ${payload.alertKey}`,
    body: `${payload.message}\nPrimary channel error: ${payload.primaryError || "N/A"}`,
  });
}

/** 1日1回の定時トリガーから呼ぶ日次ダイジェスト通知 */
function runDailyDigestReport() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("ExecutionLog");
  const values = sheet.getDataRange().getValues();
  const rows = values.slice(1).map((r) => ({
    executedAt: String(r[0]),
    status: String(r[3]),
    processed: Number(r[4] || 0),
    deadLettered: Number(r[7] || 0),
    elapsedMs: Number(r[8] || 0),
  }));
  const targetDate = Utilities.formatDate(new Date(), "UTC", "yyyy-MM-dd");
  const digest = buildDailyDigest(rows, targetDate);
  postSlackAlert_({
    alertKey: "DAILY_DIGEST",
    severity: "INFO",
    message: `Date=${digest.date} | Runs=${digest.totalRuns} | Processed=${digest.totalProcessed} | DLQ=${digest.totalDeadLettered} | LockContention=${digest.lockContentionCount} | Aborted=${digest.abortedCount} | MaxElapsed=${digest.maxElapsedMs}ms`,
    previouslySuppressed: 0,
  });
}
```

---

## 6.4 Node.js 実機単体テストと実測 PASS ログ

本章の構造化ログ・ローテーション・サイレント障害検知・通知スロットリング・Runbook 復旧のべき等性は、`examples/test_gas_advanced_patterns.mjs` の **A14〜A17** で検証されています。

| テスト ID | 検証シナリオ | 主なアサーション内容 |
|---|---|---|
| **A14** | 4 終了パスのログ生成・`maxRows = 3` ローテーション・ログ書込例外模擬 | 全パス統一スキーマ生成、最古行 `b_0` が削除され最新 3 件維持、書込失敗時は例外を握り `ok: false` 返却 |
| **A15** | 正常時 → 65 分無更新＋35 分滞留 CP＋メール残量 10 通 | 正常時 `healthy: true`、異常時は 3 種のアラートコードを漏れなく同時検知 |
| **A16** | 30 分内に同一エラー 5 回・別エラー 1 回・クールダウン後再発・主通知失敗・日次集計 | 同一エラーは 1 回のみ発火（抑制 4 回）、別種別は即発火、再発報で `previouslySuppressed === 4`、障害時フォールバック切替、日次集計完全一致 |
| **A17** | 401 連続で `ABORTED_FAIL_FAST` 停止 → 原因解消し手動再実行 | 既処理 `rb::1` を重複実行せず（`skippedDone: 1`）、残件 `rb::2〜4` のみ完走 |

Node.js v24.20.0 での実測 PASS ログ（A14〜A17 および全 17 ケースサマリー）は以下の通りです。

```bash
$ node examples/test_gas_advanced_patterns.mjs
[PASS] A14 [Ch6:構造化ログ＆ローテーション＆障害隔離] 全終了パスのメトリクス統一・上限ローテーション・ログ失敗耐性を検証する (1ms)
[PASS] A15 [Ch6:サイレント障害検知] ハートビート遅延・滞留チェックポイント・メールクォータ低下を検知する (0ms)
[PASS] A16 [Ch6:通知スロットリング＆フォールバック＆日次ダイジェスト] 同一エラー5回を1回へ抑制し障害時フォールバックと日次集計を検証する (1ms)
[PASS] A17 [Ch6:Runbook手動復旧のべき等性] 異常停止後に原因解消して手動再実行しても既処理行を再実行せず残件完走する (0ms)
-----------------------------------------------------------------------------
SUMMARY: 17/17 PASSED, 0 FAILED (12ms)
```

あわせて第 2 章のコアテスト（`node examples/test_gas_patterns.mjs`）も **6/6 PASSED（5ms）** を維持しており、合計 **23 ケース** の正常系・異常系が外部依存ゼロのローカル Node.js 環境で再現検証できます。

---

## 6.5 総合障害復旧 Runbook と四半期棚卸しチェックリスト

運用中に発生する代表的な 4 障害について、一次切り分けから恒久復旧までを 1 枚に集約します。

| 障害パターン | 検知シグナル | 一次確認 | 暫定回避・恒久復旧 | 復旧確認 |
|---|---|---|---|---|
| **1. ロック競合連続** | `ExecutionLog` に `LOCK_CONTENTION` が 3 回以上連続 | トリガー一覧の重複登録有無、前回実行の `elapsedMs` 肥大化を確認 | 重複トリガーを削除し、処理件数増なら `timeBudgetMs` またはバッチ間隔を調整 | 次回定時実行が `COMPLETED` または正常な `PAUSED_TIME_BUDGET` で終了 |
| **2. チェックポイント停滞・CB 停止** | `ABORTED_RESUME_LIMIT` / `ABORTED_STALL_LOOP` / `STALE_CHECKPOINT_DETECTED` | `BATCH_CHECKPOINT_V1` の `nextIndex` と対象シート行の `last_error` を確認 | 不良 1 行を `DEAD_LETTER` 隔離し、`resumeCount`・`stallCount` を `0` にして `runBatchResume` を手動実行 | 完走後に CP 削除済み、継続トリガー 0 件 |
| **3. DLQ 急増・401 フェイルファスト** | `ABORTED_FAIL_FAST` または `deadLettered` 急増 | DLQ の `statusCode`（401/429/503/400）を集計して原因を切り分け | 401 はトークン更新、データ不備は修正後に対象行のみ `REQUEUE` へ変更し `replayDlqRecords` 実行 | DLQ が `REPLAYED`、本シートが `DONE`、残件 `PENDING` が完走 |
| **4. サイレント障害・Webhook 401** | `SILENT_FAILURE_DETECTED` または監査ログ `SIGNATURE_MISMATCH` 急増 | トリガー有効状態・アカウント OAuth 状態・送信元シークレット更新履歴を確認 | トリガー再作成・再認可、または第 5 章の 2 鍵ローテーション手順で新鍵切替 | `LAST_HEALTHY_RUN_AT` 更新、`200 ACCEPTED` と日次ダイジェスト正常化 |

### 属人化を防ぐ四半期棚卸しチェックリスト

個人アカウントへ紐づいたままの GAS は、担当者の異動やアカウント停止と同時に業務全体が止まります。四半期ごとに以下 5 項目を点検します。

1. **実行オーナーと共有ドライブ**: スプレッドシートおよびスクリプトが共有ドライブ配下にあり、運用用 Google アカウント（または引き継ぎ可能な管理者）でトリガーが動作しているか。
2. **トリガー一覧棚卸し**: `runScheduledBatch`・`runHealthCheckMonitor`・日次ダイジェスト用トリガーのみが存在し、孤児の `runBatchResume` が残っていないか。
3. **`PropertiesService` 棚卸し**: 廃止済みキーや肥大化キーが残っておらず、合計使用量が 500 KB 上限に対して十分な余白を保っているか。
4. **シークレットと OAuth スコープ**: 外部 API トークン・Webhook シークレットの定期ローテーション期限と、`appsscript.json` の最小権限スコープが最新構成と一致しているか。
5. **ローカル回帰テスト実行**: `node examples/test_gas_patterns.mjs`（6/6 PASS）および `node examples/test_gas_advanced_patterns.mjs`（17/17 PASS）を実行し、変更後も全防衛線が壊れていないことを確認したか。

以上で、入口（Webhook・トリガー）から排他・べき等・時間バジェット分割再開・指数バックオフ＆DLQ・監視と障害復旧までを一気通貫で結ぶ、本番 GAS 業務自動化アーキテクチャの全体像が完成しました。まずは手元の Node.js 環境で付属テスト 23 ケースを動かし、既存スクリプトの最も壊れやすい箇所（排他・べき等・時間上限）から段階的に組み込んでみてください。
