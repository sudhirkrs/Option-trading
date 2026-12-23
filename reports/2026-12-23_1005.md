# NIFTY trade card: Wed 23 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,408.45 | Yahoo |
| India VIX | 13.39 | Yahoo |
| Expiry | Tue 29 Dec 2026 (6.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 11.1% | chain |
| 1-SD expected move | ±369 → 25,039 – 25,777 | |

## Regime
* IV percentile (1y): **40**
* Trend: **RANGE**  (20-DMA 25,785, 50-DMA 24,627)
* 20-day realised vol 14.0% vs implied 11.1% → premium -2.9 vol pts
* VIX calming (5-day high 14.58)
* Today's opening gap: -0.60%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (266,487) · PE 25400 (187,104)

## Verdict
**NO TRADE today.**
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25000 PE | 28.25 | 28.20/28.30 | 12.2% | -0.14 | 86% | 29% | 147,513 |
| SELL | 25100 PE | 42.20 | 42.15/42.25 | 11.9% | -0.19 | 80% | 41% | 57,888 |
| BUY (hedge, first) | 25850 CE | 24.05 | 24.00/24.10 | 11.0% | +0.13 | 87% | 25% | 27,781 |
| SELL | 25750 CE | 38.47 | 38.40/38.55 | 10.8% | +0.19 | 81% | 37% | 37,210 |
* ❌ credit/width PE 14.0/100 = 0.14, CE 14.4/100 = 0.14 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹205 = 11.1% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25100PE is beyond the 25400 wall (187,104 OI); short 25750CE is inside by 250 pts (tolerance 100), too far inside the 26000 wall (266,487 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 28.37 pts = ₹1,844/lot · max loss ₹4,762/lot · margin ~₹16,515/lot · net at 50% target ₹717/lot
* Exits: **take profit** when spread ≤ 14.19 · **stop** when spread ≥ 85.12 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25750 CE | 38.47 | 38.40/38.55 | 10.8% | +0.19 | 81% | 37% | 37,210 |
| SELL | 25650 CE | 60.95 | 60.85/61.05 | 10.8% | +0.28 | 73% | 52% | 57,004 |
* ❌ credit/width CE 22.5/100 = 0.22 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹106 = 7.3% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25650CE is inside by 350 pts (tolerance 100), too far inside the 26000 wall (266,487 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 22.48 pts = ₹1,461/lot · max loss ₹5,095/lot · margin ~₹16,515/lot · net at 50% target ₹624/lot
* Exits: **take profit** when spread ≤ 11.24 · **stop** when spread ≥ 67.43 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25100 PE | 42.20 | 42.15/42.25 | 11.9% | -0.19 | 80% | 41% | 57,888 |
| SELL | 25200 PE | 63.35 | 63.25/63.45 | 11.6% | -0.27 | 73% | 57% | 81,033 |
* ❌ credit/width PE 21.1/100 = 0.21 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹107 = 7.8% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25200PE is beyond the 25400 wall (187,104 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 21.15 pts = ₹1,375/lot · max loss ₹5,182/lot · margin ~₹16,515/lot · net at 50% target ₹580/lot
* Exits: **take profit** when spread ≤ 10.57 · **stop** when spread ≥ 63.45 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
