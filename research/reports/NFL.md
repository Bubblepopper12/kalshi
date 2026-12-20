# Kalshi NFL history test (Dec 20, 2026)

1170 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 6 | 6% | 17% | +10.1% |
| 10–20¢ | 55 | 15% | 5% | -10.5% |
| 20–30¢ | 125 | 25% | 26% | +0.2% |
| 30–40¢ | 185 | 35% | 39% | +2.7% |
| 40–50¢ | 199 | 44% | 46% | +0.4% |
| 50–60¢ | 178 | 55% | 49% | -7.3% |
| 60–70¢ | 203 | 64% | 62% | -3.9% |
| 70–80¢ | 139 | 74% | 73% | -2.8% |
| 80–90¢ | 68 | 84% | 84% | -1.0% |
| 90–100¢ | 12 | 91% | 100% | +8.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from nflverse (closing moneylines).

982 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.611, sportsbooks 0.605.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 90 | 71 | +1.2% |
| Kalshi 3+ points cheaper than the books | 3 | 2 | +36.0% |
| Kalshi 5+ points cheaper than the books | 2 | 1 | +48.9% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 980 | 2.3 pts | 39 | 27 | +7.0% |
| 48 h | 980 | 1.9 pts | 24 | 14 | -4.0% |
| 24 h | 980 | 1.6 pts | 13 | 10 | +7.5% |
| 6 h | 980 | 1.3 pts | 7 | 4 | -11.6% |
| 1 h | 980 | 1.1 pts | 1 | 1 | +10.3% |
