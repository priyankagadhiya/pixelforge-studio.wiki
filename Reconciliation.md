# Reconciliation

Webhooks are at least once but not guaranteed. `php artisan pixelforge:reconcile` catches up with Pixelforge for what they missed. Code: `App\Generations\ReconcileGenerations` (the run), `App\Generations\GenerationApplier` (applies a Pixelforge generation object), `App\Console\Commands\ReconcilePixelforgeCommand`, and `App\Jobs\CopyGenerationImageJob`.

## Schedule

Defined in `routes/console.php`: every minute, `withoutOverlapping(10)` (the mutex expires after 10 minutes so a crashed run cannot block the poller for a day) and `onOneServer()` (which needs a cache store with locks: database, redis and so on). A run prints what it did (counters below). It needs `schedule:run` in cron, or `schedule:work` locally.

## One code path with the webhook job

`GenerationApplier` holds everything that changes a generation from a Pixelforge object. `ProcessWebhookEventJob` and the poller both call it:

- `resolve()` matches by `pixelforge_id`, else by `metadata.generation_id` (storing the id when the row has none), and locks the row.
- `apply()` calls `transitionTo()` by the object's status, never backwards, and takes rates from the object when the row has none. `succeeded` runs the charge step only when `transitionTo()` returned `true`. `succeeded` for a `failed` row is an unbilled loss (usage and provider cost, never a charge). Anything behind the row is `stale`. It returns a `WebhookEventOutcome`.

Callers hold a transaction and the generation row lock. The charge step is `ChargeGeneration::handle()`. Log lines say "webhook" or "poll" depending on the caller.

