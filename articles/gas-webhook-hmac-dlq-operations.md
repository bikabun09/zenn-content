---
title: "GASのdoPost Webhook運用設計：制約回避・HMAC署名検証・バックオフ・秘匿DLQ"
emoji: "🔐"
type: "tech"
topics: ["gas", "googleappsscript", "webhook", "security", "javascript"]
published: false
---

Google Apps Script（GAS）の Web アプリ（`doPost(e)`）を使って外部サービスからの Webhook を受信し、スプレッドシートや外部 API と連携させる構成は、サーバー管理不要で素早く立ち上げられる点が魅力です。一方で、PoC のまま本番運用へ移行すると、以下の 3 つの領域で高確率に事故が発生します。

1. **GAS Web アプリ固有の制約による受信破綻**：HTTP 302 リダイレクト応答での再送嵐、カスタム HTTP ヘッダ非公開による無認証公開、`doPost(e)` 内での重い処理によるタイムアウト二重登録
2. **認証・再送耐性の欠如**：`JSON.stringify` し直しによる署名不一致、通常比較や単一鍵運用による切替断、リプレイ攻撃やミリ秒差同時到達による重複取り込み
3. **外部 API 連携と障害隔離の未整備**：4xx と 5xx/429 を区別しない無制限リトライ、6 分実行制限を無視した待機による途中終了、機密トークンを含むエラー詳細のシート平文保存

本記事では、これらの事故を構造的に防ぐための設計・実装パターンを体系的に解説します。まずは土台となる **`doPost(e)` 固有の制約（302 リダイレクト・ヘッダ非公開・非同期分離）と入口バリデーション** から整理します。

---

## 1. GAS Web アプリ（`doPost`）の制約と非同期分離アーキテクチャ

GAS の Web アプリは一般的な Node.js や Go の HTTP サーバーとは挙動が大きく異なります。設計に着手する前に、プラットフォーム固有の 4 つの制約と構成判断を明確にしておく必要があります。

### 1.1 事前に押さえるべき 4 つのプラットフォーム制約

| 制約項目 | GAS Web アプリの挙動 | 設計上の影響 | 推奨対策・構成判断 |
|---|---|---|---|
| **HTTP 302 リダイレクト応答** | `/exec` エンドポイントは `ContentService` の応答を Google の別ドメイン（`script.googleusercontent.com`）へ HTTP 302 リダイレクトして返す | 302 を追従しない、または POST に対する 302 を配信失敗とみなす送信元では、受信成功後もリトライが止まらない | 送信元が 302 追従と応答受理に対応しているかを事前検証する。非対応なら前段に軽量プロキシ（Cloudflare Workers 等）を置き、200 を即時返却して GAS へ転送する |
| **カスタム HTTP ヘッダ非公開** | `doPost(e)` の引数 `e` には `X-Slack-Signature`・`Stripe-Signature`・`X-Hub-Signature-256` などのリクエストヘッダが含まれない | ヘッダ固定で署名を付与する SaaS は GAS 単体で署名検証できない | 送信元がクエリパラメータや JSON 本文に署名・タイムスタンプを載せられる場合は GAS 直接受信。ヘッダ固定 SaaS は前段プロキシで署名検証、またはクエリ／本文へ転記・再署名して転送する |
| **公開権限の境界** | 外部 Webhook を受けるには「次のユーザーとして実行：自分」「アクセスできるユーザー：全員」で公開する必要があり、URL を知る誰でも POST できる | URL の秘匿だけではセキュリティ境界にならない | アプリケーション層で **HMAC 署名検証＋タイムスタンプ鮮度検証** を必須とし、未検証リクエストは一切シートやキューへ書き込まない |
| **受信タイムアウトと同時到達** | 外部 Webhook 送信元は 3〜10 秒以内の 200 応答を要求する。また再送やバースト配信により複数リクエストがミリ秒差で同時到達する | `doPost(e)` 内で外部 API 呼び出しや重い集計を実行するとタイムアウト再送が発生し、二重登録やシート競合を招く | `doPost(e)` は「入口検証 → 署名検証 → 短時間ロックで `PENDING` 追記 → 即時 JSON 応答」に限定し、本処理は時間主導トリガーの非同期バッチへ分離する |

### 1.2 非同期分離アーキテクチャ（即時キュー投入＋バッチ消化）

`doPost(e)` の最大の鉄則は、**「受信エンドポイントの中で業務処理を行わない」** ことです。受信フェーズと実行フェーズをスプレッドシート上の `WebhookQueue` シートで疎結合に分離することで、送信元の短いタイムアウト要件と GAS の 6 分実行制限の両方を無理なく満たせます。

