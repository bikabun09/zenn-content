---
title: "第4章 外部API障害に耐える指数バックオフとDLQ（デッドレターキュー）設計"
free: false
---

# 第4章 外部API障害に耐える指数バックオフとDLQ（デッドレターキュー）設計

GAS 自動化が外部 SaaS API（Slack・CRM・決済・メール配信・会計等）と連携し始めると、**HTTP 429（Too Many Requests）** や **HTTP 502 / 503** のような一時障害と、**HTTP 400 / 422（入力データ不備）** や **HTTP 401（トークン失効）** のような恒久障害が日常的に混在して発生します。これらをすべて同じ `catch` で握り潰したり、逆に 1 件のエラーでバッチ全体を落としたりすると、業務データの取りこぼしやヘッドオブラインブロッキング（先頭の不正行が後続全件を止め続ける事故）が避けられません。

本章では、`examples/gas_advanced_patterns.mjs` を用いて、**`muteHttpExceptions` 前提の障害分類・`Retry-After` 尊重＋残余時間バジェット連動バックオフ・連続認証エラーのフェイルファスト・秘匿情報マスキング付き DLQ 設計・べき等性を維持した安全リプレイ**までを実装と Node.js 実測ログで解説します。

---

## 4.1 一時障害と恒久障害の分類基準

GAS の `UrlFetchApp.fetch(url, options)` は、既定値のまま呼ぶと HTTP 4xx / 5xx で即座に汎用例外を投げてしまい、ステータスコードや `Retry-After` ヘッダ、エラー詳細ボディを構造的に取得できません。本番実装では**例外なく `muteHttpExceptions: true` を指定**し、レスポンスコードに応じて明示的に分類します。

### HTTP ステータス分類・アクションマトリクス

| HTTP ステータス / 例外 | 分類 | 送出例外クラス | リトライ | DLQ / 全体制御アクション |
|---|---|---|---|---|
| **200〜299** | 正常 | なし | — | `status = DONE` へ更新し `processedKeys` へ登録 |
| **429（Too Many Requests）** | 一時障害 | `RetryableError` | 実施（上限あり） | `Retry-After` ヘッダ（上限キャップ付き）または指数バックオフで待機再試行 |
| **500 / 502 / 503 / 504** | 一時障害 | `RetryableError` | 実施（上限あり） | 指数バックオフ＋ジッターで再試行。上限超過時は `retryExhausted: true` で DLQ 隔離 |
| **DNS 解決失敗・接続タイムアウト** | 一時障害 | `RetryableError` | 実施（上限あり） | ネットワーク瞬断として指数バックオフ再試行。上限超過で DLQ 隔離 |
| **400 / 404 / 422・入力スキーマ欠損** | 恒久障害 | `PermanentError` | **0 回（即隔離）** | 待機ゼロで即座に DLQ 隔離し、後続正常レコードの処理を継続 |
| **401 / 403（認証・権限失効）** | 恒久障害（認証系） | `PermanentError` (`isAuthError: true`) | **0 回（即隔離）** | 連続発生が閾値（例：3〜5 件）に達したら残件を保護して `ABORTED_FAIL_FAST` で即時停止 |

### `classifyHttpResponse()` と `Retry-After` 解析の実装

`examples/gas_advanced_patterns.mjs` では、秒数形式（例：`Retry-After: 5`）と HTTP-date 形式の両方を解析し、6 分制限を圧迫しない上限キャップ（既定 30,000 ms）を掛ける関数を提供しています。

```javascript
export function parseRetryAfterMs(headerValue, nowMs, maxCapMs = 30_000) {
  if (headerValue === null || headerValue === undefined) return null;
  const str = String(headerValue).trim();
  if (!str) return null;

  if (/^\d+(\.\d+)?$/.test(str)) {
    const ms = Math.round(Number(str) * 1000);
    return Math.max(0, Math.min(ms, maxCapMs));
  }

  const parsedDate = Date.parse(str);
  if (!Number.isNaN(parsedDate)) {
    const diff = parsedDate - nowMs;
    return Math.max(0, Math.min(diff, maxCapMs));
  }
  return null;
}

export function classifyHttpResponse(statusCode, body = "", headers = {}, nowMs = Date.now(), maxRetryAfterMs = 30_000) {
  const code = Number(statusCode);
  if (code >= 200 && code < 300) {
    return { ok: true, statusCode: code, body };
  }

  const normalizedHeaders = {};
  for (const [k, v] of Object.entries(headers || {})) {
    normalizedHeaders[k.toLowerCase()] = v;
  }

  if (code === 429 || (code >= 500 && code < 600)) {
    const err = new RetryableError(`HTTP ${code}: ${String(body).slice(0, 200)}`, code);
    const retryAfterMs = parseRetryAfterMs(normalizedHeaders["retry-after"], nowMs, maxRetryAfterMs);
    if (retryAfterMs !== null) {
      err.retryAfterMs = retryAfterMs;
    }
    throw err;
  }

  const err = new PermanentError(`HTTP ${code}: ${String(body).slice(0, 200)}`, code);
  if (code === 401 || code === 403) {
    err.isAuthError = true;
  }
  throw err;
}
```

