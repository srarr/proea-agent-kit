---
name: pine-check
description: "A repaint, lookahead and closed-bar check of a TradingView Pine Script, each finding with its line and its fix; a v5 script converted to v6 and checked again; and its alert message checked for its webhook receiver. Use when someone shares their own Pine Script and asks whether it repaints, looks ahead, waits for the bar to close or will run on Pine v6, or whether its alert message will work with their webhook."
argument-hint: "[the whole Pine Script; its alert message and webhook receiver if it sends one]"
disable-model-invocation: true
---

# Check a Pine Script for repainting, lookahead and closed bars

Answer with ProEA's tools, not from memory: the check reads every line, and a script TradingView accepts can still read a bar before it closes.

**This skill checks. It doesn't write.** Writing a script from an idea isn't its job: say so in a line, and check the script once there is one. It changes no line on its own: it reports each finding with its line and its fix. If the human asks you to apply the fixes, change only the lines the findings name, return the whole script, and list each change with its line.

**The human's script:** $ARGUMENTS

No script yet? Ask for it in one line: the whole script, from its `//@version` line to the last line.

**Calls,** in this order. Without a ProEA account the server answers 5 tool calls in 24 hours for one network, so make these and no others:

1. `pine_script_check` with `code`: the script exactly as given.
2. If its `version` is 5: `pine_v6_convert` with the same `code`, then `pine_script_check` again on the `code` it returns. Each row of `decisions` says which behaviour the returned code keeps (`in_force`): name each one, and call `pine_v6_convert` again with `choices` only if the human picks the other. Version 4 or older: TradingView's Pine Editor converts it to v5 first. Say so, and check the v5 script once they have it.
3. If the script sends a webhook (an `alert()` call or an `alert_message`): `tradingview_webhook_check` with `message` (the alert's Message box, as typed), `receiver` (`custom`, `traderspost`, `pineconnector`, `crosstrade`, `pickmytrade`, `3commas`, `discord`, `telegram`) and `source` (`strategy` or `indicator`). Ask for the message and the receiver if you don't have them. No webhook: skip this call.

**Read the answers:**

- `repaint_findings`: each with its line, what it does and its fix. The check reads the code; it doesn't run it. Read each line it names. If the line already does what the fix asks (an expression indexed `[1]` on the next line of a long call, say), say so rather than repeat the finding.
- `metrics.waits_for_bar_close`: `false` means nothing in the script tests `barstate.isconfirmed`, so a signal or an `alert()` can show or fire while the bar is still forming, and be gone when it closes. A `strategy()` with `calc_on_every_tick` and `calc_on_order_fills` off answers `true` without the test: TradingView runs it only when a bar closes, its `alert()` calls included.
- `v6_findings`: what v6 rejects or runs differently, with `compiler_says`, TradingView's own message, where one applies.
- The webhook answer: `ready`, each issue with its fix, and `sample_as_received`, the message as the receiver would get it.

**The closed-bar pattern,** for a fix the findings ask for: the higher timeframe's last finished bar, every `ta.*` call on every bar, and a decision only once the bar has closed.

```pine
//@version=6
// License: MIT — © 2026 ProEA (FLAWLESS FRANCIUM CO., LTD.)
// SPDX-License-Identifier: MIT
indicator("Closed-bar pattern", overlay = true)

// The last finished day's close: [1] with lookahead on, so history and the live chart read the same value.
dailyClose = request.security(syminfo.tickerid, "D", close[1], lookahead = barmerge.lookahead_on)

// Every ta.* call at the top level, so it runs on every bar.
fast = ta.ema(close, 20)
crossUp = ta.crossover(close, fast)

// Decide only once the bar has closed.
longSignal = barstate.isconfirmed and crossUp and close > dailyClose

plot(fast, "EMA 20", color.blue)
plot(dailyClose, "Last daily close", color.gray)
plotshape(longSignal, "Long", shape.triangleup, location.belowbar, color.green)
if longSignal
    alert("Long " + syminfo.ticker + " at " + str.tostring(close), alert.freq_once_per_bar_close)
```

**Answer:** one reply. The check's `verdict_headline` and the script's version; each finding with its line, what it does on the chart in plain words, and its fix; for a converted script, the v6 code in one block, each decision and the behaviour it keeps, and the converted code's own check; the webhook issues and the message as it would arrive. Then say that nothing was compiled: the human pastes the script into TradingView's Pine Editor and adds it to the chart, and the Pine Editor gives the verdict. Never say the script compiles, is fixed or doesn't repaint. Link the proea.app page each tool names.

A Pine Editor error to work through: `/proea:pine-fix`.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

The same check in a browser: https://proea.app/en/tools/pine-script-checker?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=pine_check
