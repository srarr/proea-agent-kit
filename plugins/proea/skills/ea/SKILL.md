---
name: ea
description: "MQL5 Expert Advisor source read for what a trade server rejects, what is left over from MQL4 and what the code does that prop firms write rules about, then the firm's own rule on each, with the date it was read. Not compiled. Use when someone has an MT5 Expert Advisor's source (.mq5) and asks whether it could run on a prop firm account, why the trade server rejects its orders, or whether a firm's rules cover its martingale, grid or missing stop loss."
argument-hint: "[the firm and account if not an FTMO Challenge, then the .mq5 code]"
disable-model-invocation: true
---

# Check an MT5 Expert Advisor before a prop challenge

Answer with ProEA's tools, not from memory: the check reads every line against MetaQuotes' own pages, and a prop firm's rules change every few weeks. Writing the code, compiling it and running the Strategy Tester stay yours (with MetaTrader's own MCP servers where they are connected).

**The question, as written for the example:** Using ProEA, check the MQL5 Expert Advisor below before I run it on an FTMO Challenge. Tell me what a trade server would reject, what is left over from MQL4, and what the code does that prop firms write rules about. Then quote FTMO's own rule on each of those, with the date it was read. (Paste your .mq5 code below this line.)

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (the firm and account if not an FTMO Challenge; paste the .mq5 code in your next message); if they'd rather see the example, ask it as written.

**Calls:** mql5_ea_check then ftmo_rules once for each practice it found, and prop_vps_ea_rules: three or more calls. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each finding with its lines, the trade server's return code where it has one, and the fix; the firm's own words on each practice the check found, with the date they were read; and that nothing was compiled or run, so MetaEditor's compiler and a Strategy Tester run come next. Never say the code would pass a challenge. Link the proea.app page each tool names.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/mt5-ea-prop-check
