# Kalshi NFL history test (Nov 30, 2026)

1104 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 4 | 5% | 25% | +19.7% |
| 10–20¢ | 52 | 15% | 6% | -10.0% |
| 20–30¢ | 117 | 25% | 26% | +0.3% |
| 30–40¢ | 174 | 35% | 40% | +3.4% |
| 40–50¢ | 191 | 44% | 45% | -0.9% |
| 50–60¢ | 172 | 55% | 50% | -6.7% |
| 60–70¢ | 192 | 64% | 62% | -3.0% |
| 70–80¢ | 129 | 74% | 71% | -4.2% |
| 80–90¢ | 63 | 84% | 84% | -0.8% |
| 90–100¢ | 10 | 91% | 100% | +8.6% |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from nflverse (closing moneylines).

916 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.614, sportsbooks 0.608.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 88 | 69 | +1.0% |
| Kalshi 3+ points cheaper than the books | 3 | 2 | +36.0% |
| Kalshi 5+ points cheaper than the books | 2 | 1 | +48.9% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.

## 3. Does Kalshi lag earlier in the week?

Kalshi's price at each time vs. where the sportsbooks *closed* (which you couldn't know yet).
A big early gap that buying would have profited from means Kalshi lags the books.

| Before kickoff | Prices | Avg gap | Kalshi 3+ pts below close | Won | Return per bet |
| --- | --- | --- | --- | --- | --- |
| 72 h | 914 | 2.3 pts | 37 | 26 | +7.9% |
| 48 h | 914 | 2.0 pts | 23 | 14 | -2.2% |
| 24 h | 914 | 1.6 pts | 12 | 10 | +12.2% |
| 6 h | 914 | 1.3 pts | 7 | 4 | -11.6% |
| 1 h | 914 | 1.2 pts | 1 | 1 | +10.3% |
