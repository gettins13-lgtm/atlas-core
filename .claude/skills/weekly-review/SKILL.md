---
name: weekly-review
description: Sunday weekly review across all areas: what got done, what slipped, money, health, store and channel numbers, and the 3 things that matter next week. Run by the nightly review on Sundays, or when Jacob says "weekly review".
---
Runs once a week (skip if `runs/log` has a `weekly` item in the last 6 days). Cheap: SQL + portal db, no inbox reading beyond what the area agents already saw tonight.

1. **Gather (one pass each):**
   - Tasks: completed in the last 7 days per area (`tasks.completed_at`, map project → area per CLAUDE.md table), still overdue per area, P1s open.
   - Cards: approved / skipped / still open this week (portal `cards`).
   - Areas: each `areas/{slug}.log` entries from the last 7 days.
   - Money: `money/ledger` (paid this week, still owed, bills due next 14 days).
   - Health: run `fuel` weekly trend.
   - Stores: `areas/stores.numbers` (week revenue, orders, pace vs month target).
   - Brand: task-log lines for YouTube/Discord this week, repurpose cards.
   - Next 7 days of calendar (Outlook + Google 16): travel, events, big meetings.
1b. **Results:** run the `results` skill step 2 (check rows that are due; lessons). **Focus:** each area line starts with its level and colour ("Main quest, green: ...").
2. **Write** portal doc `week/review` `{week: <Monday date>, wins:[...], slipped:[...], areas:{slug: one line}, money: line, health:[3 lines], next:[3 items], at}`. Wins and slipped max 5 each, plain words.
3. **Next week's 3:** pick the 3 things that matter most next week (deadlines, money, clients waiting, travel prep). For each, make sure a task exists with a date (create if missing, `source='core'`).
4. **One `fyi` card, area personal:** title "Your week in review", ask "Just so you know.", why "<N> done, <M> slipped.", `body` = the full review. Plus at most one `decide` card for the worst slip ("Drop or reschedule <thing>?") with `apply` holding the new date.
5. Prepend `runs/log` `{job:"weekly", note:"38 done, 6 slipped, 3 set for next week"}`.
