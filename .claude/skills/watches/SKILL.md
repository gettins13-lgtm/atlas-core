---
name: watches
description: Deals agent (NOT SWITCHED ON YET). Core's own version of Jacob's DR deal, cruise, Canaveral Groves house and Monday post-idea watches, for when he switches the originals off. Until then the task-log skill reads the originals' results instead.
---
Status: the original scheduled tasks (DR All-Inclusive Deal Watch, Cruise Deal Watch, Canaveral Groves House Watch, Jako13 Monday Post Ideas) still run and post to #claude-task-log, and the task-log skill files their results. Running these here as well would pay for the same web work twice, so this skill only runs when Jacob says the originals can go.

When switched on (one daily run ~7:50 New York, Monday adds post ideas), one Sonnet subagent per watch, each following the original task's prompt (kept in `handoff/watch-prompts.md` once copied) with these changes:
- Output goes to the portal, not Slack: a real find → one `fyi` card in `personal` (house, DR, cruise) or a `draft` card in `brand` (post ideas, FULL text, Jacob approves); nothing new → one line in the area `log`.
- "Already told?" checks the area `log` and open/done cards from the last 60 days instead of Slack.
- Real finds only: a price under the watch's target, a new listing that matches, or a drop of 10%+ since the last find. Everything else is a log line, never a card. Vacation ideas (beyond DR) only when Jacob dumps a destination; then add it as a watch line in `areas/personal.knowledge`.
- Read-only on the web; never book, contact, sign up or post.
