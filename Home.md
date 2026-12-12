# Pixelforge Studio

Pixelforge Studio lets signed-in users generate images through the external Pixelforge API. Each generation is billed exactly: the provider's cost plus a 25% markup. Money is never stored or computed as a float; every amount is an integer number of nanodollars (1 USD = 1,000,000,000 nanodollars).

Pixelforge reports generation progress through signed webhooks, and a scheduled poller catches up on anything a webhook missed. Every status change on a generation goes through a single transition method, so state and billing stay consistent.

Setup, the "Try it" walkthrough, trade-offs and next steps are in the [README](https://github.com/priyankagadhiya/pixelforge-studio#readme). This wiki holds the detail behind it.

## Pages

| Page | What it covers |
| --- | --- |
| [Money and pricing](Money-and-pricing) | The `Money` type, cost and markup maths, the rounding rule |
| [Billing](Billing) | When a charge happens, the once-only guarantee, balances, holds, demo credit |
| [Data model](Data-model) | `generations`, `webhook_events` and ledger tables, status transitions |
| [Pixelforge client](Pixelforge-client) | The API client, DTOs, error mapping |
| [Submit flow](Submit-flow) | From the form to a generation Pixelforge has accepted |
| [Webhooks](Webhooks) | Signature check, dedupe, processing, outcomes |
| [Reconciliation](Reconciliation) | The poller, image copy, rate limits |
| [Generate UI](Generate-UI) | The generate page, polling, the image route |
| [History UI](History-UI) | The history page and its queries |
| [Admin report](Admin-report) | The admin report and `generations:reprice` |
| [Deployment](Deployment) | Running on Laravel Cloud |

## Stack

| Layer | Choice |
| --- | --- |
| Backend | Laravel 13, PHP 8.3+ |
| Auth | Laravel Fortify (login, register, 2FA, passkeys; email verification is off) |
| Frontend bridge | Inertia 3 |
| UI | Vue 3.5, TypeScript, Tailwind CSS v4, reka-ui components |
| Routing helpers | Laravel Wayfinder (typed routes and actions generated into `resources/js`) |
| Build | Vite+ (`vp build`) |
| Database | MySQL. Tests run on MySQL too: `pixelforge_studio_testing` locally, a MySQL 8.4 service in CI |
| Testing | Pest 5 |
| Static analysis | Larastan 3, level 7 |
| Code style | Pint, Laravel preset |

## Configuration

Pixelforge settings are read in `config/services.php` under `services.pixelforge`: `api_key` (`PIXELFORGE_API_KEY`), `webhook_secret` (`PIXELFORGE_WEBHOOK_SECRET`) and `base_url` (`PIXELFORGE_BASE_URL`). The API key and webhook secret are blank in `.env.example`. Code reads them through `config('services.pixelforge.*')`, never `env()`.

## Commands

| Command | What it runs |
| --- | --- |
| `composer lint` | Pint, fixing in place |
| `composer lint:check` | Pint in test mode |
| `composer analyse` | Larastan |
| `composer test` | Clears the config cache, runs Pest |
| `npm run build` | Production frontend build; also generates the route files the type check needs |
| `composer ci:check` | Frontend checks, type check, lint check, analyse, tests (run `npm run build` first) |
| `composer dev` | App server, queue listener, logs, Vite |

CI starts a MySQL 8.4 service container, then runs `composer setup` and `composer ci:check`. The job-level `DB_*` variables are real environment variables, so they take precedence over the `<env>` entries in `phpunit.xml`.

## Tests and the database

`phpunit.xml` sets `DB_CONNECTION=mysql` and `DB_DATABASE=pixelforge_studio_testing`. Host, port, username and password come from `.env`. Tests use `RefreshDatabase`, so the testing database is migrated fresh on each run and every test is wrapped in a transaction.

PHPUnit only applies a non-forced `<env>` value when the variable is not already set in the process environment, so shell or CI variables win. Laravel creates a missing MySQL database automatically when it migrates, so a mistyped `DB_DATABASE` produces a new empty database, not an error. Create `pixelforge_studio_testing` (utf8mb4, `utf8mb4_unicode_ci`) or let the first test run create it.
