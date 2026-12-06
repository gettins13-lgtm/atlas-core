---
name: ad-watch
description: Client ad watch. Weekday check of each client's Meta ad accounts for problems (spend spikes, zero spend, rejected ads, payment failures), and on Mondays a short per-client week summary. Run by the morning sweep on weekdays, or when Jacob says "check the ads".
---
READ-ONLY in Meta: never create, edit, pause, activate, boost, duplicate or change budgets or payment. Client firewall (rules/scope.md): one client per card, one client per bundle; never put one client's numbers on another's card or in personal/brand. Skip if `runs/log` already has an `ad-watch` item today, and on weekends.
Not covered here: Jako13's own account 1344898484092653 (store-pulse and Jacob's "Jako13 Ad Guard" task watch it).

1. **Account map** in `runs/ad-accounts.md` (account id → client area slug / client name / report: yes|no). If the file has no rows yet: `ads_get_ad_accounts`, match names to the clients in CLAUDE.md (LES, RTR, Ecumaster/WHP, Tuff Tile/McNally, CM Wheels, Boost Factory, Gorst, Strom, RayState, Fass, Drift Games → drift, ZZX's own → zzx), write the matches to the file in the return (the sweep's commit is not needed: the portal doc `areas/clients` field `ad_accounts` holds the live copy), and put the unmatched ones in ONE `decide` card in `zzx` "3 ad accounts unmatched", ask "Which client is each?".
2. **Daily check per mapped account** (active ones only; skip accounts with no spend in 30 days): `ads_get_ad_entities` level campaign, effective_status ACTIVE, fields [name, amount_spent, daily_budget, effective_status], date_preset yesterday, then last_7d for the average. Also check `ads_get_errors` / account status. Flag:
   - yesterday's spend > 2× the 7-day daily average, or > its budget by 20%+
   - an ACTIVE campaign with $0 spend yesterday (stuck, billing, or rejected)
   - ads DISAPPROVED or WITH_ISSUES, account disabled, or a payment failure
   - a campaign named for a date or promo that has passed ("Black Friday", "starts today", "Dec 5") and is still spending
   Use the `reader` subagent if the responses are long; it returns flags only.
3. **Cards.** Per client with a flag: ONE `fyi` card in that client's area (`decide` if money is burning: spike, expired promo still spending), title "RTR: Black Friday ad still on", ask "Pause it in Ads Manager?", why one line with the $ amount, body = campaign names and numbers, `link` = the Ads Manager URL for the account. Core never pauses it. No flag → one line in that area's `log` only.
4. **Mondays:** for each client with `report: yes`, a week summary (spend, results, cost per result, vs last week, one plain sentence on what changed). If the area knowledge names the person who gets reports, draft the email to them in Outlook and make it a `draft` card with the FULL text (client-facing: Jacob sends). Otherwise append it to that client's area `log` for Jacob to use in calls. Max 4 report cards; the rest go to the log.
5. Prepend `runs/log` `{job:"ad-watch", note:"9 accounts, 2 flags"}`. Return one brief line per flagged client.
