# Bank Nifty Options: Best Strategies & Implementation Framework

## Executive Summary

This document combines insights from three sources:
1. **Market Truth Framework** (Polars+Numba, burst detection, liquidity events)
2. **ChatGPT Strategy Design** (Iron Fly, False Expansion Fade, market microstructure)
3. **Our Backtesting Engine** (VRP, IV, GEX, order book metrics)

**Goal:** Establish the **definitive set of strategies** for Bank Nifty/Nifty options trading with:
- Non-directional, low-risk core
- Algorithmic edge (speed, calculation complexity)
- Realistic execution (200ms latency, 10 orders/sec)

---

## Part 1: The Core Framework

### 1.1 How the Market Actually Works (Mental Model)

**Three Interacting Engines:**

| Engine | What It Does | Your Data Shows |
|--------|--------------|-----------------|
| **Liquidity Provision** | Who posts bids/asks, how fragile | `bq0-bq4`, `sq0-sq4`, depth stability |
| **Order Flow** | Who crosses spreads aggressively | Trade frequency, volume at bid/ask |
| **Inventory/Hedging** | Who is forced to trade | OI changes, delta-driven flow |

**Price Moves For 4 Reasons:**
1. **Liquidity Withdrawal** → Quotes vanish, gaps occur
2. **Aggressive Order Flow** → Someone keeps crossing spread
3. **Forced Hedging** → Gamma/expiry forces action
4. **Information Shock** → Rare intraday

### 1.2 Key Variables to Track

**Bucket A: Liquidity Health**
- Spread (absolute and bps)
- Top-5 depth (sum of bq0-bq4, sq0-sq4)
- Depth change rate (pull/replenish detection)
- Front-loading ratio: `bq0 / (bq0+bq1+bq2+bq3+bq4)` (high = fragile)

**Bucket B: Order Flow Pressure**
- Order Book Imbalance: `OBI = (Σbid_qty - Σask_qty) / (Σbid_qty + Σask_qty)`
- Trade aggression (at bid vs at ask)
- OBI persistence (stable skew = trend, flip-flopping = chop)

**Bucket C: Volatility Regime**
- `RV_10s`, `RV_30s`, `RV_120s` (realized volatility)
- Volatility expansion: `RV_10s > k1 × RV_120s`
- IV vs RV gap (VRP)

**Bucket D: Risk Triggers**
- Spot acceleration: `|ret_1s - ret_5s_avg|`
- Delta drift speed
- Depth collapse without trades (liquidity vacuum)

---

## Part 2: The Best Strategies

### Strategy 1: Micro-Range Iron Fly (PRIMARY - Option Selling)

**When:** Market is provably NOT about to move
**Structure:** Iron Fly (ATM straddle + wings for protection)
**Hold Time:** 10-180 seconds
**Edge:** Predicting ABSENCE of movement (easier than direction)

**Entry Conditions (ALL must be true):**

```
1. VOLATILITY COMPRESSION
   RV_10s < RV_30s < RV_120s
   (Vol is actively compressing)

2. MICRO-RANGE STABLE
   range_120s < R_threshold (6-10 pts NIFTY, 15-25 pts BANKNIFTY)

3. ORDER BOOK BALANCED
   |OBI| < 0.20

4. SPREAD & LIQUIDITY OK
   spread ≤ 2 ticks
   top_5_depth ≥ minimum
   no sudden depth drop
```

**Exit Rules:**

| Exit Type | Condition |
|-----------|-----------|
| **Profit** | P&L ≥ 10-25% of collected premium OR time ≥ t_max |
| **Stop Loss** | Spot breaks range +/- buffer OR delta > cap OR loss > 30% of max |
| **Time** | Max hold 180s |

**Why This Works:**
- Pre-capped risk (wings define max loss)
- Doesn't depend on ultra-fast cancels
- Scales by frequency, not size

---

### Strategy 2: VRP-Filtered Premium Selling (Option Selling)

**When:** IV is rich relative to expected RV
**Structure:** Short straddle or strangle with defined-risk hedge
**Hold Time:** Minutes to hours
**Edge:** Only sell when VRP > threshold (market overpricing vol)

**Entry Conditions:**

```
1. VRP POSITIVE
   VRP = ATM_IV - RV_30m > 3%

2. IV RANK HIGH
   IV_percentile > 60-70%

3. GEX REGIME FAVORABLE
   aggregate_GEX > 0 (dealers stabilizing)

4. NO SCHEDULED EVENTS
   Not RBI day, no major data, no expiry chaos
```

**From Our Backtest:**
The April 10, 2019 loss (-₹3,618) had LOW entry premium (₹331) indicating cheap IV.
Days with HIGH entry premium (₹514-714) were profitable.
**VRP filter would have avoided the loss day.**

---

### Strategy 3: False Expansion Fade (Counter-Momentum Selling)

**When:** After a spike FAILS to continue
**Structure:** Slightly OTM strangle + far wings
**Hold Time:** Quick (under 2 minutes)
**Edge:** Most intraday spikes are short-lived and newsless

**Detection Phase (NO TRADE YET):**
```
Detect a volatility burst:
- Spot moves ≥ X points in ≤ Y seconds
- RV_10s jumps above RV_120s
- Option IV jumps locally
→ Mark as CANDIDATE, not trade
```

**Confirmation Phase (THE EDGE):**
```
Wait for:
1. Spot FAILS to continue in same direction
2. Price stalls or retraces ≥ Z%
3. Order book re-balances (OBI returns near 0)
4. Volume drops after burst
→ THEN sell the faded spike
```

