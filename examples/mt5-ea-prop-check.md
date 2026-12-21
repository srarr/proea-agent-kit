# Check an MT5 Expert Advisor before a prop challenge

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, check the MQL5 Expert Advisor below before I run it on an FTMO Challenge. Tell me what a trade server would reject, what is left over from MQL4, and what the code does that prop firms write rules about. Then quote FTMO's own rule on each of those, with the date it was read. (Paste your .mq5 code below this line.)

**In Claude Code with the plugin:** `/proea:ea FundedNext 2-step, code below` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `mql5_ea_check` | `{"code":"(A moving-average EA that doubles its lot after a loss: 21 lines)"}` | expert advisor, 21 lines. 3 to fix before it compiles or runs as written, 7 likely to refuse an order or break a prop rule, 1 to know about. error, line 14: 1 function MQL5 does not have. error, line 16: Predefined series MQL5 dropped (Open[], High[], Low[], Close[], Volume[], Time[]). error, line 10: An indicator function's handle used as its value. warning, line 11: OrdersTotal() used to count open trades. warning, lines 17, 19: The lot isn't checked against the symbol's volume limits (retcode 10014). warning, lines 17, 19: Free margin isn't checked before an order (retcode 10019). warning, lines 17, 19: The trade server's return code is never read. warning, lines 4, 15: The lot is multiplied from one order to the next. warning, lines 17, 19: No stop loss is sent with an order or added after it. warning, lines 17, 19: Orders carry no magic number. note, lines none: Nothing reads the account's equity. Not compiled. |
| 2 | `ftmo_rules` | `{"practice":"martingale","stage":"evaluation"}` | Does FTMO allow martingale or grid trading? Not named by FTMO. FTMO: "undertaking repeated simulated trading activity that results in higher Risk per Trade Idea, thereby exposing your simulated account to cumulative exposure in a specific symbol or correlated symbols" Read 2026-11-22. |
| 3 | `ftmo_rules` | `{"practice":"stop-loss","stage":"evaluation"}` | Can I trade without a stop loss on FTMO? Allowed. FTMO: "We do not require you to use a Stop-loss" Read 2026-11-22. |
| 4 | `ftmo_rules` | `{"practice":"ea","stage":"evaluation"}` | Can I use an EA (Expert Advisor) or a trading bot on FTMO? Allowed, with limits. FTMO: "we have no reason for limiting or restricting your trading strategy, whether it’s discretionary trading, algorithmic trading or EAs" Read 2026-11-22. |
| 5 | `prop_vps_ea_rules` | `{"firm":"ftmo"}` | FTMO, VPS: allowed, with conditions; EAs: allowed. Yes: FTMO says a VPN or VPS is generally allowed. Its one exception is location: don't let the VPS put your MetaTrader, cTrader or TradingView login in the United States. Read 2026-11-10. |

5 calls on an example written the way an assistant often writes an EA ("A moving-average EA that doubles its lot after a loss"). The code goes in whole; the table shows its size, not the text.

The page: [proea.app/en/agents/mt5-ea-prop-check](https://proea.app/en/agents/mt5-ea-prop-check?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
