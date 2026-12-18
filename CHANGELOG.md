# Changelog

## 1.2.0

- One question for an MT5 Expert Advisor, `/proea:ea`: what a trade server would reject in the source, what is left over from MQL4, and what the code does that prop firms write rules about, with the firm's own rule on each and the date it was read.
- One tool behind it, `mql5_ea_check`: 46 read-only tools and 15 worked questions now.
- Real runs of 13 questions in `examples/`.
- Without an account the server answers 10 tool calls in 24 hours for one network. The manifests, the README and the guide say so.
- claude.ai and ChatGPT call from their own cloud, where the calls without an account are shared with everyone else who uses the app: the README gives them the address that runs on a ProEA account.
- The guide lists the jobs your agent can do itself (a position size, session times, indicator values, journal statistics, risk of ruin, Pine fixes, a webhook message), with the method for each and what a call adds, and the jobs to call the server for.
- README only (not written by the site's kit script): who operates the server and what ProEA sells; the companion repository's ICT Levels Desk is 1,203 lines, with a link to ICT Killzones & Levels (MPL-2.0); the Complete Suite line matches `proea.app/en/pricing` (12 tools plus Pine Pro Library and 8 PDF guides, formerly the Founder Suite); two buyer-guide links go straight to their `/en/alternatives` pages.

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
