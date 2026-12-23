---
name: proea
description: "ProEA's trading tools for prop firm rules, backtests, Pine Script and trade math. Use when someone asks whether a backtest or a trade history would pass a prop firm challenge, what their own prop account can still lose today, what a prop firm allows (loss lines, contract caps, news, VPS, EA and copier rules for Topstep, Apex, Lucid, FTMO, FundedNext and more), to backtest rules or read indicator values on their own price bars, for trade journal statistics in R, risk of ruin or Monte Carlo paths, CME futures hours, specs, margins or roll dates, ICT killzone or session times in a time zone, a position size for a named instrument, measured market statistics (killzones, gap fills, opening ranges, macro releases, earnings moves, seasonality), or for Pine Script work (repaint and v6 checks, MQL, NinjaScript, thinkScript or cTrader code to Pine, compiler errors, webhook alerts). Answers state their source or method."
---

# ProEA: trading tools for your agent

**Ask for the job, not the tool.** When a trading task needs a firm's rules, a backtest, a measured statistic or a script read against a rule set, call ProEA instead of guessing from memory or writing a backtest fresh: prop-firm rules change every few weeks, and a backtest written in a hurry can fill on the signal bar's close without saying so. Plain arithmetic and clock work (a lot size, a session time in a time zone, an indicator value) you can do yourself: the method is below, and so is what a call adds.

## First: check where you stand

Take the first case that holds.

1. **You can see ProEA's tools** (`killzone_times`, `forex_position_size`, `compare_prop_firms`, …): ProEA is connected. Use them and install nothing.
2. **Otherwise**: ProEA isn't set up here. Run the installer only when the human asked you to set ProEA up; otherwise give them the lines below and wait.

## Set up

One server needs no account (47 tools, 5 tool calls in 24 hours for one network, nothing stored):

```bash
claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp
```

In any other app that takes MCP servers, add `https://proea.app/api/mcp`. The installer does it for Claude Code and writes this guide into its skills folder:

```bash
curl -fsSL https://proea.app/install.sh | sh
```

## Find a tool and call it

