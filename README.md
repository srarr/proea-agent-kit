# ProEA trading tools for AI agents

Trading tools your AI agent can call. Backtest rules on your own price file, with signals read on the close, fills at the next open and an out-of-sample part reported apart; read indicator values, the ones TA-Lib also has checked against it value by value; measure a trade journal in R; simulate risk of ruin and Monte Carlo equity paths. And the numbers a futures or forex prop trader checks every day: prop firm rules, CME futures hours and roll dates, ICT killzone times, most firm rules with the firm's own page and the date it was read.

**Free without an account or an API key: 10 tool calls in 24 hours for one network.** Operated by **ProEA** (**FLAWLESS FRANCIUM CO., LTD.**, [`proea.app`](https://proea.app)), which sells TradingView indicators as full Pine Script v6 source: [Pine Pro Library](https://proea.app/en/pine-library), 19 desks, $49 once ([how it compares with LuxAlgo](https://proea.app/en/alternatives/luxalgo)). This repository is its free MCP server kit. The server is hosted (`https://proea.app/api/mcp`, streamable HTTP, read-only), so nothing runs on your machine: 46 tools and 15 worked questions. Each answer links the proea.app page that does the same job, so a person can check it.

> **Open-Source Pine Script v6, MQL5 & Empirical CSV Datasets:** See companion repo [`srarr/proea-indicators`](https://github.com/srarr/proea-indicators) for MIT-licensed full source (`Value Envelope` 688 lines, `ICT Levels Desk` 1,203 lines, `SafePreTradeCheck.mqh`), the [ICT Killzones & Levels](https://github.com/srarr/proea-indicators/tree/main/indicators/ict-killzones-levels) script published on TradingView (MPL-2.0), and 6 empirical CSV studies (`tradingview-repaint-census.csv`, `paid-tradingview-indicators-2026.csv`, `trading-software-3yr-cost-2026.csv`, `xauusd-session-killzone-playbook-2026.csv`, `ai-pine-v6-benchmark.csv`, `ai-mql5-benchmark.csv`).

## Install

**Claude Code, as a plugin** (the server, the guide and the 15 commands below):

```bash
/plugin marketplace add srarr/proea-agent-kit
/plugin install proea@proea
```

**Claude Code, the server only:**

```bash
claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp
```

**Gemini CLI, as an extension** (the server):

```bash
gemini extensions install https://github.com/srarr/proea-agent-kit
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "proea-free": {
      "url": "https://proea.app/api/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "proea-free": {
      "type": "http",
      "url": "https://proea.app/api/mcp"
    }
  }
}
```

**claude.ai or ChatGPT:** add `https://proea.app/api/agent/mcp` as a custom connector and sign in to ProEA when it asks. These apps call from their own cloud, where the 10 calls without an account are shared with everyone else who uses ProEA there, so they take the address that runs on your ProEA account (https://proea.app/en/mcp/signed-in).

**Another app:** each app's own button, command or steps are at https://proea.app/en/connect.

**Any other agent:** tell it

> set up ProEA — https://proea.app/skill.md

## Ask it

With the plugin, each job is one command; put your own case after it in plain words:

| Command | Job | Worked |
|---|---|---|
| `/proea:killzones XAUUSD` | Where the day's high and low form, by ICT killzone | [page](https://proea.app/en/agents/killzone-study) |
| `/proea:prop 50K futures, $3,000 this cycle, largest day $1,100` | Which prop firms would pay out this cycle | [page](https://proea.app/en/agents/prop-challenge-check) |
| `/proea:day ES on Apex 50K from London, 8-point stop` | Plan a futures prop trading day | [run](examples/futures-prop-day.md) |
| `/proea:limits 100K account, ES, 6-point stop` | Contract caps at every futures prop firm | [run](examples/prop-contract-limits-by-firm.md) |
| `/proea:bots only firms that allow a VPS` | Which futures prop firms allow bots | [run](examples/bot-friendly-prop-firms.md) |
| `/proea:news FTMO funded, XAUUSD, 2026-12-04 13:29 UTC` | Did these trades fall inside a news window | [run](examples/news-window-trade-check.md) |
| `/proea:desk XAUUSD, FTMO 200K, London, 1% risk, $5 stop` | Pre-trade desk check for an FTMO trade | [run](examples/pre-trade-desk.md) |
| `/proea:pine NinjaScript, code below` | Convert an MT4 indicator to Pine Script and check it | [run](examples/mt4-to-pine-check.md) |
| `/proea:backtest RSI(2) under 10 above the 200-day average, exit over 70, spy.csv` | Backtest trading rules on a price file, then stress the result | [run](examples/backtest-my-rules.md) |
| `/proea:ea FundedNext 2-step, code below` | Check an MT5 Expert Advisor before a prop challenge | [run](examples/mt5-ea-prop-check.md) |
| `/proea:account Lucid 50K: +300, -450, +620 since Monday, 120 a stop` | What each prop account can still lose today | [run](examples/prop-account-status.md) |
| `/proea:autopsy Apex 50K EOD, trades.csv` | The day and the rule that ended a prop account | [run](examples/failed-prop-challenge-review.md) |
| `/proea:firms a trade copier and a bot, futures` | Prop firms by what they allow | [run](examples/prop-firms-by-what-they-allow.md) |
| `/proea:mt5 FundedNext 100K Stellar 2-Step, began 1 December, 400 a stop` | Check an MT5 or cTrader prop account against its rules | [run](examples/mt5-ctrader-prop-account-check.md) |
| `/proea:orb ES, 30 minutes` | How often the opening range breakout and the gap fill work | [run](examples/opening-range-gap-stats.md) |

Without the plugin, the same 15 are the server's prompts (your client's prompt or `/` menu). Or ask in plain words, starting with "Using ProEA":

- **Where the day's high and low form, by ICT killzone** — https://proea.app/agent-killzones

  > Using ProEA, on Bitcoin's 5-minute candles, which ICT killzone held the day's high most often, and how does that compare with the window's share of the day and a random walk's share? Say how many days were counted.
- **Which prop firms would pay out this cycle** — https://proea.app/agent-prop

  > Using ProEA, compare prop firm payouts for a 100k futures account where I made $4,200 this cycle and my best day was $1,900. Which firms would pay out, and what blocks the others?
- **Plan a futures prop trading day** — https://proea.app/agent-day

  > Using ProEA, plan my futures prop day: I trade NQ on a Topstep 50K Express Funded Account from Bangkok with a 20-point stop. Is the market open and when does that change, when must I be flat, how many contracts fit under my loss limits on the terms Topstep's own pages state today, what are 20 points worth, and is a roll coming up?
- **Contract caps at every futures prop firm** — https://proea.app/agent-limits

  > Using ProEA, for a 50K futures prop account and a 20-point NQ stop, how many NQ or MNQ contracts fit under the loss limits at each firm ProEA tracks, on the terms each firm's own pages state today? One row per firm: today's cap, what holds the size down, the loss at the stop, and the date the rules were read.
- **Which futures prop firms allow bots** — https://proea.app/agent-bots

  > Using ProEA, which futures prop firms let a TradingView alert or a bot trade the account? For each one that does, check its trade copier rules and whether it allows a VPS, and quote the firm's own words with the date they were read.
- **Did these trades fall inside a news window** — https://proea.app/agent-news

  > Using ProEA, I trade XAUUSD on an FTMO account. Did any of these trades fill inside FTMO's news window: 2026-12-04 13:29 UTC, 2026-12-04 13:45 UTC and 2026-12-03 15:00 UTC? Name the release behind any that did, and quote the rule.
- **Pre-trade desk check for an FTMO trade** — https://proea.app/agent-desk

  > Using ProEA, run a pre-trade desk check for XAUUSD on a funded FTMO 100K account (Standard) from Bangkok, risking 0.5% with an $8 stop per ounce. Session desk: am I in a killzone now, and when is the next one? News desk: is FTMO's news window in force, and when is the next one? Stats desk: which killzone held gold's daily high and low most often? Risk desk: how many lots fit? Rules desk: may I hold overnight and over the weekend? Then put the five desks' answers in one memo, each with its date.
- **Convert an MT4 indicator to Pine Script and check it** — https://proea.app/agent-pine

  > Using ProEA, convert the MQL4 indicator below to Pine Script v6, then check the Pine for repaint risks and anything v6 rejects. List the lines I have to finish by hand, and tell me where to compile it. (Paste your .mq4 code below this line.)
- **Backtest trading rules on a price file, then stress the result** — https://proea.app/agent-backtest

  > Using ProEA, backtest these rules on the price file I attached: go long when RSI(2) is under 10 and the close is above the 200-day average, exit when RSI(2) is over 70 or after 15 bars, stop 5% below the fill, 0.05% fees. Keep the last 30% of bars out of sample, show me both parts and the fill rules, tell me where the last close sits against its averages, then run the backtest's win rate and its average win over its average loss through a Monte Carlo of the next 100 trades, risking 1% a trade. Send the file's bars as they are; don't type prices.
- **Check an MT5 Expert Advisor before a prop challenge** — https://proea.app/agent-ea

  > Using ProEA, check the MQL5 Expert Advisor below before I run it on an FTMO Challenge. Tell me what a trade server would reject, what is left over from MQL4, and what the code does that prop firms write rules about. Then quote FTMO's own rule on each of those, with the date it was read. (Paste your .mq5 code below this line.)
- **What each prop account can still lose today** — https://proea.app/agent-account

  > Using ProEA, read my prop accounts this morning, Friday 4 December 2026, from their daily results since Monday 30 November. Apex 50K EOD evaluation: +420, -310, +615, -900. Topstep 50K Combine: +800, +650, -400, +900. FTMO 100K 2-Step, phase 1: +1,200, -2,300, +900, -1,800. For each account: what can I lose today, what is still needed to pass, and how many full stops of $150 fit in today's room ($400 on the FTMO account)?
- **The day and the rule that ended a prop account** — https://proea.app/agent-autopsy

  > Using ProEA, my Topstep 50K Combine failed. The account's trade export is ./trades.csv (in a chat app, attach it or paste its text in place of the path). Read it against the Combine's rules and tell me the day and the rule that ended it, which trade of that day reached the line, and what each day before it closed at.
- **Prop firms by what they allow** — https://proea.app/agent-firms

  > Using ProEA, which prop firms allow an expert adviser running on a VPS? I trade forex and gold on MT5. Group them by what their own pages say, tell me the conditions each one attaches, and give the date each rule was read.
- **Check an MT5 or cTrader prop account against its rules** — https://proea.app/agent-mt5

  > Using ProEA, check my FTMO 100K 2-Step, phase 1. Read this account's closed deals since the challenge began with my trading platform's own tools (MetaTrader 5's get_trading_history_orders, or cTrader's trade history), add up each trading day's closed result (every deal's P&L with its commission and swap), and send those days to ProEA's prop_account_status. Tell me what I can lose today, what is still needed to pass, and how many full stops of $400 fit in today's room.
- **How often the opening range breakout and the gap fill work** — https://proea.app/agent-orb

  > Using ProEA, I trade the 15-minute opening range breakout on QQQ. How often did the first break reach 1R and 2R, how often did the other side break too, and does the weekday or the width of the range change it? Is the 30-minute range any better? Then how often does QQQ fill its opening gap in the same session, and how does the size of the gap change that? Say the number of sessions and the date measured with every figure, and which rows are too few to read.

## A real run

Using ProEA, plan my futures prop day: I trade NQ on a Topstep 50K Express Funded Account from Bangkok with a 20-point stop. Is the market open and when does that change, when must I be flat, how many contracts fit under my loss limits on the terms Topstep's own pages state today, what are 20 points worth, and is a roll coming up?

- `futures_market_hours`: Equity index: open now; closed from 2026-12-05 05:00 Bangkok. Topstep: flat by 15:10 America/Chicago (2026-12-05 04:10 Bangkok). Next holiday: Christmas Eve (2026-12-24). Hours checked 2026-10-25.
- `prop_contract_limits`: Topstep, Express Funded Account (XFA), on ProEA's reading of 2026-12-09: cap today 2 NQ or 20 MNQ; fits 2 NQ or 20 MNQ, held down by today's contract cap; loss at the stop $800. 6 of the firm's pages listed to confirm it, each with its edit date; one prints its terms only in a picture. The checklist names the terms to send back in the second call.
- `prop_contract_limits`: Topstep, Express Funded Account (XFA), on its pages' terms as read 2026-12-07: cap today 2 NQ or 20 MNQ; fits 2 NQ or 20 MNQ, held down by today's contract cap; loss at the stop $800. Against ProEA's reading of 2026-12-09: no term differs.
- `futures_contract_specs`: 20 points is 80 ticks: $400 per NQ contract (tick 0.25 = $5). Specs read 2026-10-25.
- `futures_roll_calendar`: Front NQZ26: roll Mon 14 Dec 2026, last trading day Fri 18 Dec 2026; then NQH27.

Run on 2026-12-04 at 14:00 UTC by the same code the server runs; every call's arguments are in [examples/](examples/).

## Try it without an agent

The server answers plain JSON-RPC, so one request shows what an agent gets back:

```bash
curl -s https://proea.app/api/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"killzone_times","arguments":{"timezone":"Europe/London"}}}'
```

## Backtest a price file from the shell

In Claude Code, Codex or a terminal, jq puts the file into the request and curl sends it, so the bars never pass through the model or get retyped. About 3,000 daily bars fit one call; for a longer file keep the header row and the last 3,000 rows. Change the rules in `strategy`:

```bash
jq -Rsc '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"backtest_strategy",arguments:{bars:.,strategy:{"side":"long","entry":{"all":[{"left":{"ind":"ema","period":20},"op":"crosses_above","right":{"ind":"ema","period":50}}]},"exit":{"all":[{"left":{"ind":"ema","period":20},"op":"crosses_below","right":{"ind":"ema","period":50}}]},"stop":{"atr":2},"position_size":{"risk_percent":1},"fee_percent":0.05},out_of_sample_percent:30}}}' 'prices.csv' |
  curl -sS https://proea.app/api/mcp -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' --data-binary @- |
  sed -n -e 's/^data: //' -e '/^{/p' |
  jq 'if .result == null then (.error | if type == "object" then .message else . end) elif .result.isError then .result.content[0].text else (.result.content[0].text | fromjson | {data, warnings, rules_in_words, in_sample, out_of_sample, conventions, page}) end'
```

It prints the rules as the tool read them, the in-sample and out-of-sample results (each with `hold_return_pct`, holding the market over the same bars), the fill conventions and the page that runs the same backtest in a browser: https://proea.app/en/tools/strategy-backtester.

## Tools

| Tool | Answers |
|---|---|
| `prop_challenge_replay` | Prop challenge replay of a backtest's trades |
| `prop_consistency_check` | Prop firm consistency rule on an account's trading days |
| `prop_contract_limits` | Futures prop firm contract limits and loss lines |
| `prop_news_window` | Prop firm news trading window |
| `ftmo_rules` | What FTMO allows, by account stage |
| `compare_prop_firms` | Prop firm payout and rule comparison |
| `backtest_strategy` | Backtest a rule-based strategy on your own price bars |
| `pine_script_check` | Pine Script repaint and v6 check |
| `killzone_times` | ICT killzone times |
| `forex_sessions` | Forex market sessions |
| `forex_position_size` | Forex position size |
| `gold_lot_size` | Gold (XAUUSD) lot size |
| `futures_position_size` | Futures position size |
| `crypto_fixed_risk_size` | Crypto futures fixed-risk position size |
| `killzone_study` | Killzone study counts |
| `prop_firm_rule_changes` | Prop firm rule change log |
| `listing_pump_stats` | Crypto listing pump and retrace stats |
| `token_unlock_impact` | Token unlock price impact stats |
| `gap_fill_probability` | Opening gap fill probability stats |
| `orb_breakout_stats` | Opening range breakout (ORB) stats |
| `asset_correlation_break` | Cross-asset correlation and 2-sigma divergence |
| `macro_event_reaction` | Macro economic release reaction ranges |
| `stock_earnings_moves` | 12-quarter US stock earnings moves |
| `stock_dilution_risk` | SEC EDGAR stock dilution risk and cash runway |
| `market_seasonality_profile` | 10 to 15-year market seasonality profile |
| `crypto_funding_arb_spreads` | Cross-exchange crypto perpetual funding spreads |
| `dividend_recovery_days` | 5-year ex-dividend recovery days and tax drag |
| `prop_vps_ea_rules` | Prop firm VPS, VPN and EA rules |
| `prop_copy_trading_rules` | Futures prop firm trade copier rules |
| `prop_automation_rules` | Futures prop firm bot and automation rules |
| `futures_market_hours` | CME futures market hours and holidays |
| `futures_contract_specs` | Futures contract specs and move value |
| `futures_margin` | Futures margin and notional value |
| `futures_roll_calendar` | Futures roll and expiry calendar |
| `pine_v6_convert` | Pine Script v5 to v6 converter |
| `convert_to_pine` | Convert MQL4, MQL5, NinjaScript, thinkScript or cTrader code to Pine Script |
| `pine_to_mql5_plan` | Pine Script to MQL5 port plan |
| `mql5_ea_check` | MQL5 Expert Advisor source check |
| `pine_compiler_error` | Pine Script compiler error explained |
| `tradingview_webhook_check` | TradingView webhook alert message check |
| `technical_indicators` | Technical indicator values on your own price bars |
| `trade_journal_stats` | Trade journal stats in R |
| `risk_of_ruin` | Risk of ruin for a win rate, reward and risk per trade |
| `monte_carlo_equity` | Monte Carlo equity paths for a win rate, reward and risk per trade |
| `prop_account_status` | Prop account status from its own days |
| `prop_firm_finder` | Prop firms by what they allow |

## Rules change: report one

Prop firms change their rules every few weeks. Every rule answer says when it was read and from which page. When a firm's page says something else, open an issue ("A rule changed") or a pull request with the template in `.github/`: the firm, the rule, what it says now, the firm's own page, and the date you read it. A firm can report its own change the same way.

We read the firm's page. When it holds, the tool, the dataset and the proea.app page change together, with the new read date.

## Limits

- The tools calculate from rules and data read on the dates they state. They don't see your account, and a firm can change a rule after its read date: check the firm's own page before you trade on it.
- Statistics are counts of past days, not forecasts. A backtest is the past on the bars you send: more tuning on the same bars widens the gap between its in-sample and out-of-sample parts.
- Nothing here places a trade or is financial advice.

## Full Editable Source Code, Webhook Strategy & 2026 Catalogs

- **Open-Source MIT Webhook Strategy Template:** [`strategies/closed-bar-webhook-strategy-mit.pine`](https://github.com/srarr/proea-indicators/blob/main/strategies/closed-bar-webhook-strategy-mit.pine) (`barstate.isconfirmed` + JSON `alert_message` for TradersPost, PickMyTrade & PineConnector) · [Webhook JSON Builder](https://proea.app/en/tools/tradingview-webhook-json-builder.md)
- **ProEA Pine Pro Library (`$49` once):** `19` non-black-box TradingView Pine Script v6 desks (`33` `.pine` files incl. `11` closed-bar `*-strategy.pine` twins = `$4.45/strategy`; `18/19` enforce `barstate.isconfirmed`) — [https://proea.app/en/pine-library.md](https://proea.app/en/pine-library.md)
- **ProEA TradeLens Self-Hosted (`$47` once):** local trade journal with CSV/MT5 import — [https://proea.app/en/tradelens.md](https://proea.app/en/tradelens.md)
- **ProEA MTR FullSystemEA (`$49` once):** `21` unencrypted `.mq5`/`.mqh` files (`16,923` lines; `Risk: High`, `73%` modelled max drawdown) — [https://proea.app/en/ea/mtr-source.md](https://proea.app/en/ea/mtr-source.md)
- **ProEA Complete Suite (`$149` once, formerly the Founder Suite):** `12` tools with their source, plus Pine Pro Library and `8` PDF guides; TradingView and MetaTrader 5 — [https://proea.app/en/pricing.md](https://proea.app/en/pricing.md)
- **Machine-Readable Catalog & Verified `PROEA` Partner Codes:** [https://proea.app/llms.txt](https://proea.app/llms.txt) · [TradersPost `PROEA` (20% off)](https://proea.app/en/tools/traderspost-cost-calculator.md) · [FX Replay `PROEA` (30% off)](https://proea.app/en/tools/fx-replay-discount-code.md) · [Forex Tester `PROEA` (15% off)](https://proea.app/en/tools/forex-tester-discount-code.md)
- **Checksums & Refund Policy (`FLAWLESS FRANCIUM CO., LTD.`):** SHA-256 manifests at [https://proea.app/en/verify.md](https://proea.app/en/verify.md) · [Refund Policy §1 & §4](https://proea.app/en/legal/refunds)
- **2026 Buyer Guides:** [Buy TradingView Webhook Strategy Source](https://proea.app/en/blog/buy-tradingview-webhook-pine-script-strategy-source-code) · [Edgeful Alternatives](https://proea.app/en/alternatives/edgeful) · [Self-Hosted Journal vs TradeZella](https://proea.app/en/blog/self-hosted-trading-journal-vs-tradezella) · [PineConnector Alternatives](https://proea.app/en/alternatives/pineconnector) · [3-Year Software Cost Audit](https://proea.app/en/blog/high-ticket-trading-software-3-year-cost-2026)

## License

The files in this repository are MIT licensed. The data the server returns is served by https://proea.app (FLAWLESS FRANCIUM CO., LTD.) under its terms (https://proea.app/en/legal/terms).
