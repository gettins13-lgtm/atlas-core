# FAQ (the only facts client and customer drafts may state)
Rule (CLAUDE.md "No guessing"): a draft to a client or customer uses only facts from the thread itself, this file, and the live answers in portal docs `faq/{area}`. Anything else is `[UNAVAILABLE: <what>]` and the card asks Jacob.
How it grows: when Jacob fills an UNAVAILABLE gap (card Reply or edit), the sweep appends `{q, a, at}` to `faq/{area}` in the portal. The dream pass merges duplicates. A coding session copies settled answers here.
Voice (all areas): short, direct, friendly, no filler, no exclamation stacks, signs off "Jacob".

## stores (Jako13 Store customers)
- Shipping time, carrier, returns, exchanges, sizing: UNAVAILABLE until Jacob answers or the store's own policy pages are read (Zapier Shopify read `policies.json`, read-only); quote the policy text, don't paraphrase it into promises.
- Order status: only what the order shows (fulfilled / tracking number). Never promise a ship date.

## clients (ZZX Digital clients)
- Rates, scope, timelines, ad results: only from that client's own thread, signed quote or the ad-watch read. Never compare one client to another (rules/scope.md).

## drift (organisers, Drift Games)
- Day rate, travel terms, invoice details: only from past invoices in the money ledger or the thread.

## brand (collabs, sponsors)
- Rates and availability: UNAVAILABLE by default; route big asks through the `advisor` skill.
