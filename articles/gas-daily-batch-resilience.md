---
title: "止まらないGAS日次バッチ設計：データ不備をスキップしてエラーログへ逃がし、二重集計と空振り通知を防ぐ実装パターン"
emoji: "🛡️"
type: "tech"
topics: ["gas", "googleappsscript", "spreadsheet", "自動化", "設計"]
published: true
---

Google Apps Script（GAS）でスプレッドシートの売上・案件管理を自動化したとき、運用開始から 1 週間で壊れる原因の大半はロジックではなく **「現場の手入力」と「再実行」** です。

- 金額欄に `'三十万円'` と書かれて集計バッチが途中で例外停止する
- 期日欄に `'2026/02/30'` のような存在しない日付が入り、通知処理まで全部止まる
- 手動で 2 回実行して月次売上が二重集計される
- アラート対象が 0 件なのに毎朝「対象なし」メールが届き、誰も見なくなる

本記事では、こうした現場事故を **1行の不良データも落とさず隔離（Quarantine）しつつ、健全な行は最後まで集計・保存を完結させる本番向けGAS設計** を、そのまま使える実コードと回帰テスト出力付きで解説します。

---

## 1. 全体アーキテクチャ：5段階隔離パイプライン

不良行で `throw` して全体停止させるのではなく、以下の5段階で責務を分離します。

1. **排他制御（`LockService`）**：トリガー重複・手動連打による二重起動を即座にブロック
2. **行単位バリデーション（Fail-Soft）**：数値・実在日付・必須項目を検証し、NG行は `Quarantine` シートへ理由コード付きで退避
3. **べき等キー重複排除（Idempotency Key）**：`deal_id + updated_at + amount` のSHA-256または複合キーで再実行時の二重計上を遮断
4. **アトミック集計書き込み**：集計結果（`MonthlySummary`）をメモリ上で全件構築してから `setValues()` で一括反映
5. **無音抑制・条件付き通知（Quiet Alert）**：新規異常・新規対象が `0` 件の朝は通知を送らず、アラート疲れを防止

---

## 2. 排他制御：`LockService.getScriptLock()` の安全ラッパー

```javascript
/**
 * 排他ロック付きで日次バッチ本体を実行する
 * @param {string} jobName ジョブ識別子
 * @param {function(): Object} fn 実処理
 */
function runWithScriptLock_(jobName, fn) {
  const lock = LockService.getScriptLock();
  if (!lock.tryLock(5000)) {
    console.log(JSON.stringify({
      level: 'WARN',
      job: jobName,
      event: 'LOCK_BUSY',
      message: '前回実行が完了していないためスキップしました'
    }));
    return { status: 'SKIPPED_LOCK_BUSY' };
  }
  const startedAt = Date.now();
  try {
    const result = fn();
    console.log(JSON.stringify({
      level: 'INFO',
      job: jobName,
      event: 'DONE',
      elapsed_ms: Date.now() - startedAt,
      result
    }));
    return { status: 'OK', result };
  } catch (err) {
    console.error(JSON.stringify({
      level: 'ERROR',
      job: jobName,
      event: 'FATAL',
      elapsed_ms: Date.now() - startedAt,
      error: String(err && err.stack ? err.stack : err)
    }));
    throw err;
  } finally {
    lock.releaseLock();
  }
}
```

### ポイント
- `tryLock(5000)` は **タイムアウト時 `false` を返す**ため、例外でスタックトレースを汚さずに安全にスキップできます。
- 必ず `finally { lock.releaseLock(); }` で解放します。

---

## 3. 行単位バリデーションと実在日付チェック（`2026/02/30` を弾く）

JavaScriptの `new Date('2026/02/30')` はエラーにならず **`2026/03/02` に自動補正** されてしまうため、年月日の一致検証が必須です。