Objects are applied as `Payload` (the lenient parsing of a webhook's `data.object`), so `PixelforgeClient::getGenerationObject()` returns the raw `Payload`. `getGeneration()` still returns the typed DTO.

## What a run does, in order

Settings are in `config/services.php` under `services.pixelforge.reconcile`.

| Step | Selects | Result |
| --- | --- | --- |
| 0. Timed out | `queued` / `processing`, `pixelforge_id` set, `submitted_at` (else `created_at`) older than `max_age_hours` (24) | `transitionTo(Failed)` with `failure_code = reconcile_timeout`. Never charged. No API call. A late `succeeded` webhook then takes the unbilled-loss path (usage and provider cost stored, status stays failed, no charge). |
| 1. Unsubmitted | `queued`, `pixelforge_id` null, `created_at` older than `unsubmitted_after_minutes` (20; the submit job retries for 15) | Locked and re-checked, then `transitionTo(Failed)` with `failure_code = submission_timeout`. Never charged. No API call. |
| 2. Unmatched events | `webhook_events.outcome = unmatched`, received within `unmatched_window_hours` (6), `reconciled_at` null or older than the stale threshold | Fetch by `pixelforge_generation_id`, `resolve()` (id, then metadata), `apply()`. The event gets `generation_id`, the new `outcome` and `reconciled_at`. If still unmatched, only `reconciled_at` moves, so it is retried every `stale_after_minutes`, not every minute. |
| 3. Stuck generations | `queued` / `processing`, `pixelforge_id` set, `updated_at` older than `stale_after_minutes` (5, env `PIXELFORGE_RECONCILE_STALE_MINUTES`), oldest first | Fetch, then lock and `apply()`. If nothing changed the row is touched, so it is polled again after another threshold. A row a webhook already finished is skipped. |
| 4. Images (backstop) | `succeeded`, `image_url` set, `image_path` null, up to `image_batch_size` (25) | `CopyGenerationImageJob` dispatched. The applier already dispatches it after commit; this catches lost jobs. |

Counters printed by the command: `unsubmitted_failed`, `timed_out`, `events_resolved`, `events_unresolved`, `generations_polled`, `generations_applied`, `generations_failed_not_found`, `images_queued`, `paused`.

The API is never called inside a transaction. Lock order is the same as the webhook job (event row, then generation row); the generation-only paths lock just the generation.

## Racing with webhooks

The poller fetches outside any lock, then locks the generation and applies. If a webhook finished the row in between, the poller sees a final status and does nothing. If the poller finishes it first, the webhook becomes `stale`. Either way `transitionTo()` returns `true` once, so the charge runs once, and `charged_at IS NULL` in the conditional write is the second guard (see [Billing](Billing)).

## Not found

A `GenerationNotFoundException` for a generation we hold an id for is logged as a warning. The row is touched and left alone until `submitted_at` (else `created_at`, only for rows that never got a `submitted_at`) is older than `not_found_grace_minutes` (30). The age never looks at `updated_at`, so touching the row does not extend the grace. After that, `transitionTo(Failed)` runs with `failure_code = generation_not_found` and an error log. It is never charged, because no usage ever arrived. For an unmatched event the not-found is logged and `reconciled_at` is set; nothing else changes.

## Rate limits and API errors

- At most `batch_size` (20) Pixelforge calls per run, events first.
- Any `RetryAfterException` (rate limit, concurrency limit, overloaded) ends the run and stores `pixelforge:reconcile:paused_until` in the cache for `Retry-After` seconds (60 when the header is missing). Runs inside that window still do steps 1 and 4 but make no API calls (`paused = 1`).
- A connection failure, a bad API key (critical log) or any other API error ends the run without a pause.
- An unparseable object is logged, the row is touched, and the run moves on.

## Image copy

`CopyGenerationImageJob` is queued, `ShouldBeUnique` per generation, with 5 tries and backoff of 10s / 30s / 2m / 5m. `GenerationApplier` dispatches it **after commit** when a generation really becomes `succeeded` and has an `image_url` (webhook or poll), and the poller dispatches it as a backstop for any succeeded row with an `image_url` and no `image_path` (step 4).

| Key | Env | Default |
| --- | --- | --- |
| `services.pixelforge.image_hosts` | `PIXELFORGE_IMAGE_HOSTS` (comma separated) | empty = host of `base_url` |
| `services.pixelforge.image_max_bytes` | none | 20 MB |
| `filesystems.generation_image_disk` | `GENERATION_IMAGE_DISK` | `local` |

Steps:

1. Skip unless the generation is `succeeded` with an `image_url` and no `image_path`. The disk must not be the `public` disk or a disk with `visibility = public` (critical log, nothing copied).
2. If `image_url_expires_at` has passed, refresh the link (below). With no fresh link the image is lost.
3. Download. Only `https` links on `image_hosts` are accepted, with no userinfo. Redirects are followed by hand (max 3) and every hop is checked against the list, so a redirect to another host or to `http` is refused. No API key is sent. The size cap is enforced on `Content-Length`, while streaming, and on the body. The body must start with the PNG signature. Each refusal is logged as an error (`Generation image refused; not stored.`, with the reason and never the link) and not retried. The link is then dropped (`image_url` set to null), so the same refusal is never queued again and refused rows cannot fill the poller's batch.
4. A 403 means the link is dead: refresh once and retry the download once.
5. 5xx and other non-2xx answers, and connection failures, throw so the queue retries. Exceptions never carry the signed URL.
6. Write `generations/{idempotency_key}.png` with visibility `private` to the image disk and set `image_path` (a conditional update, `image_path IS NULL`). `image_url` is kept.
7. After the last attempt, `failed()` logs an error with the generation id and expiry.

### Refresh

At most once per run, when the link is expired or answered 403, the job calls `PixelforgeClient::getGenerationObject()`. The new `image_url` and `image_url_expires_at` are saved only if the new expiry is in the future and, when the stored link is still unexpired (the 403 case), later than the stored one. Then the download is tried again. Otherwise (no link, no expiry, not later, or an API error such as not found) an error is logged saying the image is lost and `image_url` is cleared, so the row is not picked up again. A rate limit or connection failure on the refresh throws and the job is retried.

### Storage

Files are private and never on the public disk. They are served to their owner through the image route (see [Generate UI](Generate-UI)). Production needs persistent object storage (an S3-compatible disk, set through `GENERATION_IMAGE_DISK`): the default `local` disk lives on the app server's filesystem, is lost on a redeploy to fresh hosts, and is not shared between servers.

A copy that exhausts its retries leaves `image_url` set until the link expires. The poller queues it again, and the expired-link path then ends it.
