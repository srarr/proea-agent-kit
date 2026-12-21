# Prop firms by what they allow

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, which prop firms allow an expert adviser running on a VPS? I trade forex and gold on MT5. Group them by what their own pages say, tell me the conditions each one attaches, and give the date each rule was read.

**In Claude Code with the plugin:** `/proea:firms a trade copier and a bot, futures` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `prop_firm_finder` | `{"needs":["automation","vps"],"market":"cfd_forex"}` | 12 forex and CFD firms in scope. Their pages allow both: none. Allow both, with conditions: Blue Guardian, FTMO, FundedNext. Not settled (a page is silent, two pages differ, or one wasn't read): Alpha Capital Group, AquaFunded, E8 Markets, Funded Trading Plus, FundingPips, FXIFY, The5ers. Refuse one: Goat Funded Trader, Maven Trading. Each firm's row quotes the reading with the date it was read. Firms are in name order inside a group; none is ranked. |

One call. A trade copier or a VPN is one more entry in needs; market futures gives the futures firms. A firm that was not read for a need is listed as not settled, never as refused.

The page: [proea.app/en/agents/prop-firms-by-what-they-allow](https://proea.app/en/agents/prop-firms-by-what-they-allow?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