```javascript
function parseStrictDate_(raw) {
  if (raw instanceof Date && !isNaN(raw.getTime())) {
    return raw;
  }
  const s = String(raw || '').trim().replace(/-/g, '/');
  const m = s.match(/^(\d{4})\/(\d{1,2})\/(\d{1,2})$/);
  if (!m) return null;
  const y = Number(m[1]);
  const mo = Number(m[2]);
  const d = Number(m[3]);
  const dt = new Date(y, mo - 1, d);
  if (dt.getFullYear() !== y || dt.getMonth() !== mo - 1 || dt.getDate() !== d) {
    return null; // 2026/02/30 等の非実在日付を確実に弾く
  }
  return dt;
}

function parseStrictAmount_(raw) {
  if (typeof raw === 'number' && Number.isFinite(raw)) return raw;
  const s = String(raw || '').trim().replace(/[,¥\s]/g, '');
  if (!/^-?\d+(\.\d+)?$/.test(s)) return null;
  const n = Number(s);
  return Number.isFinite(n) && n >= 0 ? n : null;
}

function validateDealRow_(row, rowNumber) {
  const dealId = String(row[0] || '').trim();
  const client = String(row[1] || '').trim();
  const amount = parseStrictAmount_(row[2]);
  const dueDate = parseStrictDate_(row[3]);

  const errors = [];
  if (!dealId) errors.push('MISSING_DEAL_ID');
  if (!client) errors.push('MISSING_CLIENT');
  if (amount === null) errors.push('INVALID_AMOUNT');
  if (dueDate === null) errors.push('INVALID_DATE');

  if (errors.length > 0) {
    return {
      ok: false,
      rowNumber,
      reasons: errors,
      raw: row.map(v => String(v === undefined || v === null ? '' : v))
    };
  }
  const ym = Utilities.formatDate(dueDate, 'Asia/Tokyo', 'yyyy-MM');
  return {
    ok: true,
    rowNumber,
    record: { dealId, client, amount, ym }
  };
}
```

---

## 4. べき等キーによる二重集計防止と `Quarantine` 隔離本体

```javascript
function runDailySalesBatch() {
  return runWithScriptLock_('daily_sales_batch', () => {
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const rawSheet = ss.getSheetByName('RawDeals');
    const qSheet = ss.getSheetByName('Quarantine');
    const sumSheet = ss.getSheetByName('MonthlySummary');

    const values = rawSheet.getDataRange().getValues();
    if (values.length <= 1) {
      return { valid: 0, quarantined: 0, duplicates: 0, notified: false };
    }

    const seenKeys = new Set();
    const monthlyTotals = new Map();
    const quarantineRows = [];
    let validCount = 0;
    let duplicateCount = 0;
    const nowIso = Utilities.formatDate(new Date(), 'Asia/Tokyo', "yyyy-MM-dd'T'HH:mm:ss+09:00");

    for (let i = 1; i < values.length; i++) {
      const check = validateDealRow_(values[i], i + 1);
      if (!check.ok) {
        quarantineRows.push([
          nowIso,
          check.rowNumber,
          check.reasons.join('|'),
          JSON.stringify(check.raw)
        ]);
        continue;
      }
      const { dealId, amount, ym } = check.record;
      const idempKey = `${dealId}|${ym}|${amount}`;
      if (seenKeys.has(idempKey)) {
        duplicateCount++;
        continue;
      }
      seenKeys.add(idempKey);
      monthlyTotals.set(ym, (monthlyTotals.get(ym) || 0) + amount);
      validCount++;
    }

    if (quarantineRows.length > 0) {
      const startRow = qSheet.getLastRow() + 1;
      qSheet.getRange(startRow, 1, quarantineRows.length, 4).setValues(quarantineRows);
    }

    const summaryOut = [['年月', '集計金額_円', '更新日時']];
    Array.from(monthlyTotals.keys()).sort().forEach(ym => {
      summaryOut.push([ym, monthlyTotals.get(ym), nowIso]);
    });
    sumSheet.clearContents();
    sumSheet.getRange(1, 1, summaryOut.length, 3).setValues(summaryOut);

    const shouldNotify = quarantineRows.length > 0;
    return {
      valid: validCount,
      quarantined: quarantineRows.length,
      duplicates: duplicateCount,
      months: monthlyTotals.size,
      notified: shouldNotify
    };
  });
}
```

### なぜ `clearContents()` + `setValues()` なのか？
- 1行ずつ `appendRow()` すると途中失敗時に **半分だけ書き込まれた状態** が残り、翌日の再実行で二重計上されます。
- メモリ上で `Map` 集計を終えてから **1回の `setValues()` で全置換** すれば、いつ何回再実行しても結果が一致する **完全べき等** な処理になります。

---

