# The day and the rule that ended a prop account

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, my Topstep 50K Combine failed. The account's trade export is ./trades.csv (in a chat app, attach it or paste its text in place of the path). Read it against the Combine's rules and tell me the day and the rule that ended it, which trade of that day reached the line, and what each day before it closed at.

**In Claude Code with the plugin:** `/proea:autopsy Apex 50K EOD, trades.csv` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `prop_account_status` | `{"challenge":"topstep-50k","trades":"(the export's text: 19 closed trades, a Closed and a P&L column)","columns":{"time":"Closed","pnl":"P&L"}}` | Topstep 50K Combine: ACCOUNT CLOSED BY ITS RULES · max loss reached on 2026-11-23. The line stood at $48,400; it was reached at the close of trade 5 of the 5 that day, with the day at -$1,500 and the balance at $48,230. The closes before it: 2026-11-17 -$580, 2026-11-18 +$570, 2026-11-19 -$1,050, 2026-11-20 +$390. 19 closed trades over 6 trading days, read trade by trade. Rules read 2026-11-19. |

One call. The account is made up to show the shape of the answer: 19 trades, three losing days where trading went on after two losing trades in a row. The verdict is the tool's own.

The page: [proea.app/en/agents/failed-prop-challenge-review](https://proea.app/en/agents/failed-prop-challenge-review?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
