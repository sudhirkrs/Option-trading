# NIFTY trade card: Mon 21 Dec 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,593.95 | Yahoo |
| India VIX | 14.02 | Yahoo |
| Expiry | Tue 29 Dec 2026 (8.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 12.4% | chain |
| 1-SD expected move | ±476 → 25,118 – 26,070 | |

## Regime
* IV percentile (1y): **48**
* Trend: **RANGE**  (20-DMA 25,783, 50-DMA 24,564)
* 20-day realised vol 15.2% vs implied 12.4% → premium -2.8 vol pts
* VIX calming (5-day high 14.97)
* Today's opening gap: +0.01%
* Events up to expiry: none listed
* OI walls (largest OI within 2 SD): CE 26000 (168,276) · PE 25500 (121,317)

## Verdict
**NO TRADE today.**
* IRON CONDOR failed a gate (see ❌ below)

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25150 PE | 42.17 | 42.10/42.25 | 12.9% | -0.16 | 83% | 34% | 5,786 |
| SELL | 25250 PE | 60.05 | 59.95/60.15 | 12.7% | -0.21 | 78% | 46% | 5,985 |
| BUY (hedge, first) | 26150 CE | 33.83 | 33.75/33.90 | 12.3% | +0.14 | 86% | 27% | 6,856 |
| SELL | 26050 CE | 48.88 | 48.75/49.00 | 12.2% | +0.19 | 81% | 36% | 7,237 |
* ❌ credit/width PE 17.9/100 = 0.18, CE 15.0/100 = 0.15 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹211 = 9.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25250PE is beyond the 25500 wall (121,317 OI); short 26050CE is beyond the 26000 wall (168,276 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 32.92 pts = ₹2,140/lot · max loss ₹4,470/lot · margin ~₹16,636/lot · net at 50% target ₹859/lot
* Exits: **take profit** when spread ≤ 16.46 · **stop** when spread ≥ 98.77 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 26050 CE | 48.88 | 48.75/49.00 | 12.2% | +0.19 | 81% | 36% | 7,237 |
| SELL | 25950 CE | 69.85 | 69.70/70.00 | 12.2% | +0.25 | 75% | 47% | 7,105 |
* ❌ credit/width CE 21.0/100 = 0.21 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹109 = 8.0% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25950CE is inside by 50 pts (tolerance 100) the 26000 wall (168,276 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 20.97 pts = ₹1,363/lot · max loss ₹5,194/lot · margin ~₹16,636/lot · net at 50% target ₹573/lot
* Exits: **take profit** when spread ≤ 10.49 · **stop** when spread ≥ 62.92 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25250 PE | 60.05 | 59.95/60.15 | 12.7% | -0.21 | 78% | 46% | 5,985 |
| SELL | 25350 PE | 83.85 | 83.70/84.00 | 12.6% | -0.28 | 72% | 59% | 5,094 |
* ❌ credit/width PE 23.8/100 = 0.24 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹112 = 7.2% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 25350PE is beyond the 25500 wall (121,317 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 23.80 pts = ₹1,547/lot · max loss ₹5,012/lot · margin ~₹16,636/lot · net at 50% target ₹662/lot
* Exits: **take profit** when spread ≤ 11.90 · **stop** when spread ≥ 71.40 (loss = 2× credit) · **time exit** Mon 28 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
