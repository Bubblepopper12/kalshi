# Kalshi NFL history test (Dec 10, 2026)

1134 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 5 | 6% | 20% | +13.8% |
| 10–20¢ | 52 | 15% | 6% | -10.0% |
| 20–30¢ | 124 | 25% | 27% | +0.3% |
| 30–40¢ | 178 | 35% | 41% | +4.2% |
| 40–50¢ | 193 | 44% | 45% | -0.8% |
| 50–60¢ | 175 | 55% | 50% | -7.0% |
| 60–70¢ | 196 | 64% | 62% | -3.8% |
| 70–80¢ | 136 | 74% | 72% | -3.4% |
| 80–90¢ | 64 | 84% | 83% | -2.1% |
| 90–100¢ | 11 | 91% | 100% | +8.5% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from nflverse (closing moneylines).

946 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.616, sportsbooks 0.610.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 89 | 70 | +1.0% |
| Kalshi 3+ points cheaper than the books | 3 | 2 | +36.0% |
| Kalshi 5+ points cheaper than the books | 2 | 1 | +48.9% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 944 | 2.3 pts | 39 | 27 | +7.0% |
| 48 h | 944 | 2.0 pts | 24 | 14 | -4.0% |
| 24 h | 944 | 1.6 pts | 13 | 10 | +7.5% |
| 6 h | 944 | 1.3 pts | 7 | 4 | -11.6% |
| 1 h | 944 | 1.2 pts | 1 | 1 | +10.3% |
