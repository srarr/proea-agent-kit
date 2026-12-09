---
name: pine
description: "An MQL4 (or MQL5, NinjaScript, thinkScript or cTrader) indicator or strategy translated to Pine Script v6, the lines left to finish by hand, and a repaint and v6 check of the result, with where to compile it. Use when someone wants an MT4 or MT5 indicator or EA, a NinjaScript, a thinkScript or a cTrader script converted to TradingView Pine Script, or asks whether the converted script repaints."
argument-hint: "[language if not MQL4, then the code]"
disable-model-invocation: true
---

# Convert an MT4 indicator to Pine Script and check it

Answer with ProEA's tools, not from memory: the converter and the checker read every line, and Pine Script v6 rejects code that v5 accepted.

**The question, as written for the example:** Using ProEA, convert the MQL4 indicator below to Pine Script v6, then check the Pine for repaint risks and anything v6 rejects. List the lines I have to finish by hand, and tell me where to compile it. (Paste your .mq4 code below this line.)

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (the source language if not MQL4 (MQL5, NinjaScript, thinkScript or cTrader); paste the code in your next message); if they'd rather see the example, ask it as written.

**Calls:** convert_to_pine then pine_script_check on its result: two calls (pine_compiler_error if TradingView then prints an error). Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. The Pine code in one block; each line left to finish by hand, with its source line; each check finding, with its line; and that the code is not compiled until it is pasted into TradingView's Pine Editor. Link the proea.app page each tool names.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/mt4-to-pine-check
