# NIFTY trade card: Thu 31 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,094.30 | Yahoo |
| India VIX | 13.62 | Yahoo |
| Expiry | Tue 05 Jan 2027 (5.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 12.1% | chain |
| 1-SD expected move | ±362 → 24,732 – 25,457 | |

## Regime
* IV percentile (1y): **45**
* Trend: **RANGE**  (20-DMA 25,618, 50-DMA 24,933)
* 20-day realised vol 8.5% vs implied 12.1% → premium +3.5 vol pts
* VIX RISING (5-day high 13.39)
* Today's opening gap: +0.14%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 25500 (212,890) · PE 25000 (126,162)

## Verdict
**NO TRADE today.**
* range-bound but VIX not calming: condor waits
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 24700 PE | 26.45 | 26.40/26.50 | 12.8% | -0.14 | 86% | 28% | 81,039 |
| SELL | 24800 PE | 41.08 | 41.00/41.15 | 12.5% | -0.20 | 80% | 41% | 77,415 |
| BUY (hedge, first) | 25550 CE | 23.35 | 23.30/23.40 | 12.4% | +0.13 | 88% | 24% | 55,218 |
| SELL | 25450 CE | 36.77 | 36.75/36.80 | 12.2% | +0.19 | 82% | 35% | 86,512 |
* ❌ credit/width PE 14.6/100 = 0.15, CE 13.4/100 = 0.13 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹204 = 11.2% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 24800PE is beyond the 25000 wall (126,162 OI); short 25450CE is inside by 50 pts (tolerance 100) the 25500 wall (212,890 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 28.05 pts = ₹1,823/lot · max loss ₹4,782/lot · margin ~₹16,311/lot · net at 50% target ₹707/lot
* Exits: **take profit** when spread ≤ 14.03 · **stop** when spread ≥ 84.15 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25450 CE | 36.77 | 36.75/36.80 | 12.2% | +0.19 | 82% | 35% | 86,512 |
| SELL | 25350 CE | 57.42 | 57.35/57.50 | 12.0% | +0.26 | 74% | 50% | 89,207 |
* ❌ credit/width CE 20.6/100 = 0.21 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹106 = 7.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25350CE is inside by 150 pts (tolerance 100), too far inside the 25500 wall (212,890 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 20.65 pts = ₹1,342/lot · max loss ₹5,213/lot · margin ~₹16,311/lot · net at 50% target ₹565/lot
* Exits: **take profit** when spread ≤ 10.32 · **stop** when spread ≥ 61.95 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 24800 PE | 41.08 | 41.00/41.15 | 12.5% | -0.20 | 80% | 41% | 77,415 |
| SELL | 24900 PE | 62.60 | 62.50/62.70 | 12.3% | -0.27 | 72% | 58% | 80,228 |
* ❌ credit/width PE 21.5/100 = 0.22 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹107 = 7.6% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 24900PE is beyond the 25000 wall (126,162 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 21.52 pts = ₹1,399/lot · max loss ₹5,157/lot · margin ~₹16,311/lot · net at 50% target ₹593/lot
* Exits: **take profit** when spread ≤ 10.76 · **stop** when spread ≥ 64.57 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
