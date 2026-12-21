---
name: stack
description: "A trading bot's indicator filters on the bars of a CSV: the indicators on the last bar, the rules backtested in full and again without each filter from the same first bar, after costs and with an out-of-sample part, each filter's unique vetoes, then the full rules' win rate and reward through a Monte Carlo of the next trades. Use when someone has a trading bot or strategy that stacks indicator filters (a baseline, ADX, Supertrend, RSI, Bollinger band width and the like) and a price file, and asks which filter does the work, which one adds nothing, or what happens without one."
argument-hint: "[Your bot's filters, stop and exit in plain words, and the market; attach the price file's CSV]"
disable-model-invocation: true
---

# Which indicator in a trading bot does the work

Answer with ProEA's tools, not from memory or with new code: a filter's worth shows only when the same rules run without it from the same first bar, with the same costs, and a test written fresh can start each run on another bar or fill on the signal bar's close without showing it.

**The question, as written for the example:** Using ProEA, find out which filter in my trading bot does the work, on the price file I attached. First tell me where the last close sits against McGinley Dynamic(14), and the last ADX(14), RSI(14) and Bollinger band width against its average. Then backtest the stack, long and short: the close above McGinley Dynamic(14) for a long and below it for a short, ADX(14) at 25 or more, Supertrend(10, 3) pointing the trade's way, RSI(14) above 50 for a long and below it for a short, and Bollinger band width(20, 2) above its 20-bar average; a stop 1.5 × ATR(14) from the fill, 1% of the account at risk a trade, and the exit on a close beyond the opposite end of the last 20 bars' range; 0.1% fees and 0.05% slippage; keep the last 30% of bars out of sample. Run it again without each filter in turn, from the same first bar, and tell me which filter changed no trade, which cut trades, and each one's unique vetoes, with the in-sample and out-of-sample results beside each. Then run the full stack's win rate and its average win over its average loss through a Monte Carlo of the next 100 trades, risking 1% a trade. Send the file's bars as they are; don't type prices.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (your bot's filters, stop and exit in plain words, and the market; attach the price file's CSV); if they'd rather see the example, ask it as written.

**Calls:** technical_indicators then backtest_strategy with remove_each, then monte_carlo_equity on the full stack's win rate and payoff when it has wins and losses: three calls. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. The bars the tool read and its warnings; the rules as it read them, and `stack_test.tested_from`, the first bar every run tests; the full stack's row, then one row per filter from `stack_test.without`: its trades and the change against the full stack, whether they were the same trades, its unique vetoes, the gross win/loss ratio, the drawdown and the fees, in sample and out of sample; which filters changed no trade and which cut trades; the pairs of filters that agree most (`stack_test.agreement`); any filter in `stack_test.skipped`, with its reason; the Monte Carlo spread when the full stack has both wins and losses; and that a backtest is the past on these bars, not a forecast. Send the file's bars as they are, never typed prices. Link the proea.app page each tool names.

**A price file on disk: send its bytes, never retype the bars.** With a shell, read the file into the request in any language you have (jq, Python, Node) and post it to the server; the bars then never pass through your context. One way, with jq and curl, with the stack at its defaults in `strategy` (change a filter, the stop or the exit there to match the human's bot):

```bash
jq -Rsc '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"backtest_strategy",arguments:{bars:.,strategy:{"side":"both","entry":{"all":[{"left":{"price":"close"},"op":">","right":{"ind":"mcginley","period":14}},{"left":{"ind":"adx","period":14},"op":">=","right":25},{"left":{"ind":"supertrend","period":10,"mult":3,"line":"direction"},"op":">","right":0},{"left":{"ind":"rsi","period":14},"op":">","right":50},{"left":{"ind":"bbw","period":20,"mult":2,"signal":20,"line":"ratio"},"op":">","right":1}]},"exit":{"any":[{"left":{"price":"close"},"op":"<","right":{"ind":"lowest","period":20,"offset":1}}]},"short_entry":{"all":[{"left":{"price":"close"},"op":"<","right":{"ind":"mcginley","period":14}},{"left":{"ind":"adx","period":14},"op":">=","right":25},{"left":{"ind":"supertrend","period":10,"mult":3,"line":"direction"},"op":"<","right":0},{"left":{"ind":"rsi","period":14},"op":"<","right":50},{"left":{"ind":"bbw","period":20,"mult":2,"signal":20,"line":"ratio"},"op":">","right":1}]},"short_exit":{"any":[{"left":{"price":"close"},"op":">","right":{"ind":"highest","period":20,"offset":1}}]},"stop":{"atr":1.5},"atr_period":14,"position_size":{"risk_percent":1},"fee_percent":0.1,"slippage_percent":0.05},out_of_sample_percent:30,remove_each:true}}}' 'prices.csv' |
  curl -sS https://proea.app/api/mcp -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' --data-binary @- |
  sed -n -e 's/^data: //' -e '/^{/p' |
  jq 'if .result == null then (.error | if type == "object" then .message else . end) elif .result.isError then .result.content[0].text else (.result.content[0].text | fromjson | {data, warnings, rules_in_words, results, in_sample, out_of_sample, stack_test, conventions, page}) end'
```

Run it as printed, as one command on its own from the file's folder, with the file's name in place inside the quotes: a `cd`, a shell variable or a `$` added to it makes Claude Code stop and ask first.

Without a shell (claude.ai, ChatGPT), send the file's text as it is when it is short; for a long file, https://proea.app/en/tools/bot-stack-test runs the Bot Stack's own roles (each one switchable, with a McGinley or EMA(14) baseline, at the stack's stop, exit and risk) in the browser on up to 10,000 bars without sending the file. Other filters, stops or exits need the call, on fewer bars.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/bot-stack-test
