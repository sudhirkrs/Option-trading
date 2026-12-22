# NIFTY trade card: Tue 22 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,419.25 | Yahoo |
| India VIX | 13.55 | Yahoo |
| Expiry | Tue 29 Dec 2026 (7.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 11.9% | chain |
| 1-SD expected move | ±426 → 24,993 – 25,845 | |

## Regime
* IV percentile (1y): **43**
* Trend: **RANGE**  (20-DMA 25,785, 50-DMA 24,627)
* 20-day realised vol 14.0% vs implied 11.9% → premium -2.1 vol pts
* VIX calming (5-day high 14.58)
* Today's opening gap: +0.03%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (194,062) · PE 25000 (110,936)

## Verdict
**NO TRADE today.**
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25000 PE | 31.08 | 31.05/31.10 | 11.9% | -0.14 | 85% | 30% | 110,936 |
| SELL | 25100 PE | 46.08 | 46.00/46.15 | 11.7% | -0.20 | 80% | 42% | 26,854 |
| BUY (hedge, first) | 25900 CE | 35.10 | 35.05/35.15 | 12.1% | +0.16 | 85% | 29% | 56,398 |
| SELL | 25800 CE | 52.60 | 52.50/52.70 | 12.1% | +0.22 | 79% | 41% | 120,817 |
* ❌ credit/width PE 15.0/100 = 0.15, CE 17.5/100 = 0.18 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹209 = 9.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25100PE is inside by 100 pts (tolerance 100) the 25000 wall (110,936 OI); short 25800CE is inside by 200 pts (tolerance 100), too far inside the 26000 wall (194,062 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 32.50 pts = ₹2,113/lot · max loss ₹4,496/lot · margin ~₹16,523/lot · net at 50% target ₹848/lot
* Exits: **take profit** when spread ≤ 16.25 · **stop** when spread ≥ 97.50 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25850 CE | 43.03 | 42.95/43.10 | 12.1% | +0.18 | 82% | 35% | 13,867 |
| SELL | 25750 CE | 64.08 | 63.95/64.20 | 12.1% | +0.25 | 76% | 47% | 17,275 |
* ❌ credit/width CE 21.0/100 = 0.21 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹107 = 7.8% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25750CE is inside by 250 pts (tolerance 100), too far inside the 26000 wall (194,062 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 21.05 pts = ₹1,368/lot · max loss ₹5,188/lot · margin ~₹16,523/lot · net at 50% target ₹577/lot
* Exits: **take profit** when spread ≤ 10.52 · **stop** when spread ≥ 63.15 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25100 PE | 46.08 | 46.00/46.15 | 11.7% | -0.20 | 80% | 42% | 26,854 |
| SELL | 25200 PE | 67.42 | 67.30/67.55 | 11.5% | -0.27 | 73% | 57% | 40,506 |
* ❌ credit/width PE 21.3/100 = 0.21 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹108 = 7.8% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25200PE is inside by 200 pts (tolerance 100), too far inside the 25000 wall (110,936 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 21.35 pts = ₹1,388/lot · max loss ₹5,169/lot · margin ~₹16,523/lot · net at 50% target ₹586/lot
* Exits: **take profit** when spread ≤ 10.67 · **stop** when spread ≥ 64.05 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
