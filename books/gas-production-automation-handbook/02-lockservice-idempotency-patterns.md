---
title: "第2章 LockService排他・べき等キー・チェックポイント再開のコア実装とNode.js実測"
free: true
---

# 第2章 LockService排他・べき等キー・チェックポイント再開のコア実装とNode.js実測

第 1 章では、本番 GAS が破綻する 4 大要因と、排他・べき等・分割再開・障害隔離・観測可能性を統合した標準アーキテクチャを整理しました。本章ではその中核ロジックを、そのまま GAS V8 環境へ持ち込めて、かつローカルの Node.js 上で自動テストできるコア実装（`examples/gas_core_patterns.mjs`）として組み上げ、単体テスト（`examples/test_gas_patterns.mjs`）の実測結果まで一気に検証します。

---

## 2.1 LockService 3種の使い分けと安全な排他ラッパー

GAS の `LockService` にはスコープの異なる 3 種類のロックがあります。誤ったロック種別を選ぶと「防ぎたかった競合を防げない」、あるいは逆に「無関係な利用者までブロックする」事態を招きます。

| メソッド | 排他スコープ | 主な用途 | 注意点 |
|---|---|---|---|
| `getScriptLock()` | **スクリプト全体（全ユーザー・全トリガー共通）** | 定時バッチ、Webhook キュー処理、単一スプレッドシートへの一括書き込み | バッチ自動化の基本はこれ。競合時は即座に退く設計が必須 |
| `getDocumentLock()` | **コンテナバインドされた特定ドキュメント単位** | スプレッドシートのカスタムメニューから複数担当者が同時操作するアドオン・ツール | スタンドアロン GAS では利用できない |
| `getUserLock()` | **実行ユーザー単位** | ユーザーごとの設定保存や個別レポート出力 | 複数ユーザーが同一シートを書き換える競合は防げない |

### 競合時にやってはいけないこと・守るべきこと

`LockService` を使う現場コードで最も多い不具合は、次の 2 つです。

1. `tryLock()` の戻り値を無視する、または競合時に `releaseLock()` を呼んでしまう設計ミス。
2. 処理本体で例外が飛んだ際に `releaseLock()` が呼ばれず、タイムアウトまで後続トリガーが詰まり続けるミス。

これらを構造的に防ぐのが `executeWithLock()` です（`examples/gas_core_patterns.mjs` より抜粋）。

```javascript
export function executeWithLock(lock, timeoutMs, fn) {
  if (!lock || typeof lock.tryLock !== "function") {
    throw new Error("Valid GAS-compatible lock object is required");
  }
  const acquired = lock.tryLock(timeoutMs);
  if (!acquired) {
    return {
      ok: false,
      acquired: false,
      skippedReason: "LOCK_CONTENTION",
      value: null,
    };
  }
  try {
    const value = fn();
    return {
      ok: true,
      acquired: true,
      skippedReason: null,
      value,
    };
  } finally {
    if (typeof lock.hasLock === "function" ? lock.hasLock() : true) {
      lock.releaseLock();
    }
  }
}
```

設計上のポイントは 3 点です。

- **取得失敗時は `fn()` を一切実行せず `LOCK_CONTENTION` を返す**: 競合は本番で普通に起こりうる事象であり、例外で異常終了させるのではなく構造化ステータスとして呼び出し元へ返します。
- **`finally` ブロック＋`hasLock()` 確認で確実に解放する**: 処理途中で未捕捉例外が発生しても、自分が保持しているロックだけを確実に解放し、次回のトリガー実行を詰まらせません。
- **ロック種別は設定で切り替え可能にする**: バッチエンジン側では `lockType`（`"script"` / `"document"` / `"user"`）に応じて `LockService` から対応ロックを取得します。

---

## 2.2 べき等キー規約と 1 パス重複排除

排他制御で「同時実行」を防いでも、**途中終了後の再実行**や**取り込み元 CSV・フォームの重複行**による二重実行は防げません。そこで、すべての処理対象レコードに決定論的なべき等キー（`idempotency_key`）を定義します。

### 良いべき等キーと悪いべき等キー

