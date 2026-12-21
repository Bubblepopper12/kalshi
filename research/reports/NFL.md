# Kalshi NFL history test (Dec 21, 2026)

1192 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 6 | 6% | 17% | +10.1% |
| 10–20¢ | 56 | 15% | 5% | -10.5% |
| 20–30¢ | 127 | 25% | 27% | +0.5% |
| 30–40¢ | 191 | 35% | 40% | +3.5% |
| 40–50¢ | 201 | 44% | 46% | -0.1% |
| 50–60¢ | 180 | 55% | 50% | -6.7% |
| 60–70¢ | 208 | 64% | 61% | -4.4% |
| 70–80¢ | 142 | 74% | 72% | -3.6% |
| 80–90¢ | 69 | 84% | 84% | -0.8% |
| 90–100¢ | 12 | 91% | 100% | +8.4% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from nflverse (closing moneylines).

1004 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.613, sportsbooks 0.608.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 92 | 72 | +0.5% |
| Kalshi 3+ points cheaper than the books | 3 | 2 | +36.0% |
| Kalshi 5+ points cheaper than the books | 2 | 1 | +48.9% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 1002 | 2.3 pts | 40 | 27 | +5.3% |
| 48 h | 1002 | 1.9 pts | 25 | 15 | -1.9% |
| 24 h | 1002 | 1.6 pts | 14 | 11 | +10.6% |
| 6 h | 1002 | 1.3 pts | 7 | 4 | -11.6% |
| 1 h | 1002 | 1.1 pts | 1 | 1 | +10.3% |
