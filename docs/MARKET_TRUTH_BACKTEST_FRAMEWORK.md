# Market Truth Extraction & Backtest Framework

*Final integrated approach: From raw data → Market truths → Strategy validation*

---

## Overview

This document merges:
1. **Our Backtesting Engine** (volatility, order book, execution simulation)
2. **Market Truth Framework** (5 layers, 8 states, 6 phases)
3. **Truth Extraction Pipeline** (what to measure, how to validate)

**Goal:** Discover the actual behavior of NIFTY/BANKNIFTY options from your data, not assumptions.

---

# PHASE 1: TRUTH EXTRACTION (Before Any Strategy)

*"What does the market actually do in my data?"*

## 1.1 Burst Statistics (by DTE)

**What to Measure:**

| Metric | How to Calculate | Why It Matters |
|--------|------------------|----------------|
| Burst frequency | Count bursts per day | How often does vol expand? |
| Burst magnitude | max(spot) - min(spot) in burst | How big are moves? |
| Burst duration | seconds from start to end | How long do they last? |
| Burst direction | sign(end - start) | Up vs down ratio |
| Option response | ATM CE/PE move during burst | Relative delta empirically |

**DTE Buckets:** 0, 1-2, 3-4, 5-6, 7+

**Output:** `burst_truth_table.csv`
```
dte_bucket, count, avg_magnitude_pts, avg_duration_sec, pct_up, avg_ce_response, avg_pe_response
0, 245, 28.5, 42, 48%, 0.62, -0.58
1-2, 312, 32.1, 55, 51%, 0.55, -0.52
...
```

---

## 1.2 Liquidity Behavior

**What to Measure:**

| Metric | Calculation | What It Reveals |
|--------|-------------|-----------------|
| Pull rate | Pulls per minute (35% depth drop) | HFT fear level |
| Replenish rate | Replenishes per minute (25% rise) | Market resilience |
| Flicker frequency | Both >5 in 30s windows | HFT churn zones |
| Average spread | mean(sp0 - bp0) by time of day | Liquidity cost |
| Depth ratio | bq0 / total_bid_depth | Front-loading fragility |

**Slice by:** Time of day, DTE, market state

**Output:** `liquidity_truth_table.csv`

---

## 1.3 Move Cause Decomposition

**For every significant move (>X points), classify:**

| Move Type | Signature | Pct in Your Data |
|-----------|-----------|------------------|
| **Trade-driven** | Volume ↑, depth stable | ?% |
| **Vacuum-driven** | Volume flat, depth ↓ | ?% |
| **Dealer-driven** | Near ATM, OI change | ?% |
| **Mixed/Unknown** | Unclear signals | ?% |

**Output:** `move_cause_distribution.csv`

---

## 1.4 Fear Event Analysis

**Detect and measure:**

| Metric | Description |
|--------|-------------|
| Fear spike frequency | How often does fear occur? |
| Fear duration | Seconds from spike to exhaustion |
| IV expansion | ATM IV change during fear |
| Recovery time | Seconds to return to normal |
| Continuation % | How often does fear lead to trend? |

**Output:** `fear_event_truth.csv`

---

## 1.5 Regime Distribution

**Label every second as one of 8 states, then count:**

```
State Distribution (example):
- Quiet Chop: 45%
- Fragile Chop: 12%
- Vacuum: 8%
- Aggressive Trend: 15%
- Forced Hedging: 5%
- Fear Spike: 3%
- Fear Exhaustion: 2%
- No-Trade: 10%
```

**Slice by:** Time of day, DTE, VIX level

**Output:** `regime_distribution.csv`

---

# PHASE 2: FILTER VALIDATION

*"Do my filters actually work?"*

## 2.1 VRP Filter Test

**Hypothesis:** Selling when VRP > 3% is more profitable

**Backtest:**
```python
for each day:
    calculate VRP = ATM_IV - RV_30m_forward
    
    Group A: Days where VRP > 3% at entry
    Group B: Days where VRP <= 3% at entry
    
    Compare: win_rate, avg_pnl, max_drawdown
```

**Output:** `vrp_filter_validation.csv`

---

## 2.2 IV Rank Filter Test

**Hypothesis:** Selling when IV_rank > 60% is better

**Backtest:**
```python
for each day:
    iv_rank = (current_iv - 30d_low) / (30d_high - 30d_low)
    
    Group A: IV_rank > 60%
    Group B: IV_rank <= 60%
    
    Compare outcomes
```

---

