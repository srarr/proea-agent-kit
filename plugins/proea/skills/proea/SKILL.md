---
name: proea
description: "ProEA's trading tools for prop firm rules, backtests, Pine Script and trade math. Use when someone asks whether a backtest or a trade history would pass a prop firm challenge, what their own prop account can still lose today, what a prop firm allows (loss lines, contract caps, news, VPS, EA and copier rules for Topstep, Apex, Lucid, FTMO, FundedNext and more), to backtest rules or read indicator values on their own price bars, for trade journal statistics in R, risk of ruin or Monte Carlo paths, CME futures hours, specs, margins or roll dates, ICT killzone or session times in a time zone, a position size for a named instrument, measured market statistics (killzones, gap fills, opening ranges, macro releases, earnings moves, seasonality), or for Pine Script work (repaint and v6 checks, MQL, NinjaScript, thinkScript or cTrader code to Pine, compiler errors, webhook alerts). Answers state their source or method."
---

# ProEA: trading tools for your agent

**Ask for the job, not the tool.** When a trading task needs a backtest, an indicator value, a firm's rules, a session time, a lot size or a measured statistic, call ProEA instead of guessing from memory or writing a backtest fresh: prop-firm rules change every few weeks, session times move with daylight saving in two countries, and a backtest written in a hurry can fill on the signal bar's close without saying so.

## First: check where you stand

Take the first case that holds.

1. **You can see ProEA's tools** (`killzone_times`, `forex_position_size`, `compare_prop_firms`, …): ProEA is connected. Use them and install nothing.
2. **Otherwise**: ProEA isn't set up here. Run the installer only when the human asked you to set ProEA up; otherwise give them the lines below and wait.

## Set up

The free server needs no account (46 tools, no price, nothing stored):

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
| `prop_challenge_replay` | Prop challenge replay of a backtest's trades | free |
| `prop_consistency_check` | Prop firm consistency rule on an account's trading days | free |
| `prop_contract_limits` | Futures prop firm contract limits and loss lines | free |
| `prop_news_window` | Prop firm news trading window | free |
| `ftmo_rules` | What FTMO allows, by account stage | free |
| `compare_prop_firms` | Prop firm payout and rule comparison | free |
| `backtest_strategy` | Backtest a rule-based strategy on your own price bars | free |
| `pine_script_check` | Pine Script repaint and v6 check | free |
| `killzone_times` | ICT killzone times | free |
| `forex_sessions` | Forex market sessions | free |
| `forex_position_size` | Forex position size | free |
| `gold_lot_size` | Gold (XAUUSD) lot size | free |
| `futures_position_size` | Futures position size | free |
| `crypto_fixed_risk_size` | Crypto futures fixed-risk position size | free |
| `killzone_study` | Killzone study counts | free |
| `prop_firm_rule_changes` | Prop firm rule change log | free |
| `listing_pump_stats` | Crypto listing pump and retrace stats | free |
| `token_unlock_impact` | Token unlock price impact stats | free |
| `gap_fill_probability` | Opening gap fill probability stats | free |
| `orb_breakout_stats` | Opening range breakout (ORB) stats | free |
| `asset_correlation_break` | Cross-asset correlation and 2-sigma divergence | free |
| `macro_event_reaction` | Macro economic release reaction ranges | free |
| `stock_earnings_moves` | 12-quarter US stock earnings moves | free |
| `stock_dilution_risk` | SEC EDGAR stock dilution risk and cash runway | free |
| `market_seasonality_profile` | 10 to 15-year market seasonality profile | free |
| `crypto_funding_arb_spreads` | Cross-exchange crypto perpetual funding spreads | free |
| `dividend_recovery_days` | 5-year ex-dividend recovery days and tax drag | free |
| `prop_vps_ea_rules` | Prop firm VPS, VPN and EA rules | free |
| `prop_copy_trading_rules` | Futures prop firm trade copier rules | free |
| `prop_automation_rules` | Futures prop firm bot and automation rules | free |
| `futures_market_hours` | CME futures market hours and holidays | free |
| `futures_contract_specs` | Futures contract specs and move value | free |
| `futures_margin` | Futures margin and notional value | free |
| `futures_roll_calendar` | Futures roll and expiry calendar | free |
| `pine_v6_convert` | Pine Script v5 to v6 converter | free |
| `convert_to_pine` | Convert MQL4, MQL5, NinjaScript, thinkScript or cTrader code to Pine Script | free |
| `pine_to_mql5_plan` | Pine Script to MQL5 port plan | free |
| `mql5_ea_check` | MQL5 Expert Advisor source check | free |
| `pine_compiler_error` | Pine Script compiler error explained | free |
| `tradingview_webhook_check` | TradingView webhook alert message check | free |
| `technical_indicators` | Technical indicator values on your own price bars | free |
| `trade_journal_stats` | Trade journal stats in R | free |
| `risk_of_ruin` | Risk of ruin for a win rate, reward and risk per trade | free |
| `monte_carlo_equity` | Monte Carlo equity paths for a win rate, reward and risk per trade | free |
| `prop_account_status` | Prop account status from its own days | free |
| `prop_firm_finder` | Prop firms by what they allow | free |

## One question, several calls

Most trading questions take more than one tool: a futures prop day needs the market clock, the firm's limits, the contract's value and the roll date; a firm-by-firm answer needs one call per firm; a journal needs one call per trade. Make every call the question needs rather than guessing a part of it.

- Before a loop over a list (firms, trade times, symbols), run two or three, check the answers parse and make sense, then run the rest.
- The free tools have no price. Their limit is 600 requests in 10 minutes per network, far above one task: no need to ask before a loop of free calls.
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