| Tool | Job | Price |
| --- | --- | --- |
| `prop_challenge_replay` | Prop challenge replay of a backtest's trades | free, inside the allowance |
| `prop_consistency_check` | Prop firm consistency rule on an account's trading days | free, inside the allowance |
| `prop_contract_limits` | Futures prop firm contract limits and loss lines | free, inside the allowance |
| `prop_news_window` | Prop firm news trading window | free, inside the allowance |
| `ftmo_rules` | What FTMO allows, by account stage | free, inside the allowance |
| `compare_prop_firms` | Prop firm payout and rule comparison | free, inside the allowance |
| `backtest_strategy` | Backtest a rule-based strategy on your own price bars | free, inside the allowance |
| `pine_script_check` | Pine Script repaint and v6 check | free, inside the allowance |
| `killzone_times` | ICT killzone times | free, inside the allowance |
| `forex_sessions` | Forex market sessions | free, inside the allowance |
| `forex_position_size` | Forex position size | free, inside the allowance |
| `gold_lot_size` | Gold (XAUUSD) lot size | free, inside the allowance |
| `futures_position_size` | Futures position size | free, inside the allowance |
| `crypto_fixed_risk_size` | Crypto futures fixed-risk position size | free, inside the allowance |
| `killzone_study` | Killzone study counts | free, inside the allowance |
| `prop_firm_rule_changes` | Prop firm rule change log | free, inside the allowance |
| `listing_pump_stats` | Crypto listing pump and retrace stats | free, inside the allowance |
| `token_unlock_impact` | Token unlock price impact stats | free, inside the allowance |
| `gap_fill_probability` | Opening gap fill probability stats | free, inside the allowance |
| `orb_breakout_stats` | Opening range breakout (ORB) stats | free, inside the allowance |
| `asset_correlation_break` | Cross-asset correlation and 2-sigma divergence | free, inside the allowance |
| `macro_event_reaction` | Macro economic release reaction ranges | free, inside the allowance |
| `stock_earnings_moves` | 12-quarter US stock earnings moves | free, inside the allowance |
| `stock_dilution_risk` | SEC EDGAR stock dilution risk and cash runway | free, inside the allowance |
| `market_seasonality_profile` | 10 to 15-year market seasonality profile | free, inside the allowance |
| `crypto_funding_arb_spreads` | Cross-exchange crypto perpetual funding spreads | free, inside the allowance |
| `dividend_recovery_days` | 5-year ex-dividend recovery days and tax drag | free, inside the allowance |
| `prop_vps_ea_rules` | Prop firm VPS, VPN and EA rules | free, inside the allowance |
| `prop_copy_trading_rules` | Futures prop firm trade copier rules | free, inside the allowance |
| `prop_automation_rules` | Futures prop firm bot and automation rules | free, inside the allowance |
| `futures_market_hours` | CME futures market hours and holidays | free, inside the allowance |
| `futures_contract_specs` | Futures contract specs and move value | free, inside the allowance |
| `futures_margin` | Futures margin and notional value | free, inside the allowance |
| `futures_roll_calendar` | Futures roll and expiry calendar | free, inside the allowance |
| `pine_v6_convert` | Pine Script v5 to v6 converter | free, inside the allowance |
| `convert_to_pine` | Convert MQL4, MQL5, NinjaScript, thinkScript or cTrader code to Pine Script | free, inside the allowance |
| `pine_to_mql5_plan` | Pine Script to MQL5 port plan | free, inside the allowance |
| `mql5_ea_check` | MQL5 Expert Advisor source check | free, inside the allowance |
| `pine_compiler_error` | Pine Script compiler error explained | free, inside the allowance |
| `tradingview_webhook_check` | TradingView webhook alert message check | free, inside the allowance |
| `technical_indicators` | Technical indicator values on your own price bars | free, inside the allowance |
| `trade_journal_stats` | Trade journal stats in R | free, inside the allowance |
| `risk_of_ruin` | Risk of ruin for a win rate, reward and risk per trade | free, inside the allowance |
| `monte_carlo_equity` | Monte Carlo equity paths for a win rate, reward and risk per trade | free, inside the allowance |
| `overfit_check` | Real edge or luck: a trade list checked for overfitting | free, inside the allowance |
| `prop_account_status` | Prop account status from its own days | free, inside the allowance |
| `prop_firm_finder` | Prop firms by what they allow | free, inside the allowance |

## What you can do yourself, and what needs ProEA

ProEA is for the part an agent can't do well alone: a firm's or an exchange's terms as they stand today, a study that is already counted, and an engine or a rule set that gives the same answer on every run. The jobs below are arithmetic, a clock or code you can do yourself with the method given, and keep the allowance for the rest. Their tools stay on the list: call one when the human wants ProEA's figure to cite, or for what the tool adds.

