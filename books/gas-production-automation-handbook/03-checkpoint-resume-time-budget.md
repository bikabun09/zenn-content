---
title: "第3章 6分実行制限を突破する時間バジェット管理とチェックポイント再開設計"
free: false
---

# 第3章 6分実行制限を突破する時間バジェット管理とチェックポイント再開設計

Google Apps Script（GAS）の業務自動化が本番環境で最初にぶつかる構造的な壁が、**1 実行あたり 6 分（360,000 ms）の強制打ち切り（`Exceeded maximum execution time`）**です。第 2 章では `runIdempotentBatch()` による最小限の計画中断と再開を実装しましたが、実際の運用現場では「1 件だけ外部 API が極端に遅い」「チェックポイント JSON が手動操作で壊れた」「継続トリガーが削除されずに上限 20 個へ到達した」「毎分 0 件進捗で再起動し続けて日次実行時間クォータを食い潰した」といった複合的なエッジケースが発生します。

本章では、第 2 章のコア設計を拡張した `examples/gas_advanced_patterns.mjs` をベースに、**時間バジェットの定量設計・`PropertiesService` チェックポイントの厳格検証・定時トリガーを保護する継続トリガー管理・サーキットブレーカー（再開上限＆空転ループ検知）・障害復旧 Runbook** までを実装と Node.js 実測ログで体系化します。

---

## 3.1 時間バジェット算出と 1 件処理スパイクへの安全マージン

「6 分制限なのだから 5 分 30 秒（330 秒）まで粘ればよい」という設計は本番では必ず破綻します。GAS のループ内で時間判定を行えるのは**処理の切れ目（レコード開始前）**だけであり、あるレコードの処理中に外部 API タイムアウトや指数バックオフ待機が重なると、判定を通過したあとに数十秒〜1 分以上を消費するからです。

安全時間バジェット（`timeBudgetMs`）は、次の計算式で決定します。

$$\text{timeBudgetMs} = 360{,}000 - (T_{\text{worst\_record}} + T_{\text{flush}} + T_{\text{cleanup}})$$

### 処理種別ごとの時間バジェット設計表

| 処理パターン | 1 件最悪処理時間 $T_{\text{worst\_record}}$ | シート書戻し・後処理 $T_{\text{flush}} + T_{\text{cleanup}}$ | 推奨 `timeBudgetMs` | 確保する安全マージン |
|---|---|---|---|---|
| **軽量シート転記・集計**（外部 API なし） | 〜5 秒 | 〜15 秒 | **270,000 ms（4 分 30 秒）** | 90 秒 |
| **外部 SaaS API 連携**（`UrlFetchApp`＋リトライ最大 3 回） | 〜60 秒（タイムアウト＋バックオフ計 7〜30 秒） | 〜30 秒（シート反映＋CP 保存＋トリガー登録） | **240,000 ms（4 分 00 秒）** | 120 秒 |
| **PDF 生成・Drive 保存・メール送信**（重量 I/O） | 〜90 秒（PDF 変換遅延＋Drive API スパイク） | 〜30 秒 | **210,000〜240,000 ms（3 分 30 秒〜4 分）** | 120〜150 秒 |

### 判定ポイントの 2 段配置

本番バッチでは、時間チェックを 1 か所だけに置かず次の 2 段で配置します。

1. **ループ先頭の事前ガード**: 各レコードに着手する前に `clock.now() - startedAt >= timeBudgetMs` を検査し、超過していればそのレコードには一切触れず `PAUSED_TIME_BUDGET` へ遷移します。
2. **バックオフ待機前の残余バジェット検査**: 外部 API 呼び出しが一時失敗した際、次回の待機時間 `waitMs` を実行すると `timeBudgetMs` を突き抜ける場合は、`Utilities.sleep()` を呼ばずにそのレコードを `PENDING` のまま残してチェックポイント中断へ回します（詳細は第 4 章で扱います）。

多段パイプライン（例：抽出 → 変換 → 外部送信 → 結果反映）では、**外部副作用を伴う 1 レコード単位（または 1 顧客単位）でシートの `status` を永続化**し、バッチ末尾にまとめて書き戻さないことが鉄則です。末尾一括書き戻しは、途中クラッシュ時に「外部送信は成功したのにシートは `PENDING` のまま」という最悪の不整合を生みます。

