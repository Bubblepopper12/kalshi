# Kalshi Serie A history test (Dec 11, 2026)

1560 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 36 | 8% | 6% | -2.6% |
| 10–20¢ | 248 | 15% | 15% | -1.1% |
| 20–30¢ | 437 | 25% | 22% | -4.3% |
| 30–40¢ | 395 | 33% | 29% | -5.4% |
| 40–50¢ | 158 | 44% | 56% | +10.3% |
| 50–60¢ | 114 | 55% | 52% | -4.8% |
| 60–70¢ | 95 | 65% | 64% | -2.1% |
| 70–80¢ | 63 | 74% | 76% | +1.1% |
| 80–90¢ | 14 | 82% | 93% | +10.0% |
| 90–100¢ | 0 | | | |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1556 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.559, sportsbooks 0.560.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 102 | 42 | -0.6% |
| Kalshi 3+ points cheaper than the books | 2 | 0 | -30.4% |
| Kalshi 5+ points cheaper than the books | 0 | 0 | +0.0% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1527 | 1.9 pts | 35 | 18 | +7.8% |
| 48 h | 1540 | 1.7 pts | 33 | 16 | +5.7% |
| 24 h | 1549 | 1.6 pts | 29 | 15 | +6.7% |
| 6 h | 1550 | 1.1 pts | 6 | 2 | -6.8% |
| 1 h | 1556 | 1.0 pts | 2 | 0 | -30.4% |
