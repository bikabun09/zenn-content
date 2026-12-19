---
title: "第5章 doPost Webhook受信の制約・HMAC署名検証・セキュリティ設計"
free: false
---

# 第5章 doPost Webhook受信の制約・HMAC署名検証・セキュリティ設計

スプレッドシート自動化を「定時バッチ」から「外部イベント駆動のリアルタイム連携」へ拡張するとき、GAS の Web アプリ（`doPost(e)`）を Webhook 受信エンドポイントとして公開する構成がよく使われます。しかし、GAS の Web アプリ基盤には一般的な Web サーバーとは異なる固有の制約があり、これを知らずに公開すると「送信元の署名ヘッダが取得できず無認証のまま公開してしまう」「302 リダイレクトで送信元が配信失敗扱いにして再送嵐が起きる」「重い処理を `doPost` 内に書いてタイムアウト再送で二重登録される」といった深刻な事故を招きます。

本章では、`examples/gas_advanced_patterns.mjs` の実装と Node.js 実測ログをもとに、**GAS Web アプリ固有の制約と構成選定・HMAC-SHA256 署名検証と定数時間比較・2 鍵シークレットローテーション・リプレイ防止・二段重複排除＋即時応答非同期キュー化・障害復旧 Runbook** を体系化します。

---

## 5.1 GAS Web アプリ（`doPost`）固有の制約とアーキテクチャ選定

GAS で Web アプリを公開する際、最初に必ず確認すべき 4 つのプラットフォーム仕様があります。

### `doPost(e)` 固有仕様と採用判断マトリクス

| 制約項目 | GAS Web アプリの挙動 | 設計上の影響 | 推奨対策・構成判断 |
|---|---|---|---|
| **カスタム HTTP ヘッダ取得不可** | `e` オブジェクトに `X-Slack-Signature`・`Stripe-Signature`・`X-Hub-Signature-256` 等のリクエストヘッダが含まれない | ヘッダ固定で署名を渡す SaaS は GAS 単体で署名検証できない | 送信元がクエリ／本文に署名を載せられる場合は GAS 直接受信。ヘッダ固定 SaaS の場合は前段に軽量プロキシ（Cloudflare Workers 等）を置き、署名検証またはクエリ／本文転記後に GAS へ転送する |
| **HTTP 302 リダイレクト応答** | `/exec` エンドポイントは `ContentService` の応答を Google の別ドメインへ 302 リダイレクトして返す | 302 を追従せず失敗とみなす Webhook クライアントでは再送が続く | 送信元が 302 追従＋POST 応答許容かを事前確認する。非対応なら前段プロキシで 200 を即返し非同期転送する |
| **公開権限の境界** | 「次のユーザーとして実行：自分」「アクセスできるユーザー：全員」で公開すると URL を知る誰でも叩ける | URL 秘匿だけではセキュリティ境界にならない | **アプリ層で必ず HMAC 署名＋タイムスタンプ鮮度検証**を行い、通過しないリクエストは一切キューへ書かない |
| **受信タイムアウトと同時到達** | 外部 Webhook は 3〜10 秒以内の 200 応答を要求する。また複数イベントがミリ秒差で同時到達する | `doPost` 内で重い処理を行うとタイムアウト再送で二重登録される | `doPost` は「検証 → 短時間ロックで `PENDING` 追記 → 即時 JSON 200 応答」に限定し、本処理は第 2〜4 章のバッチへ分離する |

### 入口バリデーション（不正入力の早期遮断）

署名計算へ進む前に、以下の 3 条件を入口で即時拒否することで、未捕捉例外やメモリ消費攻撃を防ぎます。

1. `e`・`e.postData`・`e.postData.contents` が欠落または空文字 → **400 `EMPTY_POST_DATA`**
2. `Content-Type`（パラメータ除去・小文字正規化後）が `application/json` 以外 → **415 `UNSUPPORTED_CONTENT_TYPE`**
3. UTF-8 バイト長が上限（例：100 KB）超過 → **413 `PAYLOAD_TOO_LARGE`**

