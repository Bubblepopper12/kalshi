# Kalshi Bundesliga history test (Dec 12, 2026)

1251 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 38 | 7% | 8% | +0.8% |
| 10–20¢ | 159 | 15% | 12% | -4.3% |
| 20–30¢ | 479 | 25% | 24% | -2.4% |
| 30–40¢ | 207 | 34% | 32% | -3.7% |
| 40–50¢ | 131 | 44% | 47% | +0.7% |
| 50–60¢ | 112 | 54% | 53% | -3.0% |
| 60–70¢ | 62 | 64% | 74% | +8.4% |
| 70–80¢ | 37 | 73% | 76% | +0.9% |
| 80–90¢ | 18 | 83% | 78% | -6.6% |
| 90–100¢ | 8 | 91% | 62% | -29.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1176 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.563, sportsbooks 0.563.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 101 | 41 | -1.4% |
| Kalshi 3+ points cheaper than the books | 7 | 2 | -6.8% |
| Kalshi 5+ points cheaper than the books | 1 | 0 | -40.7% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1159 | 1.8 pts | 32 | 20 | +13.1% |
| 48 h | 1170 | 1.8 pts | 25 | 13 | +6.0% |
| 24 h | 1167 | 1.7 pts | 20 | 9 | +0.2% |
| 6 h | 1170 | 1.3 pts | 5 | 3 | +13.0% |
| 1 h | 1176 | 1.1 pts | 7 | 2 | -6.8% |
