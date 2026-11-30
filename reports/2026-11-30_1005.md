# NIFTY trade card: Mon 30 Nov 2026, 10:05 IST

## Data
| Item | Value | Source |
|---|---|---|
| NIFTY spot | 25,783.20 | Yahoo |
| India VIX | 16.13 | Yahoo |
| Expiry | Tue 08 Dec 2026 (8.2 calendar days) | NSE |
| Option prices | LIVE | NSE live option chain |
| ATM IV (this expiry) | 15.9% | chain |
| 1-SD expected move | ±617 → 25,166 – 26,400 | |

## Regime
* IV percentile (1y): **70**
* Trend: **UP**  (20-DMA 25,012, 50-DMA 23,713)
* 20-day realised vol 16.9% vs implied 15.9% → premium -1.0 vol pts
* VIX calming (5-day high 17.70)
* Today's opening gap: +0.70%
* Events up to expiry: 04 Dec RBI monetary policy decision (verify date)
* OI walls (largest OI within 2 SD): CE 26000 (42,185) · PE 25000 (46,583)

## Verdict
**NO TRADE today.**
* event before exit: 04 Dec RBI monetary policy decision (verify date)
* BULL PUT SPREAD failed a gate (see ❌ below)

### BULL PUT SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25400 PE | 93.60 | 93.40/93.80 | 16.3% | -0.25 | 75% | 52% | 13,470 |
| SELL | 25500 PE | 121.20 | 120.95/121.45 | 16.3% | -0.30 | 69% | 64% | 21,610 |
* ✅ credit/width PE 27.6/100 = 0.28 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹120 = 6.7% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25500PE is inside by 500 pts (tolerance 100), too far inside the 25000 wall (46,583 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 27.60 pts = ₹1,794/lot · max loss ₹4,771/lot · margin ~₹16,759/lot · net at 50% target ₹777/lot
* Exits: **take profit** when spread ≤ 13.80 · **stop** when spread ≥ 82.80 (loss = 2× credit) · **time exit** Mon 07 Dec 15:00 IST

<details><summary>Other structures (for reference only)</summary>


### BEAR CALL SPREAD
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 26250 CE | 86.25 | 86.05/86.45 | 15.6% | +0.24 | 76% | 46% | 2,810 |
| SELL | 26150 CE | 112.38 | 112.20/112.55 | 15.6% | +0.30 | 71% | 56% | 2,296 |
* ✅ credit/width CE 26.1/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹118 = 6.9% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ✅ OI wall: short 26150CE is beyond the 26000 wall (42,185 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 26.12 pts = ₹1,698/lot · max loss ₹4,866/lot · margin ~₹16,759/lot · net at 50% target ₹731/lot
* Exits: **take profit** when spread ≤ 13.06 · **stop** when spread ≥ 78.38 (loss = 2× credit) · **time exit** Mon 07 Dec 15:00 IST

### IRON CONDOR
| Leg | Strike | Price | Bid/Ask | IV | Delta | P(OTM) | P(touch) | OI |
|---|---|---|---|---|---|---|---|---|
| BUY (hedge, first) | 25400 PE | 93.60 | 93.40/93.80 | 16.3% | -0.25 | 75% | 52% | 13,470 |
| SELL | 25500 PE | 121.20 | 120.95/121.45 | 16.3% | -0.30 | 69% | 64% | 21,610 |
| BUY (hedge, first) | 26250 CE | 86.25 | 86.05/86.45 | 15.6% | +0.24 | 76% | 46% | 2,810 |
| SELL | 26150 CE | 112.38 | 112.20/112.55 | 15.6% | +0.30 | 71% | 56% | 2,296 |
* ✅ credit/width PE 27.6/100 = 0.28, CE 26.1/100 = 0.26 (need ≥ 0.25)
* ✅ short delta ≤ 0.30
* ✅ cost ₹238 = 6.8% of credit (net ≥ 4× cost)
* ✅ liquidity: OK
* ❌ OI wall: short 25500PE is inside by 500 pts (tolerance 100), too far inside the 25000 wall (46,583 OI); short 26150CE is beyond the 26000 wall (42,185 OI)
* ✅ size: 1 lot(s) within 2% risk (₹10,000), cap 1
* Credit 53.73 pts = ₹3,492/lot · max loss ₹3,137/lot · margin ~₹16,759/lot · net at 50% target ₹1,508/lot
* Exits: **take profit** when spread ≤ 26.86 · **stop** when spread ≥ 161.18 (loss = 2× credit) · **time exit** Mon 07 Dec 15:00 IST

</details>

_Estimates for analysis. Verify lot size, expiry, margin and charges against the exchange and your broker before trading. Not investment advice._
