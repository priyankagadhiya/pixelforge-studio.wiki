# Deployment on Laravel Cloud

The live app runs on Laravel Cloud. The short version is in the [README](https://github.com/priyankagadhiya/pixelforge-studio#deployment-on-laravel-cloud); this page adds the reasons.

## Code changes made for production

- `bootstrap/app.php`: `trustProxies(at: '*')`. Cloud's load balancer is the only way in, so forwarded headers are trusted. This gives HTTPS URLs and the real client IP for the per-IP `pixelforge-webhooks` limit.
- `config/filesystems.php`: the `s3` disk is private. On Cloud, the platform injects `LARAVEL_CLOUD_DISK_CONFIG` and the framework builds the `s3` disk from it, replacing this entry, so the entry only serves local use.
- `league/flysystem-aws-s3-v3` is required for bucket disks.

## Setup

1. **Application.** Create the application from the GitHub repository. Push to deploy is on for `main`.
2. **Database.** A Laravel MySQL 8.4 database. Attaching it injects the `DB_*` variables and `CACHE_STORE`. `SESSION_DRIVER=database` and `QUEUE_CONNECTION=database` are used.
3. **Cache.** No cache resource. The database cache store backs the `cache_locks` table that `onOneServer` and `withoutOverlapping` need.
4. **Bucket.** A private Laravel Object Storage bucket with disk name `s3`. Cloud makes the first disk the default and `FILESYSTEM_DISK` cannot be overridden, so the bucket is the app's default disk. This is harmless: the app always names its disk (`GENERATION_IMAGE_DISK=s3`) and nothing else uses the default disk.
5. **App cluster.** The smallest size, with the **scheduler on** (it runs `schedule:run` every minute) and **scale to zero off**. A sleeping environment can interrupt a running queue job, and queued jobs do not wake it.
6. **Background process.** `php artisan queue:work database --sleep=3`, one process (restarted on deploy). The database queue is used instead of the managed queue, which has no failed-job tooling.
7. **Deployments.**
   - Build: `composer install --no-dev --optimize-autoloader`, `npm ci --audit false`, `npm run build`, `php artisan optimize`
   - Deploy: `php artisan migrate --force`
   - Not used: `queue:restart`, `optimize:clear`, `storage:link`.
8. **Webhook.** Register `https://<cloud domain>/webhooks/pixelforge` as a second endpoint in the Pixelforge dashboard. Use that endpoint's own signing secret as `PIXELFORGE_WEBHOOK_SECRET` on Cloud, not the local one, and redeploy.
9. **Admin.** After the first deploy nobody is an admin: run `php artisan admin:grant <email>` once (see [Admin report](Admin-report)).

## Environment variables

Entered in the dashboard and never committed: `APP_KEY`, `PIXELFORGE_API_KEY`, `PIXELFORGE_WEBHOOK_SECRET`.

| Variable | Value |
| --- | --- |
| `LOG_LEVEL` | `info` |
| `APP_URL` | `https://<cloud domain>` |
| `SESSION_SECURE_COOKIE` | `true` (Cloud only; not in `.env.example`) |
| `SESSION_DRIVER` | `database` |
| `QUEUE_CONNECTION` | `database` |
| `MAIL_MAILER` | `log` |
| `GENERATION_IMAGE_DISK` | `s3` |
| `PIXELFORGE_BASE_URL`, `PIXELFORGE_IMAGE_HOSTS`, `PIXELFORGE_RECONCILE_STALE_MINUTES`, `BILLING_STARTING_BALANCE`, `BILLING_DAILY_PURCHASE_CAP` | real values, as in `.env.example` |
| `BCRYPT_ROUNDS` | `12` |

A key that is present but empty is read as an empty string, not as its default, so every custom key is set to a real value or left out entirely. Values containing `$` must be single-quoted.

Injected by Cloud: `APP_NAME`, `APP_ENV` and `APP_DEBUG`, the `DB_*` variables, `CACHE_STORE` and `SCHEDULE_CACHE_DRIVER` (database), `FILESYSTEM_DISK` and `LARAVEL_CLOUD_DISK_CONFIG` (bucket). No `AWS_*` variables are needed in production. Mail, Redis and Memcached settings are unused.

## Email verification is off

Production has no mail provider, so `Features::emailVerification()` is off in `config/fortify.php` and Fortify registers no verification routes. A new account can use the app straight away. The `email_verified_at` column stays in the table, unused. The next step would be a real mail provider, then turning verification back on.

## Spending limits

Every generation is spent on a real Pixelforge account. This is limited by the demo-credit design: a new account starts with $0.10 and fake top-ups are capped at $0.50 per rolling 24 hours (see [Billing](Billing)).