```text
[外部SaaS] ─(HTTPS POST)─▶ [前段プロキシ(302非対応・ヘッダ署名必須時)] ─▶ [GAS doPost(e)]
                                                                               │
  1. 入口検証 (空Body=400 / Content-Type=415 / サイズ超過=413)                 ▼
  2. 認証検証 (鍵未設定=503 / 鮮度検証=401 / HMAC署名検証=401)                 ▼
  3. 重複排除 (CacheService一次遮断 ─▶ ScriptLock ─▶ WebhookQueue二次照合)     ▼
                                                                               │
                 ┌───(重複検知)──▶ 論理200 DUPLICATE_IGNORED (追記なし)        │
                 └───(新規受理)──▶ WebhookQueueへPENDING 1行追記 ─▶ 論理200 ───┘
                                         │
                                         ▼ (非同期・時間主導トリガー)
                               [本番バッチ処理（再試行・バックオフ・DLQ隔離）]
```

実務上もう 1 点見落としやすい仕様として、GAS の `ContentService.createTextOutput()` は **任意の HTTP ステータスコード（400 / 401 / 413 / 415 / 503 など）を直接返せない** 点があります。そのため、GAS 側のレスポンス JSON 内に `ok`・`status`（論理ステータスコード）・`reason` を必ず含めて返却し、前段プロキシや監視側が応答本文から成否と拒否理由を機械判定できるように設計します。

### 1.3 入口バリデーション（不正入力の早期遮断）

署名計算や `LockService` の取得へ進む前に、入力の妥当性を `doPost(e)` の最前段で検証します。これにより、空リクエストや巨大ペイロードによる未捕捉例外・メモリ圧迫・不要なロック待ちを最小限に抑えられます。

チェック項目は次の 3 つです。

1. **本文の存在確認（論理 400 `EMPTY_POST_DATA`）**：`e`・`e.postData`・`e.postData.contents` が欠落している、または空文字列の場合は即時拒否します。
2. **Content-Type 正規化確認（論理 415 `UNSUPPORTED_CONTENT_TYPE`）**：`e.postData.type` から `; charset=utf-8` などのパラメータを除去し小文字へ正規化した値が `application/json` と一致しない場合は拒否します。
3. **UTF-8 バイト長の上限確認（論理 413 `PAYLOAD_TOO_LARGE`）**：文字列長（`length`）ではなく UTF-8 バイト長で上限（例：100 KB = `100 * 1024` バイト）を検査します。マルチバイト文字を多く含むペイロードでも正確に上限を制御できます。

以下は、入口バリデーションと非同期キュー分離の骨格となる GAS 実装例です。

```javascript
const MAX_WEBHOOK_BYTES = 100 * 1024; // 100 KB

/**
 * ContentService で JSON 応答を生成する（論理ステータスを本文へ明示）
 */
function buildJsonResponse_(payload) {
  return ContentService
    .createTextOutput(JSON.stringify(payload))
    .setMimeType(ContentService.MimeType.JSON);
}

/**
 * Content-Type からパラメータを除去して小文字正規化する
 */
function normalizeContentType_(rawType) {
  if (typeof rawType !== "string") return "";
  return rawType.split(";")[0].trim().toLowerCase();
}

/**
 * GAS V8 環境で UTF-8 バイト長を算出する
 */
function getUtf8ByteLength_(text) {
  return Utilities.newBlob(String(text), "text/plain", "payload.txt").getBytes().length;
}

/**
 * doPost(e) の最前段で不正入力を早期遮断する
 */
function validateWebhookIngress_(e, maxBytes) {
  const limit = typeof maxBytes === "number" ? maxBytes : MAX_WEBHOOK_BYTES;
  if (!e || !e.postData || typeof e.postData.contents !== "string" || e.postData.contents.length === 0) {
    return { ok: false, status: 400, reason: "EMPTY_POST_DATA" };
  }

  const contentType = normalizeContentType_(e.postData.type);
  if (contentType !== "application/json") {
    return { ok: false, status: 415, reason: "UNSUPPORTED_CONTENT_TYPE" };
  }

  const byteLength = getUtf8ByteLength_(e.postData.contents);
  if (byteLength > limit) {
    return { ok: false, status: 413, reason: "PAYLOAD_TOO_LARGE" };
  }

  return { ok: true, rawBody: e.postData.contents, byteLength: byteLength };
}

/**
 * 非同期分離を前提とした doPost(e) の入口骨格
 */
function doPost(e) {
  const ingress = validateWebhookIngress_(e, MAX_WEBHOOK_BYTES);
  if (!ingress.ok) {
    return buildJsonResponse_({
      ok: false,
      status: ingress.status,
      reason: ingress.reason,
    });
  }

  // この後段で署名・鮮度検証および二段重複排除を行い、
  // 受理済みイベントのみを WebhookQueue シートへ PENDING 追記して即時応答する
  return handleVerifiedWebhookEnqueue_(e, ingress.rawBody);
}
```

この段階では `e.postData.contents` を `JSON.parse()` せず、生の文字列（`rawBody`）のまま後段の署名検証へ渡す点が重要です。一度パースしてからシリアライズし直すとキー順や空白が変化し、送信元が計算した署名と一致しなくなるためです。

---

## 2. HMAC-SHA256 定数時間検証・2 鍵ローテーション・±300 秒リプレイ防止・二段重複排除

