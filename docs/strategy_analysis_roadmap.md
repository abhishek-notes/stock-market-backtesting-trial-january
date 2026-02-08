# Strategy Analysis Roadmap - Bank Nifty Options

*Created: January 19, 2026*

---

## Your Data Summary

**Location:** `/Volumes/Abhishek-HD/.../options_date_packed_OLD5Y_v3_SPOT_ENRICHED/`

**Structure:**
- Daily folders (2019-04-09 to present)
- BANKNIFTY subfolder with parquet files
- ~2M rows per day (second-by-second)
- All strikes, all expiries in one file

**Available Columns:**

| Category | Columns |
|----------|---------|
| **Price/Trade** | `timestamp`, `price`, `qty`, `volume`, `avgPrice`, `open`, `high`, `low`, `close` |
| **Order Book (5 levels)** | `bq0-bq4` (bid qty), `bp0-bp4` (bid price), `bo0-bo4` (bid orders), `sq0-sq4`, `sp0-sp4`, `so0-so4` |
| **OI** | `oi`, `oiHigh`, `oiLow`, `vol_delta` |
| **Instrument** | `symbol`, `opt_type`, `strike`, `expiry`, `expiry_type`, `is_weekly`, `is_monthly` |
| **Enriched** | `spot_price`, `mid_price`, `distance_from_spot`, `moneyness_pct`, `intrinsic_value`, `time_value` |

---

## Analysis Phases (In Order)

### Phase 1: Foundation Metrics (Do First)
Build these metrics engine before any strategy testing.

```
1.1 IMPLIED VOLATILITY (IV)
    ├── Calculate per strike per second using Newton-Raphson
    ├── ATM IV interpolation (your "VIX" proxy)
    ├── IV percentile (rolling 20-day)
    └── IV rank

1.2 REALIZED VOLATILITY (RV)
    ├── From spot_price column
    ├── Multiple windows: 5min, 15min, 30min, 60min
    ├── Use log returns, annualize
    └── Parkinson estimator if building OHLC bars

1.3 VOLATILITY RISK PREMIUM (VRP)
    └── VRP = ATM_IV - RV_30min

1.4 ORDER BOOK METRICS
    ├── Bid-Ask spread: sp0 - bp0
    ├── Total bid depth: sum(bq0:bq4)
    ├── Total ask depth: sum(sq0:sq4)
    ├── Depth imbalance: (bid_depth - ask_depth) / (bid_depth + ask_depth)
    └── Microprice: (bp0 * sq0 + sp0 * bq0) / (bq0 + sq0)
```

---

### Phase 2: Option-Specific Metrics

```
2.1 GREEKS CALCULATION
    ├── Delta (from IV, spot, strike, dte)
    ├── Gamma
    ├── Theta
    └── Vega

2.2 IV SURFACE
    ├── IV smile per expiry
    ├── IV skew (25Δ put IV - 25Δ call IV)
    └── Term structure (ATM IV across expiries)

2.3 OI METRICS
    ├── OI change per strike
    ├── Max pain calculation
    ├── PCR (put OI / call OI)
    └── GEX (gamma exposure) per strike
```

---

### Phase 3: Order Flow Metrics

```
3.1 TRADE FLOW ANALYSIS
    ├── Volume delta (already have vol_delta)
    ├── Trade imbalance: from volume changes
    ├── Trade size distribution
    └── Large trade detection (>95th percentile)

3.2 AGGRESSION METRICS
    ├── Trades at bid vs at ask
    ├── Trade-through detection
    └── Quote change rate

3.3 SMART MONEY SIGNALS
    ├── Block trade detection
    ├── Sweep detection (multiple fills same direction)
    ├── Unusual volume (>3x average)
    └── OI buildup patterns
```

---

### Phase 4: Strategy Components to Test

Based on our conversation, here are the strategies in priority order:

#### 🏆 TIER 1: High Priority (Test First)

| # | Strategy | Type | Key Signals | Expected Edge |
|---|----------|------|-------------|---------------|
| 1 | **VRP Regime Filter** | Filter | VRP > 2%, IV Rank > 60% | Avoids bad trades |
| 2 | **GEX-Based Selling** | Selling | Positive GEX = sell ATM | Dealers help you |
| 3 | **RV Momentum Entry** | Timing | RV contracting + IV elevated | Best entry timing |
| 4 | **Order Book Entry** | Timing | Spread compression, depth building | Precise entries |

#### 🥈 TIER 2: After Tier 1 Validated

