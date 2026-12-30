# NIFTY trade card: Wed 30 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,437.80 | Yahoo |
| India VIX | 12.70 | Yahoo |
| Expiry | Tue 05 Jan 2027 (6.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 11.4% | chain |
| 1-SD expected move | ±380 → 25,058 – 25,817 | |

## Regime
* IV percentile (1y): **30**
* Trend: **RANGE**  (20-DMA 25,665, 50-DMA 24,902)
* 20-day realised vol 9.0% vs implied 11.4% → premium +2.4 vol pts
* VIX flat/mixed (5-day high 13.38)
* Today's opening gap: +0.19%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 25500 (143,887) · PE 25400 (171,477)

## Verdict
**NO TRADE today.**
* IVP 30 < 30: premium too thin
* range-bound but VIX not calming: condor waits
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25050 PE | 27.35 | 27.30/27.40 | 11.7% | -0.14 | 86% | 29% | 21,227 |
| SELL | 25150 PE | 40.67 | 40.60/40.75 | 11.2% | -0.20 | 80% | 41% | 28,998 |
| BUY (hedge, first) | 25800 CE | 41.08 | 41.00/41.15 | 11.5% | +0.20 | 81% | 37% | 94,142 |
| SELL | 25700 CE | 66.80 | 66.75/66.85 | 11.8% | +0.28 | 73% | 53% | 70,146 |
* ❌ credit/width PE 13.3/100 = 0.13, CE 25.7/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹210 = 8.3% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25150PE is beyond the 25400 wall (171,477 OI); short 25700CE is beyond the 25500 wall (143,887 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 39.05 pts = ₹2,538/lot · max loss ₹4,071/lot · margin ~₹16,535/lot · net at 50% target ₹1,059/lot
* Exits: **take profit** when spread ≤ 19.52 · **stop** when spread ≥ 117.15 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25800 CE | 41.08 | 41.00/41.15 | 11.5% | +0.20 | 81% | 37% | 94,142 |
| SELL | 25700 CE | 66.80 | 66.75/66.85 | 11.8% | +0.28 | 73% | 53% | 70,146 |
* ✅ credit/width CE 25.7/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹107 = 6.4% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25700CE is beyond the 25500 wall (143,887 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 25.72 pts = ₹1,672/lot · max loss ₹4,885/lot · margin ~₹16,535/lot · net at 50% target ₹729/lot
* Exits: **take profit** when spread ≤ 12.86 · **stop** when spread ≥ 77.17 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25150 PE | 40.67 | 40.60/40.75 | 11.2% | -0.20 | 80% | 41% | 28,998 |
| SELL | 25250 PE | 60.08 | 60.00/60.15 | 10.8% | -0.27 | 72% | 58% | 45,759 |
* ❌ credit/width PE 19.4/100 = 0.19 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹106 = 8.4% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25250PE is beyond the 25400 wall (171,477 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 19.40 pts = ₹1,261/lot · max loss ₹5,295/lot · margin ~₹16,535/lot · net at 50% target ₹524/lot
* Exits: **take profit** when spread ≤ 9.70 · **stop** when spread ≥ 58.20 (loss = 2× credit) · **time exit** Mon 04 Jan 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
