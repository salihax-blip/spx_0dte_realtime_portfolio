# SPX 0DTE Real-Time TWAP Monitoring System

A production-grade real-time trading analytics platform for monitoring SPX 0DTE (zero days-to-expiry) options using Time-Weighted Average Price (TWAP) levels, Greeks exposure analysis, and regime-based signal generation.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![License](https://img.shields.io/badge/License-Private-red.svg)

---

## Overview

This system provides institutional-quality market monitoring by combining:

- **Real-time spot price streaming** with sub-second latency via Interactive Brokers API
- **Dynamic TWAP calculations** as support/resistance levels anchored to market open
- **Aggregate Greeks exposure** (Gamma/Vega/Charm) by strike for market maker positioning analysis
- **Regime classification** using rolling correlations for trend vs. mean-reversion detection
- **Interactive terminal dashboard** with color-coded alerts and signal panels

<!--
![Dashboard Screenshot](docs/dashboard_screenshot.png)
-->

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           DATA LAYER                                    │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐               │
│  │ SpotStreamer │    │ Options Chain│    │   History    │               │
│  │  (Real-time) │    │   Fetcher    │    │   Builder    │               │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘               │
│         │                   │                   │                       │
│         ▼                   ▼                   ▼                       │
│  ┌──────────────────────────────────────────────────────┐               │
│  │              Interactive Brokers API                 │               │
│  │           (ib_insync async connection)               │               │
│  └──────────────────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        PROCESSING LAYER                                 │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐               │
│  │  TWAP Engine │    │   Greeks     │    │   Regime     │               │
│  │  (Anchors &  │    │ Aggregation  │    │Classification│               │
│  │  Crossings)  │    │              │    │  (Signals)   │               │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘               │
│         │                   │                   │                       │
│         └───────────────────┴───────────────────┘                       │
│                             │                                           │
└─────────────────────────────┼───────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      PRESENTATION LAYER                                 │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌────────────────────────────────────────────────────────────────┐     │ 
│  │                    TWAP Dashboard (Terminal UI)                │     │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │     │
│  │  │ TWAP Levels │  │Signal Panel │  │ Alert Log   │             │     │
│  │  │ & Distances │  │ Bull/Bear/N │  │ (Crossings) │             │     │
│  │  └─────────────┘  └─────────────┘  └─────────────┘             │     │
│  └────────────────────────────────────────────────────────────────┘     │ 
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │              Interactive CLI (add/remove/save)                 │     │
│  └────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Key Features

### Real-Time Data Pipeline
- **Sub-second spot streaming** via IBKR market data subscriptions
- **Auto-reconnection** with exponential backoff and client ID rotation
- **Thread-safe design** with lock-protected shared state for concurrent access
- **Staleness detection** to reject stale prices and maintain data integrity

### TWAP/VWAP Engine
- **Multi-anchor system** with 3-tier hierarchy (Immediate, Regime Gates, Structure)
- **Automatic daily open anchoring** from historical 1-minute bars
- **Incremental calculation** — updates without full recalculation on each tick
- **Crossing detection** with direction tracking and alert generation
- **Confluence zones** — identifies TWAPs as reinforced support/resistance

### Options Analytics
- **Vectorized Black-Scholes** Greeks computation (Delta, Gamma, Vega, Theta)
- **Strike-level aggregation** of Greek exposures
- **Strike_level detection** approaching support/resistance
- **Multi-pass chain fetching** respecting IBKR rate limits 

### Regime Classification
- **Rolling correlation analysis** between market microstructure and forward returns
- **Causal feature engineering** — no look-ahead bias in signal generation
- **Hysteresis logic** — multi bar confirmation to avoid whipsaw signals
- **Entry/exit criteria** combining regime confidence, polarity, and bandwidth quartiles

### Terminal Dashboard
- **ANSI color-coded display** with real-time refresh
- **In-place rendering** using cursor save/restore for flicker-free updates
- **Signal panel** showing spot relative position, GREEK status, and directional bias
- **Alert log** with timestamped crossing events, approaching warnings and audio

---

## Technical Highlights

| Challenge | Solution |
|-----------|----------|
| IBKR rate limits on market data | Multi-pass subscription strategy with backoff; client ID rotation |
| Real-time updates without flicker | ANSI cursor save/restore; calculate visible width excluding escape codes |
| Look-ahead bias in signals | Causal rolling statistics; expanding-window quartile calculation |
| Thread-safe spot access | Lock-protected SpotStreamer with callback support |
| Efficient historical storage | Parquet format with incremental streaming cache |
| Trading day awareness | NYSE holiday calendar; dynamic anchor labeling by days ago |

---

## Technology Stack

**Core**
- Python 3.10+
- pandas / NumPy (vectorized computations)
- PyArrow (Parquet I/O)

**Market Data**
- `ib_insync` (Interactive Brokers async API)
- Real-time streaming + historical bar downloads

**Quantitative**
- Black-Scholes model (custom vectorized implementation)
- Rolling correlations, robust Z-scores, regime classification

**Infrastructure**
- YAML configuration management
- Environment-based credentials (python-dotenv)
- Timezone-aware processing (pytz, NYSE calendar)

---

## Project Structure

```
spx_0dte_realtime/
├── config/
│   ├── settings.py           # Environment-based configuration
│   ├── twap_config.yaml      # Anchor definitions and thresholds
│   └── expiry_rules.py       # Trading calendar and expiry logic
│
├── pipeline/
│   ├── twap_engine.py        # Core TWAP calculation engine
│   ├── twap_watcher.py       # Main monitoring loop and CLI
│   ├── twap_dashboard.py     # Terminal UI rendering
│   ├── spot_streamer.py      # Real-time IBKR spot streaming
│   ├── snap_fetch_spxw.py    # Options chain snapshots
│   ├── aggregate_exposures.py# Greek aggregation
│   └── regime_tools.py       # Regime classification
│
├── calculations/
│   └── black_scholes.py      # Vectorized Greeks computation
│
└── data/
    ├── twap_history/         # Parquet historical bars
    └── oi/                   # Open interest snapshots
```

---

## Sample Dashboard Output

```
╔════════════════════════════════════════════════════════════════════╗
║  SPX TWAP MONITOR                                    15:42:30 ET   ║
║  Spot: 5945.67                              ATM Strike: 5945       ║
╠════════════════════════════════════════════════════════════════════╣
║  [1] Today RTH Open        5938.25    +7.42   ABOVE   ◀ approaching║
║  [2] J_13 Regime Gate      5925.50   +20.17   ABOVE   (far)        ║
║  [3] Dec_18 Structure      5890.00   +55.67   ABOVE   (far)        ║
╠════════════════════════════════════════════════════════════════════╣
║  GEX: -142.5 (09:35: -89.2)                                        ║
║                                                                    ║ 
║  Signal: Below TWAP | Negative GEX | Bearish Bias                  ║
╚════════════════════════════════════════════════════════════════════╝
```

---

## Skills Demonstrated

- **Data Engineering**: Real-time streaming pipelines, caching strategies, incremental aggregation
- **Quantitative Finance**: TWAP, Black-Scholes Greeks, Gamma exposure, regime detection
- **Software Architecture**: Modular design, thread-safe concurrency, configuration management
- **API Integration**: Interactive Brokers TWS/Gateway, rate limit handling, reconnection logic
- **Production Systems**: Error recovery, offline modes, audit logging, graceful degradation

---

## Author

Built as a personal trading analytics tool for SPX 0DTE options monitoring.
Contact salihax@206@gmail.com

---

*This repository is private. Code samples available upon request.*
