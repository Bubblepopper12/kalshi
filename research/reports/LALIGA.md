# Kalshi La Liga history test (Dec 11, 2026)

1589 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 68 | 6% | 3% | -4.0% |
| 10–20¢ | 191 | 15% | 16% | -0.4% |
| 20–30¢ | 490 | 25% | 23% | -3.6% |
| 30–40¢ | 393 | 33% | 31% | -3.4% |
| 40–50¢ | 189 | 44% | 46% | -0.0% |
| 50–60¢ | 117 | 54% | 54% | -2.4% |
| 60–70¢ | 60 | 64% | 63% | -2.5% |
| 70–80¢ | 43 | 74% | 77% | +1.3% |
| 80–90¢ | 33 | 83% | 97% | +13.1% |
| 90–100¢ | 5 | 91% | 100% | +8.2% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1574 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.558, sportsbooks 0.557.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 88 | 34 | +1.0% |
| Kalshi 3+ points cheaper than the books | 4 | 1 | -9.5% |
| Kalshi 5+ points cheaper than the books | 0 | 0 | +0.0% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1533 | 1.8 pts | 28 | 16 | +9.8% |
| 48 h | 1547 | 1.6 pts | 23 | 13 | +8.7% |
| 24 h | 1559 | 1.4 pts | 13 | 7 | +6.0% |
| 6 h | 1571 | 1.2 pts | 4 | 2 | -5.6% |
| 1 h | 1574 | 1.0 pts | 4 | 1 | -9.5% |
