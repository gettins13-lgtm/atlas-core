# Core config
- Portal artifact slug: `399371a5-2e51-4083-8f8b-2e478476f1ff` (https://claude.ai/artifact/87N7VX9BbZCfcM4jKcs74z)
- Time zone: America/New_York
- Supabase project: `vryynkddxypfsxythtfi`

# Scheduled runs (ids: sweep trig_01Q8kHdh224Sve6AJMj8ssNq, sort trig_01Fg1XnLtUmYGCpGhedohNWe, review trig_019znjH4iotKJy4L4oyCMFUM) (Claude scheduled tasks, fresh session each time, on Jacob's plan)
| name | when (New York) | prompt |
|---|---|---|
| Core: sort dumps | 9:10, 13:10, 15:10, 19:10 | "Run the sort skill." |
| Core: sweep | 7:40, 12:40, 17:40 | pre-check (project notes, taps, new dumps, task-log posts, new mail in 5 h) exits early; 7:40 always runs and writes the brief |
| Core: nightly review | 22:10 | "Run the area-review skill." |
Each run starts by reading CLAUDE.md and runs/config.md. PC-only work stays in Jacob's Claude desktop scheduled tasks on Pendragon.

## Other scheduled tasks
Jacob's own scheduled tasks keep running unchanged and post results to Slack #claude-task-log (C0CGEBU365D). The sweep's `task-log` skill files them into areas; the nightly review's `store-pulse` adds Jako13 store numbers (read-only, Shopify via Zapier connection 0258a10c-1713-8c74-9575-0db0f82d3439 because the Shopify connector points at Lake Erie Speedway). `watches` is written but not scheduled until Jacob switches the originals off.

## Old app overlap (what the old Atlas app still does; Core must not double it)
Change a line to OFF only after Jacob OKs switching the old job off.
| Old app job | Old app status | Core's version |
|---|---|---|
| 5am maintenance: roll overdue | ON | day-start step 1 (idempotent, safe to run too) |
| Auto-plan the day | ON | day-start step 6 waits |
| Waiting-on-reply chase tasks | ON | chasers skips threads with a `waiting` task |
| Spinach recaps → tasks | ON | meetings logs only |
| Package tasks | ON | day-start step 5 brief lines only |
| Evening shutdown push | ON | wrap writes the portal, no push |