---

### Webhook 受信・検証・非同期キュー分離構成図

```text
[外部SaaS] ─(HTTPS POST)─▶ [前段プロキシ(ヘッダ署名必須時)] ─▶ [GAS doPost(e)]
                                                                     │
  1. 入口検証 (空Body=400 / Content-Type=415 / サイズ超過=413)       ▼
  2. 鍵確認   (ScriptProperties未設定なら 503 フェイルクローズ)      ▼
  3. 鮮度検証 (|now - ts| > 300秒 なら 401 リプレイ拒否)             ▼
  4. 署名検証 (HMAC-SHA256 + 定数時間比較 / CURRENT・PREVIOUS 2鍵)   ▼
  5. 二段重複排除: CacheService一次遮断 ─▶ ScriptLock ─▶ WebhookQueueシート二次照合
                                                                     │
                   ┌───(重複検知)──▶ 200 DUPLICATE_IGNORED (追記なし) │
                   └───(新規受理)──▶ PENDING 1行追記 ─▶ 200 ACCEPTED ┘
                                           │
                                           ▼ (非同期・定時トリガー)
                                 [第2〜4章 本番バッチエンジン (runAdvancedBatch)]
```

---

## 5.2 HMAC-SHA256 署名検証・定数時間比較・2 鍵シークレットローテーション

Webhook 署名検証で守るべき実務上の原則は 4 つあります。

1. **生ペイロード基準で署名計算する**: `JSON.parse()` したあとに `JSON.stringify()` し直すとキー順や空白が変わり署名が一致しません。必ず受信直後の生文字列 `e.postData.contents` とタイムスタンプを連結した `${timestampSec}.${rawBody}` を署名対象にします。
2. **定数時間比較（Timing-Safe Comparison）を使う**: 通常の `===` 比較は先頭から不一致バイトが見つかった時点で戻るため、タイミング差異を避ける定数時間比較を用います。また長さ不一致・空文字・非文字列が渡されても例外でクラッシュせず `false` を返す実装にします。
3. **シークレット未設定時はフェイルクローズ**: `PropertiesService` に秘密鍵が未設定の状態で全通過させる事故を防ぐため、鍵が空なら無条件に **503 `SECRET_NOT_CONFIGURED`** で拒否します。
4. **2 鍵ローテーション対応**: 共有秘密鍵を差し替える際、`WEBHOOK_SECRET_CURRENT` 1 本だけだと切替瞬間に受信断が起きます。移行期間中は `WEBHOOK_SECRET_CURRENT` と `WEBHOOK_SECRET_PREVIOUS` の 2 鍵で検証し、送信元側の更新完了後に旧鍵を削除します。

### 検証コア実装（`examples/gas_advanced_patterns.mjs` より抜粋）