## 2.3 GEX Regime Filter Test

**Hypothesis:** Positive GEX days favor premium selling

**Backtest:**
```python
for each day:
    calculate aggregate_gex from ATM ±5 strikes
    
    Group A: GEX > 0 (dealers long gamma)
    Group B: GEX < 0 (dealers short gamma)
    
    Compare straddle selling outcomes
```

---

## 2.4 Volatility Compression Filter Test

**Hypothesis:** RV_10 < RV_30 < RV_120 predicts chop

```python
for each potential entry:
    if rv_10 < rv_30 < rv_120:
        # Compression = sell premium
        track outcome
    else:
        # Expansion = avoid
        track what would have happened
```

---

## 2.5 OBI Filter Test

**Hypothesis:** |OBI| < 0.20 indicates balanced book, good for selling

```python
for each potential entry:
    obi = (bid_depth - ask_depth) / (bid_depth + ask_depth)
    
    Group A: |OBI| < 0.20
    Group B: |OBI| >= 0.20
    
    Compare outcomes
```

---

# PHASE 3: STRATEGY BACKTESTING

*"Given true market behavior and validated filters, which strategies work?"*

## 3.1 Strategy Pipeline

```
┌─────────────────────────────────────────────────────┐
│                 FOR EACH TRADING DAY                │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. CONTEXT CHECK (Phase 0)                         │
│     - DTE bucket                                    │
│     - Event calendar (RBI, expiry, etc.)            │
│     - Allowed strategy set                          │
│                                                     │
│  2. STATE CLASSIFICATION (Phase 1)                  │
│     - Every second: which of 8 states?              │
│     - Track state transitions                       │
│                                                     │
│  3. SIGNAL GENERATION                               │
│     - VRP check                                     │
│     - IV rank check                                 │
│     - GEX regime check                              │
│     - Vol compression check                         │
│     - OBI balance check                             │
│                                                     │
│  4. STRATEGY GATING (Phase 4)                       │
│     - Is current state allowed for strategy?        │
│     - All filters pass?                             │
│                                                     │
│  5. EXECUTION SIMULATION                            │
│     - Entry with realistic slippage (200ms)         │
│     - Position tracking                             │
│                                                     │
│  6. EXIT MANAGEMENT                                 │
│     - State change exit                             │
│     - Time-based exit                               │
│     - Stop loss                                     │
│     - Profit target                                 │
│                                                     │
│  7. RECORD TRADE                                    │
│     - Entry state, Exit state                       │
│     - Filter values at entry                        │
│     - Actual P&L                                    │
│     - Cause of exit                                 │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 3.2 Strategies to Backtest

### Strategy A: VRP-Filtered Straddle Selling

```
ENTRY:
  - Time: 10:30 AM
  - Condition: VRP > 3% AND IV_rank > 60% AND GEX > 0
  - Structure: Sell ATM CE + ATM PE

EXIT:
  - Time: 3:00 PM OR
  - State changes to Vacuum/Fear Spike OR
  - Loss > 30% of premium collected
```

### Strategy B: Micro-Range Iron Fly

```
ENTRY:
  - Any time during market hours
  - Condition: RV_10 < RV_30 < RV_120 (compression)
             AND |OBI| < 0.20 (balanced)
             AND spread < 2 ticks
  - Structure: ATM straddle + wings

EXIT:
  - Profit > 10-25% of collected premium OR
  - Time in trade > 180 seconds OR
  - State change to non-chop
```

### Strategy C: Fear Exhaustion Premium Capture

```
ENTRY:
  - After Fear Spike → Fear Exhaustion transition
  - Condition: RV_10 < RV_30 (vol falling)
             AND replenish_rate > pull_rate
             AND no new low for 60s
  - Structure: Slightly OTM strangle + wings

EXIT:
  - IV crush captured (premium down 20%+) OR
  - State reverts to Fear Spike
```

### Strategy D: Burst Buying

```
ENTRY:
  - Burst START detected (all 3 factors true)
  - Direction: Buy ATM CE if burst up, PE if down

EXIT:
  - Burst END detected OR
  - Loss > 30% OR
  - Profit > 50% OR
  - Time > 90 seconds
