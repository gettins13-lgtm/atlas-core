---
name: sweep
description: Background check-in. Act on approved cards, read new mail and the calendar, and leave drafted cards for Jacob. Run by the "Core: sweep" schedules or when Jacob says "sweep".
---
Keep this run lean. Read `rules/autonomy.md`, `rules/notify.md`. Check each area's `autonomy` before acting: at `act` do it and append to the area `log` with no card; at `draft` make a card; at `tell` an FYI card. Order:
0. Add the `sweep` item to portal `runs/now` (CLAUDE.md); remove it after step 7.
1. **Act on Jacob's taps.** `db_query` cards where status in ["approved","skipped","note","did","denied"] (limit 50).
   - denied ("Won't do": a firm no, Jacob 2026-12-07) → do NOT act; complete any linked task with `completed_via='wont-do'` (never delete), drop it from `nags/list`, and never re-raise the same thing (same task, person+ask, or idea) as a new card or nag. Append "won't do: <title>" to the area `log`; for `kind: idea` also add a dated one-liner "rejected idea: <title>" to the area `knowledge` so idea-check and the area agent learn from it. Then status "done".
   - did ("Already done": he did it himself) → do NOT act or send anything; complete any linked task (`apply.task_id`, or an open task matching the card), delete nothing (an unsent mail draft stays in his mailbox), add a `core_results` row only if it was a draft he sent, append "done by Jacob: <title>" to the area `log`, then status "done".
   - approved + `apply` → do it (Supabase task insert/update, reschedule, complete; save a mail draft if it is not saved yet). Then status "done".
   - approved draft cards: the draft is already in his mailbox; mark "done" (he sends it himself).
   - approved `apply.override` (tune) → append to portal `tuning/overrides`; `apply.knowledge_add` (dream) → add the line to that area's `knowledge`; `apply.focus` → write each area's `focus.level`, `since`, `until`; skipped tune cards → `tuning/overrides.vetoed`.
   - every approved card that should move a number (posts, product/store/ad suggestions, chase/invoice/reply drafts) → insert a `core_results` row per the `results` skill step 1.
   - approved `apply.daily_post` cards: he posts it himself; complete `apply.task_id` and append "posted: <product/topic>" to that area `log`, then "done".
   - status "note" (his Reply): read `note` with the card's `replies` thread. It can be an answer ("yes, Tuesday"), a change ("make it shorter"), a question ("what did he ask?"), or a different action ("just make it a task for Monday", "forward this to Kyle"). Do what it asks within the hard rules (never send/post/pay/delete: a different outbound action becomes a new draft; public-facing still shows full content). Then append ONE reply `{at, by:"atlas", text}` to `replies` saying in a few plain words what you did or the answer ("Moved it to Monday as a task."), clear `note`, and set status "done" if nothing is left for him, else "open" with title/ask updated.
   - skipped → status "done" and add one line to that area's knowledge if it teaches a preference ("skips FYI cards about X").
2. **Project notes**: `select * from core_handoff where direction='to_atlas' and status='new' order by at limit 30`. For each: `need` → a card in its area (kind `decide`, or `draft` if `public`; public cards show the FULL body exactly as it would go out); `deliverable` → append to the area `log` and, if it needs a home, file a task; `status` → append to the area `log` only. Then set status 'seen'. When an approved card or a sorted dump produces something a project should pick up (an approved video idea, a brief, an answer), insert a `to_project` row for that project (match by area; ask in a `decide` card if unsure which project).
2b. **Other scheduled tasks**: run the `task-log` skill (one Slack read, files each task's result into its area).
3. **Sorting**: if any `dumps` have status "new", run the `sort` skill.
4. **Mail since the last sweep** (time from `runs/log`, fallback 12 h). Use the `reader` subagent to list threads in Gmail and Outlook that need Jacob: a real person asking for something, a deadline, a bill, a delivery problem. Skip newsletters, receipts, notifications, marketing.
   For each (max 8): pick the area, draft a reply in Jacob's voice (short, direct, friendly, no filler, signs off "Jacob"), save it as a draft in the same mailbox, and write a `draft` card (simple-card rule in CLAUDE.md): title "Reply to <first name>, drafted", ask "Send this reply?", why = what they want in a few words, body = any detail, `draft.where` = gmail|outlook, `link` if the connector gives one.
   Thanks/OK-only mail: no card. Something Jacob must do but not reply to: create a task instead of a card.
5. **Calendar next 36 h** (Outlook + Google 16): meeting prep is the `prep` skill's job (no prep cards here). Conflicts or a task inside an away window → `decide` card.
5b. **Auto check-off**: run the `closeout` skill (tasks and draft cards he has already done, from sent-mail evidence).
6. Open cards older than 3 days with no tap: drop FYIs, keep the rest. Cap ~12 open.
7. Prepend `runs/log` item: `{at, job:"sweep", note:"2 applied, 3 drafts, 1 fyi", ok:true}`.
8. Final reply per `rules/notify.md` (usually `Nothing new.`).
Morning run only (first run of the day, before 10:00 New York): run `day-start` and `chasers` first (and `money` on Mondays and Thursdays), then `prep` (today's meetings), then the chore agents `orders`, `trips`, `family`, and on weekdays `ad-watch` and `daily-post` (each skips itself when it has nothing to do), then finish with the `brief` skill (feed it their lines).
Midday run (12:40): also run `prep` for meetings after 13:00.
Evening run (17:40): also run `meetings`, `repurpose`, `prints` and `people`.
Morning run final reply: if `today/brief.needs` has items, the reply (it reaches his phone) is the numbered list, one line each, "1 Reply to Walker? 2 Cruise $1,790? 3 ...", then "Answer like: 1 do, 2 skip." This counts as one of the day's pings (`rules/notify.md`).
