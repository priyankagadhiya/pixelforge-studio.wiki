# Generation submit flow

From the form to a generation Pixelforge has accepted. The API reference is the [Pixelforge docs](https://pixelforge.promptedit.dev/docs) (create generation, idempotency, errors, rate limits, webhooks).

## Pieces

| Piece | File |
| --- | --- |
| Route `POST /generations` (`generations.store`), `auth` + `throttle:generations` | `routes/web.php` |
| Rate limiter `generations`: 10 per minute per user (falls back to IP) | `AppServiceProvider::configureRateLimiting()` |
| Form Request | `app/Http/Requests/StoreGenerationRequest.php` |
| Controller action | `GenerationController::store()` |
| Queue job | `app/Jobs/SubmitGenerationJob.php` |

## Request validation

| Field | Rule | Docs |
| --- | --- | --- |
| `prompt` | required string, max 4000 characters (multibyte-aware) | "At most 4,000 characters" |
| `size` | optional, `1024x1024` / `1536x1024` / `1024x1536` (`GenerationSize`) | default `1024x1024` |
| `quality` | optional, `low` / `medium` / `high` (`GenerationQuality`) | default `low` |
| `reference_images` | optional list, max 4, each an `http` / `https` URL up to 2048 characters | "http(s) image URLs ... at most 4" |
| anything else | rejected with a validation error on that key (`_token` is ignored for plain HTML forms) | the API rejects unknown params with 422 |

Only `StoreGenerationRequest::FIELDS` are read from the validated data. Users cannot set `metadata`; the job adds its own.

## Controller

1. Checks the estimated charge against the user's available credit and writes the hold (see [Billing](Billing)). If credit is short, nothing is created.
2. Creates the `Generation` row for the user, status `queued`, with a fresh UUID `idempotency_key` minted once and stored.
3. Dispatches `SubmitGenerationJob` after commit.
4. Flashes `generation` (`{id, status}`) through `Inertia::flash()` and redirects back.

## Job

- Sends the stored `idempotency_key` on every attempt and builds the exact same body every time (a different body under the same key gets `409 idempotency_key_reused`).
- Adds `metadata.generation_id = <our id>`. The docs say metadata is returned on the generation and in every webhook (`data.object.metadata`). A webhook can arrive before the create call returns, so webhook matching goes by `pixelforge_id` first and falls back to `metadata.generation_id`.
- Skips without calling the API if the row already has a `pixelforge_id` or is no longer `queued`.
- Uses `WithoutOverlapping` keyed by generation id (`releaseAfter(10)`, `expireAfter(120)`, well over the 15s HTTP timeout), so the same idempotency key is never in flight twice from this side. A second copy of the job is released for 10s.
- On `202` (first time or `Idempotent-Replayed: true`), under a row lock: sets `pixelforge_id` only if it is null (a different stored id is kept and logged as a warning), and sets `rates` and `submitted_at` only if they are null. Status is **never** changed here, because an early webhook may already have moved it and the 202 body can show any status on a replay. Moving it is left to the webhook and poller through `transitionTo()`.
- When failing (non-retryable errors and `failed()`), under a row lock: only if the row is still `queued` **and** has no `pixelforge_id`. Otherwise an early webhook proved the generation exists at Pixelforge, so it is left alone and logged.
- Logs every outcome with `generation_id` and `attempt`. The API key never appears, because client messages are already redacted.

### Retry and failure table

There is no fixed try count. `retryUntil()` returns a deadline fixed at dispatch, 15 minutes later. The delay is `Retry-After` (0 if absent) + `min(120, 5 × 2^(attempt-1))` seconds + random jitter of 0–5s. So attempt 1 waits RA+5..10s, attempt 2 RA+10..15s, attempt 3 RA+20..25s, attempt 4 RA+40..45s, attempt 5 RA+80..85s, then RA+120..125s each time. If the next retry would land after the deadline, the job calls `fail()` instead of `release()`.

| Response | Exception | Action | failure_code | Log level |
| --- | --- | --- | --- | --- |
| 202 | none | store id, rates, submitted_at | none | info |
| 202 + `Idempotent-Replayed: true` | none | same as 202 | none | info |
| 429 `rate_limit_exceeded` | `RateLimitedException` | release after RA + backoff + jitter | (if attempts run out) `submission_failed` | warning |
| 429 `concurrency_limit_exceeded` | `ConcurrencyLimitException` | release | same | warning |
| 503 `overloaded` | `OverloadedException` | release | same | warning |
| network error / timeout | `ConnectionFailedException` | release with backoff, same key (the generation may already exist) | same | warning |
| other 5xx (for example an HTML 502) | `ApiException` (status ≥ 500) | release with backoff | same | warning |
| 2xx with malformed body | `UnexpectedResponseException` | release with backoff; the replay returns the same generation | same | warning |
| 429 `daily_limit_exceeded` | `DailyLimitException` | fail the generation, no retry | `daily_limit_exceeded` | warning |
| 400 `content_policy_violation` | `ContentPolicyException` | fail, no retry | `content_policy_violation` | warning |
| 422 `validation_failed` | `ValidationFailedException` | fail, no retry; message includes the API's | `validation_failed` | warning |
| 409 `idempotency_key_reused` | `IdempotencyKeyReusedException` | fail, no retry | `idempotency_key_reused` | error |
| 401 `invalid_api_key` | `AuthenticationException` | fail, no retry; the user sees a generic message | `invalid_api_key` | critical (a configuration problem) |
| other 4xx / unknown codes | `ApiException`, other `PixelforgeException` | fail, no retry | API code or `submission_failed` | warning |
| retry window (15 min) used up, or an unexpected crash past it | any | `failed()` marks it failed | `submission_failed` | error |

Every failure path goes through `transitionTo(GenerationStatus::Failed, ...)`, releases the hold, and never sets the charge columns, so nothing here is billed. Every "fail" in the table only applies if the row is still `queued` with no `pixelforge_id`; otherwise the row is left as the webhook set it.

## Giving up after timeouts

If every attempt timed out, Pixelforge may still have created (and will bill) the generation while the app marks it `submission_failed`. Its webhooks carry `metadata.generation_id`. A `succeeded` report for a row already failed is recorded as an unbilled loss and never charged to the user, because the transition rules forbid `failed → succeeded`. See [Billing](Billing) and [Webhooks](Webhooks).
