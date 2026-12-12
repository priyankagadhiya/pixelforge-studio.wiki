# Generate UI

The page where a signed-in user writes a prompt, watches the generation, and sees the result and its charge.

## Routes

| Route | Name | Purpose |
| --- | --- | --- |
| `GET /generate` | `generations.create` | The page (Inertia component `Generate`) |
| `GET /generations/{generation}/image` | `generations.image` | The result image, owner only |
| `POST /generations` | `generations.store` | Submit (`throttle:generations`, 10/min per user). See [Submit flow](Submit-flow) |

All three sit in the `auth` group (email verification is off). The sidebar has a "Generate" link.

## Page props

- `options`: sizes, qualities, defaults and limits, read from the enums and from constants on `StoreGenerationRequest` (`PROMPT_MAX_LENGTH`, `REFERENCE_IMAGES_MAX`, `REFERENCE_IMAGE_MAX_LENGTH`). The validation rules use the same constants, so the client hints (maxlength, up to 4 reference rows, character counter) cannot drift from the server.
- `generation`: the generation named by `?generation=<id>`, or `null` (no id, an unknown id, or someone else's, with no visible difference). It is a closure prop, so a partial reload of `generation` builds nothing else.
- `credit`: the user's balance, available credit and per-choice estimates (see [Billing](Billing)).

`GenerationResource` is the field whitelist for `generation`:

`id, status, prompt, size, quality, image_url, charge, failure_code, failure_message`

- `image_url` is the app's own `generations.image` route (never the Pixelforge link), and only when the generation succeeded and either `image_path` is set or `Generation::usableImageUrl()` returns a link (unexpired, https, host allowed). Otherwise it is `null` and the card shows a placeholder.
- `charge` is `Money::format()` of the customer charge (for example `$0.062875`), only for succeeded generations. The browser never sees nanodollars or a float. If a succeeded generation has no charge yet (pricing failed or not charged), it is `null` and the card says "Charge pending", never `$0.00` or "free".
- `failure_code` is one of a known list, and anything else becomes `generation_failed`. `failure_message` is friendly wording chosen from the code. The stored `failure_message` can quote the provider and is never sent.
- Provider cost, markup, usage, rates, the idempotency key and Pixelforge ids are never sent.

## Submit and status flow

1. The form posts to `generations.store`. Blank `reference_images` rows are dropped, and an empty list is not sent.
2. The controller flashes `generation: {id, status}` and redirects back. The page's `onFlash` handler reloads with `?generation=<id>` and `only: ['generation']`.
3. While the status is `queued` or `processing`, `usePoll(3000)` reloads only `generation`. Polling starts on an active status and stops on `succeeded` or `failed`. A page opened with `?generation=<id>` of an active generation polls too.
4. Succeeded shows the image and `Charged: $…`. Failed shows the friendly message and "You were not charged."

## Errors

- Validation errors show under each field, including `reference_images.N`.
- A 429 from `throttle:generations` is handled in `onHttpException`: the Laravel error page is suppressed and a message, "Too many requests. Please try again in N seconds.", counts down from the `Retry-After` header (60 s if it is missing). The submit button is disabled until it reaches zero.
- If the estimate is above the user's available credit, the button is disabled with a "Not enough credit" message and a Buy credits link. The server check at submit is the real gate.

## Image route

`GenerationPolicy::view` allows only the owner (403 otherwise, 404 for an unknown id).

1. `image_path` set: the image is streamed from `filesystems.generation_image_disk` (private) with `Content-Type: image/png`, `Cache-Control: private, max-age=3600` and `X-Content-Type-Options: nosniff`. A file missing from the disk gives 404.
2. `image_path` null: the route redirects to `image_url` (`Cache-Control: private, no-store`, `nosniff`) only while `image_url_expires_at` is in the future and the link passes `App\Support\ImageHosts::permits()` (https, no credentials, host in `services.pixelforge.image_hosts`, or the `base_url` host when that list is empty). The copy job uses the same check.
3. Otherwise 404 (an off-list host counts as missing).

## Frontend files

- `resources/js/pages/Generate.vue`: form, throttle message, polling.
- `resources/js/components/GenerationStatusCard.vue`: status badge, image or placeholder, charge or failure text.
- `resources/js/components/ReferenceImagesField.vue`: up to N URL rows.
- `resources/js/types/generation.ts`: `Generation`, `GenerateOptions`.
- The Wayfinder route files are generated and git-ignored; `npm run build` produces them.
