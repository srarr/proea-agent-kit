# Did these trades fall inside a news window

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, I trade XAUUSD on an FTMO account. Did any of these trades fill inside FTMO's news window: 2026-12-04 13:29 UTC, 2026-12-04 13:45 UTC and 2026-12-03 15:00 UTC? Name the release behind any that did, and quote the rule.

**In Claude Code with the plugin:** `/proea:news FTMO funded, XAUUSD, 2026-12-04 13:29 UTC` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `ftmo_rules` | `{"practice":"news","stage":"standard"}` | Allowed, with limits. FTMO: "FTMO restricts order execution for 2 minutes before and 2 minutes after selected news releases for all accounts, excluding the exceptions mentioned below." Read 2026-11-22. |
| 2 | `prop_news_window` | `{"preset":"ftmo-funded","instrument":"XAUUSD","timezone":"UTC","at":"2026-12-04T13:29:00Z"}` | Inside the window 13:28–13:32 UTC: US jobs report (NFP). |
| 3 | `prop_news_window` | `{"preset":"ftmo-funded","instrument":"XAUUSD","timezone":"UTC","at":"2026-12-04T13:45:00Z"}` | Clear; that day's window: 13:28–13:32 UTC (US jobs report (NFP)). |
| 4 | `prop_news_window` | `{"preset":"ftmo-funded","instrument":"XAUUSD","timezone":"UTC","at":"2026-12-03T15:00:00Z"}` | Clear; no window that day. |

One call per trade time, plus the rule. Past moments are history: the tool answers any of them.

The page: [proea.app/en/agents/news-window-trade-check](https://proea.app/en/agents/news-window-trade-check?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
