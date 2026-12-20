# Kalshi La Liga history test (Dec 20, 2026)

1634 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 74 | 7% | 3% | -4.3% |
| 10–20¢ | 199 | 15% | 16% | -0.0% |
| 20–30¢ | 502 | 25% | 24% | -3.3% |
| 30–40¢ | 399 | 33% | 31% | -3.6% |
| 40–50¢ | 192 | 44% | 46% | -0.2% |
| 50–60¢ | 119 | 54% | 54% | -2.4% |
| 60–70¢ | 64 | 64% | 64% | -1.9% |
| 70–80¢ | 44 | 74% | 75% | -0.4% |
| 80–90¢ | 36 | 83% | 97% | +13.0% |
| 90–100¢ | 5 | 91% | 100% | +8.2% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1604 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.558, sportsbooks 0.557.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 90 | 35 | +1.0% |
| Kalshi 3+ points cheaper than the books | 4 | 1 | -9.5% |
| Kalshi 5+ points cheaper than the books | 0 | 0 | +0.0% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1563 | 1.8 pts | 29 | 16 | +8.3% |
| 48 h | 1577 | 1.6 pts | 24 | 13 | +6.9% |
| 24 h | 1589 | 1.4 pts | 14 | 7 | +3.1% |
| 6 h | 1601 | 1.2 pts | 4 | 2 | -5.6% |
| 1 h | 1604 | 1.0 pts | 4 | 1 | -9.5% |