入口バリデーションを通過したリクエストに対しては、「本当に正当な送信元からの改ざんされていないリクエストか」「過去の正当リクエストの再送（リプレイ）ではないか」「すでに受理済みのイベントではないか」を 3 段階で検証します。

### 2.1 HMAC-SHA256 署名検証の 4 原則と GAS 実装

本番運用で署名検証を破綻させないための原則は次の 4 点です。

1. **生ペイロード基準で署名対象を構成する**：受信した生文字列 `rawBody` と Unix タイムスタンプ `ts` を `${ts}.${rawBody}` の形式で連結して HMAC-SHA256 を算出します。
2. **定数時間比較（Timing-Safe Comparison）を用いる**：通常の `===` 比較は不一致バイトが見つかった時点で早期リターンします。GAS V8 には `node:crypto` の `timingSafeEqual` が存在しないため、文字コードの XOR を全文字分累積して最後に `0` と比較する定数時間関数を用意します。また、非文字列・空文字・長さ不一致でも例外を投げずに `false` を返します。
3. **シークレット未設定時はフェイルクローズする**：`PropertiesService.getScriptProperties()` に署名鍵が 1 つも登録されていない状態で通過させる設定ミスを防ぐため、有効な鍵が 0 件なら無条件に論理 **503 `SECRET_NOT_CONFIGURED`** で拒否します。
4. **監査ログへ秘密鍵・生署名を出力しない**：拒否時の監査ログには時刻・判定結果（`REJECTED`）・理由コード・`event_id` のみを記録し、共有秘密鍵や受信した生署名文字列は一切残しません。

```javascript
/**
 * 本番 GAS 用: Utilities.computeHmacSha256Signature で 16進小文字 hex を算出
 */
function computeGasHmacSha256Hex_(payload, secret) {
  const rawBytes = Utilities.computeHmacSha256Signature(
    payload,
    secret,
    Utilities.Charset.UTF_8
  );
  return rawBytes
    .map((b) => (b < 0 ? b + 256 : b).toString(16).padStart(2, "0"))
    .join("");
}

/**
 * 本番 GAS 用: XOR 累積による定数時間文字列比較
 */
function timingSafeEqualGas_(a, b) {
  if (typeof a !== "string" || typeof b !== "string") return false;
  if (a.length === 0 || a.length !== b.length) return false;
  let diff = 0;
  for (let i = 0; i < a.length; i += 1) {
    diff |= a.charCodeAt(i) ^ b.charCodeAt(i);
  }
  return diff === 0;
}

/**
 * 2 鍵ローテーション・±300秒鮮度検証・フェイルクローズ対応の署名検証
 */
function verifyGasWebhookSignature_(rawBody, timestampSec, signature, secrets, nowMs, toleranceSec) {
  const windowSec = typeof toleranceSec === "number" ? toleranceSec : 300;
  const validSecrets = (Array.isArray(secrets) ? secrets : [secrets])
    .map((s, idx) => ({ slot: idx === 0 ? "current" : "previous", value: typeof s === "string" ? s.trim() : "" }))
    .filter((s) => s.value.length > 0);

  if (validSecrets.length === 0) {
    return { valid: false, status: 503, matchedKeySlot: null, reason: "SECRET_NOT_CONFIGURED" };
  }
  if (!Number.isInteger(timestampSec) || timestampSec <= 0) {
    return { valid: false, status: 401, matchedKeySlot: null, reason: "INVALID_TIMESTAMP" };
  }
  const nowSec = Math.floor(nowMs / 1000);
  if (Math.abs(nowSec - timestampSec) > windowSec) {
    return { valid: false, status: 401, matchedKeySlot: null, reason: "TIMESTAMP_OUT_OF_WINDOW" };
  }
  if (typeof signature !== "string" || signature.trim() === "") {
    return { valid: false, status: 401, matchedKeySlot: null, reason: "MISSING_SIGNATURE" };
  }

  const candidate = signature.trim().replace(/^sha256=/, "");
  const signingBase = `${timestampSec}.${rawBody}`;
  for (let i = 0; i < validSecrets.length; i += 1) {
    const expected = computeGasHmacSha256Hex_(signingBase, validSecrets[i].value);
    if (timingSafeEqualGas_(expected, candidate)) {
      return { valid: true, status: 200, matchedKeySlot: validSecrets[i].slot, reason: null };
    }
  }
  return { valid: false, status: 401, matchedKeySlot: null, reason: "SIGNATURE_MISMATCH" };
}
```

### 2.2 2 鍵シークレットローテーションの無停止切替手順

共有秘密鍵を `WEBHOOK_SECRET_CURRENT` の 1 本だけで管理していると、送信元と受信側の鍵を切り替える数秒〜数分のあいだに正当な Webhook がすべて 401 で落ちます。`WEBHOOK_SECRET_CURRENT` と `WEBHOOK_SECRET_PREVIOUS` の 2 枠を併用すれば、以下の 4 段階で無停止ローテーションが可能です。