| # | Strategy | Type | Key Signals | Expected Edge |
|---|----------|------|-------------|---------------|
| 5 | **0DTE Theta Harvest** | Selling | 10:30-14:00 window, theta/gamma ratio | Intraday premium |
| 6 | **Option Flow Lead** | Buying | Options move before spot | Follow smart money |
| 7 | **IV Surface Arb** | Both | Mispriced strikes vs fitted curve | Relative value |
| 8 | **Mean Reversion Scalp** | Buying | Spike exhaustion signal | Quick direction |

#### 🥉 TIER 3: Refinement

| # | Strategy | Type | Key Signals | Expected Edge |
|---|----------|------|-------------|---------------|
| 9 | **Smart Money Follow** | Buying | Block trades, sweeps | Piggyback institutions |
| 10 | **Gamma Scalping** | Both | Delta hedge short straddles | Volatility capture |
| 11 | **Term Structure Play** | Both | Near vs far IV divergence | Calendar edges |

---

## Phase 5: Backtesting Framework

### 5.1 Data Pipeline

```python
# Recommended pipeline structure

class DataPipeline:
    def load_day(self, date):
        """Load and process one day's data"""
        pass
    
    def calculate_foundation_metrics(self, df):
        """Add IV, RV, VRP, order book metrics"""
        pass
    
    def calculate_greeks(self, df):
        """Add delta, gamma, theta, vega"""
        pass
    
    def calculate_flow_metrics(self, df):
        """Add order flow signals"""
        pass
    
    def generate_signals(self, df, strategy_config):
        """Generate trading signals"""
        pass
```

### 5.2 Execution Simulation

```
LATENCY MODEL:
├── Signal to decision: 50ms
├── Decision to exchange: 250ms
├── Total: 300ms

SLIPPAGE MODEL:
├── Base: 1 tick (₹0.05)
├── + Spread cost: (sp0 - bp0) / 2
├── + Volatility factor: RV * 0.01
├── + Size impact: (lots - 10) * 0.02 if lots > 10

EXECUTION RULES:
├── Use price at signal_time + 300ms
├── Apply slippage to that price
├── For buys: use worst price in 300ms window
├── For sells: use worst price in 300ms window
```

### 5.3 Position Management

```
SCALP POSITIONS (15sec - 2min):
├── Entry: ATM or ATM±100
├── Stop: 20-30% of premium
├── Target: 1.5x risk
├── Time stop: 2 minutes max
└── Trail to breakeven at +15%

SELLING POSITIONS (intraday):
├── Entry: 16-delta strangles (ATM±200)
├── Stop: Premium doubles
├── Target: 50-70% of max premium
├── Time stop: Exit by 15:15
└── Gamma stop: If gamma risk > 50% of remaining premium
```

---

## Phase 6: Analysis Execution Order

### Step-by-Step Implementation

```
WEEK 1: Foundation
├── Day 1-2: Build IV calculation (Newton-Raphson)
├── Day 3-4: Build RV calculation (multiple windows)
├── Day 5: Build VRP, IV percentile, IV rank
└── Validate on 1 month of data

WEEK 2: Order Book & Greeks
├── Day 1-2: Order book metrics (spread, depth, imbalance)
├── Day 3-4: Greeks calculation
├── Day 5: GEX calculation per strike
└── Validate on 1 month of data

WEEK 3: Regime Filters
├── Day 1: VRP regime classification
├── Day 2: GEX regime classification  
├── Day 3: RV momentum classification
├── Day 4-5: Backtest REGIME ONLY (no strategy yet)
└── Output: Which regimes are profitable to trade

WEEK 4: Strategy Backtests
├── Day 1-2: Straddle/strangle selling in positive regimes
├── Day 3-4: Scalp buying on flow signals
├── Day 5: Combine into master strategy
└── Output: Full backtest results

WEEK 5: Optimization & Robustness
├── Day 1-2: Parameter optimization
├── Day 3: Out-of-sample testing
├── Day 4: Slippage sensitivity
├── Day 5: Final strategy document
└── Output: Production-ready strategy
```

---

## Quick Start: First Analysis Script

