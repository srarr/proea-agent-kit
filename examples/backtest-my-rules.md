# Backtest trading rules on a price file, then stress the result

Run on 2026-12-04 14:00 UTC, by the same code the server runs. Ask it now and the answers follow today's clock and the rules as last read.

**Asked:** Using ProEA, backtest these rules on the price file I attached: go long when RSI(2) is under 10 and the close is above the 200-day average, exit when RSI(2) is over 70 or after 15 bars, stop 5% below the fill, 0.05% fees. Keep the last 30% of bars out of sample, show me both parts and the fill rules, tell me where the last close sits against its averages, then run the backtest's win rate and its average win over its average loss through a Monte Carlo of the next 100 trades, risking 1% a trade. Send the file's bars as they are; don't type prices.

**In Claude Code with the plugin:** `/proea:backtest RSI(2) under 10 above the 200-day average, exit over 70, spy.csv` asks the same with your own case.

| # | Tool | Arguments | Answer |
|---|---|---|---|
| 1 | `technical_indicators` | `{"bars":"(2,500 made-up daily bars (a random walk), not a market: the backtester page's sample walk run on, sent whole)","indicators":[{"ind":"rsi","period":2},{"ind":"sma","period":200},{"ind":"ema","period":20},{"ind":"atr","period":14}]}` | Last bar 2030-11-04, close 205.47: RSI(2) 6.71, SMA(200) 184.94 (close +11.1%), EMA(20) 206.14 (close -0.3%), ATR(14) 2.69. |
| 2 | `backtest_strategy` | `{"bars":"(2,500 made-up daily bars (a random walk), not a market: the backtester page's sample walk run on, sent whole)","strategy":{"side":"long","entry":{"all":[{"left":{"ind":"rsi","period":2},"op":"<","right":10},{"left":{"price":"close"},"op":">","right":{"ind":"sma","period":200}}]},"exit":{"any":[{"left":{"ind":"rsi","period":2},"op":">","right":70}]},"stop":{"percent":5},"max_bars_in_trade":15,"fee_percent":0.05},"out_of_sample_percent":30}` | 2,500 daily bars, 2024-01-01 to 2030-11-04. Long when RSI(2) < 10 and close > SMA(200). Exit when RSI(2) > 70. Stop 5% from the fill; size: 100% of the account's value. All bars: 51 trades, 9.89% return, 13.49% max drawdown, win rate 63%; holding the market instead 106.32%. In sample: 27 trades, -5.00% return, 13.49% max drawdown, win rate 52%. Out of sample from 2028-10-16: 24 trades, 15.67% return, 7.21% max drawdown, win rate 75%. Fills: Signals are read on each bar's close; orders fill at the next bar's open. |
| 3 | `monte_carlo_equity` | `{"win_rate_pct":62.8,"reward_r":0.78,"risk_percent":1,"trades":100,"sims":5000}` | From the backtest's 51 trades: 5,000 paths of 100 trades at 62.8% and 0.78R, 1% risked: ending equity 0.9754× (5th percentile), 1.1248× (median), 1.2743× (95th); median drawdown 5.98%, 95th percentile 11.52%; 9.2% of paths end below the start. |

Three calls on 2,500 made-up daily bars (a random walk), not a market, the backtester page's sample walk run on, so the numbers show what the tools return, not how the rules do on a real market. 51 trades is a small sample: the sample-size page says how far a win rate from that many can sit from the true one. Send your own file to learn how the rules did on it.

The page: [proea.app/en/agents/backtest-my-rules](https://proea.app/en/agents/backtest-my-rules?utm_source=github&utm_medium=readme&utm_campaign=proea_agent_kit&utm_content=example)
