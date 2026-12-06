# When to ping Jacob
The sweep's push notification fires when a run reports something noteworthy. So the run's FINAL reply decides it:
- Reply exactly `Nothing new.` (no push wanted) unless at least one is true: a new card that is time-sensitive today (reply/decision due within 24 h, a customer or client waiting 2+ days, a bill or deadline), or a scheduled run failed.
- Quiet hours 22:00-07:00 New York: always `Nothing new.`
- At most 3 noteworthy replies a day: check today's `runs/log` items with `pinged: true`; mark the log item `pinged: true` when you report something.
- The 7:40 morning sweep may send the numbered "needs you" list (sweep skill) when there is at least one card; it counts as a ping.
- When noteworthy: one line, the most urgent card first, e.g. `2 replies drafted, RTR wants the budget by noon.`