```javascript
export function computeHmacSha256Hex(payload, secret) {
  return crypto.createHmac("sha256", String(secret)).update(String(payload), "utf8").digest("hex");
}

export function timingSafeEqualString(a, b) {
  if (typeof a !== "string" || typeof b !== "string") return false;
  if (a.length === 0 || b.length === 0) return false;
  const bufA = Buffer.from(a, "utf8");
  const bufB = Buffer.from(b, "utf8");
  if (bufA.length !== bufB.length) return false;
  return crypto.timingSafeEqual(bufA, bufB);
}

export function verifyWebhookSignature({
  rawBody,
  timestampSec,
  signature,
  secrets,
  nowMs,
  toleranceSec = 300,
  signaturePrefix = "sha256=",
}) {
  const validSecrets = (Array.isArray(secrets) ? secrets : [secrets])
    .map((s, idx) => ({ slot: idx === 0 ? "current" : "previous", value: typeof s === "string" ? s.trim() : "" }))
    .filter((s) => s.value.length > 0);

  if (validSecrets.length === 0) {
    return { valid: false, matchedKeySlot: null, reason: "SECRET_NOT_CONFIGURED" };
  }
  if (typeof rawBody !== "string" || rawBody.length === 0) {
    return { valid: false, matchedKeySlot: null, reason: "EMPTY_PAYLOAD" };
  }
  const tsNum = Number(timestampSec);
  if (!Number.isFinite(tsNum) || !Number.isInteger(tsNum) || tsNum <= 0) {
    return { valid: false, matchedKeySlot: null, reason: "INVALID_TIMESTAMP" };
  }
  const nowSec = Math.floor(nowMs / 1000);
  if (Math.abs(nowSec - tsNum) > toleranceSec) {
    return { valid: false, matchedKeySlot: null, reason: "TIMESTAMP_OUT_OF_WINDOW" };
  }
  if (typeof signature !== "string" || signature.trim() === "") {
    return { valid: false, matchedKeySlot: null, reason: "MISSING_SIGNATURE" };
  }

  let candidate = signature.trim();
  if (signaturePrefix && candidate.startsWith(signaturePrefix)) {
    candidate = candidate.slice(signaturePrefix.length);
  }

  const signingBase = `${tsNum}.${rawBody}`;
  for (const item of validSecrets) {
    const expected = computeHmacSha256Hex(signingBase, item.value);
    if (timingSafeEqualString(expected, candidate)) {
      return { valid: true, matchedKeySlot: item.slot, reason: null };
    }
  }

  return { valid: false, matchedKeySlot: null, reason: "SIGNATURE_MISMATCH" };
}
```

### 本番 GAS 環境での HMAC-SHA256＆定数時間比較実装

GAS V8 環境には Node.js の `node:crypto` がないため、`Utilities.computeHmacSha256Signature` とバイト XOR 累積による定数時間比較へ置き換えて同じ検証仕様を実装します。

```javascript
/** 本番 GAS 用: Utilities.computeHmacSha256Signature で 16進小文字 hex を算出 */
function computeGasHmacSha256Hex_(payload, secret) {
  const rawBytes = Utilities.computeHmacSha256Signature(
    payload,
    secret,
    Utilities.Charset.UTF_8
  );
  return rawBytes
    .map((b) => ((b < 0 ? b + 256 : b).toString(16).padStart(2, "0")))
    .join("");
}

/** 本番 GAS 用: 定数時間文字列比較（XOR 累積） */
function timingSafeEqualGas_(a, b) {
  if (typeof a !== "string" || typeof b !== "string") return false;
  if (a.length === 0 || a.length !== b.length) return false;
  let diff = 0;
  for (let i = 0; i < a.length; i += 1) {
    diff |= a.charCodeAt(i) ^ b.charCodeAt(i);
  }
  return diff === 0;
}
```

---

### 2 鍵シークレットローテーションの無停止切替手順表

| フェーズ | `WEBHOOK_SECRET_CURRENT` | `WEBHOOK_SECRET_PREVIOUS` | 送信元 SaaS 設定 | 期待される挙動 |
|---|---|---|---|---|
| **Phase 0（通常運用）** | `whsec_v1` | 未設定 | `whsec_v1` | `v1` 署名のみ受理（`matchedKeySlot: "current"`） |
| **Phase 1（移行準備）** | `whsec_v2`（新鍵） | `whsec_v1`（旧鍵） | `whsec_v1` | `v1` を `previous` 枠で無停止受理しつつ新鍵待機 |
| **Phase 2（送信元切替）** | `whsec_v2` | `whsec_v1` | `whsec_v2` へ変更 | 切替直後の遅延イベントは `v1`、新規イベントは `v2` で両方受理 |
| **Phase 3（旧鍵破棄）** | `whsec_v2` | **削除（未設定）** | `whsec_v2` | `v1` 署名は即座に `401 SIGNATURE_MISMATCH` で拒否 |