```python
import pyarrow.parquet as pq
import numpy as np
from datetime import datetime, timedelta
from scipy.stats import norm

# Load one day
def load_day(date_str):
    path = f'/Volumes/Abhishek-HD/.../options_date_packed_OLD5Y_v3_SPOT_ENRICHED/{date_str}/BANKNIFTY/part-banknifty-0.parquet'
    table = pq.read_table(path)
    
    # Convert to dict format for processing (avoids pandas uint32 issue)
    data = table.to_pydict()
    return data

# Calculate IV for one option
def calculate_iv(mid_price, spot, strike, dte_years, opt_type, r=0.07):
    """Newton-Raphson IV calculation"""
    # ... (use code from conversation)
    pass

# Calculate RV from spot prices
def calculate_rv(spot_prices, window=1800):  # 30 min of seconds
    """Realized volatility from spot"""
    returns = np.diff(np.log(spot_prices))
    rv = np.std(returns[-window:]) * np.sqrt(252 * 375 * 60)  # Annualized
    return rv

# Filter to ATM options
def get_atm_options(data, timestamp_idx):
    spot = data['spot_price'][timestamp_idx]
    strike = round(spot / 100) * 100
    
    # Find rows matching this strike and timestamp
    atm_mask = [
        i for i in range(len(data['timestamp']))
        if data['strike'][i] == strike and 
           data['timestamp'][i] == data['timestamp'][timestamp_idx]
    ]
    return atm_mask

# Example: Calculate ATM IV for one timestamp
def analyze_timestamp(data, idx):
    spot = data['spot_price'][idx]
    strike = data['strike'][idx]
    mid = data['mid_price'][idx]
    opt_type = data['opt_type'][idx]
    expiry = data['expiry'][idx]
    ts = data['timestamp'][idx]
    
    # Calculate DTE
    dte_days = (expiry - ts.date()).days + (15.5 - ts.hour - ts.minute/60) / 24
    dte_years = dte_days / 365
    
    # Calculate IV
    iv = calculate_iv(mid, spot, strike, dte_years, opt_type)
    
    # Order book metrics
    spread = data['sp0'][idx] - data['bp0'][idx]
    bid_depth = sum([data[f'bq{i}'][idx] for i in range(5)])
    ask_depth = sum([data[f'sq{i}'][idx] for i in range(5)])
    imbalance = (bid_depth - ask_depth) / (bid_depth + ask_depth)
    
    return {
        'timestamp': ts,
        'spot': spot,
        'strike': strike,
        'iv': iv,
        'spread': spread,
        'imbalance': imbalance,
        'oi': data['oi'][idx]
    }
```

---

## Key Metrics to Calculate by Priority

### MUST HAVE (Without these, no strategy works)

| Metric | Formula | From Columns |
|--------|---------|--------------|
| **ATM IV** | Newton-Raphson on ATM options | `mid_price`, `spot_price`, `strike`, `expiry` |
| **RV 30min** | `std(log_returns[-1800:]) * sqrt(annualize)` | `spot_price` |
| **VRP** | `ATM_IV - RV_30min` | Derived |
| **Spread** | `sp0 - bp0` | Order book |
| **Depth Imbalance** | `(Σbq - Σsq) / (Σbq + Σsq)` | Order book |

### SHOULD HAVE (Significantly improves accuracy)

| Metric | Formula | From Columns |
|--------|---------|--------------|
| **GEX per strike** | `gamma * OI * spot * 100` | Derived + `oi` |
| **IV Skew** | `IV_25Δ_put - IV_25Δ_call` | Derived |
| **Trade Imbalance** | From `vol_delta` changes | `vol_delta` |
| **OI Change** | Current OI - Previous OI | `oi` |

### NICE TO HAVE (Fine-tuning)

| Metric | Formula | From Columns |
|--------|---------|--------------|
| **Microprice** | `(bp0*sq0 + sp0*bq0)/(bq0+sq0)` | Order book |
| **Quote Rate** | Count of quote changes per second | Derived |
| **Sweep Detection** | Multiple fills same direction | `vol_delta`, `price` |

---

## Strike Selection for Backtesting

| Strategy Type | Strikes to Analyze |
|---------------|-------------------|
| **ATM Scalping** | ATM ± 100 (2 strikes each side) |
| **Straddle Selling** | ATM only |
| **Strangle Selling** | ATM ± 200 to ATM ± 400 |
| **Flow Analysis** | All strikes with OI > 1000 |
| **GEX Calculation** | All strikes with OI > 100 |

---

## Expected Findings (Hypothesis to Validate)

1. **VRP Regime**: Positive VRP periods should have 60-70% win rate for selling
2. **GEX Effect**: Positive GEX days should show 30% less volatility
3. **RV Momentum**: Contracting RV + elevated IV should be best entry
4. **Time of Day**: 10:30-14:00 should show best theta capture
5. **Option Flow**: Options should lead underlying by 1-5 seconds

---

## Next Steps

1. **Set up Python environment** with pyarrow, numpy, scipy
2. **Run foundation metrics** on 1 week of data
3. **Validate calculations** manually on a few timestamps
4. **Scale to full dataset** once validated
5. **Implement regime filters** before any strategy
6. **Backtest strategies** only in favorable regimes

---

*Ready to start implementation?*