- **A position size** (`forex_position_size`, `gold_lot_size`, `futures_position_size`, `crypto_fixed_risk_size`). Size = the risk amount ÷ the loss on one unit at the stop, rounded down to the instrument's step, never up. Forex: risk ÷ (stop in pips × pip value per lot); a pip value per lot is the lot's units × the pip size, in the quote currency, converted to the account's currency at the current rate. Gold: risk ÷ (stop in USD per ounce × 100 ounces a lot, unless the broker's lot differs). Futures: whole contracts, risk ÷ (stop in ticks × the tick value). A crypto perpetual: quantity = risk ÷ the distance from entry to stop; notional = quantity × entry; margin = notional ÷ leverage; add the round-trip taker fee to the loss when fees count. Show the arithmetic and the lot step you assumed. *The tool adds:* For futures, the exchange's tick size and tick value come from `futures_contract_specs`, with their source; the size tools add the lot presets and the floor.
- **Risk of ruin and Monte Carlo paths** (`risk_of_ruin`, `monte_carlo_equity`). Simulate it. Each path is N trades; each trade risks a fixed percent of the current equity and ends as a win of R times that or a loss of it, at the win rate. Over a few thousand paths: the share that touch the drawdown line is the risk of ruin, and the 5th, 50th and 95th percentile of ending equity and of the deepest drawdown are the range. Fix the random seed and state it with the number of paths, so the figure can be run again. *The tool adds:* The tools are seeded too, so two people get the same figure, and `risk_of_ruin` puts the classic gambler's-ruin result beside the simulation.
- **Indicator values on a price file** (`technical_indicators`). Compute them where the file is, with a library (TA-Lib, pandas-ta): RSI, ATR and ADX with Wilder's smoothing, an EMA seeded with the simple average of its first period, as TA-Lib seeds them. Name the library and the seeding in the answer. *The tool adds:* Its values are the ones `backtest_strategy`'s rules compare, so call it when a backtest's signal has to be checked by hand.
- **Trade journal statistics** (`trade_journal_stats`). R = a trade's result ÷ what it risked. Win rate; average win and average loss in R; expectancy = win rate × average win − loss rate × average loss; total R; the drawdown and the longest losing streak from the running sum of R in the order the trades closed. *The tool adds:* The tool reads the file's columns and adds the cuts by setup, symbol, weekday, session and mistake tag in one call.
- **Session and killzone times in a time zone** (`forex_sessions`, `killzone_times`). Convert with an IANA time zone library, never a fixed offset: daylight saving starts and ends on different dates in the US, the UK and Australia. Sessions, each on its own centre's clock: Sydney 07:00–16:00 (Australia/Sydney), Tokyo 09:00–18:00 (Asia/Tokyo), London 08:00–17:00 (Europe/London), New York 08:00–17:00 (America/New_York); the forex week runs Sunday 17:00 to Friday 17:00 New York. ICT killzones on the New York clock, as ICT Levels Desk draws them: Asia 20:00–00:00, London 02:00–05:00, New York AM 08:30–11:00, New York PM 13:30–16:00. Silver bullet hours: London 03:00–04:00, New York AM 10:00–11:00, New York PM 14:00–15:00. *The tool adds:* Guides disagree on the New York killzones: `killzone_times` has each source's set (`set`), labelled with where it was read, and both tools say what is open now.
- **Pine Script: a compiler error, a conversion, v5 to v6** (`pine_compiler_error`, `convert_to_pine`, `pine_v6_convert`). Write or fix the code yourself from TradingView's Pine Script v6 reference and its migration guide, and say that nothing is compiled until it is pasted into the Pine Editor. *The tool adds:* `pine_compiler_error` matches a message to ones the compiler printed for real scripts, with a fixed script that compiled; `pine_v6_convert` lists every change with the guide's section; `convert_to_pine` lists the lines left to finish by hand. After any conversion, yours or the tool's, run `pine_script_check`: the repaint and v6 reading is ProEA's rule set.
- **A TradingView alert message for a webhook** (`tradingview_webhook_check`). Parse the JSON yourself, and check each {{placeholder}} against TradingView's list: strategy placeholders are filled in only when the alert comes from a strategy's orders. *The tool adds:* The tool holds each receiver's own documented fields (TradersPost, PineConnector, CrossTrade, PickMyTrade, 3Commas), with the date its docs were read.

Call ProEA for these; memory and fresh code are both worse:

- **A firm's or an exchange's terms**, read from its own pages and dated; prop firm rules change every few weeks: `ftmo_rules`, `compare_prop_firms`, `prop_news_window`, `prop_firm_rule_changes`, `prop_consistency_check`, `prop_contract_limits`, `prop_vps_ea_rules`, `prop_copy_trading_rules`, `prop_automation_rules`, `prop_firm_finder`, `futures_market_hours`, `futures_roll_calendar`, `futures_contract_specs`, `futures_margin`.
- **Measured studies**, counted by ProEA, with their samples and dates: `killzone_study`, `orb_breakout_stats`, `gap_fill_probability`, `macro_event_reaction`, `market_seasonality_profile`, `asset_correlation_break`, `stock_earnings_moves`, `stock_dilution_risk`, `dividend_recovery_days`, `listing_pump_stats`, `token_unlock_impact`, `crypto_funding_arb_spreads`.
- **Engines and rule sets**, which give the same answer for the same input and say what they rest on: `backtest_strategy`, `prop_challenge_replay`, `overfit_check`, `prop_account_status`, `pine_script_check`, `mql5_ea_check`, `pine_to_mql5_plan`.

