# Kalshi NFL history test (Dec 26, 2026)

1202 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 6 | 6% | 17% | +10.1% |
| 10–20¢ | 57 | 15% | 7% | -8.9% |
| 20–30¢ | 128 | 25% | 27% | +0.3% |
| 30–40¢ | 194 | 35% | 40% | +2.9% |
| 40–50¢ | 201 | 44% | 46% | -0.1% |
| 50–60¢ | 180 | 55% | 50% | -6.7% |
| 60–70¢ | 211 | 64% | 62% | -3.9% |
| 70–80¢ | 143 | 74% | 72% | -3.4% |
| 80–90¢ | 70 | 84% | 83% | -2.0% |
| 90–100¢ | 12 | 91% | 100% | +8.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from nflverse (closing moneylines).

1014 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.614, sportsbooks 0.609.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 93 | 72 | -0.4% |
| Kalshi 3+ points cheaper than the books | 3 | 2 | +36.0% |
| Kalshi 5+ points cheaper than the books | 2 | 1 | +48.9% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1012 | 2.3 pts | 40 | 27 | +5.3% |
| 48 h | 1012 | 1.9 pts | 25 | 15 | -1.9% |
| 24 h | 1012 | 1.6 pts | 14 | 11 | +10.6% |
| 6 h | 1012 | 1.3 pts | 7 | 4 | -11.6% |
| 1 h | 1012 | 1.1 pts | 1 | 1 | +10.3% |