| フェーズ | `WEBHOOK_SECRET_CURRENT` | `WEBHOOK_SECRET_PREVIOUS` | 送信元設定 | 期待される挙動 |
|---|---|---|---|---|
| **Phase 0（通常運用）** | 新旧切替前の鍵（`v1`） | 未設定 | `v1` | `v1` のみ受理（`matchedKeySlot: "current"`） |
| **Phase 1（移行準備）** | 新鍵（`v2`） | 旧鍵（`v1`） | `v1` | `v1` を `previous` 枠で無停止受理しつつ `v2` を待機 |
| **Phase 2（送信元切替）** | 新鍵（`v2`） | 旧鍵（`v1`） | `v2` へ変更 | 切替直後の遅延イベントは `v1`、新規イベントは `v2` で両方受理 |
| **Phase 3（旧鍵破棄）** | 新鍵（`v2`） | **削除（未設定）** | `v2` | `v1` 署名は即座に論理 `401 SIGNATURE_MISMATCH` で拒否 |

なお、秘密鍵漏洩が疑われる緊急時は Phase 1〜2 を飛ばし、`WEBHOOK_SECRET_CURRENT` へ新鍵を設定すると同時に `WEBHOOK_SECRET_PREVIOUS` を空にして旧鍵を即時失効させます。

### 2.3 ±300 秒リプレイ防止と二段重複排除（CacheService ＋ WebhookQueue）

署名が正当であっても、攻撃者による過去リクエストの再送（リプレイ攻撃）や、送信元 SaaS のネットワーク再送による重複配信は発生します。これを防ぐため、時間窓と二段重複排除を組み合わせます。

1. **±300 秒のタイムスタンプ鮮度検証**：`Math.abs(nowSec - timestampSec) > 300` で、過去方向だけでなく未来方向へ 300 秒を超えたリクエストも `401 TIMESTAMP_OUT_OF_WINDOW` として拒否します。
2. **一次フィルタ（`CacheService.getScriptCache()`）**：受理したイベントの冪等キー（`WEBHOOK_EVT::webhook::${eventId}`）を 600 秒間キャッシュします。短時間に集中する再送をスプレッドシートへ一切アクセスせずに高速遮断できます。
3. **二次フィルタ（`ScriptLock` ＋ `WebhookQueue` シート照合）**：キャッシュが失効したあと（例：数分〜数時間後）に再送された場合でも、短時間ロック（`lock.tryLock(3000)`）内で `WebhookQueue` シートの `idempotency_key` 列を照合し、既存であれば行を追記せずキャッシュだけ再温めします。
4. **重複時の応答設計**：すでに受理済みの重複イベントへ 5xx やエラーを返すと送信元が再送を続けてしまいます。副作用を起こさず **論理 `200 { ok: true, status: "DUPLICATE_IGNORED" }`** を返すのが実務上の定石です。

```javascript
/**
 * 入口通過後の署名検証・二段重複排除・PENDING キュー追記
 */
function handleVerifiedWebhookEnqueue_(e, rawBody) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const queueSheet = ss.getSheetByName("WebhookQueue");
  const auditSheet = ss.getSheetByName("SecurityAuditLog");
  const props = PropertiesService.getScriptProperties();
  const cache = CacheService.getScriptCache();
  const lock = LockService.getScriptLock();

  const logAudit = (outcome, reason, eventId) => {
    auditSheet.appendRow([new Date().toISOString(), outcome, reason, eventId || ""]);
  };

  const ts = e.parameter && e.parameter.ts ? Number(e.parameter.ts) : NaN;
  const sig = e.parameter && e.parameter.sig ? String(e.parameter.sig) : "";
  const secrets = [
    props.getProperty("WEBHOOK_SECRET_CURRENT"),
    props.getProperty("WEBHOOK_SECRET_PREVIOUS"),
  ];

  const verified = verifyGasWebhookSignature_(rawBody, ts, sig, secrets, Date.now(), 300);
  if (!verified.valid) {
    logAudit("REJECTED", verified.reason, "");
    return buildJsonResponse_({ ok: false, status: verified.status, reason: verified.reason });
  }

  let parsed;
  try {
    parsed = JSON.parse(rawBody);
  } catch (err) {
    logAudit("REJECTED", "INVALID_JSON", "");
    return buildJsonResponse_({ ok: false, status: 400, reason: "INVALID_JSON" });
  }

  const eventId = parsed && parsed.event_id ? String(parsed.event_id).trim() : "";
  if (!eventId) {
    logAudit("REJECTED", "MISSING_EVENT_ID", "");
    return buildJsonResponse_({ ok: false, status: 400, reason: "MISSING_EVENT_ID" });
  }

  const idempotencyKey = `webhook::${eventId}`;
  const cacheKey = `WEBHOOK_EVT::${idempotencyKey}`;
  if (cache.get(cacheKey)) {
    logAudit("DUPLICATE_CACHE", "ALREADY_ACCEPTED", eventId);
    return buildJsonResponse_({ ok: true, status: 200, outcome: "DUPLICATE_IGNORED", event_id: eventId });
  }

  if (!lock.tryLock(3000)) {
    logAudit("BUSY", "LOCK_CONTENTION", eventId);
    return buildJsonResponse_({ ok: false, status: 503, reason: "LOCK_CONTENTION" });
  }
  try {
    const lastRow = queueSheet.getLastRow();
    const existingKeys = lastRow > 1
      ? new Set(queueSheet.getRange(2, 1, lastRow - 1, 1).getValues().flat().map(String))
      : new Set();

    if (existingKeys.has(idempotencyKey)) {
      cache.put(cacheKey, "1", 600);
      logAudit("DUPLICATE_QUEUE", "ALREADY_ENQUEUED", eventId);
      return buildJsonResponse_({ ok: true, status: 200, outcome: "DUPLICATE_IGNORED", event_id: eventId });
    }

    queueSheet.appendRow([idempotencyKey, eventId, "PENDING", 0, rawBody, new Date().toISOString()]);
    cache.put(cacheKey, "1", 600);
    logAudit("ACCEPTED", `VERIFIED_${verified.matchedKeySlot.toUpperCase()}`, eventId);
    return buildJsonResponse_({ ok: true, status: 200, outcome: "ACCEPTED", event_id: eventId });
  } finally {
    lock.releaseLock();
  }
}
```

