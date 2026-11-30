# Kalshi Serie A history test (Nov 30, 2026)

1530 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 35 | 8% | 6% | -2.4% |
| 10–20¢ | 240 | 15% | 14% | -1.8% |
| 20–30¢ | 428 | 25% | 22% | -4.4% |
| 30–40¢ | 393 | 33% | 29% | -5.6% |
| 40–50¢ | 156 | 44% | 56% | +10.4% |
| 50–60¢ | 111 | 55% | 52% | -4.2% |
| 60–70¢ | 92 | 65% | 65% | -1.0% |
| 70–80¢ | 61 | 74% | 77% | +2.0% |
| 80–90¢ | 14 | 82% | 93% | +10.0% |
| 90–100¢ | 0 | | | |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1520 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.557, sportsbooks 0.558.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 99 | 40 | -1.1% |
| Kalshi 3+ points cheaper than the books | 2 | 0 | -30.4% |
| Kalshi 5+ points cheaper than the books | 0 | 0 | +0.0% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1491 | 1.9 pts | 35 | 18 | +7.8% |
| 48 h | 1504 | 1.8 pts | 32 | 15 | +3.4% |
| 24 h | 1513 | 1.6 pts | 28 | 14 | +4.1% |
| 6 h | 1514 | 1.1 pts | 6 | 2 | -6.8% |
| 1 h | 1520 | 1.0 pts | 2 | 0 | -30.4% |
