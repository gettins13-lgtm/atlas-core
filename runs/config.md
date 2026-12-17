# Core config
- Portal artifact slug: `399371a5-2e51-4083-8f8b-2e478476f1ff` (https://claude.ai/artifact/87N7VX9BbZCfcM4jKcs74z)
- Time zone: America/New_York
- Supabase project: `vryynkddxypfsxythtfi`

# Scheduled runs (ids: sweep trig_01Q8kHdh224Sve6AJMj8ssNq, sort trig_01RC51W34EoFmD8vyEGkJrpc, review trig_019znjH4iotKJy4L4oyCMFUM, wrap trig_01Pqss5n3cQTPi3DhHJ1bdtn, claude-day trig_014DTwmYcS9dAJdcigcgH461 at 4:52 AM for the previous day) (Claude scheduled tasks, fresh session each time, on Jacob's plan)
| name | when (New York) | prompt |
|---|---|---|
| Core: sort dumps | 9:10, 13:10, 15:10, 19:10 | pre-check portal `dumps` + Supabase `core_inbox` (phone app chat), then the sort skill |
| Core: sweep | 7:40, 12:40, 17:40 | pre-check (project notes, taps, new dumps, task-log posts, new mail in 5 h) exits early; 7:40 always runs and writes the brief |
| Core: evening wrap | 20:40 | wrap skill: done/slipped, food day, tomorrow; one move card |
| Core: nightly review | 22:10 | "Run the area-review skill." (Sundays add weekly-review) |
Inside the sweeps: morning = day-start (+ fuel line), chasers, money (Mon/Thu), orders, trips, family, ad-watch + daily-post (weekdays), brief; evening = meetings, repurpose, prints.
Second-brain upgrades (2026-12-06, from the top second-brain videos): numbered replies (brief `needs` + sort 1c + morning reply), accountability (`nags/list` in brief), no-guessing + `rules/faq.md`, `tune` (monthly, 1st), `dream` (nightly), `advisor` (plan page `plan/main`, Jacob fills it), `focus` (quarterly levels + RAG), `people` (evening sweep; core_people_log), `results` (core_results; logged by sweep, checked weekly), usage meter fields in runs/log.
Chore agents (2026-12-06): orders (pick list, late orders, restocks), trips (trip packet, missing bookings, pack list, receipts after), family (hockey/school mail → tasks, clashes), ad-watch (client Meta accounts, read-only, Monday summaries; map in runs/ad-accounts.md), daily-post (drafts the weekday shop + personal posts), prints (3D Prints queue, model links and settings).
Each run starts by reading CLAUDE.md and runs/config.md. PC-only work stays in Jacob's Claude desktop scheduled tasks on Pendragon.

## Other scheduled tasks
Jacob's own scheduled tasks keep running unchanged and post results to Slack #claude-task-log (C0CGEBU365D). The sweep's `task-log` skill files them into areas; the nightly review's `store-pulse` adds Jako13 store numbers (read-only, Shopify via Zapier connection 0258a10c-1713-8c74-9575-0db0f82d3439 because the Shopify connector points at Lake Erie Speedway). `watches` is written but not scheduled until Jacob switches the originals off.

## Old app overlap (what the old Atlas app still does; Core must not double it)
Change a line to OFF only after Jacob OKs switching the old job off. Switches: atlas-pa settings `tick_jobs_off` (JSON array, names in docs/claude/tick-ops.md there); remove a name to turn a job back on.
| Old app job | Old app status | Core's version |
|---|---|---|
| 5am maintenance: roll overdue | ON | day-start step 1 (idempotent, safe to run too) |
| Auto-plan the day | ON | day-start step 6 waits |
| Waiting-on-reply chase tasks | ON | chasers skips threads with a `waiting` task |
| Spinach recaps → tasks | ON | meetings logs only |
| Package tasks | ON | day-start step 5 brief lines only |
| Trips: away days + leave alarm | ON | trips skill makes packets, missing-booking tasks and pack lists only |
| Post to … social habits | ON | daily-post drafts the content; approving completes that day's habit task |
| Evening shutdown push | ON | wrap writes the portal, no push |
| Health coach (API, Sonnet) | ON | fuel writes the brief line + weekly trend only |
| Renewals list | ON (empty) | money skips bills with an open "renew" task |
| 4 watch jobs (API trial copies) | OFF 12-07 (Jacob's card) | watches (deals) off until Jacob OKs the card |
| Prep brief push before meetings (API) | ON again 12-17 (Core paused; off again when Core resumes) | prep skill: morning + 12:40 sweeps, briefs in today/brief.prep |
| Foresight 14-day look-ahead (API) | ON again 12-17 (Core paused; off again when Core resumes) | lookahead skill: nightly review Sun + Wed |
| Clarity: nightly task retitles (API) | ON again 12-17 (Core paused; off again when Core resumes) | clarity skill: every nightly review |
| Inbound asks from mail (API, every 15 min) | ON again 12-17 (Core paused; off again when Core resumes) | sweep step 4 (3x a day) |
| Owed replies + chase drafts + promises (API) | ON again 12-17 (Core paused; off again when Core resumes) | chasers (morning sweep) |
| Deep reap + reaper (API, nightly) | ON again 12-17 (Core paused) | closeout (every sweep) |
| Area agents + lab idea scores (API, daily) | ON again 12-17 (Core paused; off again when Core resumes) | area-review nightly + idea-check in sort |
| Learn v1/v2 profile (API, daily) | ON again 12-17 (Core paused; off again when Core resumes) | dream + area knowledge (nightly review) |
| Weekly review (API, Sun) | ON again 12-17 (Core paused; off again when Core resumes) | weekly-review (Sun nightly review) |
| Morning brief narration (API, on open) | ON | brief skill writes today/brief |
| Adoption coach line in push (API) | ON again 12-17 (Core paused; off again when Core resumes) | none: drop, Core has no equivalent need |
