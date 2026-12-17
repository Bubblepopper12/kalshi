# Kalshi Bundesliga history test (Dec 17, 2026)

1275 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 38 | 7% | 8% | +0.8% |
| 10–20¢ | 162 | 15% | 12% | -4.6% |
| 20–30¢ | 489 | 25% | 24% | -2.3% |
| 30–40¢ | 211 | 34% | 33% | -3.4% |
| 40–50¢ | 133 | 44% | 46% | +0.0% |
| 50–60¢ | 115 | 54% | 52% | -3.5% |
| 60–70¢ | 64 | 64% | 75% | +9.2% |
| 70–80¢ | 37 | 73% | 76% | +0.9% |
| 80–90¢ | 18 | 83% | 78% | -6.6% |
| 90–100¢ | 8 | 91% | 62% | -29.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1203 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.563, sportsbooks 0.564.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 103 | 43 | -0.3% |
| Kalshi 3+ points cheaper than the books | 7 | 2 | -6.8% |
| Kalshi 5+ points cheaper than the books | 1 | 0 | -40.7% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1186 | 1.9 pts | 33 | 21 | +15.0% |
| 48 h | 1197 | 1.8 pts | 25 | 13 | +6.0% |
| 24 h | 1194 | 1.7 pts | 20 | 9 | +0.2% |
| 6 h | 1197 | 1.2 pts | 5 | 3 | +13.0% |
| 1 h | 1203 | 1.1 pts | 7 | 2 | -6.8% |
