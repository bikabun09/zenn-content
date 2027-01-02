---
title: "GAS 6分制限×Webhook二重起動を止める：LockService・チェックポイント・DLQの本番設計"
emoji: "🛡️"
type: "tech"
topics: ["gas", "googleappsscript", "webhook", "automation", "spreadsheet"]
published: false
---

## はじめに：業務自動化が壊れる2大パターン

Google Apps Script（GAS）でバックオフィス自動化や Webhook 受信を本番運用していると、必ず次の2つの障害にぶつかります。

1. **6分実行上限の壁**：データ量が増えた日に処理が途中終了し、シートが「半分だけ更新された」状態になる。
2. **Webhook の二重起動・リトライ嵐**：SaaS 側がタイムアウトで再送した結果、請求書発行や通知が二重で走る。

この記事では、`LockService`・`PropertiesService`（チェックポイント保存）・**DLQ（Dead Letter Queue：失敗退避シート）**・**べき等キー**を組み合わせて、壊れない GAS バッチと Webhook 受信をそのままコピペで動く形で実装します。

---

## 全体アーキテクチャ

```text
[外部Webhook / 時間トリガー]
        │
        ▼
  1. LockService.getScriptLock().tryLock(10000)   ← 並列実行を直列化
        │
        ▼
  2. べき等キー確認 (CacheService + 処理済みシート) ← 二重処理スキップ
        │
        ▼
  3. 経過時間ガード (240秒で安全停止)              ← 6分強制終了を回避
        │
        ├─ 正常完了 → チェックポイント消去
        ├─ 時間到達 → nextRow を保存し 1分後トリガーを自己再登録
        └─ 例外発生 → リトライ回数 +1、上限超過で DLQ シートへ退避
```

ポイントは **「6分ギリギリまで粘らない（240秒〜270秒で自主停止）」** ことと、**「失敗した1行のせいで残り99行を止めない（DLQ退避）」** ことの2点です。

---

## 1. 定数と設定値（1か所に集約）

```javascript
const CONFIG = {
  MAX_RUNTIME_MS: 240 * 1000,   // 4分で安全停止（6分制限に2分の余裕）
  LOCK_WAIT_MS: 10 * 1000,      // ロック待機最大10秒
  MAX_RETRY: 3,                 // DLQ送りのしきい値
  SHEET_SOURCE: 'InputQueue',   // 処理対象シート
  SHEET_DONE: 'ProcessedIds',   // べき等キー永続化シート
  SHEET_DLQ: 'DeadLetterQueue', // 失敗退避シート
  PROP_CURSOR: 'BATCH_CURSOR_ROW',
  PROP_TRIGGER_HANDLER: 'runResumableBatch',
};
```

---

## 2. チェックポイント付きレジュームバッチ（コピペ動作）