### 2.4 Node.js 実機検証結果（A9〜A13：異常系含む 5/5 PASS）

ここまでの入口バリデーション・HMAC 定数時間検証・2 鍵ローテーション・±300 秒リプレイ防止・二段重複排除は、`test_gas_advanced_patterns.mjs` の **A9〜A13（5 ケース）** として Node.js 実機で自動検証しています。

| テスト ID | 検証シナリオ | 主なアサーション内容 |
|---|---|---|
| **A9** | 正常 Webhook 受信＆非同期分離 | 署名検証通過イベントが `200 ACCEPTED` で `PENDING` 追記され、後段バッチで冪等完了する |
| **A10** | 署名改ざん＆不正入力拒否 | 本文 1 文字改変・署名改変・空ペイロード・不正 Content-Type・サイズ超過をすべて拒否し、秘密鍵・生署名を監査ログへ出力しない |
| **A11** | 2 鍵シークレットローテーション | 移行期間中は新旧両鍵（`current` / `previous`）を受理し、旧鍵削除後は旧鍵署名を即座に拒否する |
| **A12** | リプレイ防止＆鍵未設定フェイルクローズ | 過去・未来の時間窓（±300 秒）超過とシークレット未設定（503）を全件拒否する |
| **A13** | 二段重複排除 | `CacheService` 一次遮断とキャッシュ失効後のキューシート二次遮断により、重複再送でも追記を 1 回に収束させる |

`Node.js v24.20.0` で `test_gas_advanced_patterns.mjs` を実機実行した際の実測 PASS ログ（A9〜A13 抜粋、スイート全体は 17/17 PASSED・0 FAILED）は以下の通りです。

```text
=== GAS Production Advanced Patterns (Ch3-Ch6): Node.js Unit Test Suite ===
Node.js v24.20.0 | Total Cases: 17
-----------------------------------------------------------------------------
[PASS] A9 [Ch5:正常Webhook受信＆非同期分離] 署名検証通過イベントがPENDING追記され後段バッチで冪等完了する (1ms)
[PASS] A10 [Ch5:署名改ざん＆不正入力拒否] 本文1文字改変・署名改変・空ペイロード・不正Content-Typeを拒否し秘密情報を監査ログへ出さない (0ms)
[PASS] A11 [Ch5:2鍵シークレットローテーション] 移行期間中は新旧両鍵を受理し旧鍵削除後は即座に拒否する (0ms)
[PASS] A12 [Ch5:リプレイ防止＆シークレット未設定フェイルクローズ] 過去/未来の時間窓超過と未設定鍵を全件拒否する (0ms)
[PASS] A13 [Ch5:二段重複排除] CacheService一次遮断とキャッシュ失効後のキューシート二次遮断で追記を1回に収束する (1ms)
-----------------------------------------------------------------------------
SUMMARY: 17/17 PASSED, 0 FAILED (9ms)
```

---

## 3. HTTP 分類・Retry-After・時間バジェット連動バックオフ・秘匿マスキング DLQ と安全リプレイ

`WebhookQueue` に積まれた `PENDING` イベントを時間主導トリガーのバッチで外部 SaaS API へ連携するフェーズでは、**一時障害（429 / 5xx）** と **恒久障害（400 / 422 / 401）** が混在します。すべてを一律にリトライすると 6 分制限を食い潰し、逆に 1 件のエラーで全体を止めると後続の正常イベントが滞留します。

### 3.1 `muteHttpExceptions` 前提の HTTP ステータス分類と `Retry-After` 解析

