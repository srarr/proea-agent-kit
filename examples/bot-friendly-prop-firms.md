# Which futures prop firms allow bots

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, which futures prop firms let a TradingView alert or a bot trade the account? For each one that does, check its trade copier rules and whether it allows a VPS, and quote the firm's own words with the date they were read.

**In Claude Code with the plugin:** `/proea:bots only firms that allow a VPS` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `prop_automation_rules` | `{}` | 8 firms: Lucid Trading (allowed), MyFundedFutures (with conditions), Tradeify (with conditions), Topstep (with conditions), Bulenox (with conditions) allow bots; Apex Trader Funding, Take Profit Trader, Alpha Futures don't. Each row has its read date. |
| 2 | `prop_copy_trading_rules` | `{"firm":"Lucid Trading"}` | Lucid Trading, trade copiers: allowed, with limits. Yes. Lucid permits trade copiers, with up to 5 funded accounts per household; any hedge between your accounts, a copier's included, is banned, and on Live it means a permanent ban. Read 2026-11-05. |
| 3 | `prop_vps_ea_rules` | `{"firm":"Lucid Trading"}` | Lucid Trading, VPS: not stated; EAs: allowed, with conditions. Lucid Trading's help pages don't mention a VPS: we searched them on 10 November 2026 and found no rule either way. That is not permission: ask Lucid Trading in writing before you run an account from one. Read 2026-11-10. |
| 4 | `prop_copy_trading_rules` | `{"firm":"MyFundedFutures"}` | MyFundedFutures, trade copiers: allowed, with limits. Yes, on every account type, and MyFundedFutures names Tradesyncer its preferred copier partner. Copying another trader is not permitted, nor is hedging of any kind. Read 2026-11-05. |
| 5 | `prop_vps_ea_rules` | `{"firm":"MyFundedFutures"}` | MyFundedFutures, VPS: not stated; EAs: allowed, with conditions. MyFundedFutures's help pages don't mention a VPS: we searched them on 10 November 2026 and found no rule either way. That is not permission: ask MyFundedFutures in writing before you run an account from one. Read 2026-11-10. |
| 6 | `prop_copy_trading_rules` | `{"firm":"Tradeify"}` | Tradeify, trade copiers: not checked. Not fully checked. Tradeify's agreement allows copying your own trades across your own accounts only as far as its Help Center rules allow, never into opposing positions, and strictly prohibits copying anyone else. Its Help Center blocked our reader on 2026-11-05, so we can't say what those rules allow. Read 2026-11-05. |
| 7 | `prop_vps_ea_rules` | `{"firm":"Tradeify"}` | Tradeify, VPS: not checked; EAs: not checked. Not checked: Tradeify's help centre refused an automated read on 10 November 2026, so we haven't read its rule pages. The one clause we did read, in its Terms of Use, prohibits a VPS where it masks your device, network, location or identity from Tradeify. Ask Tradeify in writing. Read 2026-11-10. |
| 8 | `prop_copy_trading_rules` | `{"firm":"Topstep"}` | Topstep, trade copiers: allowed, with limits. Yes, in the Trading Combine and on Express Funded Accounts, with the trade copier built into TopstepX; not on a Live Funded Account. Copying anyone else is prohibited. Read 2026-11-05. |
| 9 | `prop_vps_ea_rules` | `{"firm":"Topstep"}` | Topstep, VPS: not allowed; EAs: allowed, with conditions. No. Topstep says all trading must originate from your personal device, and that a VPS, a VPN and remote servers are prohibited by its Terms of Use. Read 2026-11-10. |
| 10 | `prop_copy_trading_rules` | `{"firm":"Bulenox"}` | Bulenox, trade copiers: its pages differ. Its pages differ. The FAQ permits trade copiers but only tools you built for your own use, not commercial ones, with a $100 monthly fee for a third-party Rithmic API connection; the October 2026 Terms say any third-party trading technology needs Bulenox's approval first. Read 2026-11-05. |
| 11 | `prop_vps_ea_rules` | `{"firm":"Bulenox"}` | Error the agent can act on: Unknown firm "Bulenox". Use one of: ftmo, fundednext, goat-funded-trader, alpha-capital-group, blue-guardian, topstep, the5ers, maven-trading, tradeify, aquafunded, myfundedfutures, lucid-trading, funded-trading-plus, fxify, fundingpips, e8-markets, apex-trader-funding, take-profit-trader. |

11 calls: one list, then two per firm that allows bots. A firm the VPS table doesn't hold answers with the firms it does.

The page: [proea.app/en/agents/bot-friendly-prop-firms](https://proea.app/en/agents/bot-friendly-prop-firms?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
