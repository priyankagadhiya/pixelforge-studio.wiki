# History UI

The page where a signed-in user sees every generation they made, what each cost, and how much they have spent in total.

## Routes

| Route | Name | Purpose |
| --- | --- | --- |
| `GET /history` | `generations.index` | The list (Inertia component `History`, `GenerationHistoryController@index`) |
| `GET /generations/{generation}` | `generations.show` | Owner-only entry: `GenerationPolicy::view`, then a redirect to `/generate?generation=<id>` |

Both sit in the `auth` group (email verification is off). The sidebar has a "History" link. A row links to `generations.show`, so opening someone else's generation is a 403 (the generate page itself shows `null` for foreign ids).

## Page props

- `filter`: `all` (default), `succeeded`, `failed` or `in_progress` (queued + processing). `GenerationHistoryRequest::filter()` accepts only those values; a missing or unknown value falls back to `all` with no redirect and no error. The page's pagination links append only a valid, non-`all` filter, so an invalid value is never carried into them. Changing the filter in the UI returns to page 1.
- `generations`: a `GenerationHistoryResource` collection, 20 per page, newest first (`created_at desc, id desc`). A closure prop.
- `total_spent`: `Money::format()` of `SUM(charge_nanodollars)` over all of the user's rows (not limited by filter or page). Failed and uncharged rows have a null charge and add nothing. A closure prop, shown as `$0.00` when nothing was spent.

`GenerationHistoryResource` extends `GenerationResource`, so the field whitelist is the same (`id, status, prompt, size, quality, image_url, charge, failure_code, failure_message`) plus:

- `created_at`: ISO 8601, formatted in the browser's locale.
- `charge_label`: worded on the server. Succeeded with a charge: `Money::format()`. Succeeded without one: `Charge pending`. Failed: `No charge`. Queued or processing: `-`.

Provider cost, markup, usage, rates and nanodollar values are never sent. The thumbnail is the `generations.image` route, and `image_url` is null (placeholder icon) when there is no viewable image.

## Queries

- Scoped through `$user->generations()`.
- Only the columns a row needs are selected (no references, usage or rates), so there is no relation to eager load and no N+1. The query count does not grow with the number of rows.
- The `(user_id, created_at)` index on `generations` serves the list.

## Polling

`usePoll(3000, { only: ['generations', 'total_spent'] })` starts while any row on the current page is queued or processing and stops when none are. The reload keeps the current URL, so filter and page are preserved, and builds only those two closures. The total is one SQL sum, so a newly charged row shows up in it as soon as it is charged.

## Thumbnails

A thumbnail that fails to load (`@error`) is swapped for the placeholder icon. The image route streams `image_path` when the file exists. If the file is missing from the disk it falls back to the unexpired, allowed `image_url`, and otherwise returns 404, never 500. See [Generate UI](Generate-UI).
