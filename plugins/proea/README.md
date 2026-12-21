# ProEA trading tools

Trading tools for Claude: 46 read-only tools on ProEA's hosted MCP server, a guide skill, and 16 worked questions and two Pine Script skills as commands. No account and no API key: the server answers 10 tool calls in 24 hours for one network.

## Install

In Claude Code (2.1.275 or later), one step:

```bash
/plugin install proea --marketplace srarr/proea-agent-kit
```

## What Claude can do with it

- Backtest rules on a price file you provide, with the out-of-sample part reported apart, run them again without each entry filter to see which one does the work, and read indicator values on the same bars.
- Replay a backtest's closed trades against a prop challenge's rules, check a payout's consistency rule, and look up a prop firm's rules with their source and the date they were read.
- Measure a trade journal in R, and simulate risk of ruin and Monte Carlo paths.
- Give CME futures hours, contract specs and roll dates, ICT killzone and session times in your time zone, and a position size for a named instrument.
- Check a Pine Script for repaint and lookahead risks and for what v6 rejects, check its webhook alert message, work through the Pine Editor's errors one at a time, and check or convert MQL, NinjaScript, thinkScript and cTrader code.

## Commands

- `/proea:killzones`: Where the day's high and low form, by ICT killzone
- `/proea:prop`: Which prop firms would pay out this cycle
- `/proea:day`: Plan a futures prop trading day
- `/proea:limits`: Contract caps at every futures prop firm
- `/proea:bots`: Which futures prop firms allow bots
- `/proea:news`: Did these trades fall inside a news window
- `/proea:desk`: Pre-trade desk check for an FTMO trade
- `/proea:pine`: Convert an MT4 indicator to Pine Script and check it
- `/proea:backtest`: Backtest trading rules on a price file, then stress the result
- `/proea:stack`: Which indicator in a trading bot does the work
- `/proea:ea`: Check an MT5 Expert Advisor before a prop challenge
- `/proea:account`: What each prop account can still lose today
- `/proea:autopsy`: The day and the rule that ended a prop account
- `/proea:firms`: Prop firms by what they allow
- `/proea:mt5`: Check an MT5 or cTrader prop account against its rules
- `/proea:orb`: How often the opening range breakout and the gap fill work
- `/proea:pine-check`: Check a Pine Script for repainting, lookahead and closed bars
- `/proea:pine-fix`: Fix a Pine Editor error, one at a time

## What it runs, sends and fetches

- It runs nothing on your machine: no hook, no script, no local server. The plugin is the address of one remote MCP server (`https://proea.app/api/mcp`), the guide skill and the commands above.
- A tool call sends what the question needs (a time zone, a balance, price bars, a trade list, a script) to proea.app and to no other service. It is read in the server's memory for that one answer and is not stored. Analytics count calls by the tool's name only. Without an account, the call limit counts each network's calls in the server's memory for 24 hours, and a restart clears it.
- `/proea:day` and `/proea:limits` have Claude open the prop firm's own public rules pages first, at the addresses the tools return, so a rule is read as it stands that day.
- An answer is a calculation on the data you send and on dated readings. It is not trading advice.

Privacy: https://proea.app/en/legal/privacy · Tools: https://proea.app/en/mcp · Source: https://github.com/srarr/proea-agent-kit · License: MIT
