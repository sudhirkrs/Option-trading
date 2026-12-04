# NIFTY trade card: Fri 04 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,505.45 | Yahoo |
| India VIX | 15.95 | Yahoo |
| Expiry | Tue 15 Dec 2026 (11.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 15.6% | chain |
| 1-SD expected move | ±700 → 24,805 – 26,205 | |

## Regime
* IV percentile (1y): **69**
* Trend: **UP**  (20-DMA 25,453, 50-DMA 23,910)
* 20-day realised vol 18.8% vs implied 15.6% → premium -3.1 vol pts
* VIX flat/mixed (5-day high 16.55)
* Today's opening gap: +0.11%
* Events up to expiry: 04 Dec RBI monetary policy decision (verify date)
* OI walls (largest OI within 2 SD): CE 26000 (26,957) · PE 25000 (19,059)

## Verdict
**NO TRADE today.**
* event before exit: 04 Dec RBI monetary policy decision (verify date)
* BULL PUT SPREAD failed a gate (see ❌ below)

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25100 PE | 109.38 | 109.10/109.65 | 15.8% | -0.25 | 74% | 55% | 4,257 |
| SELL | 25200 PE | 134.48 | 134.15/134.80 | 15.6% | -0.30 | 69% | 64% | 8,123 |
* ✅ credit/width PE 25.1/100 = 0.25 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹123 = 7.5% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25200PE is inside by 200 pts (tolerance 100), too far inside the 25000 wall (19,059 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 25.10 pts = ₹1,632/lot · max loss ₹4,936/lot · margin ~₹16,579/lot · net at 50% target ₹693/lot
* Exits: **take profit** when spread ≤ 12.55 · **stop** when spread ≥ 75.30 (loss = 2× credit) · **time exit** Mon 14 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 26100 CE | 87.28 | 87.00/87.55 | 15.4% | +0.22 | 79% | 42% | 6,128 |
| SELL | 26000 CE | 112.67 | 112.35/113.00 | 15.6% | +0.27 | 74% | 50% | 26,957 |
* ✅ credit/width CE 25.4/100 = 0.25 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹118 = 7.1% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 26000CE is inside by 0 pts (tolerance 100) the 26000 wall (26,957 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 25.40 pts = ₹1,651/lot · max loss ₹4,913/lot · margin ~₹16,579/lot · net at 50% target ₹708/lot
* Exits: **take profit** when spread ≤ 12.70 · **stop** when spread ≥ 76.20 (loss = 2× credit) · **time exit** Mon 14 Dec 15:00 IST

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25100 PE | 109.38 | 109.10/109.65 | 15.8% | -0.25 | 74% | 55% | 4,257 |
| SELL | 25200 PE | 134.48 | 134.15/134.80 | 15.6% | -0.30 | 69% | 64% | 8,123 |
| BUY (hedge, first) | 26100 CE | 87.28 | 87.00/87.55 | 15.4% | +0.22 | 79% | 42% | 6,128 |
| SELL | 26000 CE | 112.67 | 112.35/113.00 | 15.6% | +0.27 | 74% | 50% | 26,957 |
* ✅ credit/width PE 25.1/100 = 0.25, CE 25.4/100 = 0.25 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹241 = 7.3% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25200PE is inside by 200 pts (tolerance 100), too far inside the 25000 wall (19,059 OI); short 26000CE is inside by 0 pts (tolerance 100) the 26000 wall (26,957 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 50.50 pts = ₹3,283/lot · max loss ₹3,348/lot · margin ~₹16,579/lot · net at 50% target ₹1,400/lot
* Exits: **take profit** when spread ≤ 25.25 · **stop** when spread ≥ 151.50 (loss = 2× credit) · **time exit** Mon 14 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
