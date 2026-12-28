---
name: decodo-price-monitoring
description: >-
  Track and compare product prices across Amazon, Walmart, Target, and Google Shopping with
  Decodo — check a current price, find the cheapest seller, or watch a product for price drops
  over time. A workflow on top of the Decodo CLI, which handles JS rendering, anti-bot, and
  geo/currency. Reach for this when the user wants to monitor or compare prices, detect a
  discount or price drop, or build a price-tracking log — instead of scraping retail pages by
  hand with curl, requests, or Playwright.
license: MIT
---

# Price monitoring with Decodo

A workflow for pricing tasks, built on the Decodo CLI: get a current price, compare across
retailers, and track prices over time to catch drops. It assumes the `decodo` CLI is set up —
for installation/auth, see the **decodo-web-scraping** skill.

## When to use

- "What does product X cost right now?"
- "Compare the price of X across retailers / find the cheapest."
- "Tell me if X drops below $Y" / "track this price over time."
- Building a price log, deal alert, or competitive pricing report.

## Prerequisites

This builds on the `decodo` CLI. Quick check:

```bash
decodo whoami    # or: npx -y @decodo/cli whoami
```

If it isn't installed or authenticated, set it up first via the **decodo-web-scraping** skill
(`npx @decodo/cli`, then `DECODO_AUTH_TOKEN` / `decodo setup --token`). Everything below assumes
the CLI works.

## A missing price is a failed read, not a free data point

Retailer pages are the most heavily defended on the web, so a price check fails more often than
a normal scrape. **A missing `price` does not mean the item is out of stock** — an empty page, a
block page or a CAPTCHA omits it the same way.

Treat a missing price as a failed read and handle it before it reaches your log:

1. **Check the content, not the exit code.** A block page or cookie wall can still exit `0`.
   If `price` is absent, the read failed until you have confirmed otherwise on the page itself.
2. **Retry** following the rules in the **decodo-web-scraping** skill (render JavaScript, then
   add a country, then one plain retry). The dedicated templates (`amazon-pricing`,
   `walmart-product`, …) already use the premium pool and their own unblocking, so retry the
   same target rather than switching to a generic scrape. Flags vary per target — check
   `decodo <target> --help`.
3. **Never append a missing price to the log.** Skip the entry or record the failure separately.
   A `null` in the time series is worse than a gap: in `jq`, `null` compares below every number,
   so a single failed read will fire a false "price drop" alert (see step 4).

Only after a read genuinely succeeds and the product page shows no price should you treat it as
out of stock.

## Pricing targets

| Need | Targets |
| --- | --- |
| Price for a known product (ID/URL) | `amazon-pricing` / `amazon-product` (ASIN), `walmart-product`, `target-product`, or generic `ecommerce` by URL |
| Find the product first (keyword) | `amazon-search`, `walmart-search`, `target-search` |
| Compare many sellers in one call | `google-shopping-search` |

Run `decodo targets` for the full list and `decodo <target> --help` for flags — note `--parse`
(structured JSON), `--geo` (storefront/locale), and `--currency` (Amazon).

## 1. Get a current price

Use a parse-enabled target with `--parse`. Price field paths are target-specific — inspect with
`jq 'keys'` if unsure. Verified examples:

```bash
# Amazon by ASIN — price lives at .results.pricing[].price
decodo amazon-pricing B09H74FXNW --parse | jq -r '.results.pricing[].price'

# Cross-retailer via Google Shopping — sellers + prices under .results.results.organic[]
decodo google-shopping-search "logitech mx master 3s" --parse \
  | jq -r '.results.results.organic[] | "\(.price_str)\t\(.title)"'
```

## 2. Find the cheapest seller

Show the lowest listings with merchant + title and **let the user/agent judge** — don't blindly
take the global minimum. Google Shopping results mix in accessories (skins, cases, grips), used
items, and variants, so the cheapest row is often *not* the product (e.g. an $18.99 "Skins &
Wraps" outranking the $36 mouse).

```bash
decodo google-shopping-search "logitech mx master 3s" --parse \
  | jq -r '[.results.results.organic[]] | sort_by(.price) | .[0:5][]
           | "\(.price_str)\t\(.merchant.name)\t\(.title)"'
```

To narrow to the actual product, filter out accessory titles first:

```bash
  ... | jq -r '[.results.results.organic[]
       | select(.title | test("skin|wrap|case|cover|grip|protector"; "i") | not)]
       | sort_by(.price) | .[0] | "\(.price_str) — \(.merchant.name)"'
```

## 3. Record a price over time (NDJSON log)

Append one timestamped line per check; the file becomes your time series.

```bash
ts=$(date -u +%Y-%m-%dT%H:%M:%SZ)
sku=B09H74FXNW
price=$(decodo amazon-pricing "$sku" --parse | jq -r '.results.pricing[0].price // empty')

if [ -z "$price" ]; then
  # Failed read, not a price of zero: keep it out of the series and retry instead.
  printf '%s  no price for %s — read failed, nothing appended\n' "$ts" "$sku" >&2
  exit 1
fi

printf '{"ts":"%s","sku":"%s","price":%s}\n' "$ts" "$sku" "$price" >> prices.ndjson
```

`// empty` here makes the failure visible (an empty string you can test) instead of writing the
string `null` into the log. Without the guard a failed read appends `"price":` — invalid JSON
that breaks every later `jq` pass over the file.

## 4. Detect a drop

Compare the two most recent records:

```bash
tail -2 prices.ndjson | jq -s '
  if length < 2 then "not enough history"
  elif (.[0].price | type) != "number" or (.[1].price | type) != "number"
    then "incomplete record — check the log"
  elif .[1].price < .[0].price
    then "DROP \(.[0].price) → \(.[1].price)"
  else "no drop (\(.[1].price))" end'
```

The type check is the safety net for step 3's guard. `null < 5` is **true** in `jq`, so a single
failed read written into the log as `null` would otherwise report a drop to every alert you have
wired up.

Schedule step 3 (e.g. a cron job) to build history; run step 4 after each append to alert.

## Tips & gotchas

- Keep `--geo` (and `--currency` on Amazon) **fixed across runs** so prices stay comparable —
  storefront/locale changes both price and availability.
- `price` is a number; `price_str` keeps the currency symbol (e.g. `$79.99`), `price_old` is the
  pre-discount price when present.
- A missing `price` means the read failed or the item is genuinely unavailable, and you cannot
  tell which from the JSON alone — retry before you record it, and never log it as `null`
  (see **A missing price is a failed read**).
- Exit 5 (rate limited) → lower frequency / back off. Exit 3 (auth) → recheck the token (see
  decodo-web-scraping). Exit codes are listed in that skill.

## Links

- Setup, surfaces, output handling: the **decodo-web-scraping** skill
- Targets & parameters: <https://help.decodo.com/docs/web-scraping-api-targets>
