# Kalshi NFL history test (Dec 30, 2026)

1226 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 6 | 6% | 17% | +10.1% |
| 10–20¢ | 57 | 15% | 7% | -8.9% |
| 20–30¢ | 132 | 25% | 27% | +0.2% |
| 30–40¢ | 198 | 35% | 39% | +2.0% |
| 40–50¢ | 205 | 44% | 45% | -0.5% |
| 50–60¢ | 183 | 55% | 50% | -6.5% |
| 60–70¢ | 216 | 64% | 62% | -3.0% |
| 70–80¢ | 146 | 74% | 72% | -3.5% |
| 80–90¢ | 71 | 84% | 83% | -1.7% |
| 90–100¢ | 12 | 91% | 100% | +8.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from nflverse (closing moneylines).

1038 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.612, sportsbooks 0.607.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 95 | 74 | +0.4% |
| Kalshi 3+ points cheaper than the books | 3 | 2 | +36.0% |
| Kalshi 5+ points cheaper than the books | 2 | 1 | +48.9% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1036 | 2.3 pts | 43 | 30 | +7.5% |
| 48 h | 1036 | 2.0 pts | 28 | 17 | +0.0% |
| 24 h | 1036 | 1.6 pts | 17 | 13 | +11.4% |
| 6 h | 1036 | 1.3 pts | 8 | 5 | -3.2% |
| 1 h | 1036 | 1.1 pts | 1 | 1 | +10.3% |
