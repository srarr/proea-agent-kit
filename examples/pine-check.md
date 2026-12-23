# Check a Pine Script: a worked run

A v5 strategy and its webhook alert message, made up for this example, checked by the code ProEA's server runs for these tools, each time this repository is written. No call was sent to the server to write this page: ask with your own script and the answers come from the server.

**Asked:** `/proea:pine-check`, then this script, and its alert message for the trader's own webhook server:

```pine
//@version=5
strategy("Daily trend pullback", overlay = true)
dailyClose = request.security(syminfo.tickerid, "D", close, lookahead = barmerge.lookahead_on)
fast = ta.ema(close, 20)
longSignal = ta.crossover(close, fast) and close > dailyClose
strategy.entry("Long", strategy.long, when = longSignal)
strategy.close("Long", when = ta.crossunder(close, fast))
plot(fast, "EMA 20", color = color.blue, transp = 0)
```

```json
{"action": {{strategy.order.action}}, "ticker": "{{ticker}}", "contracts": {{strategy.order.contracts}}}
```

| # | Tool | Sent | Answer |
|---|---|---|---|
| 1 | `pine_script_check` | the script above | Version 5, strategy. High repaint / lookahead risk (1 critical issue). Line 3 (high): Future lookahead leak: barmerge.lookahead_on without [1] offset. Line 1 (warning): Script targets Pine Script v5 (current is v6). Line 2 (warning): Strategy without margin_long / margin_short. Line 6 (high): Removed when= parameter in strategy.* call. On v6, TradingView prints: `The "strategy.entry" function does not have an argument with the name "when"`. Line 7 (high): Removed when= parameter in strategy.* call. On v6, TradingView prints: `The "strategy.close" function does not have an argument with the name "when"`. Line 8 (high): Removed transp= parameter. On v6, TradingView prints: `The "plot" function does not have an argument with the name "transp"`. Waits for the bar to close (`barstate.isconfirmed`, a once-per-bar-close alert, or a strategy that runs only at the close): yes. |
| 2 | `pine_v6_convert` | the same script | Converted from v5. 4 edits: line 1, The header now says //@version=6; line 8, transp = folded into color.new() (plot); line 6, when = moved into an if block (strategy.entry); line 7, when = moved into an if block (strategy.close). Decision `D4#0`, line 2: strategy() doesn't set margin_long or margin_short; in force: a (Keep v5: margin_long = 0, margin_short = 0). 2 notes. |
| 3 | `pine_script_check` | the converted code | Version 6, strategy. High repaint / lookahead risk (1 critical issue). Line 3 (high): Future lookahead leak: barmerge.lookahead_on without [1] offset. Waits for the bar to close (`barstate.isconfirmed`, a once-per-bar-close alert, or a strategy that runs only at the close): yes. |
| 4 | `tradingview_webhook_check` | `{"receiver":"custom","source":"strategy","message":"the message above"}` | Your own server: not ready, 1 error, 0 warnings. Line 1, column 12: {{strategy.order.action}} is text, outside quotes. TradingView writes buy or sell, for the executed order here, which is not JSON on its own. Wrap it: "{{strategy.order.action}}". Arrives as text/plain: `{"action": buy, "ticker": "NQ1!", "contracts": 2}`. |

The converted code, `pine_v6_convert`'s `code`:

```pine
//@version=6
strategy("Daily trend pullback", overlay = true, margin_long = 0, margin_short = 0)
dailyClose = request.security(syminfo.tickerid, "D", close, lookahead = barmerge.lookahead_on)
fast = ta.ema(close, 20)
longSignal = ta.crossover(close, fast) and close > dailyClose
if longSignal
    strategy.entry("Long", strategy.long)
if ta.crossunder(close, fast)
    strategy.close("Long")
plot(fast, "EMA 20", color = color.new(color.blue, 0))
```

**The answer the skill asks for,** from these four:

- Line 3, still marked after the conversion: Future lookahead leak: barmerge.lookahead_on without [1] offset. Calling request.security() with lookahead_on and an unshifted expression lets historical intraday bars see the finished higher-timeframe bar before it closes. Fix: Request expression[1] paired with lookahead = barmerge.lookahead_on, for example close[1]. Never use lookahead_on without the [1].
- Converted to v6: The header now says //@version=6 (line 1); transp = folded into color.new() (plot) (line 8); when = moved into an if block (strategy.entry) (line 6); when = moved into an if block (strategy.close) (line 7).
- One decision, line 2: strategy() doesn't set margin_long or margin_short. In force: Keep v5: margin_long = 0, margin_short = 0. v5 strategies defaulted to 0% margin, which never checks the funds available. v6 defaults to 100%, which can bring margin calls the v5 backtest never had. Setting 0 keeps the v5 backtest. Set your broker's values if you want a realistic one.
- The alert message: {{strategy.order.action}} is text, outside quotes. TradingView writes buy or sell, for the executed order here, which is not JSON on its own. Wrap it: "{{strategy.order.action}}".
- Nothing was compiled: paste the script into TradingView's Pine Editor and add it to the chart. The Pine Editor gives the verdict.

The page: [proea.app/en/tools/pine-script-checker](https://proea.app/en/tools/pine-script-checker?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