```javascript
/**
 * 6分制限を回避し、途中再開できるバッチ本体
 * 時間トリガーからはこの関数を呼び出す
 */
function runResumableBatch() {
  const startMs = Date.now();
  const lock = LockService.getScriptLock();

  if (!lock.tryLock(CONFIG.LOCK_WAIT_MS)) {
    console.warn('別インスタンスが実行中のためスキップします');
    return;
  }

  const props = PropertiesService.getScriptProperties();
  try {
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const sheet = ss.getSheetByName(CONFIG.SHEET_SOURCE);
    if (!sheet) throw new Error(`シートが見つかりません: ${CONFIG.SHEET_SOURCE}`);

    const lastRow = sheet.getLastRow();
    if (lastRow < 2) {
      clearCheckpoint_(props);
      return;
    }

    // 前回の再開位置（未設定なら2行目＝ヘッダ次行）
    const startRow = Math.max(2, Number(props.getProperty(CONFIG.PROP_CURSOR) || '2'));
    const values = sheet.getRange(startRow, 1, lastRow - startRow + 1, 5).getValues();
    const doneSet = loadProcessedIdSet_(ss);

    for (let i = 0; i < values.length; i++) {
      // 時間ガード：残り時間に余裕があるうちに安全停止
      if (Date.now() - startMs >= CONFIG.MAX_RUNTIME_MS) {
        const nextRow = startRow + i;
        props.setProperty(CONFIG.PROP_CURSOR, String(nextRow));
        scheduleContinuationTrigger_(CONFIG.PROP_TRIGGER_HANDLER, 1);
        console.info(`時間上限に近づいたため row=${nextRow} で一時停止し継続予約しました`);
        return;
      }

      const rowNum = startRow + i;
      const [eventId, payloadJson, status, retryRaw] = values[i];
      if (!eventId || status === 'DONE' || status === 'DLQ') continue;

      const idStr = String(eventId).trim();
      if (doneSet.has(idStr)) {
        sheet.getRange(rowNum, 3).setValue('DONE');
        continue;
      }

      try {
        processOneRecord_(idStr, payloadJson);
        recordProcessedId_(ss, idStr);
        doneSet.add(idStr);
        sheet.getRange(rowNum, 3, 1, 3).setValues([['DONE', 0, new Date()]]);
      } catch (err) {
        const retryCount = Number(retryRaw || 0) + 1;
        const msg = err && err.message ? err.message : String(err);

        if (retryCount >= CONFIG.MAX_RETRY) {
          pushToDlq_(ss, idStr, payloadJson, retryCount, msg);
          sheet.getRange(rowNum, 3, 1, 3).setValues([['DLQ', retryCount, new Date()]]);
        } else {
          sheet.getRange(rowNum, 3, 1, 3).setValues([['RETRY', retryCount, msg]]);
        }
      }
    }

    // 全行完了：チェックポイントと使い捨てトリガーを掃除
    clearCheckpoint_(props);
    deleteContinuationTriggers_(CONFIG.PROP_TRIGGER_HANDLER);
    console.info('全行の処理が完了しました');
  } finally {
    lock.releaseLock();
  }
}
```

---

## 3. Webhook 受信（二重起動・即時200応答パターン）

Webhook エンドポイント（`doPost`）の中で重い処理を行うと、送信元のタイムアウト（3〜10秒）に引っかかり **再送地獄** になります。受信関数は **「べき等チェック → キューシートへ1行追記 → 即座に 200 を返す」** だけに徹します。

```javascript
/**
 * 外部Webhook受信（軽量Enqueue専用）
 */
function doPost(e) {
  const lock = LockService.getScriptLock();
  if (!lock.tryLock(5000)) {
    return jsonResponse_({ ok: false, reason: 'busy' });
  }

  try {
    const raw = (e && e.postData && e.postData.contents) ? e.postData.contents : '';
    if (!raw) return jsonResponse_({ ok: false, reason: 'empty_body' });

    const body = JSON.parse(raw);
    const eventId = String(body.event_id || body.id || '').trim();
    if (!eventId) return jsonResponse_({ ok: false, reason: 'missing_event_id' });

    // 高速重複ガード（CacheServiceで直近6時間の再送を即時吸収）
    const cache = CacheService.getScriptCache();
    const cacheKey = `wh_${eventId}`;
    if (cache.get(cacheKey)) {
      return jsonResponse_({ ok: true, duplicate: true });
    }

    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const qSheet = getOrCreateSheet_(ss, CONFIG.SHEET_SOURCE, [
      'event_id', 'payload_json', 'status', 'retry_count', 'updated_at'
    ]);
    qSheet.appendRow([eventId, raw, 'PENDING', 0, new Date()]);

    // 6時間キャッシュに記録（21600秒）
    cache.put(cacheKey, '1', 21600);
    return jsonResponse_({ ok: true, enqueued: true });
  } catch (err) {
    console.error(err);
    return jsonResponse_({ ok: false, reason: 'internal_error' });
  } finally {
    lock.releaseLock();
  }
}
```

---

## 4. ヘルパー関数（DLQ退避・継続トリガー掃除・べき等セット）

