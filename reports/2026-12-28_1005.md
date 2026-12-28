# NIFTY trade card: Mon 28 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,175.85 | Yahoo |
| India VIX | 13.39 | Yahoo |
| Expiry | Tue 05 Jan 2027 (8.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 12.9% | chain |
| 1-SD expected move | ±489 → 24,687 – 25,665 | |

## Regime
* IV percentile (1y): **40**
* Trend: **RANGE**  (20-DMA 25,721, 50-DMA 24,795)
* 20-day realised vol 12.1% vs implied 12.9% → premium +0.9 vol pts
* VIX calming (5-day high 13.62)
* Today's opening gap: +0.00%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 25500 (51,726) · PE 24500 (24,399)

## Verdict
**NO TRADE today.**
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 24700 PE | 37.55 | 37.45/37.65 | 13.1% | -0.15 | 85% | 31% | 14,977 |
| SELL | 24800 PE | 52.20 | 52.10/52.30 | 12.8% | -0.19 | 80% | 41% | 18,361 |
| BUY (hedge, first) | 25600 CE | 62.33 | 62.25/62.40 | 13.1% | +0.22 | 78% | 42% | 27,380 |
| SELL | 25500 CE | 89.40 | 89.35/89.45 | 13.3% | +0.29 | 72% | 54% | 51,726 |
* ❌ credit/width PE 14.7/100 = 0.15, CE 27.1/100 = 0.27 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹218 = 8.0% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 24800PE is inside by 300 pts (tolerance 100), too far inside the 24500 wall (24,399 OI); short 25500CE is inside by 0 pts (tolerance 100) the 25500 wall (51,726 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 41.73 pts = ₹2,712/lot · max loss ₹3,903/lot · margin ~₹16,364/lot · net at 50% target ₹1,139/lot
* Exits: **take profit** when spread ≤ 20.86 · **stop** when spread ≥ 125.18 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25600 CE | 62.33 | 62.25/62.40 | 13.1% | +0.22 | 78% | 42% | 27,380 |
| SELL | 25500 CE | 89.40 | 89.35/89.45 | 13.3% | +0.29 | 72% | 54% | 51,726 |
* ✅ credit/width CE 27.1/100 = 0.27 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹112 = 6.4% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25500CE is inside by 0 pts (tolerance 100) the 25500 wall (51,726 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 27.08 pts = ₹1,760/lot · max loss ₹4,800/lot · margin ~₹16,364/lot · net at 50% target ₹767/lot
* Exits: **take profit** when spread ≤ 13.54 · **stop** when spread ≥ 81.23 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 24800 PE | 52.20 | 52.10/52.30 | 12.8% | -0.19 | 80% | 41% | 18,361 |
| SELL | 24900 PE | 72.03 | 71.90/72.15 | 12.6% | -0.25 | 74% | 54% | 12,302 |
* ❌ credit/width PE 19.8/100 = 0.20 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹109 = 8.5% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 24900PE is inside by 400 pts (tolerance 100), too far inside the 24500 wall (24,399 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 19.83 pts = ₹1,289/lot · max loss ₹5,269/lot · margin ~₹16,364/lot · net at 50% target ₹535/lot
* Exits: **take profit** when spread ≤ 9.91 · **stop** when spread ≥ 59.48 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
