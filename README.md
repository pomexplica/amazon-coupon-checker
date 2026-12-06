# Amazon Coupon Code & Promo Code Checker (amazon.com.br)

Amazon coupon code checker and finder for amazon.com.br: is the promo code accepted, restricted or invalid? Checked live in the Amazon checkout coupon box. Finds codes when you send none and keeps a history of every code. Cupom Amazon. $0.01 per code.

**[Run it on Apify](https://apify.com/pomlabs/amazon-coupon-checker?utm_source=github&utm_medium=readme&utm_campaign=amazon-coupon-checker)**: no install, free credit on a new Apify account.

**Does this Amazon coupon code actually work?** This Amazon promo code checker (coupon validator) takes your list of codes and applies each one **live in the coupon box of the amazon.com.br checkout**, then tells you whether Amazon accepts it, restricts it or rejects it. Coupon sites list many codes that are dead or only work for some customers.

- **Live answer from Amazon**, with the exact store message.
- **No codes? It finds them:** leave `codes` empty and it collects candidate codes from Amazon product pages, public coupon sites and its own history, then checks them.
- **History for every code:** how many times it was checked, when it first and last worked and when it stopped.
- **$0.01 per code checked.** Errors are not charged.
- **No Amazon account or cookies needed from you.**

## What the status means

| `status` | Meaning |
|---|---|
| `valid` | Amazon accepted the code on our test order |
| `exists_not_applicable` | Amazon knows the code, but it does not apply to our test order (books). The code is restricted: some products, new customers, app orders, a payment card or a membership |
| `invalid` | Amazon rejected the code as invalid (it does not exist, expired or can no longer be used) |
| `error`, `rate_limited`, `service_unavailable`, `validator_offline`, `invalid_input` | No answer for this code. **Never charged** |

The test order contains books and belongs to an existing customer account, so codes limited to other categories or to first purchases show as `exists_not_applicable`, not as `valid`.

## Input

```json
{ "codes": ["RECORD10OFF", "PORTO15OFF", "NAOEXISTE123"] }
```

Find codes without sending any:

```json
{ "codes": [], "maxCodes": 10 }
```

`maxCacheAgeHours` accepts an answer Amazon gave within that many hours, returned at once (`cached: true`). Default: 0 (live) for your codes, 6 for found codes.

## Output (example)

```json
{
  "code": "PORTO15OFF",
  "store": "amazon",
  "status": "exists_not_applicable",
  "valid": null,
  "message": "Code exists but does not apply to the test item (category or product restriction)",
  "storeMessage": "O cupom de desconto inserido não pode ser aplicado à esta compra.",
  "checkedAt": "2026-12-04T04:10:39Z",
  "history": { "checks": 3, "validChecks": 0, "lastStatus": "exists_not_applicable" }
}
```

## Use it from your tools

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~amazon-coupon-checker/run-sync-get-dataset-items?token=<APIFY_TOKEN>" \
  -H "Content-Type: application/json" -d '{"codes": ["RECORD10OFF", "NAOEXISTE123"]}'
```

**AI agents (MCP):** `https://mcp.apify.com?tools=pomlabs/amazon-coupon-checker`. Schedules, webhooks, Make, Zapier and n8n work through Apify integrations.

## Speed, limits and price

About 5 seconds per code, one after another; up to 40 codes per hour and 250 per day, shared. Larger lists wait inside the run. **$0.01 per code with a definite answer** (`valid`, `invalid`, `exists_not_applicable`).

## Other stores

Mercado Livre codes: use our Mercado Livre coupon checker. Need another Amazon site or store? Email us.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~amazon-coupon-checker/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"codes": ["NAOEXISTE123"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/amazon-coupon-checker").call(run_input={"codes": ["NAOEXISTE123"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add amazon-coupon-checker "https://mcp.apify.com?tools=pomlabs/amazon-coupon-checker" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=amazon-coupon-checker)
