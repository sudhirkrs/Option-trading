# NIFTY trade card: Mon 07 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,735.70 | Yahoo |
| India VIX | 15.19 | Yahoo |
| Expiry | Tue 15 Dec 2026 (8.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 15.3% | chain |
| 1-SD expected move | ±590 → 25,146 – 26,326 | |

## Regime
* IV percentile (1y): **60**
* Trend: **UP**  (20-DMA 25,523, 50-DMA 23,962)
* 20-day realised vol 16.8% vs implied 15.3% → premium -1.6 vol pts
* VIX calming (5-day high 16.16)
* Today's opening gap: +0.11%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (32,249) · PE 25000 (32,550)

## Verdict
**NO TRADE today.**
* BULL PUT SPREAD failed a gate (see ❌ below)

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25300 PE | 67.03 | 66.90/67.15 | 15.1% | -0.20 | 79% | 43% | 17,064 |
| SELL | 25400 PE | 87.55 | 87.40/87.70 | 14.8% | -0.25 | 74% | 54% | 21,507 |
* ❌ credit/width PE 20.5/100 = 0.21 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹113 = 8.4% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25400PE is inside by 400 pts (tolerance 100), too far inside the 25000 wall (32,550 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 20.53 pts = ₹1,334/lot · max loss ₹5,226/lot · margin ~₹16,728/lot · net at 50% target ₹554/lot
* Exits: **take profit** when spread ≤ 10.26 · **stop** when spread ≥ 61.58 (loss = 2× credit) · **time exit** Mon 14 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 26250 CE | 71.40 | 71.30/71.50 | 15.2% | +0.22 | 79% | 41% | 2,593 |
| SELL | 26150 CE | 97.42 | 97.25/97.60 | 15.5% | +0.27 | 74% | 51% | 2,969 |
* ✅ credit/width CE 26.0/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹114 = 6.8% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 26150CE is beyond the 26000 wall (32,249 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 26.02 pts = ₹1,692/lot · max loss ₹4,870/lot · margin ~₹16,728/lot · net at 50% target ₹731/lot
* Exits: **take profit** when spread ≤ 13.01 · **stop** when spread ≥ 78.07 (loss = 2× credit) · **time exit** Mon 14 Dec 15:00 IST

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25200 PE | 50.88 | 50.75/51.00 | 15.3% | -0.16 | 83% | 34% | 12,643 |
| SELL | 25300 PE | 67.03 | 66.90/67.15 | 15.1% | -0.20 | 79% | 43% | 17,064 |
| BUY (hedge, first) | 26250 CE | 71.40 | 71.30/71.50 | 15.2% | +0.22 | 79% | 41% | 2,593 |
| SELL | 26150 CE | 97.42 | 97.25/97.60 | 15.5% | +0.27 | 74% | 51% | 2,969 |
* ❌ credit/width PE 16.2/100 = 0.16, CE 26.0/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹223 = 8.1% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25300PE is inside by 300 pts (tolerance 100), too far inside the 25000 wall (32,550 OI); short 26150CE is beyond the 26000 wall (32,249 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 42.17 pts = ₹2,741/lot · max loss ₹3,877/lot · margin ~₹16,728/lot · net at 50% target ₹1,148/lot
* Exits: **take profit** when spread ≤ 21.09 · **stop** when spread ≥ 126.52 (loss = 2× credit) · **time exit** Mon 14 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
