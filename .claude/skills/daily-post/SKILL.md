---
name: daily-post
description: Drafts the weekday "Post to Jako13 shop social" and "Post to personal social" posts so Jacob only taps and posts. Run by the morning sweep on weekdays, or when Jacob says "draft my posts".
---
Public-facing: draft cards only, FULL text exactly as it would go out. Never post, schedule or upload. Never above `draft`, never promotable. Skip on weekends, if `runs/log` already has a `daily-post` item today, or if today has no open "Post to …" task (the old app's habits make them on weekdays).

1. **Yesterday's leftovers.** Open `draft` cards with `apply.daily_post` dated before today and no tap → status "done", note "expired". Never pile up post cards.
2. **Shop post** (if today has an open "Post to Jako13 shop social" task): pick ONE product from the Jako13 store (Zapier read exactly as `store-pulse` step 1, `products.json` fields id,title,handle,images,variants,status, published only). Prefer: new in the last 30 days, then this week's top seller (from `areas/stores.numbers`), then anything not featured in the last 14 days (check `areas/stores.log` lines "posted: <product>"). Write: platform (Instagram + Facebook, TikTok if it suits a video), a caption in Jacob's voice (short, hype but real, drift-culture, one call to action to the store link, 3-6 hashtags), and the image URL to use. Never invent a discount, price, stock level or drop date; only what the store shows.
   Card in `stores`: kind `draft`, title "Shop post: <product>", ask "Post this today?", why "Daily shop post.", body = the FULL caption + image URL + product link, `apply` = {daily_post:"shop", task_id:<that task's id>}.
3. **Personal post** (if today has an open "Post to personal social" task): one idea from what really happened recently: `areas/brand.log` and `areas/drift.log` from the last 7 days (an event he announced, a video, a stream, the G35, a hockey weekend only if he has posted family before per brand knowledge). Draft caption + what photo/clip to use. No invented facts. Card in `brand`, title "Personal post: <topic>", ask "Post this today?", same `apply` shape with "personal".
4. When the sweep sees one of these approved, it completes `apply.task_id` (tasks are `act`) and appends "posted: <product or topic>" to that area `log`. Skipped → leave the task; the old app rolls it.
5. Prepend `runs/log` `{job:"daily-post", note:"2 drafted"}`.
