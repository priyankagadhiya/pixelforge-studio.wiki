# Pixelforge API client

Code lives in `app/Services/Pixelforge/`. The API reference is the [Pixelforge docs](https://pixelforge.promptedit.dev/docs) (a simulated provider, base URL `https://pixelforge.promptedit.dev/v1`).

## Usage

```php
$client = app(PixelforgeClient::class);   // singleton, bound in PixelforgeServiceProvider

$generation = $client->createGeneration(new CreateGenerationRequest(prompt: '...'), idempotencyKey: $key);
$generation = $client->getGeneration('gen_...');
$report     = $client->getUsage('2026-11-01', '2026-11-30');   // dates optional, UTC, max 92 days
```

All methods throw a subclass of `PixelforgeException`; they never return an error value. `getGenerationObject()` returns the raw `Payload` for callers that apply a generation object themselves, such as the poller.

## Configuration

`config/services.php` → `services.pixelforge`:

| Key | Source | Notes |
| --- | --- | --- |
| `api_key` | `PIXELFORGE_API_KEY` | Sent as `Authorization: Bearer`. Required. |
| `base_url` | `PIXELFORGE_BASE_URL` | Unset falls back to the documented v1 URL; an empty value is an empty string. `.env.example` carries the URL. |
| `timeout` | fixed `15` | Total request timeout, seconds. |
| `connect_timeout` | fixed `5` | Connection timeout, seconds. |

The client constructor throws `InvalidArgumentException` if the base URL or key is blank. Because the binding is lazy, this only surfaces when the client is first resolved. Creates return `202` immediately (generation itself is async), so 15s/5s is generous.

**No retries inside the client.** Retry and backoff belong to the queue job, which uses `retryAfter` from the exceptions below. Creates carry an `Idempotency-Key`, so a retried create cannot produce a second (billed) generation.

## DTOs (`Data/`, `Enums/`)

- `CreateGenerationRequest`: prompt, size, quality, referenceImages, metadata. Unset fields are omitted from the body, because the API rejects unknown params and applies defaults.
- `Generation`: mirrors the generation object. `status`, `size` and `quality` are enums; timestamps are `CarbonImmutable`; `usage` is null until succeeded; `error` is null unless failed. `rates` are exact decimal strings in USD per 1M tokens.
- `UsageReport` → `UsageTotals` (one per day, plus `total`). Neither the day rows nor the total carry `total_tokens`. `cost_usd` stays an exact string, and `costNanodollars()` converts it to integer nanodollars through `App\Support\Money` (string parsing, no floats).
- `GenerationStatus::isFinal()` is true for `succeeded` and `failed`.

`Generation::fromPayload()`, `UsageReport::fromPayload()` and the other DTO constructors take a `Payload`, which the webhook code reuses for event bodies.

## Error mapping

Error bodies are always `{"error": {"type", "code", "message", "param?", "errors?"}}`. The client branches on `code`.

| Code | HTTP | Exception | Retry-After |
| --- | --- | --- | --- |
| `rate_limit_exceeded` | 429 | `RateLimitedException` | yes (`retryAfter`) |
| `concurrency_limit_exceeded` | 429 | `ConcurrencyLimitException` | yes |
| `overloaded` | 503 | `OverloadedException` | yes |
| `validation_failed` | 422 | `ValidationFailedException` | no; exposes `param`, `errors` |
| `content_policy_violation` | 400 | `ContentPolicyException` | no |
| `daily_limit_exceeded` | 429 | `DailyLimitException` | none documented |
| `invalid_api_key` | 401 | `AuthenticationException` | no |
| `not_found` | 404 | `GenerationNotFoundException` | no |
| `idempotency_key_reused` | 409 | `IdempotencyKeyReusedException` | no |
| `date_range_too_long`, unknown codes, undocumented non-2xx (for example a 502 with an HTML body), 3xx | any | `ApiException` carrying the HTTP `status` | no |
| 2xx with a malformed body | 2xx | `UnexpectedResponseException` | n/a |
| network failure / timeout | n/a | `ConnectionFailedException` | n/a |

Hierarchy: `PixelforgeException` (abstract, extends `RuntimeException`) ← `RetryAfterException` (abstract, adds `?int $retryAfter`) ← rate limited / concurrency / overloaded. All others extend `PixelforgeException` directly. Every exception carries `status`, `errorType`, `errorCode`, `param` and `errors`.

`retryAfter` is whole seconds. Both `Retry-After` forms are handled (delay-seconds and HTTP date). An HTTP date in the past gives `0`, never a negative, and a missing or unparseable header gives `null`.

### Unexpected responses

Response bodies are parsed strictly through `Data/Payload`, and enums use `tryFrom`. A non-JSON body, JSON scalar, missing or wrong-typed field, bad date, or unknown status, size or quality throws `UnexpectedResponseException` with `field` (a dotted path such as `usage.output_tokens`), `valueDescription` and the HTTP `status`. A backstop in the client converts any other parse-time `Throwable` (`ValueError`, `TypeError` and so on) into the same exception, so none escape.

### Secrets

The API key is never put in an exception message, property or log line, and the client does not log. Text that came from outside (API error message, `param`, `errors`, connection error text, echoed field values) has the key, `Bearer ...` and `Authorization: ...` replaced with `[redacted]`. `ConnectionFailedException` is not chained to the Guzzle exception because that holds the request headers. The key constructor parameter is `#[SensitiveParameter]`. Redirects are disabled, so the key can never be forwarded to another host.

Rejected requests create nothing and cost nothing. A `ValidationFailedException` or `ContentPolicyException` should not be retried, and a `DailyLimitException` will not clear until the next UTC day.
