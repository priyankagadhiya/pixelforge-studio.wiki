# Admin report

`/admin/report` shows what the app earned and spent, what needs attention, and whether the app's records agree with Pixelforge. Code: `app/Admin/` (`ReportRange`, `AdminReport`, `UsageReconciliation`), `Http/Controllers/Admin/ReportController`, `resources/js/pages/admin/Report.vue`, `config/admin.php`.

## Access

- An admin is a user with `users.is_admin = true`. The column defaults to false and is not fillable.
- It is set only from the command line:
  ```
  php artisan admin:grant <email>
  php artisan admin:revoke <email>
  ```
  Both work on an existing account only (soft-deleted accounts are not found) and never create one. After the migration runs in production, nobody is an admin until `admin:grant` is run there.
- An email list in the environment is deliberately not used: registration does not verify email, so anyone could register an admin's address first and get admin rights.
- Gate `view-admin-report` (strict `is_admin === true`). The `admin` route middleware (`EnsureAdmin`) answers **404** to guests and to signed-in non-admins, never 403 or a login redirect.
- The sidebar link shows only when the shared `auth.user.is_admin` is true. That is a hint only; the server decides.

## After the first production deploy

1. Check the database time zone with `SELECT @@session.time_zone, @@global.time_zone;`. Expect `UTC` or `+00:00` (`SYSTEM` is fine only if the server itself runs in UTC). The report's days are UTC days as long as the wall-clock values Laravel writes are UTC and that is not changed later.
2. Run `php artisan admin:grant <email>` for the first admin.

## Range

`?from=YYYY-MM-DD&to=YYYY-MM-DD`, UTC days, both inclusive. The default is the last 30 days ending today. `to` cannot be in the future, `from` cannot be after `to`, and the range is at most 92 days (the most `/usage` takes). With only `to`, `from` is 29 days earlier.

## Figures (per day and total)

Every sum is `SUM()` / `COUNT()` in SQL: one grouped query per measure for the days, and one for the total row. The number of queries does not depend on the data. Amounts are integer nanodollars, formatted only through `Money` (`Money::formatSigned()` where a value can be negative). Days with nothing are shown with zeros, newest first.

| Figure | Source | Day it belongs to |
| --- | --- | --- |
| Generations by status | `generations.status` | `created_at` |
| Provider cost, markup, revenue | generations with a stored provider cost; revenue is `charge_nanodollars` (the ledger charge is written in the same transaction) | `COALESCE(charged_at, completed_at)`: the charged day, or for an unbilled loss the day it completed |
| Margin | revenue minus provider cost, signed in SQL | same |
| Credit granted / purchased | `ledger_entries` `grant` / `purchase` | `created_at` of the entry |
| Open holds | ledger `hold` + `hold_release` entries, now | not per day |

Provider cost includes unbilled losses, so margin can be negative. "Open holds" is cross-checked against `SUM(users.held_nanodollars)`, and a difference is flagged.

MySQL's session time zone is not assumed to be UTC. Laravel writes UTC wall-clock values, and `DATE()` and the range comparisons read them the same way, so days are UTC days.

## Per user

A section under the daily table has one row per user with generations or ledger credit in the range. Each row shows the email (with "(deleted)" for a soft-deleted account), generations by status, provider cost, revenue, margin, credit granted, credit purchased, and the user's **current** balance and held credit (not for the range; a negative balance is shown in red).

- The day rules are the same as the daily table: status counts by `created_at`; provider cost, revenue and margin by `COALESCE(charged_at, completed_at)`; credit by the ledger entry's `created_at`.
- `AdminReport::users()` groups the three measures by `user_id` in SQL, combines them with `UNION ALL`, sums per user in an outer `GROUP BY user_id`, joins to `users` (soft-deleted ones included) and orders by revenue descending (ties by user id), limited to `admin.user_list_limit` (100). That is one query for the rows plus one for the exact count of users, so the query count does not grow with the number of users.
- A user is listed if any measure is non-empty in the range, so a user whose only activity is the signup grant inside the range appears, and one with activity only outside it does not.
- The rows add up to the daily Total row (cost, revenue, margin, credit, status counts) as long as no row is cut off by the limit. When more users have activity than the limit, the page says "showing the N with the most revenue".

## Problems (current state, not limited to the range)

