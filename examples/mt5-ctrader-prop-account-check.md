# Check an MT5 or cTrader prop account against its rules

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, check my FTMO 100K 2-Step, phase 1. Read this account's closed deals since the challenge began with my trading platform's own tools (MetaTrader 5's get_trading_history_orders, or cTrader's trade history), add up each trading day's closed result (every deal's P&L with its commission and swap), and send those days to ProEA's prop_account_status. Tell me what I can lose today, what is still needed to pass, and how many full stops of $400 fit in today's room.

**In Claude Code with the plugin:** `/proea:mt5 FundedNext 100K Stellar 2-Step, began 1 December, 400 a stop` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `prop_account_status` | `{"challenge":"ftmo-2step-100k","days":[{"date":"2026-11-30","pnl":1200},{"date":"2026-12-01","pnl":-2300},{"date":"2026-12-02","pnl":900},{"date":"2026-12-03","pnl":-1800}],"today":"2026-12-04","risk_per_trade_usd":400}` | FTMO 100K, 2-Step phase 1, the morning of 2026-12-04: ROOM TO TRADE · $5,000 loss room today. Balance $98,000; the max loss line is at $90,000, $8,000 below the balance. Today can lose $5,000 (the daily limit is $5,000): 12 full stops of $400. Still needed: $12,000. Rules read 2026-11-19. |

ProEA's one call, on the days an agent adds up from the platform's history. The days here are made up; the platform's own call comes before this one, belongs to the platform, and is not run on this page.

The page: [proea.app/en/agents/mt5-ctrader-prop-account-check](https://proea.app/en/agents/mt5-ctrader-prop-account-check?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