- **良い例**: `crm::ORD-1001`、`inv::2026-12::C001` のように、**「取り込み元（source）」「対象期間」「業務一意 ID（注文番号・顧客コード）」**を組み合わせた決定論的な値。同じ業務イベントが何度届いても必ず同一文字列になります。
- **悪い例**: `Utilities.getUuid()` や現在時刻（`Date.now()`）、スプレッドシートの行番号。再取り込みや行挿入で値が変わってしまい、重複検知が機能しなくなります。

コア実装では、`buildIdempotencyKey()` で必須フィールドの正規化と欠落検証を行います。必須フィールドが空の場合は一時障害ではなく入力不備（`PermanentError`）として即座に検出します。

```javascript
export function buildIdempotencyKey(record, keyFields = ["source", "external_id"]) {
  if (!record || typeof record !== "object") {
    throw new PermanentError("Record must be a non-null object");
  }
  const parts = keyFields.map((field) => {
    const raw = record[field];
    const normalized = raw === null || raw === undefined ? "" : String(raw).trim();
    if (!normalized) {
      throw new PermanentError(`Missing required idempotency key field: ${field}`);
    }
    return normalized;
  });
  return parts.join("::");
}
```

### 既処理行と「同一バッチ内重複行」を同時に防ぐ

バッチ開始時、エンジンはまずシート全行を 1 パス走査し、`status === "DONE"` の `idempotency_key` をメモリ上の `Set`（`processedKeys`）へ格納します。そして各行の処理ループでは次の順に判定します。

1. `row.status === "DONE"` なら `skippedDone` に計上してスキップ。
2. `row.status === "DEAD_LETTER"` または `"DUPLICATE"` なら再処理せずスキップ。
3. `processedKeys.has(key)` が真なら、`row.status = "DUPLICATE"` を記録して `skippedDuplicate` に計上し、**副作用ハンドラを呼ばずにスキップ**。
4. 副作用ハンドラが成功したら `row.status = "DONE"` を設定し、**その場で `processedKeys.add(key)` へ追加**。

ステップ 4 で即座に `Set` へ登録するため、同じシート内に `inv::2026-12::C002` の `PENDING` 行が 2 行紛れ込んでいても、1 行目だけが処理され 2 行目は確実に `DUPLICATE` として遮断されます。

---

## 2.3 PropertiesService チェックポイントと時間バジェット中断

6 分実行制限（360,000 ms）を安全に乗り越えるには、**「処理途中で止まること」を異常ではなく正常な状態遷移として設計する**必要があります。

### 9 KB / 500 KB 制約を守るチェックポイント設計

`PropertiesService` には 1 キー 9 KB・全体 500 KB の容量上限があります。処理済みキーの配列やレコード本体をプロパティに保存すると、数百件で容量上限エラーに突入します。本書では以下の軽量 JSON のみを保存します。

```json
{
  "batchId": "batch_resume_demo",
  "nextIndex": 3,
  "resumeCount": 1,
  "updatedAt": 1766000270000
}
```

このペイロードは約 90 バイト前後であり、レコードが 10,000 件になってもサイズはほぼ一定です。`loadCheckpoint()` / `saveCheckpoint()` / `clearCheckpoint()` では、読み込み時に `nextIndex` の妥当性を検証し、壊れた状態のまま再開しないよう保護します。

### 時間バジェット判定のタイミング

コアエンジン `runIdempotentBatch()` では、**各レコード処理の開始直前**に経過時間を判定します。

```javascript
for (let i = startIndex; i < records.length; i += 1) {
  const elapsedBefore = clock.now() - startedAt;
  if (elapsedBefore >= timeBudgetMs) {
    saveCheckpoint(props, checkpointKey, {
      batchId: activeBatchId,
      nextIndex: i,
      resumeCount: resumeCount + 1,
      updatedAt: clock.now(),
    });
    if (triggerManager) {
      triggerManager.scheduleResume(resumeHandlerName, resumeDelayMs);
    }
    summary.status = "PAUSED_TIME_BUDGET";
    summary.nextIndex = i;
    summary.elapsedMs = elapsedBefore;
    summary.scheduledResume = Boolean(triggerManager);
    return summary;
  }
  // ... べき等判定・指数バックオフ付き実行 ...
}

// 全件完走時はチェックポイントと継続トリガーを確実に掃除
clearCheckpoint(props, checkpointKey);
if (triggerManager) {
  triggerManager.clearResumeTriggers(resumeHandlerName);
}
```

