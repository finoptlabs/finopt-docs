# Pricing

All prices are in **US dollars (USD)**, per year unless stated otherwise.
The Beta program is free; paid plans start after the Beta.

## Beta and Trial

| Plan | Price | Limits |
|---|---|---|
| Beta (seed users) | Free, 90 days | Server 64 processes / Floating 32 tokens, 30 seed users |
| Trial | Free, 15 days | One machine, one process |

Beta and Trial licenses are issued manually by email and are not renewed
automatically.

## Commercial plans

| Plan | Price (USD / year) | Bound to |
|---|---:|---|
| Server | $1,999 per machine | One server machine |
| Floating | $199 per concurrent process | Customer license server |

### Server

- Licensed per machine; local solver processes on that machine are not
  counted separately.
- Future roadmap (not enabled in 1.0.0b4): up to 32 cloud-borrow
  concurrency units; additional units are listed at **$199 per unit per year**
  for forward planning only. Cloud borrow currently has no scheduled release.

### Floating

- Licensed per concurrent solver process (token).
- One running process consumes one token for the duration of its lease.
- Future roadmap (not enabled in 1.0.0b4): a Floating license may lend at
  most one cloud borrow, occupying one token; no scheduled release yet.
- Tokens are sold individually; Beta licenses are issued with 32.

## What counts as a process

A process is one running solver instance that holds a license or lease.
Short-lived scripts count while they are solving; queued jobs that have not
started do not. Re-running the same script sequentially reuses the same
slot.

## Renewal

- Renewal is manual; there is no automatic charge.
- Renewal keeps the same `license_id` and machine binding.
- Prices are fixed for the purchased term; renewal quotes follow the price
  list in effect at renewal time, in USD.
- Expired licenses stop solving; they do not delete data or results.

## Payment

- Paddle checkout (card)
- PayPal invoice
- Bank transfer (contracted customers)

Invoices: Paddle receipt or commercial invoice for card/PayPal payments;
bank-transfer invoices on request.

Prices exclude taxes and bank fees unless an order or contract says
otherwise. VAT/GST is collected by Paddle as merchant of record where
applicable.

## Refunds

See [REFUND.md](REFUND.md). In short: full refund within 7 days if the
license has not been activated; after activation, case by case.

## Discounts

- Beta participants may receive a founding discount when converting to a
  paid plan; the discount and its deadline are stated in the conversion
  email.
- Academic and non-profit pricing is available on request.

## Notes

- No perpetual license is offered in the 1.0 series.
- Prices may change for new orders; existing paid terms are honored until
  expiry.
- Custom terms, on-premise deployment, and enterprise contracts:
  `license@finoptlabs.com`.