---

### Strategy 4: Burst Detection Buying (Option Buying)

**From Market Truth Framework:**

**Burst Detection Algorithm (3-Factor Confirmation):**

```python
# All three must be true:

# A: DISPLACEMENT (spot moved >= B_points in last 10s)
displacement = abs(spot[t] - spot[t-10])
cond_a = displacement >= B_points

# B: VOLATILITY EXPANSION (RV_10 > k1 * RV_120)
cond_b = RV_10s > k1 * RV_120s

# C: ACCELERATION (max single step in last 3s >= B_step)
max_step = max(|spot[t-i] - spot[t-i-1]| for i in 0..2)
cond_c = max_step >= B_step

# Burst detected when all true
burst_start = cond_a AND cond_b AND cond_c
```

**DTE-Adjusted Thresholds (BANKNIFTY):**

| DTE | B_points | B_step | k1 | end_points |
|-----|----------|--------|-----|------------|
| 0 | 20 | 6 | 1.6 | 5 |
| ≤2 | 25 | 8 | 1.8 | 6 |
| ≤4 | 35 | 10 | 2.0 | 8 |
| 6+ | 45 | 12 | 2.2 | 10 |

**Trade on Burst:**
- Buy ATM option in direction of burst
- Use tight stop (30% of entry)
- Target quick exit (50% gain or 90s max)

---

### Strategy 5: Liquidity Vacuum Detection (Advanced)

**From Market Truth Framework:**

**Pull Event Detection:**
```
bid_pull = (bid_depth_change <= -35%) AND (vol_delta <= 5) AND spread_widened
ask_pull = (ask_depth_change <= -35%) AND (vol_delta <= 5) AND spread_widened
```

**Replenish Event Detection:**
```
bid_replenish = (bid_depth_change >= +25%) AND spread_tightened
ask_replenish = (ask_depth_change >= +25%) AND spread_tightened
```

**Flicker Regime:**
High frequency of pulls + replenishes (>5 each in 30s) = HFT churn.
**DO NOT TRADE in flicker regime.**

---

## Part 3: Implementation Priority

### Phase 1: Core Engine (DONE)
- [x] Volatility engine (IV, RV, VRP, Greeks, GEX)
- [x] Order book engine (spread, depth, OBI, microprice)
- [x] Data loader (parquet, filtering)
- [x] Execution simulator (latency, slippage)
- [x] Basic backtest runner

### Phase 2: Regime Filters (NEXT)
- [ ] VRP filter (only sell when VRP > 3%)
- [ ] IV rank filter (only sell when IV_rank > 60%)
- [ ] GEX regime classification
- [ ] Volatility compression detection

### Phase 3: Burst Detection
- [ ] Port Market Truth burst detection (3-factor)
- [ ] DTE-adjusted thresholds
- [ ] CE/PE relative response tracking

### Phase 4: Liquidity Events
- [ ] Pull/replenish detection
- [ ] Flicker regime detection
- [ ] Liquidity-aware position sizing

### Phase 5: Advanced Strategies
- [ ] Delta-hedged strangle
- [ ] False expansion fade
- [ ] Momentum burst buying

---

## Part 4: Data Requirements

### Current Data (Available)
```
/Volumes/Abhishek-HD/.../options_date_packed_OLD5Y_v3_SPOT_ENRICHED/
├── 2019-04-09/BANKNIFTY/part-banknifty-0.parquet  (~2M rows)
├── ...
└── 2019-07-24/
```

**Schema:**
- timestamp, price, qty, volume
- Order book: bp0-bp4, sp0-sp4, bq0-bq4, sq0-sq4
- OI, OHLC
- Enriched: spot_price, mid_price, distance_from_spot, moneyness_pct

### Recommended: Use 2024-2025 Data
User notes this is more complete and more relevant.

---

## Part 5: Key Takeaways

### What HFTs Optimize (And You Can't Beat Them On)
- Latency arbitrage (microseconds)
- Queue position
- Fee rebates

### What You CAN Exploit
- **Trade when they turn off** (low vol, balanced books)
- **Trade when they're neutral** (no directional pressure)
- **Avoid trading when they're hunting** (bursts, liquidity vacuums)

### The Core Edge Formula
```
Edge = (VRP Filter × Vol Compression × Balanced OBI × Tight Spread)
     - (Slippage + Fees + Adverse Selection)
```

### Non-Negotiables
1. Never trade around scheduled events (RBI, GDP, FII data)
2. Hard daily loss limit (kill switch)
3. Max 1 position at a time (for now)
4. Exit on depth collapse (don't wait for stop)

---

## Part 6: Questions to Ask Your Data

### Price Discovery
- [ ] Did price move because someone crossed spread OR because liquidity disappeared?
- [ ] How often do top-5 quantities vanish without trades?

### Order Flow
- [ ] Is OBI persistent or flip-flopping?
- [ ] Who is paying to move price (bid vs ask trades)?

### Volatility
- [ ] Is RV expanding, contracting, or stable?
- [ ] What's the IV-RV gap right now?

### Bursts
- [ ] How far do bursts usually go in Bank Nifty (points)?
- [ ] How many seconds do they last?
- [ ] What % are "real" moves vs fakeouts?

### Liquidity
- [ ] How often do pulls happen near ATM?
- [ ] What's the replenishment rate after pulls?
- [ ] Can you detect flicker regime in advance?

---

*This framework is designed for Bank Nifty weekly options with 200ms latency and 10 orders/sec limit.
Adapt parameters for NIFTY (smaller moves, different strike steps).*
