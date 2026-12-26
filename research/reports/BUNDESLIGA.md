# Kalshi Bundesliga history test (Dec 26, 2026)

1302 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 38 | 7% | 8% | +0.8% |
| 10–20¢ | 167 | 15% | 11% | -5.0% |
| 20–30¢ | 501 | 25% | 24% | -2.4% |
| 30–40¢ | 212 | 34% | 33% | -3.6% |
| 40–50¢ | 136 | 44% | 46% | +0.4% |
| 50–60¢ | 118 | 54% | 53% | -3.1% |
| 60–70¢ | 66 | 64% | 76% | +9.9% |
| 70–80¢ | 38 | 73% | 76% | +1.5% |
| 80–90¢ | 18 | 83% | 78% | -6.6% |
| 90–100¢ | 8 | 91% | 62% | -29.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1230 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.561, sportsbooks 0.561.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 107 | 45 | -0.2% |
| Kalshi 3+ points cheaper than the books | 8 | 3 | -2.9% |
| Kalshi 5+ points cheaper than the books | 1 | 0 | -40.7% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1213 | 1.9 pts | 37 | 24 | +15.8% |
| 48 h | 1224 | 1.8 pts | 28 | 15 | +7.1% |
| 24 h | 1221 | 1.7 pts | 21 | 10 | +1.6% |
| 6 h | 1224 | 1.3 pts | 6 | 4 | +14.9% |
| 1 h | 1230 | 1.1 pts | 8 | 3 | -2.9% |
