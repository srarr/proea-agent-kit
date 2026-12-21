# Plan a futures prop trading day

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, plan my futures prop day: I trade NQ on a Topstep 50K Express Funded Account from Bangkok with a 20-point stop. Is the market open and when does that change, when must I be flat, how many contracts fit under my loss limits on the terms Topstep's own pages state today, what are 20 points worth, and is a roll coming up?

**In Claude Code with the plugin:** `/proea:day ES on Apex 50K from London, 8-point stop` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `futures_market_hours` | `{"symbol":"NQ","timezone":"Asia/Bangkok","prop_cutoffs":true,"holidays":2,"at":"2026-12-04T14:00:00Z"}` | Equity index: open now; closed from 2026-12-05 05:00 Bangkok. Topstep: flat by 15:10 America/Chicago (2026-12-05 04:10 Bangkok). Next holiday: Christmas Eve (2026-12-24). Hours checked 2026-10-25. |
| 2 | `prop_contract_limits` | `{"firm":"topstep","account_size":50000,"symbol":"NQ","stop":20}` | Topstep, Express Funded Account (XFA), on ProEA's reading of 2026-12-09: cap today 2 NQ or 20 MNQ; fits 2 NQ or 20 MNQ, held down by today's contract cap; loss at the stop $800. 6 of the firm's pages listed to confirm it, each with its edit date; one prints its terms only in a picture. The checklist names the terms to send back in the second call. |
| 3 | `prop_contract_limits` | `{"firm":"topstep","account_size":50000,"symbol":"NQ","stop":20,"rule":{"max_contracts":5,"micros_per_mini":10,"scaling":[{"above_start_usd":0,"minis":2},{"above_start_usd":1500,"minis":3},{"above_start_usd":2000,"minis":5}],"max_loss_usd":2000,"max_loss_kind":"eod","max_loss_locks_at_start_plus_usd":0,"daily_loss_limit_usd":1000,"daily_limit_effect":"pause"}}` | Topstep, Express Funded Account (XFA), on its pages' terms as read 2026-12-07: cap today 2 NQ or 20 MNQ; fits 2 NQ or 20 MNQ, held down by today's contract cap; loss at the stop $800. Against ProEA's reading of 2026-12-09: no term differs. |
| 4 | `futures_contract_specs` | `{"symbol":"NQ","move":20,"unit":"points"}` | 20 points is 80 ticks: $400 per NQ contract (tick 0.25 = $5). Specs read 2026-10-25. |
| 5 | `futures_roll_calendar` | `{"root":"NQ","from":"2026-12-04"}` | Front NQZ26: roll Mon 14 Dec 2026, last trading day Fri 18 Dec 2026; then NQH27. |

Five calls. Between the two contract-limit calls the agent reads Topstep's pages (the scaling plan from its picture) and sends their terms back, here as read 2026-12-07; the other answers are on the run's clock. The agent puts them in one plan and links each page.

The page: [proea.app/en/agents/futures-prop-day](https://proea.app/en/agents/futures-prop-day?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
