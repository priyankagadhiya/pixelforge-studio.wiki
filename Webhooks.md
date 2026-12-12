# Webhooks

How Pixelforge webhooks reach a generation. The API reference is the Webhooks section of the [Pixelforge docs](https://pixelforge.promptedit.dev/docs).

## What Pixelforge sends

- `POST` to the key's webhook URL with a JSON body and the headers `Pixelforge-Event-Id`, `Pixelforge-Event-Type`, `Pixelforge-Delivery-Attempt` (counts retries and dashboard resends) and `Pixelforge-Signature: t=<unix>,v1=<hex>`.
- Body: `{id: "evt_…", object: "event", type, created_at, data: {object: <full generation object>}}`.
- Types: `generation.processing`, `generation.succeeded`, `generation.failed`, and `ping` (the dashboard's "Send test event").
- Any 2xx within 10 seconds counts as delivered. Anything else is retried after 10s, 30s, 2m, 10m and 15m (6 attempts). Redirects are not followed.
- Delivery is at least once, in any order, and possibly before the create call returns. It is not guaranteed: if all attempts fail, the poller catches up (see [Reconciliation](Reconciliation)).

## Pieces

| Piece | File |
| --- | --- |
| Route `POST /webhooks/pixelforge` (`webhooks.pixelforge`) | `routes/webhooks.php`, loaded from `bootstrap/app.php`, outside the `web` group: no session, cookies or CSRF |
| Rate limiter `pixelforge-webhooks`: 600/min per IP | `AppServiceProvider::configureRateLimiting()` |
| Signature middleware | `app/Http/Middleware/VerifyPixelforgeSignature.php` |
| Signature parsing and HMAC | `app/Services/Pixelforge/WebhookSignature.php` |
| Controller (store and queue) | `app/Http/Controllers/Webhooks/PixelforgeWebhookController.php` |
| Job | `app/Jobs/ProcessWebhookEventJob.php`. Matching and applying live in `app/Generations/GenerationApplier.php`, shared with the poller |
| Outcome enum | `app/Services/Pixelforge/Enums/WebhookEventOutcome.php` |

## Verification (middleware, before the body is decoded)

1. The secret comes from `config('services.pixelforge.webhook_secret')` (`PIXELFORGE_WEBHOOK_SECRET`). If it is empty the endpoint answers **500** and logs a critical error, so Pixelforge keeps retrying until it is configured. An empty key is never used for HMAC.
2. A missing or blank `Pixelforge-Signature` header gets **400**.
3. The header is parsed as comma-separated `key=value` parts: exactly one `t` (digits) and at least one `v1` (64 lowercase hex), otherwise **400**. Unknown keys are ignored. Several `v1` values are allowed so a secret rotation works, and any match passes.
4. Expected = `hash_hmac('sha256', "<t>.<raw body>", secret)` over `$request->getContent()`, compared with `hash_equals`. No match gets **400**.
5. A timestamp more than 300 seconds away from now, past or future, gets **400**. Exactly 300 is accepted.

Every rejection logs a warning, `Rejected Pixelforge webhook.`, with the reason, IP and the event-id, type and attempt headers. It never logs the secret, the signature or the body, and nothing is stored.

## Ingest (controller)

1. `json_decode` with `JSON_THROW_ON_ERROR`. Invalid JSON, a non-object, or a missing string `id` / `type` (1–64 characters) gets **400** with a warning, and nothing is stored.
2. `insertOrIgnore` into `webhook_events`: `event_id`, `type`, `pixelforge_generation_id` (`data.object.id`), `payload` (the raw body byte for byte), `delivery_attempt` (from the header) and `received_at`.
3. Load the row by `event_id`. On a redelivery, raise `delivery_attempt` to the higher of the stored and incoming values (a conditional update that never lowers it; a null stored value is filled).
4. Dispatch `ProcessWebhookEventJob` if `processed_at` is null.
5. Answer **204**. Nothing else happens in the request, and generations are never touched here.

### Dedupe rule

The unique index on `webhook_events.event_id` is the dedupe.

| Row for this event id | Action | Response |
| --- | --- | --- |
| none | insert, queue job | 204 |
| exists, `processed_at` set | raise `delivery_attempt` only | 204 |
| exists, `processed_at` null (an earlier job failed or is still queued) | raise `delivery_attempt`, queue job again | 204 |

A second job for the same event is harmless: the job re-reads the event row under `FOR UPDATE` and returns if `processed_at` is set, so two queued copies apply the event once (one transition, one charge).

## Processing (job)

One `DB::transaction()`. Lock order: the event row (`FOR UPDATE`), then the generation row. Nothing locks them in the other order, so there is no deadlock with the submit job (which locks only the generation).

1. If the event is already processed, return.
2. `ping` or an unknown type gets outcome `ignored`.
3. `data.object.id` and `data.object.status` must parse, otherwise the outcome is `invalid_payload` (logged as an error and not retried, since the same body would fail again).
4. Match the generation: `pixelforge_id = data.object.id`, else `data.object.metadata.generation_id` (our id, added by the submit job). On a metadata match with `pixelforge_id` null, the Pixelforge id is stored. The submit job's 202 handler only fills `pixelforge_id` when it is null, so it keeps it. If the metadata row already has a different `pixelforge_id`, it is not used (unmatched, with a warning).
5. Apply by `data.object.status`, not by event type or arrival order, through `canTransitionTo()` / `transitionTo()`.
6. Rates: if the generation's `rates` are null (a webhook before our 202, or a row failed before the create call returned), store `data.object.rates`, parsed the same way the 202 handler does it. This happens on the `applied` and `unbilled_loss` paths only, and rates already set are never overwritten. For `processing`, `succeeded` and unbilled loss, unparseable rates make the event `invalid_payload`. For `failed` they are optional: missing or bad rates are skipped with a warning and the row still moves to failed, since it is never billed.
7. Set `generation_id`, `outcome` and `processed_at`.

Job retries: 5 tries, backoff 5s / 30s / 2m / 10m. If it gives up, the event stays unprocessed (with an error log) and the next delivery of the same event queues it again.

### Outcome table

| Event / object status | Generation now | Change | Outcome | Log |
| --- | --- | --- | --- | --- |
| `ping` | any | none | `ignored` | info |
| unknown type | any | none | `ignored` | info |
| object missing id/status, or bad usage/error | any | none | `invalid_payload` | error |
| any generation event | no match | none | `unmatched` (the poller resolves it, see [Reconciliation](Reconciliation)) | warning |
| `processing` | queued | → processing (+ rates if null) | `applied` | info |
| `succeeded` | queued / processing | → succeeded (+ rates if null); store `usage`, `image_url`, `image_url_expires_at`, `completed_at` from the object; the charge runs only when `transitionTo()` returned true | `applied` | info |
| `failed` | queued / processing | → failed (+ rates if null and parseable; never required); `failure_code` / `failure_message` from `error.code` / `error.message` (fallback `generation_failed`); never billed | `applied` | info |
| same as current | – | none (transition no-op) | `stale` | info |
| `processing` / `queued` | succeeded / failed / processing | none (refused: already further along) | `stale` | info |
| `failed` | succeeded | none | `stale` | info |
| `succeeded` | **failed** | status unchanged, no charge; store `usage`, rates if null (and `pixelforge_id` if matched by metadata) | `unbilled_loss` (provider cost stored, never a charge) | warning |

An `InvalidStatusTransitionException` from a race inside `transitionTo()` is also treated as `stale`.

Logs carry `event_id`, `type`, `attempt`, `generation_id` and statuses. They never carry the payload (prompts, signed image URLs).

## Related

- The charge step calls `ChargeGeneration::handle()` inside the transaction, only on a real transition to succeeded. See [Billing](Billing).
- The unbilled-loss path calls `ChargeGeneration::recordUnbilledLoss()`, which stores `provider_cost_nanodollars` only. Find losses with `webhook_events.outcome = 'unbilled_loss'` (indexed) or failed generations with a provider cost, or on the [Admin report](Admin-report).
- Events with outcome `unmatched`, and generations stuck in queued or processing, are applied by the poller through the same `GenerationApplier`.
