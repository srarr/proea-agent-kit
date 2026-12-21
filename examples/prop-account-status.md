# What each prop account can still lose today

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, read my prop accounts this morning, Friday 4 December 2026, from their daily results since Monday 30 November. Apex 50K EOD evaluation: +420, -310, +615, -900. Topstep 50K Combine: +800, +650, -400, +900. FTMO 100K 2-Step, phase 1: +1,200, -2,300, +900, -1,800. For each account: what can I lose today, what is still needed to pass, and how many full stops of $150 fit in today's room ($400 on the FTMO account)?

**In Claude Code with the plugin:** `/proea:account Lucid 50K: +300, -450, +620 since Monday, 120 a stop` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `prop_account_status` | `{"challenge":"apex-50k-eod","days":[{"date":"2026-11-30","pnl":420},{"date":"2026-12-01","pnl":-310},{"date":"2026-12-02","pnl":615},{"date":"2026-12-03","pnl":-900}],"today":"2026-12-04","risk_per_trade_usd":150}` | Apex 50K EOD, the morning of 2026-12-04: ROOM TO TRADE · $1,000 loss room today. Balance $49,825; the max loss line is at $48,725, $1,100 below the balance. Today can lose $1,000 (the daily limit is $1,000): 6 full stops of $150. Still needed: $3,175. Rules read 2026-10-22. |
| 2 | `prop_account_status` | `{"challenge":"topstep-50k","days":[{"date":"2026-11-30","pnl":800},{"date":"2026-12-01","pnl":650},{"date":"2026-12-02","pnl":-400},{"date":"2026-12-03","pnl":900}],"today":"2026-12-04","risk_per_trade_usd":150}` | Topstep 50K Combine, the morning of 2026-12-04: ROOM TO TRADE · $2,000 loss room today · +$1,050 reaches the target. Balance $51,950; the max loss line is at $49,950, $2,000 below the balance. Today can lose $2,000: 13 full stops of $150. Still needed: $1,050; a day above $1,650 raises the target (the consistency share). Rules read 2026-11-19. |
| 3 | `prop_account_status` | `{"challenge":"ftmo-2step-100k","days":[{"date":"2026-11-30","pnl":1200},{"date":"2026-12-01","pnl":-2300},{"date":"2026-12-02","pnl":900},{"date":"2026-12-03","pnl":-1800}],"today":"2026-12-04","risk_per_trade_usd":400}` | FTMO 100K, 2-Step phase 1, the morning of 2026-12-04: ROOM TO TRADE · $5,000 loss room today. Balance $98,000; the max loss line is at $90,000, $8,000 below the balance. Today can lose $5,000 (the daily limit is $5,000): 12 full stops of $400. Still needed: $12,000. Rules read 2026-11-19. |

3 calls, one per account. The accounts and their results are made up to show the shape of the answer; the arithmetic is the tool's own, on rules with the read dates shown. Each answer also carries a link that opens the same account in the browser workspace.

The page: [proea.app/en/agents/prop-account-status](https://proea.app/en/agents/prop-account-status?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
