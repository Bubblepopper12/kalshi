# Kalshi Serie A history test (Dec 26, 2026)

1620 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 38 | 8% | 5% | -3.0% |
| 10–20¢ | 253 | 15% | 15% | -0.6% |
| 20–30¢ | 457 | 25% | 23% | -3.8% |
| 30–40¢ | 411 | 33% | 29% | -5.6% |
| 40–50¢ | 168 | 44% | 55% | +8.8% |
| 50–60¢ | 117 | 55% | 52% | -4.4% |
| 60–70¢ | 96 | 65% | 65% | -1.7% |
| 70–80¢ | 66 | 74% | 74% | -0.9% |
| 80–90¢ | 14 | 82% | 93% | +10.0% |
| 90–100¢ | 0 | | | |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1616 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.563, sportsbooks 0.563.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 106 | 43 | -1.3% |
| Kalshi 3+ points cheaper than the books | 2 | 0 | -30.4% |
| Kalshi 5+ points cheaper than the books | 0 | 0 | +0.0% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1587 | 1.9 pts | 35 | 18 | +7.8% |
| 48 h | 1600 | 1.7 pts | 33 | 16 | +5.7% |
| 24 h | 1609 | 1.6 pts | 29 | 15 | +6.7% |
| 6 h | 1610 | 1.1 pts | 6 | 2 | -6.8% |
| 1 h | 1616 | 1.0 pts | 2 | 0 | -30.4% |
