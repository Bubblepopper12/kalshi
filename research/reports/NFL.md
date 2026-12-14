# Kalshi NFL history test (Dec 14, 2026)

1160 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 6 | 6% | 17% | +10.1% |
| 10–20¢ | 53 | 15% | 6% | -10.2% |
| 20–30¢ | 125 | 25% | 26% | +0.2% |
| 30–40¢ | 183 | 35% | 40% | +3.1% |
| 40–50¢ | 198 | 44% | 46% | +0.6% |
| 50–60¢ | 177 | 55% | 49% | -7.5% |
| 60–70¢ | 202 | 64% | 61% | -4.1% |
| 70–80¢ | 138 | 74% | 72% | -3.0% |
| 80–90¢ | 66 | 84% | 83% | -1.5% |
| 90–100¢ | 12 | 91% | 100% | +8.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from nflverse (closing moneylines).

972 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.613, sportsbooks 0.608.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 89 | 70 | +1.0% |
| Kalshi 3+ points cheaper than the books | 3 | 2 | +36.0% |
| Kalshi 5+ points cheaper than the books | 2 | 1 | +48.9% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 970 | 2.3 pts | 39 | 27 | +7.0% |
| 48 h | 970 | 1.9 pts | 24 | 14 | -4.0% |
| 24 h | 970 | 1.6 pts | 13 | 10 | +7.5% |
| 6 h | 970 | 1.3 pts | 7 | 4 | -11.6% |
| 1 h | 970 | 1.1 pts | 1 | 1 | +10.3% |