ここで、デフォルトの `timeBudgetMs` を 360 秒ではなく **240 秒（4 分）** に設定しているのは、直前の 1 レコード処理が外部 API の遅延やリトライで数十秒かかった場合でも、次の判定までに 360 秒のハードリミットを踏み抜かない余白を確保するためです。全件完走時は `clearCheckpoint()` と `clearResumeTriggers()` を必ず実行し、不要な継続トリガーが残らないようにします。

---

## 2.4 指数バックオフと DLQ 隔離の統合

外部 API 連携を伴うバッチでは、一時的なレート制限（HTTP 429）や上流エラー（HTTP 502 / 503）を吸収しつつ、直らないエラーで後続を止めない仕組みが必要です。

`executeWithBackoff()` は、エラーの種別（`RetryableError` / HTTP 429 / 5xx か、`PermanentError` / HTTP 400 か）を判定し、リトライ対象のみ `Math.min(maxDelayMs, baseDelayMs * 2^(attempt - 1))`（任意でジッター加算）で待機再試行します。

```javascript
export function executeWithBackoff(fn, options = {}) {
  const {
    maxRetries = 3,
    baseDelayMs = 1000,
    maxDelayMs = 16000,
    jitterRatio = 0,
    sleepFn = () => {},
    randomFn = Math.random,
    isRetryable = isDefaultRetryableError,
  } = options;

  const delaysMs = [];
  let attempt = 0;

  while (true) {
    attempt += 1;
    try {
      const value = fn(attempt);
      return { ok: true, attempts: attempt, delaysMs, retryExhausted: false, value, error: null };
    } catch (err) {
      const retryable = Boolean(isRetryable(err));
      if (!retryable || attempt > maxRetries) {
        return {
          ok: false,
          attempts: attempt,
          delaysMs,
          retryExhausted: retryable && attempt > maxRetries,
          value: null,
          error: err,
        };
      }
      const expDelay = Math.min(maxDelayMs, baseDelayMs * Math.pow(2, attempt - 1));
      const jitter = jitterRatio > 0 ? Math.floor(expDelay * jitterRatio * randomFn()) : 0;
      const waitMs = expDelay + jitter;
      delaysMs.push(waitMs);
      sleepFn(waitMs);
    }
  }
}
```

`runIdempotentBatch()` 側では、`execResult.ok === false` になったレコードを例外で落とさず、`status = "DEAD_LETTER"` に更新して `summary.dlq` へエラー理由・試行回数・待機履歴を記録し、そのまま次の正常レコードの処理を継続します。

---

## 2.5 本番 GAS（Code.gs）への接続アダプタ

ローカルでテストしたコアモジュールを本番 GAS 上で動かすときは、GAS 固有サービスを薄いアダプタオブジェクトに包んで `deps` として渡すだけです。

```javascript
function runBatchEntry() {
  const deps = {
    lockService: LockService,
    propertiesService: PropertiesService,
    clock: {
      now: () => Date.now(),
      sleep: (ms) => Utilities.sleep(ms),
    },
    triggerManager: {
      scheduleResume: (handlerName, delayMs) => {
        clearResumeTriggersByName(handlerName);
        ScriptApp.newTrigger(handlerName).timeBased().after(delayMs).create();
      },
      clearResumeTriggers: (handlerName) => clearResumeTriggersByName(handlerName),
    },
  };

  const records = loadRowsFromSheet("Queue");
  const summary = runIdempotentBatch(records, sendToExternalApi, deps, {
    lockType: "script",
    lockTimeoutMs: 5000,
    timeBudgetMs: 240000,
    checkpointKey: "BATCH_CHECKPOINT_V1",
    resumeHandlerName: "runBatchResumeEntry",
    resumeDelayMs: 60000,
    maxRetries: 3,
    baseDelayMs: 1000,
  });

  persistRowsToSheet("Queue", records);
  appendRunSummaryLog("ExecutionLog", summary);
}

function runBatchResumeEntry() {
  runBatchEntry();
}

function clearResumeTriggersByName(handlerName) {
  ScriptApp.getProjectTriggers().forEach((trigger) => {
    if (trigger.getHandlerFunction() === handlerName &&
        trigger.getEventType() === ScriptApp.EventType.CLOCK) {
      ScriptApp.deleteTrigger(trigger);
    }
  });
}
```