- **Unbilled losses:** generations with `status = failed AND provider_cost_nanodollars IS NOT NULL`. They are taken from generations, not webhook events, because the poller records losses too and several events can point at one generation. Events with outcome `unbilled_loss` are shown as detail.
- **Pricing failures:** `Generation::awaitingPricing()`: `pricing_failed_at` set and either (succeeded, `charged_at` null) or (failed, no provider cost).
- **Stuck:** queued or processing with `COALESCE(submitted_at, created_at)` older than `admin.stuck_after_minutes` (30). It does not use `updated_at`, because the poller touches that on every run.
- **Unmatched events:** `webhook_events.outcome = unmatched`.

Counts are exact, and each list shows the newest or oldest `admin.problem_list_limit` (50) rows.

## Reconciliation with Pixelforge

This is a deferred Inertia prop (`Inertia::defer`): the page renders first, the block loads right after, and a partial reload of `reconciliation` re-runs only it.

What Pixelforge says (from its docs, "Usage"):

- `GET /v1/usage` is **per API key**: what Pixelforge billed for generations created with that key.
- A generation is billed on the UTC day it **completed**, not the day it was created.
- Only succeeded generations are billed. A generation that failed at Pixelforge has no usage and costs nothing.

So the app's side is bucketed by `completed_at` (Pixelforge's own `completed_at` once applied) and counts generations that have stored token usage: every succeeded one, plus unbilled losses (failed here, succeeded there). Failed generations without usage are not counted. The comparison is per day and in total: cost, generation count and the four token counts. The page shows cost, generation count and the token sum, and "Pixelforge minus ours" with the amounts. Any non-zero field flags the day, and the row lists which fields differ.

**A shared key causes positive differences.** If production and local development use the same key, both appear in `/usage`, so Pixelforge shows more than this database holds. That is shown as is, never hidden or subtracted, and the page carries a note. Pixelforge's own advice is one key per environment. Negative differences mean the app holds generations Pixelforge does not count (another key, or a cost recorded that it did not bill). A succeeded generation that could not be priced shows as a cost difference.

Calling and caching:

- A good answer is cached per range for 10 minutes (`admin:usage:{from}:{to}`), as plain integers.
- A failed call cannot be cached by `Cache::remember`, so it writes a separate key, `admin:usage:backoff`, for `max(60s, Retry-After)`. Until it expires no call is made, and the block says Pixelforge could not be reached or is rate limiting, and until when.
- A 429 does **not** write the poller's pause key; the page backs off on its own key. If the poller's pause is active, no call is made.
- Any `PixelforgeException` (or an unusable answer, or a missing API key) is caught, and the rest of the page still loads. The client's own timeouts (5 s connect, 15 s) only delay the deferred block, never the page.

## Page layout

- Every day row and every reconciliation row carries `empty` (nothing on either side). The page hides empty days behind a "Show empty days" checkbox (one per table, off by default). The Total row is never hidden and still covers every day, and reconciliation days that differ are never empty, so never hidden. A note under each table says how many were hidden.
- The date inputs are labelled "From (UTC)" and "To (UTC)".
- The wide tables (per day, per user, reconciliation) sit in `components/ScrollTable.vue`: day cells do not wrap, and when the table is wider than its card it shows a fade on the right edge and a "Scroll sideways" line.

## `generations:reprice`

```
php artisan generations:reprice                 # dry run: prints what it would do, writes nothing
php artisan generations:reprice --force         # applies
php artisan generations:reprice --generation=12 --generation=15
```

Selection: `(status succeeded AND charged_at IS NULL) OR (status failed AND provider_cost_nanodollars IS NULL)`, both with `pricing_failed_at NOT NULL`.

It reuses the stored usage and rates only and never refetches from Pixelforge. It helps after the data or the pricing code has been corrected; otherwise it reports "still cannot be priced" with the reason.

With `--force`, each generation runs in its own transaction: the generation row is locked and re-checked, then `ChargeGeneration` does the work (lock order: generation, then user, through `Ledger`). For a succeeded generation, `handle()` writes the amounts, the ledger charge and the hold release together. For a failed one, `recordUnbilledLoss()` writes the provider cost only, with no charge and no ledger entry, and clears `pricing_failed_at` / `pricing_error` in the same conditional update. Both write only while the row is still uncharged (or without a cost), so running it again, or racing with a webhook, cannot charge twice. A generation that still fails to price keeps its failure and its hold.