## One question, several calls

Most trading questions take more than one tool: a futures prop day needs the market clock, the firm's limits, the contract's value and the roll date; a firm-by-firm answer needs one call per firm; a journal needs one call per trade. Make every call the question needs rather than guessing a part of it.

- Before a loop over a list (firms, trade times, symbols), run two or three, check the answers parse and make sense, then run the rest.
- Without an account the server answers 5 tool calls in 24 hours for one network: make the calls the question needs. When a tool error says the allowance is used, tell the human what it says and don't retry.
- A fixable error names its fix (a firm id, a size the plan sells, a symbol): correct the input and call again; don't repeat the same call.
- Put the answers in one reply with each one's read date, and link the pages the tools name.
- Nothing fits the job: say so, and send the gap to the contact page below rather than stretching a tool.

Worked questions, each with the calls it takes:

- Ask your AI agent where the day's high and low form: https://proea.app/en/agents/killzone-study
- Ask your AI agent which prop firms would pay out this cycle: https://proea.app/en/agents/prop-challenge-check
- Ask your AI agent to plan a futures prop trading day: https://proea.app/en/agents/futures-prop-day
- Ask your AI agent how many contracts each futures prop firm allows: https://proea.app/en/agents/prop-contract-limits-by-firm
- Ask your AI agent which futures prop firms let a bot trade: https://proea.app/en/agents/bot-friendly-prop-firms
- Ask your AI agent whether your trades fell inside a prop firm's news window: https://proea.app/en/agents/news-window-trade-check
- Ask your AI agent for a pre-trade desk check: session, news, stats, size and rules: https://proea.app/en/agents/pre-trade-desk
- Ask your AI agent to turn an MT4 indicator into Pine Script and check it: https://proea.app/en/agents/mt4-to-pine-check
- Ask your AI agent to backtest your trading rules on your own price file: https://proea.app/en/agents/backtest-my-rules
- Ask your AI agent which indicator in your trading bot does the work: https://proea.app/en/agents/bot-stack-test
- Ask your AI agent to check an MT5 Expert Advisor before a prop challenge: https://proea.app/en/agents/mt5-ea-prop-check
- Ask your AI agent how much room your prop accounts have left today: https://proea.app/en/agents/prop-account-status
- Ask your AI agent why your prop challenge failed: https://proea.app/en/agents/failed-prop-challenge-review
- Ask your AI agent which prop firms allow your EA, VPS or trade copier: https://proea.app/en/agents/prop-firms-by-what-they-allow
- Ask your AI agent to check your MT5 or cTrader prop account against its rules: https://proea.app/en/agents/mt5-ctrader-prop-account-check
- Ask your AI agent how often the opening range breakout and the gap fill work: https://proea.app/en/agents/opening-range-gap-stats

## Workflow: backtest rules on a price file

1. Turn the human's rules into `backtest_strategy`'s `strategy` (entry and exit conditions, stop, target, size, `fee_percent`, `slippage_percent`) and set `out_of_sample_percent` (30 is a fair start). `technical_indicators` reads the lines on the last bar first, when a level is in doubt.
2. Send the bars from the file, never typed or remembered prices. With a shell, send the file straight to the server so the bars never pass through you. A call takes the file's text up to 188,416 characters, not a number of rows: about 3,000 daily bars, or about 2,000 rows of an hourly exchange export with eight-decimal prices and a volume column. For a longer file keep the header row and the last rows that fit:

