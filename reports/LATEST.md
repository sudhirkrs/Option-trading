# NIFTY trade card: Tue 29 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,378.60 | Yahoo |
| India VIX | 12.90 | Yahoo |
| Expiry | Tue 05 Jan 2027 (7.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 11.2% | chain |
| 1-SD expected move | ±399 → 24,979 – 25,778 | |

## Regime
* IV percentile (1y): **31**
* Trend: **RANGE**  (20-DMA 25,693, 50-DMA 24,855)
* 20-day realised vol 9.1% vs implied 11.2% → premium +2.1 vol pts
* VIX calming (5-day high 13.62)
* Today's opening gap: +0.04%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (76,195) · PE 25300 (43,939)

## Verdict
**NO TRADE today.**
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25000 PE | 32.55 | 32.50/32.60 | 11.4% | -0.15 | 84% | 33% | 38,417 |
| SELL | 25100 PE | 48.05 | 47.95/48.15 | 11.1% | -0.21 | 78% | 45% | 38,677 |
| BUY (hedge, first) | 25750 CE | 44.45 | 44.35/44.55 | 11.1% | +0.20 | 80% | 38% | 12,335 |
| SELL | 25650 CE | 70.10 | 70.00/70.20 | 11.3% | +0.28 | 72% | 53% | 16,063 |
* ❌ credit/width PE 15.5/100 = 0.15, CE 25.6/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹212 = 7.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25100PE is beyond the 25300 wall (43,939 OI); short 25650CE is inside by 350 pts (tolerance 100), too far inside the 26000 wall (76,195 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 41.15 pts = ₹2,675/lot · max loss ₹3,937/lot · margin ~₹16,496/lot · net at 50% target ₹1,125/lot
* Exits: **take profit** when spread ≤ 20.57 · **stop** when spread ≥ 123.45 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25750 CE | 44.45 | 44.35/44.55 | 11.1% | +0.20 | 80% | 38% | 12,335 |
| SELL | 25650 CE | 70.10 | 70.00/70.20 | 11.3% | +0.28 | 72% | 53% | 16,063 |
* ✅ credit/width CE 25.6/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹108 = 6.5% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25650CE is inside by 350 pts (tolerance 100), too far inside the 26000 wall (76,195 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 25.65 pts = ₹1,667/lot · max loss ₹4,890/lot · margin ~₹16,496/lot · net at 50% target ₹725/lot
* Exits: **take profit** when spread ≤ 12.82 · **stop** when spread ≥ 76.95 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25050 PE | 39.67 | 39.60/39.75 | 11.2% | -0.18 | 82% | 39% | 12,865 |
| SELL | 25150 PE | 58.05 | 57.95/58.15 | 10.9% | -0.25 | 75% | 53% | 17,199 |
* ❌ credit/width PE 18.4/100 = 0.18 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹106 = 8.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25150PE is beyond the 25300 wall (43,939 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 18.38 pts = ₹1,194/lot · max loss ₹5,361/lot · margin ~₹16,496/lot · net at 50% target ₹491/lot
* Exits: **take profit** when spread ≤ 9.19 · **stop** when spread ≥ 55.12 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