定時トリガーの入口（`runBatchEntry`）と単発継続トリガーの入口（`runBatchResumeEntry`）を関数名レベルで分けておくことで、完走時の `clearResumeTriggersByName("runBatchResumeEntry")` が定時トリガーを誤削除する事故を構造的に防げます。

---

## 2.6 Node.js 実機単体テスト設計と実測ログ

`examples/test_gas_patterns.mjs` では、GAS 互換モック（`createMockLockService` / `createMockPropertiesService` / `createMockClock` / `createMockTriggerManager`）を使い、本番運用で実際に障害源となる 6 シナリオをローカル Node.js で検証しています。

### テストケース一覧（全 6 ケース）

| ID | 区分 | 検証シナリオ | 主なアサーション内容 |
|---|---|---|---|
| **T1** | 正常系 | 排他ロック下で新規 3 件を完走 | `status === "COMPLETED"`、全行 `DONE`、終了後ロック解放済み、チェックポイント未残存 |
| **T2** | 異常系：排他競合 | 外部実行が `ScriptLock` 保持中に起動 | `LOCK_CONTENTION` で安全スキップ、ハンドラ呼び出し 0 回、**他者のロックを誤解放しない** |
| **T3** | 異常系：重複排除 | 既処理 `DONE` 行＋バッチ内重複キー混入 | 新規 2 キーのみ 1 回ずつ実行、`skippedDone === 1`、`skippedDuplicate === 2`、重複行が `DUPLICATE` |
| **T4** | 異常系：6 分前中断再開 | 仮想クロックで 1 件 90 秒×5 件を 240 秒上限実行 | Run 1 は 3 件（270 秒）で `PAUSED_TIME_BUDGET`・チェックポイント保存・トリガー 1 件登録。Run 2 で残り 2 件のみ完走・重複ゼロ・チェックポイント＆トリガー自動削除 |
| **T5** | 異常系：バックオフ＆DLQ | 一時障害回復（429）・上限超過（503）・恒久障害（400）・正常行の混在 | 429 は 2 回失敗後 3 回目で回復（待機 1000, 2000 ms）、503 は計 4 回試行後 DLQ 隔離（待機 1000, 2000, 4000 ms）、400 はリトライせず 1 回で即 DLQ 隔離、末尾の正常行は巻き込まれず `DONE` |
| **T6** | 異常系：例外解放＆9 KB 上限 | ロック内クラッシュ＋9 KB 超過保存＋ジッター計算 | 例外送出後もロックが確実に解放され直後に再取得可能、`PROPERTY_VALUE_MAX_BYTES + 1` の保存を拒否、ジッター比率 0.2（`randomFn = 0.5`）で `[550, 1100]` ms 待機 |

### 代表テストコード抜粋（T4：6 分制限前の中断と再開）

仮想クロックを使うことで、合計 450 秒（7 分 30 秒）かかる 5 件のバッチが 240 秒上限で 2 回に分かれて重複ゼロ完走する挙動を、次のように決定論的に検証しています。

```javascript
const handler = (row, { clock: c }) => {
  // 1件あたり 90秒消費（3件目終了時点で 270秒 >= 240秒安全上限に到達）
  c.advance(90_000);
  executed.push(row.idempotency_key);
};

// Run 1: 3件完了後に4件目開始前チェックで 270s >= 240s を検知し安全中断
const run1 = runIdempotentBatch(
  records,
  handler,
  { lockService, propertiesService, clock, triggerManager },
  { timeBudgetMs: GAS_LIMITS.DEFAULT_SAFE_BUDGET_MS, batchId: "batch_resume_demo" }
);
assert.equal(run1.status, "PAUSED_TIME_BUDGET");
assert.equal(run1.processed, 3);
assert.equal(run1.nextIndex, 3);
assert.equal(run1.elapsedMs, 270_000);

// Run 2: 継続トリガーからの再開（残り2件のみ実行され、既処理3件は再実行されない）
const run2 = runIdempotentBatch(
  records,
  handler,
  { lockService, propertiesService, clock, triggerManager },
  { timeBudgetMs: GAS_LIMITS.DEFAULT_SAFE_BUDGET_MS, batchId: "ignored_on_resume" }
);
assert.equal(run2.status, "COMPLETED");
assert.equal(run2.startIndex, 3);
assert.equal(run2.processed, 2);
assert.deepEqual(executed, ["job::1", "job::2", "job::3", "job::4", "job::5"]);
assert.equal(loadCheckpoint(propertiesService.getScriptProperties(), "BATCH_CHECKPOINT_V1"), null);
```