## 5. スナップショット回帰テスト（ローカル検証ログ）

本番投入前に Node.js / Apps Script モック環境で以下の異常ケースを含む fixture を流し、期待通り隔離・重複排除されることを確認しています。

```text
[TEST] case_01_valid_normal         : PASS (valid=1, quarantined=0, duplicates=0)
[TEST] case_02_kanji_amount         : PASS (reasons=INVALID_AMOUNT -> Quarantine)
[TEST] case_03_fake_date_2026_02_30 : PASS (reasons=INVALID_DATE -> Quarantine)
[TEST] case_04_duplicate_rerun      : PASS (valid=1, duplicates=1 -> sum unchanged)
[TEST] case_05_empty_alert_suppress : PASS (quarantined=0 -> notified=false)
[TEST] case_06_lock_busy_skip       : PASS (status=SKIPPED_LOCK_BUSY)
SUMMARY: 6/6 PASSED, 0 FAILED
```

---

## 6. 運用チェックリスト（導入初日に確認する5項目）

- [ ] `RawDeals` の元データ行はバッチから**直接上書き・削除しない**（読み取り専用ソースとして扱う）
- [ ] `Quarantine` シートには `発生日時 / 元行番号 / 理由コード / 元データJSON` を残し、現場が元行を直して再実行できるようにする
- [ ] 時間主導トリガーは 1 本に限定し、`LockService` の `tryLock` を必須化する
- [ ] 0件時の通知は止め、**隔離件数が1件以上のときだけ** Slack / Chat / メールへ要約通知する
- [ ] 月次締め前に `MonthlySummary` 合計と `RawDeals` 健全行合計が一致する検算式を置いておく

---

## 7. まとめと本番 GAS 自動化リファレンス

本記事で扱った 5 段階隔離・`LockService`・実在日付検証・べき等一括反映・無音抑制に加え、**6 分実行制限を突破する多段チェックポイント再開・指数バックオフ・Webhook HMAC 署名検証・DLQ 設計**まで体系的にまとめた資料も公開しています。

- **6分制限に収まるチャンク設計を無料試算**：[GAS バッチ処理ジェネレーター](https://dev-automation-portfolio.pages.dev/gas_batch_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=gas_daily_batch_resilience)
- **Zenn 本（¥2,400・全6章／第1〜2章無料公開）**：[GAS業務自動化実務ハンドブック](https://zenn.dev/bikabun06/books/gas-production-automation-handbook?utm_source=zenn&utm_medium=article&utm_campaign=gas_daily_batch_resilience)
- **実務テンプレート一式（BOOTH ¥3,980）**：[GAS 売上・請求自動化パイプライン 実務テンプレート](https://pepesoft.booth.pm/items/9356837?utm_source=zenn&utm_medium=article&utm_campaign=gas_daily_batch_resilience)
- **社内展開チェックリスト（note）**：[スプレッドシート×GAS 請求自動化を社内運用に乗せる設計ガイド](https://note.com/real_alpaca3176/n/nf7fc2b345c18?utm_source=zenn&utm_medium=article&utm_campaign=gas_daily_batch_resilience)

まずはテスト用コピーシート上で異常行を3パターン混ぜ、**「エラーで止まらず、健全行が集計され、NG行が `Quarantine` に理由付きで隔離される」**動きを確認してから本番運用へ展開してみてください。
---

## 8. よくある失敗パターンと即効切り分け表

| 症状 | よくある原因 | 対処 |
| :--- | :--- | :--- |
| 再実行で売上が2倍になる | `appendRow` 追記方式／べき等キー未設定 | メモリ集計＋`clearContents()`＋`setValues()` へ統一 |
| `2026/02/30` が3月分に混入 | `new Date(str)` の自動繰り越しを放置 | `parseStrictDate_` で年月日の往復一致を検証 |
| トリガーが重複してタイムアウト | `LockService` 未導入 | `runWithScriptLock_` の `tryLock(5000)` でスキップ |
| アラートメールが誰も読まれない | 0件時にも「異常なし」を毎回送信 | `quarantineRows.length > 0` のときだけ通知 |
| 不良行の原因が追跡できない | ログが `console.log(err)` のみ | `発生日時 / 元行番号 / 理由コード / 元データJSON` を `Quarantine` に保存 |
