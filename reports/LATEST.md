# NIFTY trade card: Thu 24 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,378.10 | Yahoo |
| India VIX | 13.16 | Yahoo |
| Expiry | Tue 05 Jan 2027 (12.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 11.7% | chain |
| 1-SD expected move | ±541 → 24,837 – 25,919 | |

## Regime
* IV percentile (1y): **34**
* Trend: **RANGE**  (20-DMA 25,747, 50-DMA 24,748)
* 20-day realised vol 12.3% vs implied 11.7% → premium -0.6 vol pts
* VIX calming (5-day high 14.58)
* Today's opening gap: -0.14%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (25,603) · PE 24800 (13,442)

## Verdict
**NO TRADE today.**
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25050 PE | 80.25 | 80.00/80.50 | 12.0% | -0.24 | 75% | 52% | 1,413 |
| SELL | 25150 PE | 106.28 | 106.10/106.45 | 11.9% | -0.30 | 69% | 65% | 1,312 |
| BUY (hedge, first) | 26000 CE | 39.60 | 39.50/39.70 | 11.4% | +0.15 | 86% | 27% | 25,603 |
| SELL | 25900 CE | 55.85 | 55.75/55.95 | 11.3% | +0.19 | 81% | 36% | 8,028 |
* ❌ credit/width PE 26.0/100 = 0.26, CE 16.2/100 = 0.16 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹222 = 8.1% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25150PE is inside by 350 pts (tolerance 100), too far inside the 24800 wall (13,442 OI); short 25900CE is inside by 100 pts (tolerance 100) the 26000 wall (25,603 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 42.28 pts = ₹2,748/lot · max loss ₹3,870/lot · margin ~₹16,496/lot · net at 50% target ₹1,152/lot
* Exits: **take profit** when spread ≤ 21.14 · **stop** when spread ≥ 126.83 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25900 CE | 55.85 | 55.75/55.95 | 11.3% | +0.19 | 81% | 36% | 8,028 |
| SELL | 25800 CE | 77.83 | 77.70/77.95 | 11.4% | +0.25 | 76% | 46% | 14,669 |
* ❌ credit/width CE 22.0/100 = 0.22 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹110 = 7.7% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25800CE is inside by 200 pts (tolerance 100), too far inside the 26000 wall (25,603 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 21.98 pts = ₹1,428/lot · max loss ₹5,130/lot · margin ~₹16,496/lot · net at 50% target ₹604/lot
* Exits: **take profit** when spread ≤ 10.99 · **stop** when spread ≥ 65.93 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25050 PE | 80.25 | 80.00/80.50 | 12.0% | -0.24 | 75% | 52% | 1,413 |
| SELL | 25150 PE | 106.28 | 106.10/106.45 | 11.9% | -0.30 | 69% | 65% | 1,312 |
* ✅ credit/width PE 26.0/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹116 = 6.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25150PE is inside by 350 pts (tolerance 100), too far inside the 24800 wall (13,442 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 26.03 pts = ₹1,692/lot · max loss ₹4,871/lot · margin ~₹16,496/lot · net at 50% target ₹729/lot
* Exits: **take profit** when spread ≤ 13.01 · **stop** when spread ≥ 78.08 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