---

### 分割再開・サーキットブレーカー構成図

```text
[定時トリガー: runScheduledBatch] ──┐
                                     ├─▶ ScriptLock.tryLock() ──(競合)──▶ LOCK_CONTENTION 終了
[単発継続トリガー: runBatchResume] ──┘           │ (取得成功)
                                                 ▼
                                 PropertiesService: loadAndValidateCheckpoint()
                                   ├── 破損JSON/負数index ──▶ PermanentError (finallyでロック解放)
                                   └── 正常復元 (batchId, nextIndex, resumeCount, stallCount)
                                                 │
                              ┌──────────────────┴──────────────────┐
                              ▼ (resumeCount >= maxResumeCount)     ▼ (実行継続)
                     ABORTED_RESUME_LIMIT                   各レコード処理ループ
                     継続トリガー削除・ロック解放               ├── 経過 >= timeBudgetMs
                                                            │     ├── 空転連続 >= maxStallResumes ─▶ ABORTED_STALL_LOOP
                                                            │     └── CP保存 + runBatchResume 1件登録 ─▶ PAUSED_TIME_BUDGET
                                                            └── 全件完走 ─▶ CP削除 + 継続トリガー削除 ─▶ COMPLETED
```

---

## 3.2 PropertiesService チェックポイント設計と厳格検証

`PropertiesService` は高速なキーバリューストアですが、**1 キーあたり 9 KB・スクリプト全体で 500 KB** という厳格な容量上限があります。そのため、処理対象データ本体や既処理のべき等キー一覧をプロパティへ入れてはなりません。

### チェックポイント最小スキーマ（150〜220 バイト前後）

| フィールド | 型 | 役割 | 異常値と扱い |
|---|---|---|---|
| `batchId` | `string` | 分割実行を跨いで同一バッチを追跡する識別子 | 空文字・非文字列は破損扱い |
| `nextIndex` | `integer (>= 0)` | 次回再開時に着手する 0 始まりの配列インデックス | 負数・小数・NaN は破損扱い |
| `resumeCount` | `integer (>= 0)` | 同一バッチ内での連続再開回数（サーキットブレーカー用） | 負数・非整数は破損扱い |
| `stallCount` | `integer (>= 0)` | `nextIndex` が 1 件も進まなかった連続空転回数 | 負数・非整数は破損扱い |
| `updatedAt` | `number` | チェックポイント最終更新の Unix エポック ms（滞留監視用） | 第 6 章の滞留検知に利用 |

### 破損チェックポイントを「無音リセット」しない理由

現場でありがちな危険な実装が、`try { return JSON.parse(raw); } catch { return { nextIndex: 0 }; }` のように破損 JSON を黙って先頭（`0`）へ戻すパターンです。もしシートの並び替えや手動編集と重なって破損していた場合、異常に気づかないまま先頭から再走査が始まります。

`examples/gas_advanced_patterns.mjs` の `loadAndValidateCheckpoint()` では、欠損・壊れた JSON・負数インデックスをすべて `PermanentError` として明示的に送出し、かつ `executeWithLock()` の `finally` で確実にロックを解放します。

