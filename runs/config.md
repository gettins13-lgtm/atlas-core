# Core config
- Portal artifact slug: `399371a5-2e51-4083-8f8b-2e478476f1ff` (https://claude.ai/artifact/87N7VX9BbZCfcM4jKcs74z)
- Time zone: America/New_York
- Supabase project: `vryynkddxypfsxythtfi`

# Scheduled runs (ids: sweep trig_013ubGLS27CqyWuTeg16B7gu, sort trig_0186FnQ3crEQ5xFbKJ7YsW6h, review trig_01APzayy9MmBq6hHbecZAXum) (Claude scheduled tasks, fresh session each time, on Jacob's plan)
| name | when (New York) | prompt |
|---|---|---|
| Core: sort dumps | 9:10, 13:10, 15:10, 19:10 | "Run the sort skill." |
| Core: sweep | 7:40, 12:40, 17:40 | pre-check (project notes, taps, new dumps, task-log posts, new mail in 5 h) exits early; 7:40 always runs and writes the brief |
| Core: nightly review | 22:10 | "Run the area-review skill." |
Each run starts by reading CLAUDE.md and runs/config.md. PC-only work stays in Jacob's Claude desktop scheduled tasks on Pendragon.

## Other scheduled tasks
Jacob's own scheduled tasks keep running unchanged and post results to Slack #claude-task-log (C0CGEBU365D). The sweep's `task-log` skill files them into areas; the nightly review's `store-pulse` adds Jako13 store numbers (read-only, Shopify via Zapier connection 0258a10c-1713-8c74-9575-0db0f82d3439 because the Shopify connector points at Lake Erie Speedway). `watches` is written but not scheduled until Jacob switches the originals off.
