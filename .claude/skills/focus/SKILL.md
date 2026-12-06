---
name: focus
description: Quarterly focus. Each area is a main quest, side quest or maintenance for 90 days; maintenance areas get a weekly keep-alive list and every area gets red/amber/green. Run by the nightly review (status nightly, keep-alive on Sundays, the quarter proposal when it ends), or when Jacob says "set my focus".
---
State in each `areas/{slug}` field `focus` `{level: main|side|maintenance, since, until, why, keepalive:[...], rag: green|amber|red, rag_why}`.
1. **Setting the quarter** (no `focus` on any area, or `until` has passed): propose ONE `decide` card in `personal`, title "Next 90 days: focus", ask "Use this split?", why one line, body = each area with the proposed level and one reason, from the last 90 days of tasks/cards/money per area and `plan/main` goals if he has filled it (max 1 main quest, 1-2 side quests, rest maintenance). `apply` = `{focus:{slug:level,...}, until:<date +90d>}`. The levels are his call: never set them without the approved card; his Reply changes them.
2. **Keep-alive (Sundays)** for each maintenance area: the 2-4 smallest things that stop it decaying (e.g. personal: "pay bills, 1 call to Mom"; stores: "ship orders within 2 days, 1 product post"), from the area's knowledge and its recurring tasks. Write `focus.keepalive`; make sure each has a dated task this week (create if missing, `source='core'`, P3).
3. **Status (nightly):** green = on track; amber = one warning (a main/side area with nothing done in 5 days, a maintenance keep-alive item 3+ days late, 3+ overdue tasks); red = two warnings or a money/client deadline missed. Write `focus.rag` + one-line `rag_why`. Main quest red → put it first in tomorrow's brief `top`.
4. The weekly review leads its area lines with the level and colour.
