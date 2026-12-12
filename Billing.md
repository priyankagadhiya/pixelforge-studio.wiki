# Billing

A user pays for a generation only when it succeeds: the exact Pixelforge cost plus a 25% markup. Every amount is an integer number of nanodollars (1 USD = 1,000,000,000). No float is used anywhere on the way.

Code: `App\Billing\ChargeGeneration` (writes the charge), `App\Billing\PriceCalculator` (the maths, see [Money and pricing](Money-and-pricing)), `App\Support\Money`, and for balances `App\Billing\Ledger`, `EstimateCharge`, `CreditSummary` and `BillingSettings`.

## Formula

```
provider cost = Σ tokens × rate (nanodollars per 1M tokens) / 1,000,000      exact, never rounded
markup        = ceil(provider cost × 25 / 100)                               nanodollars
charge        = provider cost + markup
```

- Rates are the generation's own `rates` (the ones in force when Pixelforge accepted it). Usage comes from the `succeeded` webhook or poll.
- Only the markup is ever rounded, and only up, to the next whole nanodollar. A cost that is a multiple of 4 nanodollars (every cost at today's rates) gives an exact 25%.

| Usage | Rates (per 1M) | Cost | Markup | Charge |
| --- | --- | --- | --- | --- |
| 12 text, 765 image, 6,450 output, 3,184 reasoning | 5 / 10 / 40 / 12.50 | 305,510,000 | 76,377,500 | 381,887,500 ($0.3818875) |
| 3 text, 1 output | 0.001 / 10 / 40 / 12.50 | 40,003 | 10,001 (exact 10,000.75) | 50,004 |

## Stored columns (`generations`)

| Column | Charged (succeeded) | Unbilled loss | Failed | Pricing error |
| --- | --- | --- | --- | --- |
| `provider_cost_nanodollars` | cost | cost | null | null |
| `markup_nanodollars` | markup | null | null | null |
| `charge_nanodollars` | charge | null | null | null |
| `charged_at` | time | null | null | null |
| `pricing_failed_at` / `pricing_error` | null | null | null | time / message |

The model exposes read-only `Money|null` accessors `provider_cost`, `markup` and `charge`.

## When charging happens

The webhook job and the reconcile poller both go through `GenerationApplier`, which calls `ChargeGeneration::handle()` only when `transitionTo(Succeeded)` returned `true`, meaning this call really moved the row to succeeded. It runs inside the caller's transaction with the generation row locked.

| Error | Where it is caught | Result |
| --- | --- | --- |
| Pricing error (bad or missing usage or rates, overflow) | Inside `ChargeGeneration`, never rethrown | The transaction commits: status `succeeded`, event processed, amounts null, `pricing_failed_at` set |
| Anything else (for example a database error on the charge write) | Not caught | The whole transaction rolls back: status unchanged, usage not stored, event unprocessed. The job retries, and the next delivery queues it again if it gives up |

Never charged: duplicate or late events, failed generations, and a `succeeded` report for a generation already failed (see Unbilled loss).

## Once-only guarantee

1. **`charged_at` under the row lock, plus a conditional write.** The caller holds the generation row lock for the whole transaction and only calls the charge on a real transition, which can happen once per row. `handle()` returns early if the model already has `charged_at` or is not `succeeded`. The write is `UPDATE generations SET ... WHERE id = ? AND status = 'succeeded' AND charged_at IS NULL`; if nothing matched, nothing else happens.
2. **The ledger.** The ledger charge is written only when that conditional update matched, in the same transaction. `Ledger::charge()` also refuses a second `charge` entry for the generation, and the table has `UNIQUE(generation_id, type)`, so even a bug that skipped both checks would hit a duplicate-key error and roll the charge back.

## User balances

Users spend from a credit balance. A generation is only accepted when its estimated charge fits the available credit, the estimate is held while it runs, and the real charge replaces the hold.

### Tables and columns

`ledger_entries` holds one line per change. Entries are never updated or deleted; the model refuses both.

| Column | Notes |
| --- | --- |
| `user_id` | restrict on delete |
| `type` | `grant`, `purchase`, `hold`, `hold_release`, `charge` |
| `amount_nanodollars` | **signed** bigint. The sign comes from the type, never from the caller |
| `generation_id` | nullable; set for hold, hold_release and charge |
| `reference` | nullable, **unique**. Makes a grant or purchase safe to repeat |
| `created_at` | |

Unique keys: `reference`, and `(generation_id, type)`, so a generation gets at most one hold, one release and one charge. Grants and purchases have no generation, and MySQL allows many NULLs in a unique key.

`users.balance_nanodollars` (signed bigint) = grants + purchases - charges. `users.held_nanodollars` (unsigned) = open holds. **Available = balance - held.** Neither is mass assignable, a model save that changes either throws, and only `Ledger` writes them (together with the entry, under the row lock).

| Type | Stored sign | Moves |
| --- | --- | --- |
| grant, purchase | + | balance |
| charge | - | balance |
| hold | - | held (+) |
| hold_release | + | held (-) |

### Signed amounts and `Money`

`Money` stays non-negative. Callers pass a positive `Money` and a `LedgerEntryType`, and `LedgerEntryType::sign()` decides the stored sign. Only the balance can go negative (an overage, below), so it is passed around as an `int` (`Balance` value object) and formatted by `Balance::format()` (for example `-$0.052875`), never as a negative `Money`.

### Locking

`Ledger` locks the user row (`FOR UPDATE`) for every write and changes the entry and both figures in one transaction.

**Lock order, always:** when a generation is involved (charge, release, re-price), the generation row first, then the user row. Submitting and buying credits lock the user row alone. A generation is never locked while a user lock is held.

- `Generation::transitionTo()` already holds the generation lock, then calls `Ledger::release()` when the move is to `failed`.
- `ChargeGeneration::handle()` runs with the generation locked, then `Ledger::charge()` takes the user lock.
- `GenerationController::store()` takes only the user lock and inserts the new generation row while holding it. Nobody else can lock a new row yet, so the order cannot invert.

### Submit: estimate, check, hold

`GenerationController::store()` computes the estimate for the submitted size, quality and number of reference images. `Ledger::withHold()` then does this in one transaction: lock the user, refuse with `InsufficientCreditException` if the estimate is above available credit (equal passes), create the generation, write the `hold` entry (`-estimate`) and raise `held`. Two quick submits queue on the lock, so the second sees the first one's hold and cannot overdraw. The refusal is a validation error on `credit` ("Not enough credit: this generation can cost up to $X and you have $Y available."), and nothing is created or dispatched.

### Estimate (`EstimateCharge`, `config/billing.php`)

The estimate prices the worst case allowed by the Pixelforge docs ("Pricing and token usage"): exact output tokens per size and quality, the reasoning range per quality, the prompt rule (characters / 4, up to 15% more) and 765 tokens per reference image. It goes through `PriceCalculator`, so the markup and its rounding are the real ones.

| Part | Tokens |
| --- | --- |
| Output | fixed: 1024x1024 low 280, medium 1,100, high 4,300; 1536x1024 and 1024x1536 low 420, medium 1,650, high 6,450 |
| Reasoning | the maximum: low 500, medium 2,000, high 8,000 |
| Prompt | 1,150 (a 4,000 character prompt plus 15%) |
| Reference images | 765 each, from the number actually submitted |

Rates are the ones in the docs (5.00 / 10.00 / 40.00 / 12.50 per 1M), kept in config. Estimates with no reference images: 1024x1024 low $0.029, medium $0.0934375, high $0.3471875; 1536x1024 and 1024x1536 low $0.036, medium $0.1209375, high $0.4546875. Portrait and landscape share their numbers because the docs give them the same output tokens.

The estimate is the worst case, so a charge is almost always below it. It can only be above it if Pixelforge raises its rates after they were written into config, because each generation is billed at its own rates.

### Settling

- **Success:** `ChargeGeneration::handle()` writes the amounts, the `charge` entry and the `hold_release` entry, and moves `balance` and `held`, in one transaction. A replayed webhook cannot charge again.
- **Failed or timed out:** `Generation::transitionTo(Failed)` releases the hold in its own transaction. Every failure path goes through it (submit gave up, Pixelforge rejected, `generation.failed`, reconcile timeout, not found). Nothing is charged.
- **Unbilled loss** (succeeded after we failed it): the hold was released at failure, and nothing is charged.
- **Succeeded but unpriceable:** the hold stays open, because the generation is not charged yet. It is released together with the charge when someone re-prices it.
- **Actual above the estimate:** the exact actual amount is charged and the hold released. The balance may go below zero, which the pages show as owed (for example `-$0.052875`). Available credit is then negative, so every new submit is refused until credit is added.

### Generations without a hold

A generation created before holds existed has no hold. `Ledger::release()` is then a no-op returning `false` (also when called twice), and `Ledger::charge()` charges it normally with no release entry.

### Starting balance

`config('billing.starting_balance')`, env `BILLING_STARTING_BALANCE`, a decimal string, default `0.10`. Unset means the default; a present but empty key is an empty string, which is not a valid amount, so never leave it blank. Use `0.00` for no starting credit. `CreateNewUser` creates the user and a grant with reference `signup-grant:{user_id}` in one transaction.

### Demo credit purchases ("Buy credits")

Fake: no payment is taken and the page says so. It exists because every credit is spent on a real Pixelforge account.

- Packs from config: `$0.05`, `$0.10`, `$0.25` (`billing.purchase.packs`). Only these are accepted.
- Cap: `$0.50` per user over a rolling 24 hours (`BILLING_DAILY_PURCHASE_CAP`), summed from `purchase` entries under the user lock so parallel requests cannot beat it. A pack that does not fit what is left is refused whole.
- Rate limit: 5 per minute per user.
- Double submit: the page sends a server-made UUID and the ledger reference is `purchase:{user_id}:{uuid}`, so repeating the same form adds credit once and another user's reference cannot collide.

### Backfill migration

The balances release shipped with a migration that ran once at deploy. In one transaction, with users locked in id order, it:

1. Wrote a `grant` for every user without one (soft-deleted users included), with reference `backfill-grant:{user_id}`.
2. Wrote a `charge` for every generation with `charged_at` set, with reference `backfill-charge:{generation_id}`.
3. Recomputed every user's `balance` and `held` from the ledger instead of incrementing them.

It is idempotent: fixed unique references, `INSERT IGNORE`, and recalculated figures, so a second run writes nothing new. Generations in flight at deploy got no hold and settle as described above.

### Pages

- **Generate:** the `credit` prop (a closure, not rebuilt while polling) carries `balance`, `available`, `owed` and `estimates[size][quality][reference count] = {charge, affordable}`, all computed and formatted on the server. The browser only picks the entry for the current choice and never compares money. The button is disabled with a "Not enough credit" message and a Buy credits link when `affordable` is false. The server check at submit is the real gate.
- **Credits** (`/credits`): balance, available, packs (with `affordable` from the cap), the demo notice, and the paginated ledger.

## Pricing errors

If the cost cannot be worked out (no usage, no rates, a rate that gives a fractional nanodollar, overflow), `handle()`:

- does not charge and does not mark the generation free: all amounts and `charged_at` stay null;
- logs an error, `Could not price generation; it was not charged.`, with the generation id, exception class and message;
- sets `pricing_failed_at` and `pricing_error` (a conditional write); a later successful charge clears both;
- leaves the status `succeeded`, and the webhook outcome stays `applied`.

Such generations are listed on the [Admin report](Admin-report), and `php artisan generations:reprice` prices them again once the data or code is fixed (a dry run unless `--force` is given).

## Unbilled loss

A `succeeded` report for a generation we already failed (for example `submission_failed` after timeouts) stores usage and rates, then `ChargeGeneration::recordUnbilledLoss()` writes only `provider_cost_nanodollars`. The user is never charged. The webhook outcome is `unbilled_loss`, with a warning log.

It is write-once: stored usage is kept, the service returns early if a provider cost is set, and the write is conditional on `status = 'failed' AND charged_at IS NULL AND provider_cost_nanodollars IS NULL`. It never sets `markup`, `charge` or `charged_at`, and a repeat `succeeded` event changes nothing.

## Limits

- The estimate rates live in config. If Pixelforge changes its rates, update `billing.estimate.rates`. A generation is still billed at its own rates, so a charge can exceed the estimate and the balance can go negative.
- There is no admin page for adjusting balances.
