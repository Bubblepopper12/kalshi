# Kalshi La Liga history test (Dec 23, 2026)

1649 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 75 | 7% | 3% | -4.3% |
| 10–20¢ | 200 | 15% | 16% | -0.1% |
| 20–30¢ | 509 | 25% | 23% | -3.7% |
| 30–40¢ | 400 | 33% | 31% | -3.7% |
| 40–50¢ | 194 | 44% | 46% | +0.3% |
| 50–60¢ | 121 | 54% | 55% | -1.6% |
| 60–70¢ | 64 | 64% | 64% | -1.9% |
| 70–80¢ | 44 | 74% | 75% | -0.4% |
| 80–90¢ | 37 | 83% | 97% | +13.1% |
| 90–100¢ | 5 | 91% | 100% | +8.2% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1634 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.554, sportsbooks 0.554.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 91 | 36 | +1.5% |
| Kalshi 3+ points cheaper than the books | 4 | 1 | -9.5% |
| Kalshi 5+ points cheaper than the books | 0 | 0 | +0.0% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1593 | 1.8 pts | 29 | 16 | +8.3% |
| 48 h | 1607 | 1.5 pts | 24 | 13 | +6.9% |
| 24 h | 1619 | 1.4 pts | 14 | 7 | +3.1% |
| 6 h | 1631 | 1.1 pts | 4 | 2 | -5.6% |
| 1 h | 1634 | 1.0 pts | 4 | 1 | -9.5% |