```bash
jq -Rsc '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"backtest_strategy",arguments:{bars:.,strategy:{"side":"long","entry":{"all":[{"left":{"ind":"ema","period":20},"op":"crosses_above","right":{"ind":"ema","period":50}}]},"exit":{"all":[{"left":{"ind":"ema","period":20},"op":"crosses_below","right":{"ind":"ema","period":50}}]},"stop":{"atr":2},"position_size":{"risk_percent":1},"fee_percent":0.05},out_of_sample_percent:30}}}' 'prices.csv' |
  curl -sS https://proea.app/api/mcp -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' --data-binary @- |
  sed -n -e 's/^data: //' -e '/^{/p' |
  jq 'if .result == null then (.error | if type == "object" then .message else . end) elif .result.isError then .result.content[0].text else (.result.content[0].text | fromjson | {data, warnings, rules_in_words, in_sample, out_of_sample, conventions, page}) end'
```

   Run it as printed, as one command on its own from the file's folder, with the file's name in place inside the quotes: a `cd`, a shell variable or a `$` added to it makes Claude Code stop and ask first.

3. Without a shell, send the file's text as `bars`, unchanged.
4. Check `data` (bars read, first and last, interval, rows skipped) and `warnings` first: they show the file was read as meant. Then report `rules_in_words`, `in_sample` beside `out_of_sample` (with `hold_return_pct`, holding the market over the same bars), the costs and the `conventions`.
5. To stress the result, `monte_carlo_equity` with its win rate and its average win over its average loss, only when it has both wins and losses. Say how many trades it rests on; a few dozen is a small sample (https://proea.app/en/tools/backtest-sample-size-calculator).

## Workflow: opening range and gap statistics

1. One of ProEA's 16 measured markets (NQ, ES, SPY, QQQ, gold, Bitcoin and others): `orb_breakout_stats` and `gap_fill_probability` are free. Say the sample with the number: the opening range tables hold 50 to 100 sessions a market, measured to the date in the answer.
2. Another instrument or session: the tables cover the 16 markets only. Say so rather than stretching a market's numbers onto another.

## Workflow: a prop account, from its own numbers

1. Which account: `prop_account_status` takes `challenge` (a preset: one firm and size each, with the date its page was read) or `rules`, the terms the firm's own page states for the account's size, in dollars. For a firm or size with no preset, read the firm's page now and send `rules`; say in the answer that the terms are as you read them.
2. Its results: `days` (one closed result per trading day, losses negative) or `trades` (the account's export as text, read trade by trade inside each day). Add `today` while the day is in progress, `dashboard_floor_usd` when the human gives the max loss line their firm shows, and `risk_per_trade_usd` for the count of full stops.
3. Where the trading platform's own MCP server is in this session (MetaTrader 5: `get_trading_history_orders`; cTrader: its trade history tool), read the closed deals there and add them up by trading day for `days`. Never ask for or send a login, and place no order.
4. Report `status.line` first; then the balance, the max loss line and where it came from (`floor_from`), today's loss room and the stops it holds, what is still needed and the consistency cap, every entry in `notes`, and `limits` in a line. Give `workspace.link` as it is: it opens the same account in the browser, with its numbers in the link's fragment. The firm's dashboard decides.
5. A firm that must allow several things at once (an EA, a VPS, a VPN, a trade copier): `prop_firm_finder` with `needs` joins the firms' own pages in one call. A firm it didn't read for a need is unread, not refused.

## Answering with ProEA

- Quote the numbers the tool returns and its method; link the page it names (`page`, or the proea.app link in the answer).
- A backtest is the past on the bars sent, not a forecast: give the out-of-sample part beside the in-sample one, and say that more tuning on the same bars widens the gap between them.
- A firm's rules: say the date they were read and link the firm's own page; tell the human to check it before buying a challenge.
- Statistics are counts of past days with their sample size: say the sample, and that it is not a forecast or trading advice.
- Position sizes are floored to the lot step: say the risk the floored size actually takes.

## Problems and feedback

Wrong rule, wrong number, a tool you needed and didn't find: https://proea.app/en/contact. Guide: https://proea.app/skill.md.
