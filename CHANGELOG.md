# Changelog

## 1.5.0

- One tool more on the server, `overfit_check`: whether luck could have made a trade list's result after as many versions as were tried, how many tries it holds up to, the cost a trade that ends it, how much of it a few trades carry, and the drop to expect. 47 read-only tools and 16 worked questions now.
- Without an account the server answers 5 tool calls in 24 hours for one network, where it answered 10. The manifests, the README and the guide say so.

## 1.4.0

- Two Pine Script commands, `/proea:pine-check` and `/proea:pine-fix`. The first checks your own script for repainting, lookahead and closed bars (`pine_script_check`), converts a v5 script to v6 and checks it again (`pine_v6_convert`), and checks its webhook alert for its receiver (`tradingview_webhook_check`). The second works through the Pine Editor's errors one at a time (`pine_compiler_error` for a message its list lacks). They check; they don't write a script from an idea, and they never say a script compiles. A worked run of the check is in `examples/pine-check.md`; the same 46 read-only tools.
- The README opens with the install: the plugin's two lines and the server-only command sit under the intro, and the stack test's one-liner follows. Codex CLI, Gemini CLI, Cursor, VS Code, claude.ai and ChatGPT are under Other apps.
- The TradersPost line under Free source and full desks says what ProEA earns on its code, and that TradersPost's FAQ puts a code's usual length at 12 months.
- A link to [srarr/prop-firm-skill](https://github.com/srarr/prop-firm-skill) for the prop firm skills alone, a code of conduct (the Contributor Covenant 2.1), and links from the README to the issue forms.
- The README is written by the site's kit script in full now, the lines first edited on GitHub included, so a release keeps them. The page link at the foot of each example carries the same tags as the README's proea.app links.

## 1.3.0

- One question for a trading bot's indicator filters, `/proea:stack`: which filter does the work. The rules run in full and again without each entry filter, every run from the same first bar, after fees and slippage and with an out-of-sample part; each filter's row says whether the trades changed and counts its unique vetoes (the bars on which it alone kept the entry shut). Then the full rules' win rate and payoff go through a Monte Carlo.
- `backtest_strategy` takes `remove_each` for that test, and reads two more indicators: McGinley Dynamic (`mcginley`, its constant k in `mult`) and Bollinger band width (`bbw`: the width, its average, or the width over its average). The same 46 read-only tools; 16 worked questions now.
- Real runs of 14 questions in `examples/`. The bot stack question's run is on made-up bars, and its example says so.
- README only (not written by the site's kit script): it opens with the stack question, a paste-in prompt for an agent, and the jq and curl one-liner that sends the stack with `remove_each`, with links to the free MIT Bot Stack strategy for TradingView and the page that runs the Bot Stack's own roles, each switchable, in a browser; a Codex CLI install (`codex mcp add` with `--url`, or `[mcp_servers]` in `~/.codex/config.toml`); the companion repository's lines move under Free source and full desks; the `skill.md` and `llms.txt` links carry the same tags as the other proea.app links.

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
