# How often the opening range breakout and the gap fill work

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, I trade the 15-minute opening range breakout on QQQ. How often did the first break reach 1R and 2R, how often did the other side break too, and does the weekday or the width of the range change it? Is the 30-minute range any better? Then how often does QQQ fill its opening gap in the same session, and how does the size of the gap change that? Say the number of sessions and the date measured with every figure, and which rows are too few to read.

**In Claude Code with the plugin:** `/proea:orb ES, 30 minutes` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `orb_breakout_stats` | `{"asset":"qqq","timeframe":"15m"}` | QQQ (Nasdaq-100 ETF), 15m range at 09:30 AM ET (NY Open), 60 sessions measured to 2026-11-25: the first break reached 1R on 35% and 2R on 13%; the other side broke too on 52%. 1R by weekday: Mon 55% of 11, Tue 15% of 13, Wed 33% of 12, Thu 33% of 12, Fri 42% of 12. 1R by the range's width against the 14-day average range: Tight (<20% ADR): 100% of 2; Normal (20%–35% ADR): 38% of 21; Wide (>35% ADR): 30% of 37. |
| 2 | `orb_breakout_stats` | `{"asset":"qqq","timeframe":"30m"}` | QQQ (Nasdaq-100 ETF), 30m range at 09:30 AM ET (NY Open), 60 sessions measured to 2026-11-25: the first break reached 1R on 40% and 2R on 10%; the other side broke too on 32%. 1R by weekday: Mon 55% of 11, Tue 31% of 13, Wed 42% of 12, Thu 42% of 12, Fri 33% of 12. 1R by the range's width against the 14-day average range: Normal (20%–35% ADR): 63% of 8; Wide (>35% ADR): 37% of 52. |
| 3 | `gap_fill_probability` | `{"asset":"qqq"}` | QQQ (Nasdaq-100 ETF), 445 gaps from 2024-11-25 to 2026-11-24, measured to 2026-11-25: 49% filled in the same session (gaps up 50%, gaps down 47%). By size: < 0.4%: 71% of 169; 0.4%–0.9%: 43% of 148; > 0.9%: 25% of 128. |

Three calls. Each weekday row of an opening range table is about a fifth of its sessions: too few to act on alone, and the same goes for a few points between the 15 and the 30 minute range. The gap table holds two years of daily sessions.

The page: [proea.app/en/agents/opening-range-gap-stats](https://proea.app/en/agents/opening-range-gap-stats?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