```javascript
export function loadAndValidateCheckpoint(properties, key) {
  const raw = properties.getProperty(key);
  if (raw === null || raw === undefined || raw === "") {
    return null;
  }
  let parsed;
  try {
    parsed = JSON.parse(raw);
  } catch (err) {
    throw new PermanentError(`Corrupted checkpoint JSON for key "${key}": ${err.message}`);
  }
  if (!parsed || typeof parsed !== "object" || Array.isArray(parsed)) {
    throw new PermanentError(`Checkpoint payload must be a JSON object for key "${key}"`);
  }
  if (typeof parsed.batchId !== "string" || parsed.batchId.trim() === "") {
    throw new PermanentError(`Checkpoint missing valid batchId for key "${key}"`);
  }
  if (!Number.isInteger(parsed.nextIndex) || parsed.nextIndex < 0) {
    throw new PermanentError(`Checkpoint has invalid nextIndex for key "${key}": ${parsed.nextIndex}`);
  }
  if (
    parsed.resumeCount !== undefined &&
    (!Number.isInteger(parsed.resumeCount) || parsed.resumeCount < 0)
  ) {
    throw new PermanentError(`Checkpoint has invalid resumeCount for key "${key}": ${parsed.resumeCount}`);
  }
  if (
    parsed.stallCount !== undefined &&
    (!Number.isInteger(parsed.stallCount) || parsed.stallCount < 0)
  ) {
    throw new PermanentError(`Checkpoint has invalid stallCount for key "${key}": ${parsed.stallCount}`);
  }
  return {
    batchId: parsed.batchId,
    nextIndex: parsed.nextIndex,
    resumeCount: parsed.resumeCount || 0,
    stallCount: parsed.stallCount || 0,
    updatedAt: typeof parsed.updatedAt === "number" ? parsed.updatedAt : 0,
  };
}
```

なお、運用中に担当者がシート上の既処理行を手動削除して `nextIndex` が数行ずれた場合でも、第 2 章で構築した「シート全行からの `DONE` べき等キー集合（`processedKeys`）」が二重防衛線として機能するため、既処理レコードの二重実行は構造的に防止されます。

---

## 3.3 単発継続トリガーのライフサイクル管理と孤児トリガー防止

GAS には **1 プロジェクトあたり 1 ユーザー最大 20 個**というトリガー総数上限があります。時間バジェット中断のたびに `ScriptApp.newTrigger(...).timeBased().after(60000).create()` をそのまま呼び出すと、過去の発火済みトリガーや多重生成された継続トリガーが蓄積し、上限 20 個に到達した瞬間に新規登録が例外で失敗します。

### 定時トリガーと再開トリガーの厳格分離

この事故を防ぐ鉄則は、**「定時トリガーのハンドラ関数名」と「単発継続トリガーのハンドラ関数名」を明確に分けること**です。

| トリガー種別 | ハンドラ関数名（例） | 生成タイミング | 削除タイミング |
|---|---|---|---|
| **定時トリガー**（定期バッチ） | `runScheduledBatch` | 初期セットアップ時に手動または設定関数で 1 件作成 | **バッチ側からは絶対に削除しない** |
| **単発継続トリガー**（中断再開） | `runBatchResume` | `PAUSED_TIME_BUDGET` 遷移時に既存同名トリガーを全削除してから 1 件作成 | 全件完走時（`COMPLETED`）またはサーキットブレーカー停止時に全削除 |

### 本番 GAS 向け `ScriptApp` トリガー管理実装

GAS エディタ側では、以下の薄いアダプタを `deps.triggerManager` として `runAdvancedBatch()` へ注入します。

```javascript
/**
 * 本番 GAS 用: 定時トリガー（runScheduledBatch）に一切触れず、
 * 単発継続トリガー（runBatchResume）のみを正規化・削除するラッパー。
 */
function createGasTriggerManager() {
  return {
    scheduleResume(handlerName, delayMs) {
      // 同一再開ハンドラの既存トリガーを全削除してから 1 件だけ登録
      this.clearResumeTriggers(handlerName);
      ScriptApp.newTrigger(handlerName)
        .timeBased()
        .after(Math.max(10_000, Number(delayMs) || 60_000))
        .create();
    },
    clearResumeTriggers(handlerName) {
      const all = ScriptApp.getProjectTriggers();
      for (const trigger of all) {
        if (trigger.getHandlerFunction() === handlerName) {
          ScriptApp.deleteTrigger(trigger);
        }
      }
    },
  };
}

/** 定時トリガーのエントリポイント */
function runScheduledBatch() {
  executeProductionBatch_("SCHEDULED");
}

/** 単発継続トリガー専用エントリポイント */
function runBatchResume() {
  executeProductionBatch_("RESUME");
}
```

このように関数名を分離しておけば、`clearResumeTriggers("runBatchResume")` を何度呼んでも `runScheduledBatch` が誤削除されることはなく、かつ中断が 3 回・5 回と続いてもアクティブな継続トリガーは常に **最大 1 件** に保たれます。