GAS の `UrlFetchApp.fetch()` は既定で 4xx / 5xx 応答時に汎用例外を投げるため、ステータスコードや `Retry-After` ヘッダを取り出せません。本番実装では必ず `muteHttpExceptions: true` を指定し、応答コードごとに明確な例外クラスへ分類します。

| HTTP ステータス / 例外 | 分類 | リトライ方針 | DLQ / 全体制御アクション |
|---|---|---|---|
| **200〜299** | 正常 | なし | 本シートを `DONE` へ更新し冪等キーを記録 |
| **429（Too Many Requests）** | 一時障害（`RetryableError`） | 上限付きで実施 | `Retry-After` ヘッダ（秒数・HTTP-date 両対応、上限キャップ付き）と指数バックオフの大きい方で待機再試行 |
| **500 / 502 / 503 / 504・通信瞬断** | 一時障害（`RetryableError`） | 上限付きで実施 | 指数バックオフ＋ジッターで再試行。上限超過（`retryExhausted`）時は DLQ 隔離して後続行を継続 |
| **400 / 404 / 422・スキーマ不備** | 恒久障害（`PermanentError`） | **0 回（即隔離）** | 待機ゼロで即座に DLQ 隔離し、後続の正常レコードを止めない |
| **401 / 403（認証・権限失効）** | 恒久障害（`isAuthError: true`） | **0 回（即隔離）** | 連続発生が閾値（例：3 件）に達したら残件を `PENDING` のまま保護して `ABORTED_FAIL_FAST` で早期停止 |

```javascript
/**
 * Retry-After ヘッダ（秒数形式・HTTP-date 形式）を上限キャップ付きで ms 変換する
 */
function parseRetryAfterMs_(headerValue, nowMs, maxCapMs) {
  const cap = typeof maxCapMs === "number" ? maxCapMs : 30000;
  if (headerValue === null || headerValue === undefined) return null;
  const str = String(headerValue).trim();
  if (!str) return null;

  if (/^\d+(\.\d+)?$/.test(str)) {
    return Math.max(0, Math.min(Math.round(Number(str) * 1000), cap));
  }
  const parsedDate = Date.parse(str);
  if (!Number.isNaN(parsedDate)) {
    return Math.max(0, Math.min(parsedDate - nowMs, cap));
  }
  return null;
}

/**
 * HTTP ステータスコードを一時障害 / 恒久障害（認証系含む）へ分類する
 */
function classifyHttpResponse_(statusCode, body, headers, nowMs, maxRetryAfterMs) {
  const code = Number(statusCode);
  if (code >= 200 && code < 300) {
    return { ok: true, statusCode: code, body: body };
  }

  const normalized = {};
  Object.keys(headers || {}).forEach((k) => {
    normalized[k.toLowerCase()] = headers[k];
  });

  const summary = `HTTP ${code}: ${String(body || "").slice(0, 200)}`;
  if (code === 429 || (code >= 500 && code < 600)) {
    const err = new Error(summary);
    err.name = "RetryableError";
    err.statusCode = code;
    err.retryable = true;
    const retryAfterMs = parseRetryAfterMs_(normalized["retry-after"], nowMs, maxRetryAfterMs);
    if (retryAfterMs !== null) err.retryAfterMs = retryAfterMs;
    throw err;
  }

  const err = new Error(summary);
  err.name = "PermanentError";
  err.statusCode = code;
  err.retryable = false;
  err.isAuthError = code === 401 || code === 403;
  throw err;
}
```

### 3.2 残余時間バジェット連動バックオフ（6 分制限との整合）

GAS はシングルスレッド同期実行のため、`Utilities.sleep(waitMs)` の待機時間もそのまま 6 分実行制限を消費します。ここで重要なのが **「残り時間バジェットが次回待機時間を下回ったときの境界判断」** です。

たとえば安全時間上限まで残り 1,500 ms しかない状態で 2,000 ms のバックオフ待機が必要になった場合、そのまま `sleep(2000)` すれば 6 分制限を突き破り、かといってレコードを `DEAD_LETTER` へ隔離すると「レコード自体に不備がないのに手動復旧対象になる」事故が起きます。

正攻法は、**`waitMs >= getRemainingBudgetMs()` の時点で `sleep` を呼ばずに `budgetExceeded: true` で脱出し、レコードを `PENDING` のまま残して中断（`PAUSED_TIME_BUDGET`）へ回す**ことです。次回の継続トリガーで新しい時間枠から再試行すれば、無用な DLQ 汚染を防げます。

