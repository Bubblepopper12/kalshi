# Kalshi Ligue 1 history test (Dec 22, 2026)

1299 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 30 | 7% | 3% | -4.4% |
| 10–20¢ | 179 | 15% | 11% | -5.1% |
| 20–30¢ | 482 | 25% | 25% | -1.9% |
| 30–40¢ | 220 | 33% | 35% | -0.4% |
| 40–50¢ | 145 | 44% | 48% | +1.5% |
| 50–60¢ | 112 | 54% | 54% | -1.3% |
| 60–70¢ | 67 | 64% | 58% | -7.7% |
| 70–80¢ | 44 | 74% | 68% | -6.9% |
| 80–90¢ | 19 | 83% | 84% | +0.2% |
| 90–100¢ | 1 | 90% | 100% | +9.3% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1161 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.573, sportsbooks 0.574.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 89 | 38 | +4.1% |
| Kalshi 3+ points cheaper than the books | 6 | 2 | -9.0% |
| Kalshi 5+ points cheaper than the books | 1 | 0 | -31.5% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1151 | 2.0 pts | 44 | 17 | -9.1% |
| 48 h | 1160 | 1.9 pts | 39 | 16 | -5.3% |
| 24 h | 1158 | 1.8 pts | 29 | 15 | +2.6% |
| 6 h | 1161 | 1.2 pts | 7 | 5 | +20.0% |
| 1 h | 1161 | 1.1 pts | 6 | 2 | -9.0% |