---

## 3.4 連続中断上限（サーキットブレーカー）と空転ループ抑止

継続トリガーによる自動再開には、もう 1 つ見落とされがちな危険があります。外部 API が全面的にタイムアウトし始めた場合や、先頭レコードの処理設定が壊れて 1 件も進まない状態で中断した場合、**「0 件処理 → 中断 → 1 分後に再起動 → 0 件処理」という無限ループ**に陥り、GAS の日次トリガー総実行時間クォータを数時間で使い果たしてしまいます。

そこで `examples/gas_advanced_patterns.mjs` の `runAdvancedBatch()` では、次の 2 つのサーキットブレーカー条件を標準組み込みとしています。

| サーキットブレーカー条件 | 判定ロジック | 返却ステータス | 動作 |
|---|---|---|---|
| **再開回数上限超過** | `resumeCount >= maxResumeCount`（既定 10 回） | `ABORTED_RESUME_LIMIT` | 継続トリガーを作成せず既存再開トリガーを削除し、チェックポイントを調査用に残してロック解放 |
| **進捗ゼロ空転ループ** | `pauseIndex === startIndex`（1 件も前進せず中断）が `maxStallResumes`（既定 2 回）連続 | `ABORTED_STALL_LOOP` | 継続トリガーを作成せず既存再開トリガーを削除し、異常終了してアラート通知へ引き継ぐ |

`runAdvancedBatch()` の中断・サーキットブレーカー判定部の実装は次の通りです（`examples/gas_advanced_patterns.mjs` より抜粋）。

```javascript
const pauseOrAbort = (pauseIndex, reasonDetail = "") => {
  const nextResumeCount = resumeCount + 1;
  const madeProgress = pauseIndex > startIndex;
  const nextStallCount = madeProgress ? 0 : prevStallCount + 1;

  summary.nextIndex = pauseIndex;
  summary.elapsedMs = clock.now() - startedAt;
  summary.stallCount = nextStallCount;

  if (nextStallCount >= maxStallResumes) {
    saveCheckpoint(props, checkpointKey, {
      batchId: activeBatchId,
      nextIndex: pauseIndex,
      resumeCount: nextResumeCount,
      stallCount: nextStallCount,
      updatedAt: clock.now(),
    });
    if (triggerManager) {
      triggerManager.clearResumeTriggers(resumeHandlerName);
    }
    summary.status = "ABORTED_STALL_LOOP";
    summary.scheduledResume = false;
    summary.errorSummary = `Zero-progress stall loop detected (${nextStallCount}/${maxStallResumes})`;
    return summary;
  }

  if (nextResumeCount > maxResumeCount) {
    saveCheckpoint(props, checkpointKey, {
      batchId: activeBatchId,
      nextIndex: pauseIndex,
      resumeCount: nextResumeCount,
      stallCount: nextStallCount,
      updatedAt: clock.now(),
    });
    if (triggerManager) {
      triggerManager.clearResumeTriggers(resumeHandlerName);
    }
    summary.status = "ABORTED_RESUME_LIMIT";
    summary.scheduledResume = false;
    summary.errorSummary = `Resume limit exceeded (${nextResumeCount}/${maxResumeCount})`;
    return summary;
  }

  saveCheckpoint(props, checkpointKey, {
    batchId: activeBatchId,
    nextIndex: pauseIndex,
    resumeCount: nextResumeCount,
    stallCount: nextStallCount,
    updatedAt: clock.now(),
  });
  if (triggerManager) {
    triggerManager.scheduleResume(resumeHandlerName, resumeDelayMs);
  }
  summary.status = "PAUSED_TIME_BUDGET";
  summary.scheduledResume = Boolean(triggerManager);
  summary.errorSummary = reasonDetail;
  return summary;
};
```

---

## 3.5 Node.js 実機単体テスト・実測 PASS ログと障害復旧 Runbook

### 実機単体テスト結果（A1〜A4）

本章で設計した多段中断再開・孤児トリガー防止・破損チェックポイント検知・2 種類のサーキットブレーカーは、`examples/test_gas_advanced_patterns.mjs` の **A1〜A4** として自動化されています。

