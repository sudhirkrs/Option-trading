# NIFTY trade card: Fri 01 Jan 2027, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,240.95 | Yahoo |
| India VIX | 13.46 | Yahoo |
| Expiry | Tue 12 Jan 2027 (11.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 11.9% | chain |
| 1-SD expected move | ±526 → 24,715 – 25,767 | |

## Regime
* IV percentile (1y): **42**
* Trend: **RANGE**  (20-DMA 25,609, 50-DMA 24,985)
* 20-day realised vol 9.3% vs implied 11.9% → premium +2.6 vol pts
* VIX RISING (5-day high 13.39)
* Today's opening gap: -0.41%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (27,023) · PE 25200 (22,398)

## Verdict
**NO TRADE today.**
* range-bound but VIX not calming: condor waits
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 24750 PE | 48.00 | 47.90/48.10 | 12.6% | -0.16 | 83% | 35% | 2,973 |
| SELL | 24850 PE | 64.88 | 64.75/65.00 | 12.4% | -0.21 | 79% | 45% | 2,237 |
| BUY (hedge, first) | 25700 CE | 60.48 | 60.35/60.60 | 11.4% | +0.21 | 79% | 40% | 10,462 |
| SELL | 25600 CE | 85.70 | 85.55/85.85 | 11.5% | +0.28 | 73% | 51% | 14,306 |
* ❌ credit/width PE 16.9/100 = 0.17, CE 25.2/100 = 0.25 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹220 = 8.0% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 24850PE is beyond the 25200 wall (22,398 OI); short 25600CE is inside by 400 pts (tolerance 100), too far inside the 26000 wall (27,023 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 42.10 pts = ₹2,736/lot · max loss ₹3,880/lot · margin ~₹16,407/lot · net at 50% target ₹1,149/lot
* Exits: **take profit** when spread ≤ 21.05 · **stop** when spread ≥ 126.30 (loss = 2× credit) · **time exit** Mon 11 Jan 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25700 CE | 60.48 | 60.35/60.60 | 11.4% | +0.21 | 79% | 40% | 10,462 |
| SELL | 25600 CE | 85.70 | 85.55/85.85 | 11.5% | +0.28 | 73% | 51% | 14,306 |
* ✅ credit/width CE 25.2/100 = 0.25 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹112 = 6.8% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25600CE is inside by 400 pts (tolerance 100), too far inside the 26000 wall (27,023 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 25.22 pts = ₹1,640/lot · max loss ₹4,920/lot · margin ~₹16,407/lot · net at 50% target ₹708/lot
* Exits: **take profit** when spread ≤ 12.61 · **stop** when spread ≥ 75.67 (loss = 2× credit) · **time exit** Mon 11 Jan 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 24850 PE | 64.88 | 64.75/65.00 | 12.4% | -0.21 | 79% | 45% | 2,237 |
| SELL | 24950 PE | 86.72 | 86.55/86.90 | 12.3% | -0.26 | 73% | 56% | 2,016 |
* ❌ credit/width PE 21.8/100 = 0.22 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹112 = 7.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 24950PE is beyond the 25200 wall (22,398 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 21.85 pts = ₹1,420/lot · max loss ₹5,140/lot · margin ~₹16,407/lot · net at 50% target ₹598/lot
* Exits: **take profit** when spread ≤ 10.92 · **stop** when spread ≥ 65.55 (loss = 2× credit) · **time exit** Mon 11 Jan 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
