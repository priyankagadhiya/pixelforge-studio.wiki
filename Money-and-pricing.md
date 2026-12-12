# Money and pricing

## What the Pixelforge docs say

Source: the pricing section of the [Pixelforge docs](https://pixelforge.promptedit.dev/docs).

- Money is always an exact decimal string in USD, never a float (for example `"0.046125000"`). `cost_usd` in usage reports has nine decimal places and is unrounded.
- Rates are strings in USD per 1M tokens (`GET /v1/pricing`): input text `5.00`, input image `10.00`, output `40.00`, reasoning `12.50`.
- The API never returns a price for a generation, only token usage. The caller computes cost as tokens × rate. Each generation is billed at the rates in its own `rates` object, the ones in force when it was created.
- Costs are exact and never rounded. One token at $1.00 per 1M is $0.000001. The docs suggest integers such as nanodollars.
- Only succeeded generations are billed.
- The docs say nothing about markup or a rounding direction. The 25% markup is this app's own business rule, so its rounding rule is ours too (below).

## `App\Support\Money`

A `final readonly` value object holding a non-negative `int $nanodollars` (1 USD = 1,000,000,000). The range is 0 to `PHP_INT_MAX`, about $9.22 billion.

| Method | Notes |
| --- | --- |
| `Money::fromDecimal('0.169080000')` | String parsing only. Accepts digits with an optional `.` and 1 to 9 decimals. Rejects signs, exponents, separators, whitespace (including a trailing newline), a missing whole part, more than 9 decimals, and values above `PHP_INT_MAX` nanodollars. Throws `InvalidArgumentException`. |
| `Money::ofNanodollars(int)` | Throws `InvalidArgumentException` if negative. |
| `Money::zero()` | |
| `->toDecimal()` | Exact nine-decimal string in the API's format: `"0.169080000"`. |
| `->format()` | Display string: `"$1,234.50"`, `"$0.373875"`, `"$0.000000001"`. Drops trailing zeros, keeps at least 2 decimals, never rounds. |
| `Money::formatSigned(int $nanodollars)` | Static. Same display format for a signed integer, for values that can be negative (margins, differences). |
| `->plus()` / `->minus()` | Return a new instance. `OverflowException` past `PHP_INT_MAX`; `UnderflowException` below zero. |
| `->isZero()`, `->equals()` | |

This is the only decimal-string parser in the app.

## `App\Billing\PriceCalculator`

- `providerCost(TokenUsage, TokenRates): Money` is the Pixelforge cost. It works out Σ tokens × rate (nanodollars per 1M tokens) across the four token types, then divides by 1,000,000 once, so no line is rounded on its own. If the total is not a whole nanodollar it throws `InvalidArgumentException`; that only happens with rates that have more than 3 decimals, which the docs' exact nine-decimal costs rule out. It also throws on negative token counts or malformed rates, and throws `OverflowException` on overflow.
- `markup(Money): Money` is 25% of the cost.
- `charge(Money): Money` is cost + markup, which is what the customer pays.

### Rounding rule

The markup is `ceil(cost × 25 / 100)` in nanodollars. It is computed as `25q + ceil(25r / 100)` where `cost = 100q + r`, so it cannot overflow.

- If the cost is a multiple of 4 nanodollars, the charge is exactly cost × 1.25 with no rounding. Every cost made from the current rates is a multiple of 4.
- Otherwise the markup is rounded **up** to the next whole nanodollar. The customer is never charged less than cost + 25%, and never 1 nanodollar or more above it. A cost of 1 nanodollar is charged 2; a cost of 101 is charged 127 (exact value 126.25).

Why round up: the nanodollar is the smallest unit stored, and rounding up keeps the margin at 25% or more. The most a customer can lose is less than $0.000000001 per charge.

## Worked examples

| Example | Provider cost | Markup | Charge |
| --- | --- | --- | --- |
| Maximum generation (115 text, 1,530 image, 6,450 output, 8,000 reasoning tokens) | `0.373875000` | `0.093468750` | `0.467343750` |
| Usage report day (41 text, 3,300 output, 2,950 reasoning tokens) | `0.169080000` | `0.042270000` | `0.211350000` |

How these are used to charge a generation, and the once-only guarantee: [Billing](Billing).