### 本番 GAS `doPost(e)` エントリポイント実装例（即時応答＋キュー追記）

GAS Web アプリでは HTTP ステータスコードを自由に変更できないため、JSON ボディ内の `ok`・`status`・`error` を明確に返し、正常イベントは `WebhookQueue` シートへ `PENDING` 追記するだけで数秒以内に応答を完了させます。

```javascript
/**
 * 本番 GAS Web アプリ エントリポイント。
 * 署名検証・鮮度確認・CacheService＋シート二段重複排除のみを行い即時 JSON 応答する。
 */
function doPost(e) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const queueSheet = ss.getSheetByName("WebhookQueue");
  const auditSheet = ss.getSheetByName("SecurityAuditLog");

  const props = PropertiesService.getScriptProperties();
  const cache = CacheService.getScriptCache();
  const lock = LockService.getScriptLock();

  const jsonOut = (obj) =>
    ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(
      ContentService.MimeType.JSON
    );

  const logAudit = (outcome, reason, eventId) => {
    // 秘密鍵や生署名は絶対に記録しない
    auditSheet.appendRow([new Date().toISOString(), outcome, reason, eventId || ""]);
  };

  if (!e || !e.postData || !e.postData.contents) {
    logAudit("REJECTED", "EMPTY_POST_DATA", "");
    return jsonOut({ ok: false, error: "EMPTY_POST_DATA" });
  }

  const rawBody = e.postData.contents;
  const ts = e.parameter && e.parameter.ts ? Number(e.parameter.ts) : NaN;
  const sig = e.parameter && e.parameter.sig ? String(e.parameter.sig) : "";
  const secrets = [
    props.getProperty("WEBHOOK_SECRET_CURRENT"),
    props.getProperty("WEBHOOK_SECRET_PREVIOUS"),
  ].filter(Boolean);

  if (secrets.length === 0) {
    logAudit("REJECTED", "SECRET_NOT_CONFIGURED", "");
    return jsonOut({ ok: false, error: "SECRET_NOT_CONFIGURED" });
  }
  if (!Number.isInteger(ts) || Math.abs(Math.floor(Date.now() / 1000) - ts) > 300) {
    logAudit("REJECTED", "TIMESTAMP_OUT_OF_WINDOW", "");
    return jsonOut({ ok: false, error: "TIMESTAMP_OUT_OF_WINDOW" });
  }

  const candidate = sig.replace(/^sha256=/, "");
  const matched = secrets.some((s) =>
    timingSafeEqualGas_(computeGasHmacSha256Hex_(`${ts}.${rawBody}`, s), candidate)
  );
  if (!matched) {
    logAudit("REJECTED", "SIGNATURE_MISMATCH", "");
    return jsonOut({ ok: false, error: "SIGNATURE_MISMATCH" });
  }

  const parsed = JSON.parse(rawBody);
  const eventId = parsed && parsed.event_id ? String(parsed.event_id).trim() : "";
  if (!eventId) {
    logAudit("REJECTED", "MISSING_EVENT_ID", "");
    return jsonOut({ ok: false, error: "MISSING_EVENT_ID" });
  }

  const key = `webhook::${eventId}`;
  const cacheKey = `WEBHOOK_EVT::${key}`;
  if (cache.get(cacheKey)) {
    logAudit("DUPLICATE_CACHE", "ALREADY_ACCEPTED", eventId);
    return jsonOut({ ok: true, status: "DUPLICATE_IGNORED", event_id: eventId });
  }

  if (!lock.tryLock(3000)) {
    logAudit("BUSY", "LOCK_CONTENTION", eventId);
    return jsonOut({ ok: false, error: "LOCK_CONTENTION" });
  }
  try {
    const existingKeys = new Set(
      queueSheet.getRange(2, 1, Math.max(1, queueSheet.getLastRow() - 1), 1).getValues().flat().map(String)
    );
    if (existingKeys.has(key)) {
      cache.put(cacheKey, "1", 600);
      logAudit("DUPLICATE_QUEUE", "ALREADY_ENQUEUED", eventId);
      return jsonOut({ ok: true, status: "DUPLICATE_IGNORED", event_id: eventId });
    }
    queueSheet.appendRow([key, eventId, "PENDING", 0, rawBody, new Date().toISOString()]);
    cache.put(cacheKey, "1", 600);
    logAudit("ACCEPTED", "VERIFIED", eventId);
    return jsonOut({ ok: true, status: "ACCEPTED", event_id: eventId });
  } finally {
    lock.releaseLock();
  }
}
```