---

### 障害分類・予算連動バックオフ・DLQ 隔離構成図

```text
[レコード処理: UrlFetchApp (muteHttpExceptions: true)]
       │
       ├── 2xx ─────────────────────────────▶ 本シート status=DONE / processedKeys登録
       │
       ├── 429 / 5xx (RetryableError) ──────▶ 待機時間 = max(指数バックオフ+ジッター, Retry-After)
       │                                        ├── 待機時間 >= 残余時間バジェット ─▶ sleepせずPENDING維持 (PAUSED_TIME_BUDGET)
       │                                        ├── 試行 <= maxRetries ──────────▶ Utilities.sleep() → 再試行
       │                                        └── 上限超過 (retryExhausted) ───▶ 秘匿マスキング → DLQ隔離 (後続行継続)
       │
       └── 400 / 401 / 422 (PermanentError) ─▶ リトライ0回・秘匿マスキング → DLQ隔離
                                                └── 401/403 連続 >= 閾値 ────────▶ 残件PENDING保護 (ABORTED_FAIL_FAST)
```

---

## 4.2 指数バックオフ＋ジッターと時間バジェットの整合

GAS はシングルスレッド同期実行のため、`Utilities.sleep(waitMs)` で待機している時間もそのまま 6 分実行上限を消費します。したがって、バックオフ設計は必ず第 3 章の「残余時間バジェット」と連動させる必要があります。

### 残余時間バジェット不足時の境界判断

たとえば安全時間上限が 240,000 ms で、すでに 238,500 ms を消費している（残り 1,500 ms）ときに、次のレコードで一時エラーが発生し 2,000 ms のバックオフ待機が必要になったとします。ここで 2 つの誤った設計があります。

- **誤り 1**: そのまま `sleep(2000)` してリトライを続け、6 分制限を突き破る。
- **誤り 2**: 時間不足を理由にそのレコードを `DEAD_LETTER` へ落としてしまう（レコード自体に罪がないのに手動復旧対象になる）。

正しい設計は、**「`waitMs >= getRemainingBudgetMs()` なら `sleep` を呼ばずに `budgetExceeded: true` で脱出し、レコードを `PENDING` のまま残してチェックポイント中断（`PAUSED_TIME_BUDGET`）へ回す」**ことです。こうすれば 1 分後の継続トリガーでクリーンな時間枠から再試行されます。

```javascript
export function executeWithBudgetAwareBackoff(fn, options = {}) {
  const {
    maxRetries = 3,
    baseDelayMs = 1000,
    maxDelayMs = 16000,
    maxRetryAfterMs = 30000,
    jitterRatio = 0,
    sleepFn = () => {},
    randomFn = Math.random,
    isRetryable = isDefaultRetryableError,
    getRemainingBudgetMs = () => Number.POSITIVE_INFINITY,
  } = options;

  const delaysMs = [];
  let attempt = 0;

  while (true) {
    attempt += 1;
    try {
      const value = fn(attempt);
      return { ok: true, attempts: attempt, delaysMs, retryExhausted: false, budgetExceeded: false, value, error: null };
    } catch (err) {
      const retryable = Boolean(isRetryable(err));
      if (!retryable || attempt > maxRetries) {
        return { ok: false, attempts: attempt, delaysMs, retryExhausted: retryable && attempt > maxRetries, budgetExceeded: false, value: null, error: err };
      }

      const expDelay = Math.min(maxDelayMs, baseDelayMs * Math.pow(2, attempt - 1));
      const jitter = jitterRatio > 0 ? Math.floor(expDelay * jitterRatio * randomFn()) : 0;
      let waitMs = expDelay + jitter;
      if (typeof err.retryAfterMs === "number" && err.retryAfterMs >= 0) {
        waitMs = Math.max(waitMs, Math.min(err.retryAfterMs, maxRetryAfterMs));
      }

      if (waitMs >= getRemainingBudgetMs()) {
        return { ok: false, attempts: attempt, delaysMs, retryExhausted: false, budgetExceeded: true, nextWaitMs: waitMs, value: null, error: err };
      }

      delaysMs.push(waitMs);
      sleepFn(waitMs);
    }
  }
}
```

