---
name: repurpose
description: Content repurposing agent. When a Jako13 / Jacob Gettins video goes live, drafts the posts around it (Shorts hooks, Discord, Instagram/Facebook, X, YouTube community, store email blurb) on ONE card for Jacob to approve. Run by the evening sweep, or when Jacob says "repurpose <video>".
---
Public-facing: everything here is a draft on a card with the FULL text exactly as it would go out. Never post, schedule, upload or send. Never above `draft`, never promotable (CLAUDE.md hard rule).

1. **Find newly finished videos** (since the last `repurpose` item in `runs/log`, first run: 7 days):
   - `core_handoff` rows `direction='to_atlas'` from the YouTube project with kind `deliverable` or a title saying published/live/uploaded.
   - #claude-task-log posts the `task-log` skill already filed into `areas/brand.log` that mention a new upload.
   - Dumps sorted to brand that contain a youtube.com / youtu.be link with "up", "live" or "posted".
   Skip any video that already has a repurpose card (open or done) in the last 30 days. Max 2 videos per run.
2. **Get the substance:** the handoff body, the video title and description (WebFetch the watch page; read-only), and any script/fact-bank notes the YouTube project put in its handoff. Do not invent facts, specs, prices or quotes: only use what those sources say.
3. **Draft, in Jacob's voice** (casual, car-guy, first person, no hashtags walls, no emojis spam; match past posts quoted in `areas/brand.knowledge` if any):
   - 3 Shorts ideas: timestamp or moment, hook line (≤10 words), on-screen text.
   - Discord announcement (≤60 words, with the link).
   - Instagram/Facebook caption (≤80 words, 3-5 tags).
   - X post (≤240 chars).
   - YouTube community post (≤50 words, a question to drive comments).
   - Store tie-in: only if the video features a Jako13 product → a 2-line email/Klaviyo blurb; otherwise leave it out.
4. **One `draft` card, area brand:** title "Posts for <short video name>", ask "OK these drafts?", why "Video went live <day>." `body` holds every draft in full, labelled by platform. If Jacob approves, the next run sends them to the YouTube project as a `to_project` `core_handoff` row (kind deliverable, public true) so that project (or Jacob) posts them; Core itself never posts. A Reply note → redo the named pieces and reopen.
5. Log one line in `areas/brand.log`; prepend `runs/log` `{job:"repurpose", note:"1 video, 1 card"}`.
