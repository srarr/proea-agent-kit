# Changelog

## Unreleased

- The free server has 46 read-only tools: `mql5_ea_check` (an MQL5 Expert Advisor source check) is now listed in the README and the guide skill.
- The README says what a call without an account gets (10 tool calls in any 24 hours per network) and what ProEA sells; the Complete Suite line matches `proea.app/en/pricing` (12 tools plus Pine Pro Library and 8 PDF guides, formerly the Founder Suite); two buyer-guide links go straight to their `/en/alternatives` pages.

## 1.1.0

- Four questions about your own prop account, as commands and MCP prompts: `/proea:account`, `/proea:mt5`, `/proea:autopsy`, `/proea:firms`. What today can still lose on each account, an MT5 or cTrader account read from the platform's own history, the day and the rule a failed account ended on, and the firms that allow an EA, a VPS, a VPN or a trade copier.
- Two tools behind them on the free server, `prop_account_status` and `prop_firm_finder`: 45 read-only tools and 14 worked questions now.
- One question about measured statistics, `/proea:orb`: how often the opening range breakout and the gap fill worked on one market, each figure with its number of sessions and the date measured.
- Real runs of twelve questions in `examples/`. The accounts in the four account questions are made up, and each example says so.

## 1.0.1

- Every skill's description now says when it applies ("Use when someone …").
- The plugin manifest: a description that opens with the prop firm rules and names the firms, a display name ("ProEA Trading Tools") and 25 keywords.
- The tool table follows the server's list, which opens with the prop firm checks.

## 1.0.0

- The free server, `https://proea.app/api/mcp`: 43 read-only tools, and nine worked questions as MCP prompts.
- The Claude Code plugin: the server, the guide skill, and the nine questions as commands (`/proea:killzones`, `/proea:prop`, `/proea:day`, `/proea:limits`, `/proea:bots`, `/proea:news`, `/proea:desk`, `/proea:pine`, `/proea:backtest`).
- Real runs of seven questions in `examples/`.
- A Gemini CLI extension manifest at the root (`gemini-extension.json`): the server.
