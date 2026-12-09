---
name: killzones
description: "Which ICT killzone held the day's high and low most often on 5-minute candles (Bitcoin, Ether or gold), against each window's share of the day and a random walk's, with the number of days counted. Use when someone asks whether ICT killzones hold the day's high or low, how often the high or low forms in the London or New York killzone, or wants killzone statistics for gold, Bitcoin or Ether."
argument-hint: "[ETHUSDT or XAUUSD]"
disable-model-invocation: true
---

# Where the day's high and low form, by ICT killzone

Answer with ProEA's tools, not from memory: prop firm rules change every few weeks, and session times move with daylight saving.

**The question, as written for the example:** Using ProEA, on Bitcoin's 5-minute candles, which ICT killzone held the day's high most often, and how does that compare with the window's share of the day and a random walk's share? Say how many days were counted.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (market, if not Bitcoin: ETHUSDT or XAUUSD); if they'd rather see the example, ask it as written.

**Calls:** killzone_study (market BTCUSDT; ETHUSDT and XAUUSD work the same way). Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each rule with the date it was read and the firm's own page; each statistic with its sample; link the proea.app page each tool names. Say once that a firm can change a rule after its read date.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

This question on the web, with what the tools count: https://proea.app/en/agents/killzone-study