```javascript
function scheduleContinuationTrigger_(handlerName, delayMinutes) {
  deleteContinuationTriggers_(handlerName);
  ScriptApp.newTrigger(handlerName)
    .timeBased()
    .after(delayMinutes * 60 * 1000)
    .create();
}

function deleteContinuationTriggers_(handlerName) {
  const triggers = ScriptApp.getProjectTriggers();
  for (const t of triggers) {
    if (t.getHandlerFunction() === handlerName && t.getEventType() === ScriptApp.EventType.CLOCK) {
      // 定期トリガーまで消さないよう、本番では専用ハンドラ名（例: runResumableBatchResume）に分離するのが安全
      if (t.getTriggerSource() === ScriptApp.TriggerSource.CLOCK) {
        ScriptApp.deleteTrigger(t);
      }
    }
  }
}

function loadProcessedIdSet_(ss) {
  const sheet = getOrCreateSheet_(ss, CONFIG.SHEET_DONE, ['event_id', 'processed_at']);
  const lastRow = sheet.getLastRow();
  if (lastRow < 2) return new Set();
  const ids = sheet.getRange(2, 1, lastRow - 1, 1).getValues();
  return new Set(ids.map(r => String(r[0]).trim()).filter(Boolean));
}

function recordProcessedId_(ss, eventId) {
  const sheet = getOrCreateSheet_(ss, CONFIG.SHEET_DONE, ['event_id', 'processed_at']);
  sheet.appendRow([eventId, new Date()]);
}

function pushToDlq_(ss, eventId, payloadJson, retryCount, errorMsg) {
  const dlq = getOrCreateSheet_(ss, CONFIG.SHEET_DLQ, [
    'event_id', 'payload_json', 'retry_count', 'error_message', 'failed_at'
  ]);
  dlq.appendRow([eventId, payloadJson, retryCount, errorMsg, new Date()]);
}

function getOrCreateSheet_(ss, name, headers) {
  let s = ss.getSheetByName(name);
  if (!s) {
    s = ss.insertSheet(name);
    s.appendRow(headers);
  }
  return s;
}

function clearCheckpoint_(props) {
  props.deleteProperty(CONFIG.PROP_CURSOR);
}

function jsonResponse_(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

function processOneRecord_(eventId, payloadJson) {
  const data = JSON.parse(payloadJson || '{}');
  // TODO: 業務ロジック（メール送信・外部API・請求シート更新など）をここに実装
  console.info(`Processed event=${eventId} keys=${Object.keys(data).join(',')}`);
}
```

---

## 5. 本番運用チェックリスト（事故を防ぐ4点）

1. **定期トリガーと継続トリガーの関数名を分ける**：`runDailyBatch`（定期）と `runResumableBatch`（自己再登録・完了後に削除）に分離すると、定期トリガー誤削除を防げます。
2. **`sheet.getRange()` の一括読み込み**：1行ずつ `getValue()` せず配列で読むだけで実行時間を 10 倍以上短縮できます。
3. **DLQ の日次アラート**：`DeadLetterQueue` シートの行数が前日より増えたときだけ通知すれば、「静かな欠損」にすぐ気づけます。
4. **再投入（Replay）手順を用意する**：DLQ 行の原因を修正したあと、`status` を `PENDING` に戻して `InputQueue` へ再投入するだけの運用に統一します。

---

## 関連リソース（完全オフライン運用・実戦テンプレート）

- **GAS自動化 本番運用設計ガイド（Zenn Book・¥2,400）**：べき等ロック・HMAC署名検証・DLQ・通知テンプレートの完全版。  
  https://zenn.dev/bikabun06/books/gas-automation-playbook?utm_source=zenn&utm_medium=article_cta&utm_campaign=gas_6min_timeout_dlq
- **GAS・業務自動化スポット開発相談（pepesoft）**：  
  https://dev-automation-portfolio.pages.dev/hire_gas_automation_engineer_ja