---

## 4.3 DLQ 標準スキーマ・秘匿マスキング・連続認証エラーのフェイルファスト

1 件の不良レコードを隔離して後続レコードの処理を完走させるのが DLQ（デッドレターキュー）の役割ですが、実務では次の 2 点も同時に組み込む必要があります。

1. **秘匿情報マスキング（`sanitizePayloadForLog`）**: DLQ シートは運用担当者や業務部門が閲覧することがあるため、保存前に `authorization`・`api_key`・`token`・`secret`・`password` 等のキーを再帰的に `"[REDACTED]"` へ置換します。
2. **認証エラー連続発生時のフェイルファスト（`ABORTED_FAIL_FAST`）**: API トークン失効（HTTP 401）や権限剥奪（HTTP 403）が起きたときに 500 件すべてを DLQ へ流し切ると、復旧作業が 500 件分のリプレイに膨れ上がります。`consecutiveAuthErrorLimit`（例：3〜5 件）に達した時点でバッチを早期停止し、残りの正常レコードを `PENDING` のまま保護します。

### DLQ シート標準スキーマ

| 列名 | 内容 | 運用上の用途 |
|---|---|---|
| `dlq_id` | 一意の隔離 ID（例：`dlq_<batchId>_<rowIndex>`） | 問い合わせ・監査証跡の特定キー |
| `batch_id` | 発生元バッチ ID | 実行ログ（第 6 章）との突き合わせ |
| `idempotency_key` | 元レコードのべき等キー | リプレイ時の二重実行遮断キー |
| `payload` | 秘匿情報を `[REDACTED]` 済みの元ペイロード JSON | 不備データの原因特定・修正 |
| `statusCode` / `reason` | HTTP ステータスと例外メッセージ | 一時障害超過か恒久エラーかの切り分け |
| `attempts` / `delaysMs` | 試行回数と待機時間配列 | バックオフ動作の事後検証 |
| `quarantined_at` | 隔離時刻（Unix ms / ISO-8601） | 滞留時間監視 |
| `replay_status` | `DEAD_LETTER` → `REQUEUE` → `REPLAYED` / `DUPLICATE_BLOCKED` | 安全な手動再投入の状態管理 |
| `replayed_batch_id` / `replayed_at` | 再投入バッチ ID と完了時刻 | 物理削除せず復旧履歴を保持 |

---

## 4.4 修正データの安全リプレイとタイムアウト「未知の結果」対策

DLQ に入ったレコードを復旧する際は、スプレッドシートの `DEAD_LETTER` 行をむやみに手書きで戻すのではなく、**`replay_status` を `REQUEUE` へ変更した行だけを専用関数 `replayDlqRecords()` で再投入する**運用に統一します。

### タイムアウト時の「未知の結果」への対処

外部 API への POST リクエストでネットワークタイムアウトが起きた場合、「相手サーバーでは処理が完了したが、レスポンス返却前に切断された」可能性があります。このため、本番 GAS の外部 API 呼び出しでは次のいずれかを必ず併用します。

- 送信先 API が `Idempotency-Key` リクエストヘッダをサポートしている場合は、レコードの `idempotency_key` をそのまま送信する。
- サポートしていない API の場合は、POST 実行前に `GET` で外部 ID の存在確認を行い、既存なら作成をスキップして `DONE` 扱いにする。

### 本番 GAS 向け `UrlFetchApp` 連携＆リプレイ実装例

```javascript
/** 本番 GAS 向け: muteHttpExceptions + Idempotency-Key 付き外部 API 送信 */
function postToExternalApi_(record) {
  const token = PropertiesService.getScriptProperties().getProperty("EXTERNAL_API_TOKEN");
  if (!token) {
    throw new PermanentError("EXTERNAL_API_TOKEN is not configured", 401);
  }
  const resp = UrlFetchApp.fetch("https://api.example.com/v1/orders", {
    method: "post",
    contentType: "application/json",
    muteHttpExceptions: true,
    headers: {
      Authorization: `Bearer ${token}`,
      "Idempotency-Key": record.idempotency_key,
    },
    payload: JSON.stringify(record.payload),
  });
  return classifyHttpResponse(
    resp.getResponseCode(),
    resp.getContentText(),
    resp.getAllHeaders(),
    Date.now()
  );
}
```