```

---

# PHASE 4: OUTPUT STRUCTURE

## 4.1 Per-Day Truth Files

```
output/truths/
├── 2024-01-15/
│   ├── bursts.parquet        # All burst events
│   ├── liquidity.parquet     # Pull/replenish events
│   ├── regimes.parquet       # State per second
│   ├── features.parquet      # All calculated features
│   └── summary.json          # Day statistics
```

## 4.2 Aggregate Truth Tables

```
output/analysis/
├── burst_truth_by_dte.csv
├── liquidity_by_timeofday.csv
├── move_cause_breakdown.csv
├── regime_distribution.csv
├── filter_validation/
│   ├── vrp_filter_test.csv
│   ├── iv_rank_filter_test.csv
│   ├── gex_filter_test.csv
│   └── compression_filter_test.csv
```

## 4.3 Strategy Results

```
output/backtests/
├── straddle_vrp_filtered/
│   ├── trades.csv
│   ├── daily_pnl.csv
│   ├── metrics.json
│   └── equity_curve.png
├── iron_fly_microrange/
│   └── ...
├── fear_exhaustion/
│   └── ...
└── burst_buying/
    └── ...
```

---

# PHASE 5: IMPLEMENTATION ORDER

## Step 1: Feature Engineering (Week 1)

```python
# Add to each row:
- rv_10, rv_30, rv_120
- vol_compression: bool
- obi_5level
- bid_depth, ask_depth
- spread_bps
- front_load_ratio
- atm_iv (if calculable)
```

## Step 2: State Classifier (Week 1-2)

```python
def classify_state(row, history_60s):
    # Returns one of 8 states
    # Uses: RV, depth, spread, OBI, recent bursts
```

## Step 3: Event Detectors (Week 2)

```python
def detect_burst(spot_history_120s) -> Optional[Burst]
def detect_pull(depth_t, depth_t_minus_1, vol_delta) -> bool
def detect_replenish(depth_t, depth_t_minus_1, spread) -> bool
def detect_fear_spike(state_history) -> bool
def detect_fear_exhaustion(state_history, rv, depth) -> bool
```

## Step 4: Truth Extraction Run (Week 2-3)

```bash
python extract_truths.py --data-path /path/to/data --output output/truths/
```

## Step 5: Filter Validation (Week 3)

```bash
python validate_filters.py --truths output/truths/ --output output/analysis/
```

## Step 6: Strategy Backtesting (Week 3-4)

```bash
python backtest_strategies.py --truths output/truths/ --strategy straddle_vrp --output output/backtests/
```

## Step 7: Analysis & Iteration (Week 4+)

```bash
python analyze_results.py --backtests output/backtests/ --report final_report.md
```

---

# APPENDIX: Code Structure

```
Stock Market/
├── backtesting/
│   ├── volatility_engine.py    # IV, RV, VRP, Greeks, GEX
│   ├── order_book_engine.py    # Spread, depth, OBI, microprice
│   ├── data_loader.py          # Parquet loading, filtering
│   ├── execution_simulator.py  # Latency, slippage
│   └── backtest_engine.py      # Main engine
│
├── market_truth/               # NEW
│   ├── state_classifier.py     # 8-state classification
│   ├── burst_detector.py       # 3-factor burst detection
│   ├── liquidity_detector.py   # Pull/replenish events
│   ├── fear_detector.py        # Fear spike/exhaustion
│   └── feature_engineer.py     # All derived features
│
├── analysis/                   # NEW
│   ├── extract_truths.py       # Run truth extraction
│   ├── validate_filters.py     # Test filter effectiveness
│   ├── backtest_strategies.py  # Run strategy backtests
│   └── analyze_results.py      # Generate reports
│
├── quick_backtest.py           # Fast testing (60s sampling)
├── run_backtest.py             # Full backtest
└── trading_knowledge_conversation.md
```

---

# THE BIG PICTURE

```
┌──────────────────────────────────────────────────────────────┐
│                         YOUR DATA                            │
│              (1-second ticks, 5-level book, OI)              │
└─────────────────────────┬────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                    TRUTH EXTRACTION                          │
│   Bursts │ Liquidity │ Regimes │ Fear Events │ Move Causes   │
└─────────────────────────┬────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                   FILTER VALIDATION                          │
│      VRP │ IV Rank │ GEX │ Vol Compression │ OBI Balance     │
└─────────────────────────┬────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                  STRATEGY BACKTESTING                        │
│   Straddle │ Iron Fly │ Fear Exhaustion │ Burst Buying       │
└─────────────────────────┬────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                    VALIDATED EDGE                            │
│        "In state X, with filters Y, strategy Z works"        │
└──────────────────────────────────────────────────────────────┘
```

---

*This framework turns your data into knowledge, and knowledge into edge.*
