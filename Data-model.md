# Data model and generation status rules

Source for the lifecycle, statuses and webhooks: the [Pixelforge docs](https://pixelforge.promptedit.dev/docs).

## What the Pixelforge docs say

- Statuses: `queued`, `processing`, `succeeded`, `failed`. The order is `queued` → `processing` → `succeeded` or `failed`. `succeeded` and `failed` are final, and a generation never moves back out of them.
- `POST /v1/generations` returns `202` with the generation `queued`. There is no cancel or retry endpoint. Retrying means creating a new generation with a new idempotency key.
- Generation ids are prefixed `gen_`. Event ids are prefixed `evt_`.
- `usage` is null until succeeded, then `input_text_tokens`, `input_image_tokens`, `output_tokens`, `reasoning_tokens`, `total_tokens`.
- `rates` are decimal strings, USD per 1M tokens, fixed at creation.
- `error` is null unless failed, then `code` (`generation_failed` or `internal_error`) and `message`.
- `image_url` is a signed PNG URL that expires 24 hours after completion, so the file must be stored to keep it longer.
- The API never returns a price. Failed generations are never billed.
- Webhook types: `generation.processing`, `generation.succeeded`, `generation.failed`, `ping`. There is no `generation.queued`.
- Envelope: `{ id, object: "event", type, created_at, data: { object: <full generation> } }`.
- Delivery is at least once, in any order, retried up to 6 attempts. Events are deduplicated by event `id`. A webhook can arrive before the create request returns. If every attempt fails, the generation has to be fetched with `GET /v1/generations/{id}`.

## `generations` table (`App\Models\Generation`)

| Column | Type | Notes |
| --- | --- | --- |
| `id` | bigint PK | |
| `user_id` | FK → users | **Restrict on delete**: a user with generations cannot be hard-deleted, which keeps billing records. Account deletion is a soft delete, so it never trips this |
| `idempotency_key` | uuid, **unique** | Our key, sent as `Idempotency-Key` |
| `pixelforge_id` | varchar(64), nullable, **unique** | `gen_…`, null until submitted. MySQL allows many NULLs under a unique index |
| `status` | varchar(20), indexed, default `queued` | Cast to `GenerationStatus` |
| `prompt` | text | |
| `size` | varchar(16), default `1024x1024` | Cast to `GenerationSize` |
| `quality` | varchar(16), default `low` | Cast to `GenerationQuality` |
| `reference_images` | json | `array` cast, model default `[]` |
| `metadata` | json | `array` cast, model default `[]` |
| `input_text_tokens`, `input_image_tokens`, `output_tokens`, `reasoning_tokens`, `total_tokens` | unsigned int, nullable | Virtual attribute `usage` (`TokenUsageCast` → `TokenUsage`). Null until succeeded |
| `input_text_rate`, `input_image_rate`, `output_rate`, `reasoning_rate` | unsigned bigint, nullable | **Nanodollars per 1M tokens.** Virtual attribute `rates` (`TokenRatesCast` → `TokenRates`). Null until submitted |
| `provider_cost_nanodollars` | unsigned bigint, nullable | What Pixelforge bills us. Set when charged, and on its own for an unbilled loss. Read as `Money` via `provider_cost` |
| `markup_nanodollars` | unsigned bigint, nullable | 25% markup, rounded up. Null until charged |
| `charge_nanodollars` | unsigned bigint, nullable | What the user pays (cost + markup). Null until charged |
| `charged_at` | timestamp, nullable | Set in the same conditional write as the amounts; the once-only guard (see [Billing](Billing)) |
| `pricing_failed_at` | timestamp, nullable, indexed | Set when the cost could not be worked out. The generation is then unbilled, not free |
| `pricing_error` | varchar(255), nullable | The pricing exception message |
| `failure_code` | varchar(64), nullable | `error.code` (`generation_failed`, `internal_error`) or our own code |
| `failure_message` | text, nullable | `error.message` |
| `image_path` | varchar, nullable | **Permanent** copy of the result PNG in our storage. The app serves the image from here |
| `image_url` | text, nullable | **Temporary** signed Pixelforge link. Used only to copy the PNG into our storage and never shown to users. Text because signed URLs are long |
| `image_url_expires_at` | timestamp, nullable | When `image_url` stops working. The copy must happen before this |
| `submitted_at`, `completed_at` | timestamp, nullable | `completed_at` is stamped automatically on a final status |
| `created_at`, `updated_at` | timestamps | |

Index `(user_id, created_at)` serves the per-user history.

Fillable: `user_id`, `idempotency_key`, `prompt`, `size`, `quality`, `reference_images`, `metadata`. Everything the provider reports (ids, usage, rates, money, failure, image, timestamps) is set with `forceFill()` or through `transitionTo()`.

Relations: `Generation::user()`, `Generation::webhookEvents()`, `User::generations()`.

### Casts

- Charge amounts are plain `integer` casts on the `*_nanodollars` columns, with read-only `Money|null` accessors `provider_cost`, `markup` and `charge`. Only `ChargeGeneration` writes them.
- `App\Casts\MoneyCast`: `Money|null` ↔ unsigned bigint nanodollars, used by `TokenRatesCast` for each rate. It accepts only `Money` or null. A big integer read back as a string is parsed with `FILTER_VALIDATE_INT`, never through a float, and values round-trip from `0` to `PHP_INT_MAX` exactly.
- `App\Casts\TokenUsageCast`: one attribute (`usage`) over five columns. Null when `total_tokens` is null.
- `App\Casts\TokenRatesCast`: one attribute (`rates`) over four columns. Writes go through `Money::fromDecimal()`. Reads come back as nine-decimal strings (`"5.00"` → `"5.000000000"`), equal in value and accepted by `PriceCalculator`.

## Users and account deletion

`users.deleted_at` and `SoftDeletes` on `User`.

- Settings → Delete account logs out, soft-deletes the user and invalidates the session. Generations and their billing amounts stay, still pointing at the user (`$generation->user()->withTrashed()` reaches them).
- Login is blocked by the soft-delete scope: password login, the remember-me cookie, session lookups and password reset all go through the Eloquent user provider, which no longer finds the user. Other open sessions of that user become guests on their next request.
- Passkey login resolves `$passkey->user` through the same scope, so it is null for a deleted user. `FortifyServiceProvider::configurePasskeyLogin()` registers `Passkeys::authorizeLoginUsing()` to refuse it ("Unable to sign in with this account."). Passkey rows are left in place.
- A deleted user's email stays taken, so it cannot be registered again.

## `webhook_events` table (`App\Models\WebhookEvent`)

| Column | Type | Notes |
| --- | --- | --- |
| `id` | bigint PK | |
| `event_id` | varchar(64), **unique** | Pixelforge `evt_…` id. The idempotency guard for duplicate deliveries |
| `type` | varchar(64) | Plain string, no cast, so unknown types load. `eventType()` returns `WebhookEventType::tryFrom($type)` (null if unknown) |
| `generation_id` | FK → generations, nullable | Null on delete, while no local row matches yet, and for `ping` |
| `pixelforge_generation_id` | varchar(64), nullable, indexed | `data.object.id`, kept even before the generation is known (webhooks can beat the create response). Null for `ping` |
| `payload` | longtext | Raw request body, byte for byte, so the signature can be checked again. `decodedPayload()` decodes it |
| `delivery_attempt` | smallint unsigned, nullable | `Pixelforge-Delivery-Attempt` of the delivery that first stored the event |
| `received_at` | timestamp, default now | |
| `processed_at` | timestamp, nullable | |
| `outcome` | varchar(32), nullable, indexed | `WebhookEventOutcome`: `applied`, `stale`, `unbilled_loss`, `ignored`, `unmatched`, `invalid_payload`. Null until processed. See [Webhooks](Webhooks) |
| `reconciled_at` | timestamp, nullable | Last time the poller tried to resolve this unmatched event. See [Reconciliation](Reconciliation) |

There is no `created_at` / `updated_at` (`$timestamps = false`).

## Credit balances

`users.balance_nanodollars` (signed bigint, default 0) and `users.held_nanodollars` (unsigned bigint, default 0) are written only by `App\Billing\Ledger` and are not fillable.

`ledger_entries`: `id`, `user_id` (restrict), `type` (grant, purchase, hold, hold_release, charge), `amount_nanodollars` (signed), `generation_id` (nullable, restrict), `reference` (nullable, unique), `created_at`. Unique `(generation_id, type)`; indexes `(user_id, id)` and `(user_id, type, created_at)`. Entries are never updated or deleted. Details and rules: [Billing](Billing).

## Status transitions

`App\Services\Pixelforge\Enums\GenerationStatus` holds the rules (`allowedTransitions()`, `canTransitionTo()`, `isFinal()`). The API client uses the same enum.

| From \ To | queued | processing | succeeded | failed |
| --- | --- | --- | --- | --- |
| **queued** | – | ✓ | ✓ | ✓ |
| **processing** | ✗ | – | ✓ | ✓ |
| **succeeded** (final) | ✗ | ✗ | – | ✗ |
| **failed** (final) | ✗ | ✗ | ✗ | – |

✓ allowed (returns `true`), ✗ refused (throws), – no-op (returns `false`, writes nothing).

- Forward only. Nothing leaves a final status.
- A move to the stored status is a no-op, including on a final status, so duplicate or late webhooks for the status already reached are harmless. The enum's `canTransitionTo()` still returns false for same-status pairs; the no-op is decided in `transitionTo()`.
- `queued` may skip straight to `succeeded` or `failed`. A poll can miss `processing`, `generation.processing` can arrive after the final event or never, and a request rejected before Pixelforge accepts it fails without processing. This is the app's own decision, since the docs only show the full path.

### Enforcement: `Generation::transitionTo(GenerationStatus $to, array $attributes = []): bool`

This is the only way to change a status.

1. It refuses an unsaved model (`LogicException`) and a `status` key in `$attributes` (`InvalidArgumentException`).
2. Inside `DB::transaction()`, it re-reads the stored status with `SELECT … FOR UPDATE`, so stale in-memory copies and concurrent webhooks are checked against the real row.
3. If the stored status equals `$to`, it returns `false`: no write, `$attributes` ignored, `completed_at` untouched. A stale in-memory `status` is synced to the row without writing.
4. If the rules refuse the move it throws `App\Exceptions\InvalidStatusTransitionException` (a `DomainException` with `from` / `to`) and writes nothing.
5. Otherwise it calls `forceFill($attributes)`, sets the status, stamps `completed_at` on a final status if it was not given, saves everything in one write and returns `true`.

Guards on the model:

- `creating`: a new row must be `queued`.
- `updating`: a dirty `status` outside `transitionTo()` throws.

Query-builder mass updates (`Generation::query()->update([...])`, `DB::table(...)`) skip model events, so they must not be used for `status`.

A caller handling out-of-order webhooks should still catch the exception (or check `canTransitionTo()` first) for a backward move, such as a late `generation.processing` after `succeeded`, and treat it as "already further along".
