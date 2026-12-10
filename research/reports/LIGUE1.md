# Kalshi Ligue 1 history test (Dec 10, 2026)

1272 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 30 | 7% | 3% | -4.4% |
| 10–20¢ | 178 | 15% | 11% | -5.0% |
| 20–30¢ | 470 | 25% | 25% | -2.1% |
| 30–40¢ | 214 | 33% | 34% | -0.8% |
| 40–50¢ | 140 | 44% | 49% | +2.4% |
| 50–60¢ | 110 | 54% | 55% | -0.3% |
| 60–70¢ | 66 | 64% | 58% | -8.3% |
| 70–80¢ | 44 | 74% | 68% | -6.9% |
| 80–90¢ | 19 | 83% | 84% | +0.2% |
| 90–100¢ | 1 | 90% | 100% | +9.3% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1140 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.570, sportsbooks 0.571.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 88 | 38 | +4.7% |
| Kalshi 3+ points cheaper than the books | 6 | 2 | -9.0% |
| Kalshi 5+ points cheaper than the books | 1 | 0 | -31.5% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1130 | 2.0 pts | 44 | 17 | -9.1% |
| 48 h | 1139 | 1.9 pts | 39 | 16 | -5.3% |
| 24 h | 1137 | 1.8 pts | 29 | 15 | +2.6% |
| 6 h | 1140 | 1.2 pts | 7 | 5 | +20.0% |
| 1 h | 1140 | 1.2 pts | 6 | 2 | -9.0% |