### 実行コマンドと実測出力ログ

ローカル環境で単体テストを実行した実測コマンドと出力ログは以下の通りです。

```bash
$ node examples/test_gas_patterns.mjs
=== GAS Production Core Patterns: Node.js Unit Test Suite ===
Node.js v24.20.0 | Total Cases: 6
-------------------------------------------------------------
[PASS] T1 [正常系] 排他ロック下で全件完走しロック解放と状態更新が行われる (2ms)
[PASS] T2 [異常系:排他競合] 別実行がロック保持中ならLOCK_CONTENTIONで安全スキップし既存ロックを保持する (0ms)
[PASS] T3 [異常系:重複排除] 既処理DONE行とバッチ内重複キーで副作用が1回に収束する (0ms)
[PASS] T4 [異常系:6分制限前中断再開] 240秒安全上限で計画中断し、PropertiesService再開で残件を重複ゼロ完走する (1ms)
[PASS] T5 [異常系:バックオフ＆DLQ] 一時障害回復・リトライ上限超過DLQ隔離・恒久エラー即隔離と後続正常行の継続を検証する (0ms)
[PASS] T6 [異常系:例外時解放＆9KB上限] ロック内例外後も確実にreleaseLockされ、PropertiesService 9KB超過を拒否する (1ms)
-------------------------------------------------------------
SUMMARY: 6/6 PASSED, 0 FAILED (5ms)
```

6 ケースすべてが **数ミリ秒** で PASS しており、実時間では数十分を要する「6 分制限前の中断再開」や「排他競合・バックオフ上限超過」を、変更のたびに一瞬で再現検証できることが確認できます。

---

## 2.7 本章のまとめと有料章（第 3 章〜第 6 章）で扱う本番課題

ここまでで、本番 GAS 自動化の最小コアとなる「排他・べき等・チェックポイント中断再開・指数バックオフ＆DLQ」を、Node.js で実測検証できる形で実装しました。

実際の業務運用へ投入する段階では、さらに次のようなエッジケースと運用設計が問題になります。第 3 章以降（有料パート）では、本章のコアアーキテクチャを土台にこれらを 1 つずつ潰していきます。

- **第 3 章（時間バジェット＆チェックポイント再開の深掘り）**: 1 件あたり処理時間のスパイクを見込んだ安全上限の決め方、定時トリガーと継続トリガーの分離、無限中断ループを防ぐサーキットブレーカー設計。
- **第 4 章（リトライ・バックオフ・DLQ 運用設計）**: 一時障害／恒久障害の判定テーブル、バックオフ待機時間と残り時間バジェットの衝突防止、DLQ シートのスキーマと安全な手動再投入（リプレイ）手順。
- **第 5 章（Webhook 署名検証とセキュリティ）**: `doPost(e)` の制約（カスタムヘッダ取得不可や 302 リダイレクト）を踏まえた HMAC-SHA256 署名検証、タイムスタンプによるリプレイ攻撃防止、即時 200 応答＋非同期キュー投入。
- **第 6 章（監視・アラート・障害復旧 Runbook）**: 構造化実行ログの設計、トリガー停止やクォータ上限によるサイレント障害の検知、通知嵐を防ぐアラートスロットリング、障害種別ごとの復旧手順書。

---
## 関連テンプレート・領収書対応（任意・買い切り）
- [GAS業務自動化 運用テンプレート一式（BOOTH 9356837・¥3,980）](https://pepesoft.booth.pm/items/9356837)
- [事前稟議・領収書・請求書払いガイド](https://dev-automation-portfolio.pages.dev/corporate_justification_ja)
