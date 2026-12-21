# Convert an MT4 indicator to Pine Script and check it

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, convert the MQL4 indicator below to Pine Script v6, then check the Pine for repaint risks and anything v6 rejects. List the lines I have to finish by hand, and tell me where to compile it. (Paste your .mq4 code below this line.)

**In Claude Code with the plugin:** `/proea:pine NinjaScript, code below` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `convert_to_pine` | `{"language":"mql4","code":"(EMA + RSI Filter (.mq4): the page's example, 30 lines)"}` | Pine Script v6 indicator, 14 lines from 30: 7 statements read, 0 to finish by hand, 2 plots or orders. Notes: line 24 info: MQL4 bar loop (i) unfolded: Pine evaluates every expression once per bar automatically. Static check: Passes static repaint & Pine Script v6 checks. Not compiled. |
| 2 | `pine_script_check` | `{"code":"(the 14 lines convert_to_pine returned)"}` | Passes static repaint & Pine Script v6 checks. 0 repaint findings, 0 v6 findings; 2 plot calls, 0 request.security() calls. Compile it in TradingView's Pine Editor. |

Two calls on the MQL4 converter page's own example ("EMA + RSI Filter (.mq4)"). The code goes in whole; the table shows its size, not the text.

The page: [proea.app/en/agents/mt4-to-pine-check](https://proea.app/en/agents/mt4-to-pine-check?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