---

## 5.3 リプレイ攻撃対策・二段重複排除・最小権限スコープ

署名が一致しても、攻撃者が過去の正当なリクエストをそのまま再送（リプレイ攻撃）したり、送信元 SaaS がネットワーク遅延で同一イベントを再送したりするケースは防げません。そこで 2 つの防衛線を重ねます。

1. **タイムスタンプ鮮度検証（±300 秒）**: 署名対象に含めた Unix タイムスタンプと現在時刻の差の絶対値 `Math.abs(nowSec - tsNum)` が許容窓（既定 300 秒）を超えた場合、**過去方向だけでなく未来方向の不正値も含めて** `401 TIMESTAMP_OUT_OF_WINDOW` で拒否します。
2. **イベント ID による二段重複排除**:
   - **一次フィルタ（`CacheService.getScriptCache()`）**: 受理済み `WEBHOOK_EVT::${idempotencyKey}` を 600 秒キャッシュし、短時間の連続再送をスプレッドシートへ触らずに高速遮断します。
   - **二次フィルタ（キューシート照合）**: キャッシュ失効後に再送されても、短時間 `ScriptLock` 内でキューシート上の `idempotency_key` を照合し、既存なら追記しません。
   - **応答コードの設計**: 既に受理済みの重複イベントへ 5xx を返すと送信元がリトライを続けてしまうため、副作用を起こさず **`200 { ok: true, status: "DUPLICATE_IGNORED" }`** を返します。

### `appsscript.json` による OAuth スコープ最小化

Webhook 受信専用プロジェクトやシート連携プロジェクトでは、`appsscript.json` に必要最小限のスコープを明示し、不要な Drive 全権限（`drive`）や Gmail 権限を付与しないのが原則です。

```json
{
  "timeZone": "Asia/Tokyo",
  "exceptionLogging": "STACKDRIVER",
  "runtimeVersion": "V8",
  "oauthScopes": [
    "https://www.googleapis.com/auth/spreadsheets.currentonly",
    "https://www.googleapis.com/auth/script.external_request"
  ]
}
```

また、署名不一致やリプレイ拒否を監査ログ（`auditLogs`）へ記録する際は、**秘密鍵や生署名文字列（`sig`）を絶対にログへ出力しない**ことが鉄則です。記録するのは「発生時刻・判定結果（`REJECTED`）・理由コード（`SIGNATURE_MISMATCH` 等）・`event_id`」のみに限定します。

---

## 5.4 Node.js 実機単体テストと実測 PASS ログ

本章のセキュリティ・重複排除・非同期分離要件は、`examples/test_gas_advanced_patterns.mjs` の **A9〜A13** で全件自動検証されています。