```javascript
/**
 * 残余時間バジェット・Retry-After・ジッター連動のバックオフ実行器
 */
function executeWithBudgetAwareBackoff_(fn, opts) {
  const maxRetries = opts.maxRetries !== undefined ? opts.maxRetries : 3;
  const baseDelayMs = opts.baseDelayMs !== undefined ? opts.baseDelayMs : 1000;
  const maxDelayMs = opts.maxDelayMs !== undefined ? opts.maxDelayMs : 16000;
  const maxRetryAfterMs = opts.maxRetryAfterMs !== undefined ? opts.maxRetryAfterMs : 30000;
  const jitterRatio = opts.jitterRatio !== undefined ? opts.jitterRatio : 0.2;
  const sleepFn = opts.sleepFn || ((ms) => Utilities.sleep(ms));
  const getRemainingBudgetMs = opts.getRemainingBudgetMs || (() => Number.POSITIVE_INFINITY);

  const delaysMs = [];
  let attempt = 0;

  while (true) {
    attempt += 1;
    try {
      return { ok: true, attempts: attempt, delaysMs: delaysMs, retryExhausted: false, budgetExceeded: false, value: fn(attempt), error: null };
    } catch (err) {
      const retryable = Boolean(err && err.retryable);
      if (!retryable || attempt > maxRetries) {
        return { ok: false, attempts: attempt, delaysMs: delaysMs, retryExhausted: retryable && attempt > maxRetries, budgetExceeded: false, value: null, error: err };
      }

      const expDelay = Math.min(maxDelayMs, baseDelayMs * Math.pow(2, attempt - 1));
      const jitter = jitterRatio > 0 ? Math.floor(expDelay * jitterRatio * Math.random()) : 0;
      let waitMs = expDelay + jitter;
      if (typeof err.retryAfterMs === "number" && err.retryAfterMs >= 0) {
        waitMs = Math.max(waitMs, Math.min(err.retryAfterMs, maxRetryAfterMs));
      }

      if (waitMs >= getRemainingBudgetMs()) {
        return { ok: false, attempts: attempt, delaysMs: delaysMs, retryExhausted: false, budgetExceeded: true, nextWaitMs: waitMs, value: null, error: err };
      }

      delaysMs.push(waitMs);
      sleepFn(waitMs);
    }
  }
}
```

### 3.3 秘匿マスキング付き DLQ・401 フェイルファスト・安全リプレイ

リトライ上限超過や 400/422 の恒久エラーは、後続レコードを止めずに DLQ（デッドレターキュー）シートへ隔離します。実務で必須となるガードレールは次の 3 点です。

1. **秘匿情報マスキング（`[REDACTED]`）**：DLQ シートは運用担当者や業務部門が閲覧する可能性があるため、ペイロード保存前に `authorization`・`api_key`・`token`・`secret`・`password` 等のキーを再帰的に `"[REDACTED]"` へ置換します。
2. **401 / 403 連続発生時のフェイルファスト（`ABORTED_FAIL_FAST`）**：API トークン失効時に残件 500 件をすべて DLQ へ落とすと復旧コストが跳ね上がります。連続認証エラーが閾値（例：3 件）に達した時点でバッチを早期停止し、残りの正常レコードを `PENDING` のまま保護します。
3. **冪等遮断付きの安全リプレイ**：DLQ からの再投入は、原因修正後に `replay_status` を `DEAD_LETTER` → `REQUEUE` へ変更した行だけを専用リプレイ処理で実行します。実行前に本シートの `DONE` キー集合を `ScriptLock` 下で照合し、誤って既処理キーを `REQUEUE` しても **`DUPLICATE_BLOCKED`** として副作用ゼロで遮断します。成功行も物理削除せず `REPLAYED` と再投入バッチ ID を残して監査証跡を保ちます。また外部 API 送信時は `Idempotency-Key` ヘッダを付与し、タイムアウトによる「相手側完了・応答未着」の二重作成を防ぎます。

### 3.4 Node.js 実機検証結果（A5〜A8：異常系含む 4/4 PASS）

HTTP 分類・`Retry-After`・時間バジェット連動バックオフ・秘匿マスキング＆ 401 フェイルファスト・DLQ 安全リプレイは、`test_gas_advanced_patterns.mjs` の **A5〜A8（4 ケース）** で自動検証しています。

| テスト ID | 検証シナリオ | 主なアサーション内容 |
|---|---|---|
| **A5** | HTTP 200 / 429 (`Retry-After`) / 5xx / 422 恒久エラー | 429 で `Retry-After` を尊重して待機回復、5xx は指数バックオフ再試行、400/422 は待機ゼロ・試行 1 回で即隔離 |
| **A6** | 残余時間バジェット不足時のバックオフ境界 | 次回待機が安全上限を超える場合、`sleep` ゼロ・DLQ 隔離ゼロで `PENDING` 維持し中断再開後に完走 |
| **A7** | HTTP 401 連続発生＋秘密情報含有ペイロード | 連続認証エラー閾値で `ABORTED_FAIL_FAST` 早期停止（残件 `PENDING` 保護）、DLQ 内の秘密鍵はすべて `[REDACTED]` |
| **A8** | DLQ 安全リプレイ＆既処理キー冪等遮断 | `REQUEUE` 行のみ再処理して `REPLAYED`、既処理キーは `DUPLICATE_BLOCKED` で副作用ゼロ、未修正 `DEAD_LETTER` 行はスキップ |

`Node.js v24.20.0` での実機実行 PASS ログ（A5〜A8 抜粋、A5〜A13 の計 9 件およびスイート全体 17/17 PASSED・0 FAILED）は以下の通りです。

