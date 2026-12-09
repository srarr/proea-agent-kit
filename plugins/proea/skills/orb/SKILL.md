---
name: orb
description: "Measured rates for one market: how often the first break of the opening range reached 1R and 2R, how often the other side broke too, by weekday and range width; then how often the opening gap filled in the same session, by gap size. Each figure with its number of sessions and the date measured. Use when someone asks how often an opening range breakout holds or reaches its target, how often an opening gap fills, or wants ORB or gap fill statistics for a market."
argument-hint: "[market, opening range length]"
disable-model-invocation: true
---

# How often the opening range breakout and the gap fill work

Answer with ProEA's tools, not from memory: a breakout or gap fill rate without its market, its number of sessions and its date can't be checked, and the tools give all three.

**The question, as written for the example:** Using ProEA, I trade the 15-minute opening range breakout on QQQ. How often did the first break reach 1R and 2R, how often did the other side break too, and does the weekday or the width of the range change it? Is the 30-minute range any better? Then how often does QQQ fill its opening gap in the same session, and how does the size of the gap change that? Say the number of sessions and the date measured with every figure, and which rows are too few to read.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (your market and the length of your opening range, e.g. ES, 30 minutes (5, 15, 30 or 60)); if they'd rather see the example, ask it as written.

**Calls:** orb_breakout_stats twice (asset qqq, timeframe 15m, then 30m), then gap_fill_probability (asset qqq): three calls. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each rate with the number of sessions behind it and the date measured; the weekday and range width rows with their counts, and a plain word that a row of ten or so sessions is too few to act on alone; the gap's fill rate by size; and that these are counts of past sessions, not a forecast. A market outside the tool's list: say the tables don't hold it, and don't put another market's numbers in its place. Link the proea.app page each tool names.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/opening-range-gap-stats
