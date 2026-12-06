---
name: results
description: Result tracking. Logs what Atlas drafted that Jacob approved (posts, emails, product and ad suggestions), checks the later numbers (Shopify, Meta, replies), and turns what worked or didn't into lessons. Logging by the sweep; checking by the weekly review.
---
Table `core_results` (card_id, area, kind, what, metric, baseline, after, check_on, checked_at, verdict better|same|worse|unavailable, lesson).
1. **Log (sweep step 1, every approved card that should move a number):** daily/shop post → metric "orders 3 days" or "product sessions"; repurpose posts → "video views 7 days"; product email / store change → "store revenue 7 days"; ad suggestion → "campaign CPA 7 days"; chase or invoice draft → "paid within 14 days"; reply draft → "got a reply within 5 days". `baseline` = the same metric for the 7 days before (from `areas/stores.numbers`, store-pulse or the ad-watch read), `check_on` = today + the window. If the baseline can't be read: `baseline` null and say UNAVAILABLE in `what`.
2. **Check (weekly review):** rows with `check_on <= today` and `checked_at is null`: read `after` the same way, verdict better / same (±10%) / worse, or unavailable (never guess a number). One plain `lesson` only when 3+ rows of the same kind point the same way ("Product posts with a price in the caption: 3 of 3 better"). Lessons go to that area's `log` (dream/tune pick them up) and one line in the weekly review.
3. Cheap: reuse numbers already in portal docs before calling Shopify/Meta again.
