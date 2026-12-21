# Pre-trade desk check for an FTMO trade

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, run a pre-trade desk check for XAUUSD on a funded FTMO 100K account (Standard) from Bangkok, risking 0.5% with an $8 stop per ounce. Session desk: am I in a killzone now, and when is the next one? News desk: is FTMO's news window in force, and when is the next one? Stats desk: which killzone held gold's daily high and low most often? Risk desk: how many lots fit? Rules desk: may I hold overnight and over the weekend? Then put the five desks' answers in one memo, each with its date.

**In Claude Code with the plugin:** `/proea:desk XAUUSD, FTMO 200K, London, 1% risk, $5 stop` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `killzone_times` | `{"timezone":"Asia/Bangkok"}` | 21:00 in Bangkok: inside the New York AM killzone; next, the New York PM killzone, in 270 minutes. |
| 2 | `prop_news_window` | `{"preset":"ftmo-funded","instrument":"XAUUSD","timezone":"Asia/Bangkok","at":"2026-12-04T14:00:00Z"}` | No window in force now. That day: 13:28–13:32 UTC (US jobs report (NFP)), already past. Next: 2026-12-09, 18:58–19:02 UTC (FOMC statement). No order may fill inside a window, stops included. Rule read 2026-11-19. |
| 3 | `killzone_study` | `{"market":"XAUUSD"}` | 163 days (2025-10-01 to 2026-05-29). Of the killzones, the New York AM killzone held the day's high most often (15.3% of days, for 10.9% of the day; a random walk gives 7.5%), and the low most often too (17.2%). Counts of past days, not a forecast. |
| 4 | `gold_lot_size` | `{"balance_usd":100000,"risk_percent":0.5,"stop_usd_per_oz":8}` | $500 at risk; a loss of $800 for each lot at the stop: 0.62 lots (0.625 exact), 100 oz a lot. |
| 5 | `ftmo_rules` | `{"practice":"overnight","stage":"standard"}` | Can I hold trades overnight on FTMO? Allowed, with limits. FTMO: "FTMO restricts holding positions through market breaks longer than 2 hours for all accounts, excluding the exceptions mentioned below." Read 2026-11-22. |
| 6 | `ftmo_rules` | `{"practice":"weekend-hold","stage":"standard"}` | Can I hold trades over the weekend on FTMO? Not allowed. FTMO: "FTMO restricts holding positions through market breaks longer than 2 hours for all accounts, excluding the exceptions mentioned below. You must close all open positions before the break begins." Read 2026-11-22. |

Six calls, each a computed answer with its date. The agent puts the five desks' answers in one memo, each with its date, and calls no direction.

The page: [proea.app/en/agents/pre-trade-desk](https://proea.app/en/agents/pre-trade-desk?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
