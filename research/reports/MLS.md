# Kalshi MLS history test (Dec 26, 2026)

2142 finished winner markets, priced before each game.

## 1. Are cheap contracts overpriced? (longshot bias)

Buying at the pre-game ask price, including Kalshi's fee:

| Price | Markets | Average price | Actually won | Return per bet |
| --- | --- | --- | --- | --- |
| 0–10¢ | 4 | 8% | 0% | -8.6% |
| 10–20¢ | 216 | 16% | 18% | +0.3% |
| 20–30¢ | 913 | 25% | 25% | -1.5% |
| 30–40¢ | 345 | 35% | 33% | -3.2% |
| 40–50¢ | 301 | 44% | 43% | -3.2% |
| 50–60¢ | 199 | 54% | 51% | -4.7% |
| 60–70¢ | 120 | 64% | 64% | -1.3% |
| 70–80¢ | 42 | 73% | 64% | -10.4% |
| 80–90¢ | 2 | 85% | 100% | +14.1% |
| 90–100¢ | 0 | | | |

If cheap buckets win less often than their price, longshots are overpriced.

## 2. Buying when Kalshi was cheaper than the sportsbooks

Closing lines from football-data.co.uk (Pinnacle closing odds).

1881 Kalshi prices matched with closing sportsbook lines.

Prediction error (log loss, lower is better): Kalshi 0.594, sportsbooks 0.592.

| Rule | Bets | Won | Return per bet |
| --- | --- | --- | --- |
| Kalshi any points cheaper than the books | 172 | 79 | +4.3% |
| Kalshi 3+ points cheaper than the books | 34 | 20 | +9.6% |
| Kalshi 5+ points cheaper than the books | 18 | 12 | +18.3% |

Small samples swing a lot: treat fewer than ~200 bets as a hint, not proof.