| テスト ID | 検証シナリオ | 主なアサーション内容 |
|---|---|---|
| **A1** | 1 件 90 秒 × 8 件を 240 秒上限で 3 分割完走 | 3 実行通じて `batchId` 維持・重複実行ゼロ・中断中の継続トリガー常に 1 件・定時トリガー保護・完走後 CP `null`＆継続トリガー 0 件 |
| **A2** | 壊れた JSON・負数 `nextIndex`・`batchId` 欠損・9 KB 超過 | 無音リセットせずすべて例外送出し、例外後も `ScriptLock` が確実に解放されること |
| **A3** | `maxResumeCount = 2` 到達時のサーキットブレーカー | 3 回目起動で `ABORTED_RESUME_LIMIT` を返し、継続トリガー 0 件＆ロック解放 |
| **A4** | 進捗ゼロ中断が `maxStallResumes = 2` 回連続 | 2 回目で `ABORTED_STALL_LOOP` を返し、自動再開ループを遮断＆ロック解放 |

Node.js v24.20.0 で実行した実測ログ（A1〜A4 抜粋）は以下の通りです。

```bash
$ node examples/test_gas_advanced_patterns.mjs
=== GAS Production Advanced Patterns (Ch3-Ch6): Node.js Unit Test Suite ===
Node.js v24.20.0 | Total Cases: 17
-----------------------------------------------------------------------------
[PASS] A1 [Ch3:多段中断再開＆孤児トリガー防止] 3分割完走中も継続トリガーは常に1件以下で定時トリガーを保護する (2ms)
[PASS] A2 [Ch3:破損チェックポイント検知＆9KB上限] 不正JSON・負数nextIndexを検知しロックを解放する (1ms)
[PASS] A3 [Ch3:サーキットブレーカー(再開上限)] maxResumeCount到達時に継続トリガーを遮断しABORTED_RESUME_LIMITを返す (0ms)
[PASS] A4 [Ch3:サーキットブレーカー(空転ループ検知)] 進捗ゼロ中断が連続するとABORTED_STALL_LOOPで自動再開を停止する (1ms)
```

### 障害復旧 Runbook（中断停滞・サーキットブレーカー停止時）

サーキットブレーカー（`ABORTED_RESUME_LIMIT` / `ABORTED_STALL_LOOP`）またはチェックポイント破損が発生した際は、以下の手順で切り分け・復旧を行います。

| フェーズ | 確認・実行手順 |
|---|---|
| **1. 検知シグナル** | `ExecutionLog` の `status` が `ABORTED_RESUME_LIMIT` / `ABORTED_STALL_LOOP`、または `Corrupted checkpoint JSON` 例外がアラート通知される。 |
| **2. 一次確認** | スクリプトプロパティ `BATCH_CHECKPOINT_V1` の `nextIndex`・`resumeCount`・`stallCount` を確認し、対象シートの `nextIndex + 2` 行目（ヘッダ分加算）のレコード内容と `last_error` を目視確認する。 |
| **3. 暫定回避** | 特定の 1 行が極端に重い・壊れている場合は、その行の `status` を手動で `DEAD_LETTER` へ変更して隔離し、後続行の救済を優先する。外部 API 全体の応答遅延であれば復旧を待つ。 |
| **4. 恒久復旧** | 原因解消後、`BATCH_CHECKPOINT_V1` の `resumeCount` と `stallCount` を `0` へリセット（`nextIndex` は維持、破損時のみキー削除して先頭から冪等再走査）し、`runBatchResume()` を手動実行する。 |
| **5. 復旧確認** | 完走後に `status === "COMPLETED"`、`BATCH_CHECKPOINT_V1` が削除済み、プロジェクトのトリガー一覧に `runBatchResume` が 0 件・`runScheduledBatch` が 1 件であることを確認する。 |

次章では、6 分制限の枠内で外部 API の HTTP 429 や 5xx 一時障害を自律回復させつつ、恒久エラーや認証失効からバッチ全体を守る **指数バックオフ＋DLQ（デッドレターキュー）設計** を実装します。