```text
=== GAS Production Advanced Patterns (Ch3-Ch6): Node.js Unit Test Suite ===
Node.js v24.20.0 | Total Cases: 17
-----------------------------------------------------------------------------
[PASS] A5 [Ch4:HTTP分類＆Retry-After＆ジッター] 429 Retry-After尊重・5xxリトライ・400/422即隔離を検証する (2ms)
[PASS] A6 [Ch4:残余バジェット連動バックオフ] 待機が安全上限を超える場合はDLQ隔離せずPENDINGのまま中断再開する (0ms)
[PASS] A7 [Ch4:秘匿マスキング＆401フェイルファスト] 連続認証エラーで早期停止しDLQペイロードの秘密鍵をマスクする (0ms)
[PASS] A8 [Ch4:DLQ安全リプレイ＆冪等遮断] REQUEUE行のみ再処理し既処理キーはDUPLICATE_BLOCKEDで副作用ゼロとする (1ms)
-----------------------------------------------------------------------------
SUMMARY: 17/17 PASSED, 0 FAILED (9ms)
```

---

## 4. まとめと体系的な本番運用ガイド

本記事では、GAS の `doPost(e)` Webhook 受信から外部 API 連携・障害隔離までを実務水準で運用するための設計パターンを整理しました。

- **`doPost(e)` 制約の回避と非同期分離**：302 リダイレクトやカスタム HTTP ヘッダ非公開を前提に構成を選定し、入口バリデーション（400 / 415 / 413）通過後は `WebhookQueue` への `PENDING` 追記と即時 JSON 応答に責務を限定します。
- **署名・鮮度・重複の多層防御**：生ペイロード基準の HMAC-SHA256 定数時間検証、`WEBHOOK_SECRET_CURRENT` / `PREVIOUS` の 2 鍵無停止ローテーション、±300 秒リプレイ防止、`CacheService`＋シートの二段重複排除（A9〜A13 検証済み）を組み合わせます。
- **時間バジェット連動バックオフと秘匿 DLQ**：`muteHttpExceptions: true` による HTTP 分類、`Retry-After` 尊重、残余時間不足時の `PENDING` 維持、秘匿マスキング（`[REDACTED]`）、401 フェイルファスト、冪等遮断付き安全リプレイ（A5〜A8 検証済み）で障害を局所化します。

### 本番 GAS 自動化を全 6 章で体系的に学びたい方へ

本記事で扱った Webhook 署名検証・指数バックオフ・DLQ 設計に加えて、**6 分実行上限を突破する多段チェックポイント再開・サーキットブレーカー（A1〜A4）** や **構造化ログ・サイレント障害検知・アラートスロットリング・障害復旧 Runbook（A14〜A17）** までを一貫した実測コード付きでまとめた有料本を公開しています。

- **まずは6分制限に収まるチャンク設計を試算（無料・外部通信なし）**：[GAS バッチ処理ジェネレーター](https://dev-automation-portfolio.pages.dev/gas_batch_generator.html?utm_source=zenn&utm_medium=article&utm_campaign=gas_webhook_dlq)（行数・1チャンク所要時間・安全マージンから再開トリガー骨格をブラウザ内で生成）
- **Zenn 本（¥2,400・全 6 章／第 1〜2 章無料公開）**：[GAS業務自動化実務ハンドブック](https://zenn.dev/bikabun06/books/gas-production-automation-handbook?utm_source=zenn&utm_medium=article&utm_campaign=gas_webhook_dlq)
  - 第 1 章：本番 GAS アーキテクチャ設計（無料）
  - 第 2 章：`LockService` 排他制御・べき等キー設計パターン（無料）
  - 第 3 章：6 分実行制限突破・多段チェックポイント再開・サーキットブレーカー
  - 第 4 章：外部 API 障害に耐える指数バックオフと DLQ 設計
  - 第 5 章：`doPost` Webhook 受信制約・HMAC 署名検証・セキュリティ設計
  - 第 6 章：構造化ログ・サイレント障害検知・通知スロットリング・総合復旧 Runbook
- **実務テンプレート一式（BOOTH）**：[GAS 売上・請求自動化パイプライン 実務テンプレート](https://pepesoft.booth.pm/items/9356837?utm_source=zenn&utm_medium=article&utm_campaign=gas_webhook_dlq)（`RawDeals` / `Quarantine` / `MonthlySummary` / `InvoiceTemplate` / `InvoiceLedger` 構成・排他制御・PDF冪等発行）
- **社内展開・運用チェックリスト解説（note）**：[スプレッドシート×GAS 請求自動化を社内運用に乗せる設計ガイド](https://note.com/real_alpaca3176/n/nf7fc2b345c18?utm_source=zenn&utm_medium=article&utm_campaign=gas_webhook_dlq)

まずは無料公開の第 1〜2 章で設計の全体像と排他・べき等基盤をご確認のうえ、本番運用へ展開する際のリファレンスとしてご活用ください。
