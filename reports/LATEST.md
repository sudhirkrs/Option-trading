# NIFTY trade card: Thu 17 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,533.00 | Yahoo |
| India VIX | 14.71 | Yahoo |
| Expiry | Tue 22 Dec 2026 (5.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 13.6% | chain |
| 1-SD expected move | ±414 → 25,119 – 25,947 | |

## Regime
* IV percentile (1y): **57**
* Trend: **RANGE**  (20-DMA 25,776, 50-DMA 24,442)
* 20-day realised vol 16.2% vs implied 13.6% → premium -2.6 vol pts
* VIX flat/mixed (5-day high 14.97)
* Today's opening gap: -0.27%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (216,872) · PE 25500 (115,502)

## Verdict
**NO TRADE today.**
* range-bound but VIX not calming: condor waits
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25100 PE | 29.93 | 29.85/30.00 | 13.9% | -0.14 | 86% | 29% | 82,747 |
| SELL | 25200 PE | 45.72 | 45.65/45.80 | 13.8% | -0.19 | 80% | 41% | 102,540 |
| BUY (hedge, first) | 26000 CE | 35.05 | 35.00/35.10 | 14.1% | +0.16 | 85% | 30% | 216,872 |
| SELL | 25900 CE | 50.78 | 50.70/50.85 | 13.9% | +0.21 | 79% | 41% | 141,347 |
* ❌ credit/width PE 15.8/100 = 0.16, CE 15.7/100 = 0.16 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹208 = 10.2% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25200PE is beyond the 25500 wall (115,502 OI); short 25900CE is inside by 100 pts (tolerance 100) the 26000 wall (216,872 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 31.53 pts = ₹2,049/lot · max loss ₹4,559/lot · margin ~₹16,596/lot · net at 50% target ₹816/lot
* Exits: **take profit** when spread ≤ 15.76 · **stop** when spread ≥ 94.58 (loss = 2× credit) · **time exit** Mon 21 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25950 CE | 42.22 | 42.15/42.30 | 14.0% | +0.18 | 82% | 35% | 60,101 |
| SELL | 25850 CE | 61.45 | 61.35/61.55 | 13.8% | +0.25 | 76% | 47% | 78,296 |
* ❌ credit/width CE 19.2/100 = 0.19 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹107 = 8.5% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25850CE is inside by 150 pts (tolerance 100), too far inside the 26000 wall (216,872 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 19.23 pts = ₹1,250/lot · max loss ₹5,306/lot · margin ~₹16,596/lot · net at 50% target ₹518/lot
* Exits: **take profit** when spread ≤ 9.61 · **stop** when spread ≥ 57.68 (loss = 2× credit) · **time exit** Mon 21 Dec 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25200 PE | 45.72 | 45.65/45.80 | 13.8% | -0.19 | 80% | 41% | 102,540 |
| SELL | 25300 PE | 67.72 | 67.60/67.85 | 13.6% | -0.27 | 73% | 56% | 58,448 |
* ❌ credit/width PE 22.0/100 = 0.22 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹108 = 7.6% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25300PE is beyond the 25500 wall (115,502 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 22.00 pts = ₹1,430/lot · max loss ₹5,127/lot · margin ~₹16,596/lot · net at 50% target ₹607/lot
* Exits: **take profit** when spread ≤ 11.00 · **stop** when spread ≥ 66.00 (loss = 2× credit) · **time exit** Mon 21 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