| テスト ID | 検証シナリオ | 主なアサーション内容 |
|---|---|---|
| **A9** | 正常 HMAC 署名付き Webhook 受信 → 後段バッチ処理 | `200 ACCEPTED` 即時応答、`PENDING` キュー追記 1 件、後段 `runAdvancedBatch` で `DONE` 完走 |
| **A10** | 本文 1 文字改ざん・署名 1 バイト改変・長さ不一致・空 `postData`・不正 Content-Type・サイズ超過 | すべて拒否（401/400/415/413）・キュー追記 0 件・監査ログへ秘密鍵＆生署名の非漏洩 |
| **A11** | `WEBHOOK_SECRET_CURRENT`＋`WEBHOOK_SECRET_PREVIOUS` の 2 鍵ローテーション | 移行期間中は新旧両鍵を受理（`current`/`previous`）、旧鍵削除後は旧鍵署名を即拒否 |
| **A12** | シークレット未設定・過去 301 秒超過・未来 301 秒超過 | 未設定は `503 SECRET_NOT_CONFIGURED` でフェイルクローズ、過去・未来超過は署名正当でも `401 TIMESTAMP_OUT_OF_WINDOW` |
| **A13** | 同一 `event_id` を 10 秒後（キャッシュ有効）と 80 秒後（キャッシュ失効後）に再送 | 2 回目は `DUPLICATE_CACHE`、3 回目は `DUPLICATE_QUEUE` でいずれも `200 DUPLICATE_IGNORED`、キュー追記 1 件のみ |

Node.js v24.20.0 での実測 PASS ログ（A9〜A13 抜粋）は以下の通りです。

```bash
$ node examples/test_gas_advanced_patterns.mjs
[PASS] A9 [Ch5:正常Webhook受信＆非同期分離] 署名検証通過イベントがPENDING追記され後段バッチで冪等完了する (1ms)
[PASS] A10 [Ch5:署名改ざん＆不正入力拒否] 本文1文字改変・署名改変・空ペイロード・不正Content-Typeを拒否し秘密情報を監査ログへ出さない (0ms)
[PASS] A11 [Ch5:2鍵シークレットローテーション] 移行期間中は新旧両鍵を受理し旧鍵削除後は即座に拒否する (1ms)
[PASS] A12 [Ch5:リプレイ防止＆シークレット未設定フェイルクローズ] 過去/未来の時間窓超過と未設定鍵を全件拒否する (0ms)
[PASS] A13 [Ch5:二段重複排除] CacheService一次遮断とキャッシュ失効後のキューシート二次遮断で追記を1回に収束する (0ms)
```

---

## 5.5 第 5 章 障害復旧 Runbook（署名不一致急増・シークレット漏洩時）

| フェーズ | 確認・実行手順 |
|---|---|
| **1. 検知シグナル** | 監査ログで `SIGNATURE_MISMATCH`・`TIMESTAMP_OUT_OF_WINDOW`・`SECRET_NOT_CONFIGURED` が急増、または送信元 SaaS の配信ログに 401/503 が記録される。 |
| **2. 一次確認** | 送信元側でシークレット再発行やペイロード形式変更がなかったか、前段プロキシの時計ずれ（NTP）・改行コード変換がないかを確認する。不正アクセスの場合は送信元 IP／頻度を確認する。 |
| **3. 暫定回避** | シークレット漏洩が疑われる場合は直ちに新鍵を発行し、`WEBHOOK_SECRET_CURRENT` へ新鍵を設定、`WEBHOOK_SECRET_PREVIOUS` を空にして旧鍵を即時失効させる。計画ローテーション時は旧鍵を `WEBHOOK_SECRET_PREVIOUS` へ退避してから新鍵を投入する。 |
| **4. 恒久復旧** | 送信元 SaaS 側の署名シークレットを新鍵へ更新し、正常イベント 1 件の `200 ACCEPTED` と `matched_key_slot === "current"` を確認したあと、`WEBHOOK_SECRET_PREVIOUS` を削除する。 |
| **5. 復旧確認** | 送信元側の失敗イベント再送（または手動エクスポート投入）を行い、二段重複排除とべき等キーにより重複登録なくキュー消化されることを確認する。 |

最終章となる第 6 章では、ここまで構築した仕組みを「いつの間にか止まっていた」「通知が何百通も飛んだ」という運用破綻から守る **構造化ログ・サイレント障害検知・アラートスロットリング・総合 Runbook** を仕上げます。
