# NIFTY trade card: Fri 18 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,629.05 | Yahoo |
| India VIX | 14.10 | Yahoo |
| Expiry | Tue 29 Dec 2026 (11.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 12.6% | chain |
| 1-SD expected move | ±564 → 25,065 – 26,193 | |

## Regime
* IV percentile (1y): **50**
* Trend: **RANGE**  (20-DMA 25,789, 50-DMA 24,502)
* 20-day realised vol 15.6% vs implied 12.6% → premium -3.0 vol pts
* VIX calming (5-day high 14.97)
* Today's opening gap: +0.19%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (158,648) · PE 25500 (124,587)

## Verdict
**NO TRADE today.**
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25100 PE | 50.90 | 50.80/51.00 | 13.3% | -0.16 | 83% | 35% | 17,329 |
| SELL | 25200 PE | 68.28 | 68.20/68.35 | 13.2% | -0.20 | 79% | 44% | 25,917 |
| BUY (hedge, first) | 26100 CE | 70.15 | 70.05/70.25 | 12.1% | +0.23 | 78% | 42% | 41,804 |
| SELL | 26000 CE | 95.15 | 94.95/95.35 | 12.1% | +0.28 | 72% | 53% | 158,648 |
* ❌ credit/width PE 17.4/100 = 0.17, CE 25.0/100 = 0.25 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹223 = 8.1% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25200PE is beyond the 25500 wall (124,587 OI); short 26000CE is inside by 0 pts (tolerance 100) the 26000 wall (158,648 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 42.38 pts = ₹2,754/lot · max loss ₹3,864/lot · margin ~₹16,659/lot · net at 50% target ₹1,155/lot
* Exits: **take profit** when spread ≤ 21.19 · **stop** when spread ≥ 127.13 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 26100 CE | 70.15 | 70.05/70.25 | 12.1% | +0.23 | 78% | 42% | 41,804 |
| SELL | 26000 CE | 95.15 | 94.95/95.35 | 12.1% | +0.28 | 72% | 53% | 158,648 |
* ✅ credit/width CE 25.0/100 = 0.25 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹114 = 7.0% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 26000CE is inside by 0 pts (tolerance 100) the 26000 wall (158,648 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 25.00 pts = ₹1,625/lot · max loss ₹4,936/lot · margin ~₹16,659/lot · net at 50% target ₹698/lot
* Exits: **take profit** when spread ≤ 12.50 · **stop** when spread ≥ 75.00 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25200 PE | 68.28 | 68.20/68.35 | 13.2% | -0.20 | 79% | 44% | 25,917 |
| SELL | 25300 PE | 90.60 | 90.50/90.70 | 13.1% | -0.25 | 74% | 55% | 26,594 |
* ❌ credit/width PE 22.3/100 = 0.22 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹113 = 7.8% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25300PE is beyond the 25500 wall (124,587 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 22.32 pts = ₹1,451/lot · max loss ₹5,109/lot · margin ~₹16,659/lot · net at 50% target ₹612/lot
* Exits: **take profit** when spread ≤ 11.16 · **stop** when spread ≥ 66.97 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