`replayDlqRecords()`（`examples/gas_advanced_patterns.mjs`）は、`ScriptLock` 排他制御下で本シートの `DONE` キー集合を構築し、仮に運用担当者が既に本シートで完了済みのレコードを誤って `REQUEUE` しても、`DUPLICATE_BLOCKED` として副作用を一切発生させず遮断します。成功した行も物理削除せず `replay_status = "REPLAYED"` と `replayed_batch_id` を残すため、監査証跡が途切れません。

---

## 4.5 Node.js 実機単体テスト・実測 PASS ログと障害復旧 Runbook

### 実機単体テスト結果（A5〜A8）

本章の検証項目は、`examples/test_gas_advanced_patterns.mjs` の **A5〜A8** で全件自動検証されています。

| テスト ID | 検証シナリオ | 主なアサーション内容 |
|---|---|---|
| **A5** | HTTP 200 / 429 (`Retry-After` 秒・日時・キャップ) / 422 恒久エラー | 429 で `Retry-After: 3` を尊重して `[3000]` 待機後回復、422 は試行 1 回・待機ゼロで即 `PermanentError` |
| **A6** | 残り予算 1,500 ms で次回待機 2,000 ms が発生 | `sleep` ゼロ・DLQ 隔離ゼロで `PENDING` のまま `PAUSED_TIME_BUDGET` → 再開後に `DONE` 完走 |
| **A7** | HTTP 401 連続 3 件＋ペイロードに `Authorization` / `api_key` 含有 | 3 件目で `ABORTED_FAIL_FAST` 早期停止（残り 3 件は `PENDING` 保護）、DLQ 内の秘密鍵はすべて `[REDACTED]` |
| **A8** | DLQ 3 件（正常 `REQUEUE`・既処理誤 `REQUEUE`・未修正 `DEAD_LETTER`） | 正常 1 件のみ実行し `REPLAYED`、既処理キーは `DUPLICATE_BLOCKED` で副作用ゼロ、未修正行はスキップ |

Node.js v24.20.0 での実測 PASS ログ（A5〜A8 抜粋）は以下の通りです。

```bash
$ node examples/test_gas_advanced_patterns.mjs
[PASS] A5 [Ch4:HTTP分類＆Retry-After＆ジッター] 429 Retry-After尊重・5xxリトライ・400/422即隔離を検証する (1ms)
[PASS] A6 [Ch4:残余バジェット連動バックオフ] 待機が安全上限を超える場合はDLQ隔離せずPENDINGのまま中断再開する (1ms)
[PASS] A7 [Ch4:秘匿マスキング＆401フェイルファスト] 連続認証エラーで早期停止しDLQペイロードの秘密鍵をマスクする (0ms)
[PASS] A8 [Ch4:DLQ安全リプレイ＆冪等遮断] REQUEUE行のみ再処理し既処理キーはDUPLICATE_BLOCKEDで副作用ゼロとする (1ms)
```

### 障害復旧 Runbook（DLQ 急増・401 フェイルファスト発生時）

| フェーズ | 確認・実行手順 |
|---|---|
| **1. 検知シグナル** | `ExecutionLog` で `status === "ABORTED_FAIL_FAST"` または `deadLettered` 件数が急増しアラート通知が届く。 |
| **2. 一次確認** | DLQ シートの `statusCode` と `reason` を集計する。401/403 集中なら認証トークン失効、429/503 集中なら送信先 API 障害、400/422 集中なら入力データ仕様変更と切り分ける。 |
| **3. 暫定回避** | 認証障害・送信先全面障害の場合は定時トリガーの過剰再試行を避けるため原因復旧まで待機（フェイルファストにより残件は `PENDING` で保護されている）。 |
| **4. 恒久復旧** | 認証系なら `PropertiesService` の API トークンを更新し、データ不備なら DLQ 側のペイロードまたは元データ不備を修正したうえで、再投入対象行のみ `replay_status = "REQUEUE"` に変更して `replayDlqRecords` を実行する。 |
| **5. 復旧確認** | 対象行が `REPLAYED`（既処理なら `DUPLICATE_BLOCKED`）へ遷移し、本シートの該当行が `DONE`・未処理の `PENDING` 残件が次回定時実行で完走することを確認する。 |

次章では、定時バッチの入口をリアルタイム連携へ拡張する **`doPost(e)` Webhook 受信の制約と HMAC-SHA256 署名検証・セキュリティ設計** を解説します。
