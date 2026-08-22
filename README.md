> ### ⚠️ Design specification — not implemented
>
> **This repository contains a design document only. There is no source code here.**
>
> Everything below describes an intended architecture. Any performance figure, benchmark,
> latency target, throughput number or Sharpe ratio in this document is a **design target
> that has never been measured**, not a result. Installation and usage instructions
> describe files that do not exist in this repository.
>
> It is published as a specification and planning artefact. For systems that are actually
> built and tested, see
> **[low-latency-execution-systems](https://github.com/pranay123-stack/low-latency-execution-systems)**.

---

# NSE Derivatives HFT Market Making System

[![C++](https://img.shields.io/badge/C++-20-00599C?style=flat&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![NSE](https://img.shields.io/badge/NSE-India-FF6600?style=flat)](https://www.nseindia.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A high-frequency trading market-making system for NSE F&O (Futures & Options) segment with ultra-low latency execution and institutional-grade risk management.

---

## Overview

| Metric | Target |
|--------|--------|
| **Latency** | < 50 microseconds |
| **Throughput** | 10,000+ orders/sec |
| **Instruments** | NIFTY, BANKNIFTY, Stock F&O |
| **Connectivity** | Co-location, NEAT Plus |

---

## Features

- **Ultra-Low Latency** - C++20 core with lock-free data structures
- **Market Making** - Two-sided quoting for Index & Stock options
- **Delta Hedging** - Real-time Greeks calculation and auto-hedging
- **Volatility Trading** - IV surface modeling and vol arbitrage
- **Smart Order Routing** - Optimal execution across order types
- **Co-location Ready** - NSE co-lo optimized architecture
- **Risk Controls** - SEBI-compliant pre-trade risk checks

---

## Supported Instruments

| Segment | Instruments | Expiries |
|---------|-------------|----------|
| **Index Futures** | NIFTY, BANKNIFTY, FINNIFTY | Weekly, Monthly |
| **Index Options** | NIFTY, BANKNIFTY Options | Weekly, Monthly |
| **Stock Futures** | F&O stocks (180+) | Monthly |
| **Stock Options** | Liquid stock options | Monthly |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                 NSE DERIVATIVES HFT MARKET MAKING SYSTEM                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                      NSE CONNECTIVITY LAYER                            │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │ │
│  │  │  NEAT Plus  │  │   Multicast │  │   Order     │  │   Trade     │  │ │
│  │  │   (Orders)  │  │   (Quotes)  │  │ Broadcast   │  │ Broadcast   │  │ │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │ │
│  │         └────────────────┴────────┬───────┴─────────────────┘        │ │
│  └──────────────────────────────────┬┴──────────────────────────────────┘ │
│                                     ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                         CORE ENGINE (C++)                              │ │
│  │                                                                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │ │
│  │  │  Order Book  │  │   Options    │  │   Market     │                │ │
│  │  │  Manager     │  │   Pricer     │  │   Data       │                │ │
│  │  │ (Lock-free)  │  │  (Greeks)    │  │   Handler    │                │ │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                │ │
│  │         └─────────────────┴─────────────────┘                        │ │
│  │                           │                                           │ │
│  │  ┌────────────────────────▼───────────────────────────────────────┐  │ │
│  │  │                   STRATEGY LAYER                                │  │ │
│  │  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐ │  │ │
│  │  │  │   Market   │  │   Delta    │  │    Vol     │  │  Spread  │ │  │ │
│  │  │  │   Making   │  │   Hedging  │  │  Arbitrage │  │  Trading │ │  │ │
│  │  │  └────────────┘  └────────────┘  └────────────┘  └──────────┘ │  │ │
│  │  └────────────────────────────────────────────────────────────────┘  │ │
│  └──────────────────────────────────┬───────────────────────────────────┘ │
│                                     ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                          RISK LAYER                                    │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │ │
│  │  │  Pre-Trade   │  │   Position   │  │   Greeks     │  │   Kill    │ │ │
│  │  │  Risk Check  │  │   Limits     │  │   Limits     │  │  Switch   │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └───────────┘ │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Options Pricing & Greeks

```
┌─────────────────────────────────────────────────────────────────┐
│                    OPTIONS GREEKS ENGINE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Black-Scholes / Binomial Tree / Monte Carlo                    │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Delta (Δ)  │  Gamma (Γ)  │  Theta (Θ)  │  Vega (ν)    │   │
│  │  Position   │  Convexity  │  Time       │  Volatility  │   │
│  │  Hedge      │  Risk       │  Decay      │  Exposure    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  IV Surface Modeling:                                           │
│  • SABR Model                                                   │
│  • SVI Parameterization                                         │
│  • Local Volatility                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
NSE-derivatives-HFT-market-making-system/
│
├── src/
│   ├── core/                      # C++ Core Engine
│   │   ├── orderbook/
│   │   ├── matching/
│   │   ├── network/
│   │   └── utils/
│   │
│   ├── pricing/                   # Options Pricing
│   │   ├── black_scholes.hpp
│   │   ├── greeks.hpp
│   │   ├── iv_surface.hpp
│   │   └── vol_models.hpp
│   │
│   ├── strategy/
│   │   ├── market_maker.cpp
│   │   ├── delta_hedger.cpp
│   │   ├── vol_arb.cpp
│   │   └── spread_trader.cpp
│   │
│   ├── risk/
│   │   ├── pre_trade_risk.cpp
│   │   ├── greeks_manager.cpp
│   │   └── position_limits.cpp
│   │
│   └── connectors/
│       ├── neat_plus/
│       └── multicast/
│
├── python/
│   ├── backtester/
│   ├── analytics/
│   └── monitoring/
│
├── config/
├── tests/
├── CMakeLists.txt
└── README.md
```

---

## Quick Start

```bash
# Clone repository
git clone https://github.com/pranay123-stack/NSE-derivatives-HFT-market-making-system.git
cd NSE-derivatives-HFT-market-making-system

# Build
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)

# Configure
cp config/config.example.yaml config/config.yaml

# Run simulation
./bin/market_maker --config config/config.yaml --mode simulation
```

---

## Configuration

```yaml
# config/config.yaml
exchange:
  segment: NFO
  member_id: YOUR_MEMBER_ID
  neat_plus:
    host: nse-colo.example.com
    port: 9100

instruments:
  index_options:
    - NIFTY
    - BANKNIFTY
  expiries:
    - WEEKLY
    - MONTHLY

strategy:
  spread_bps: 5
  max_position_lots: 100
  delta_hedge_threshold: 0.1
  gamma_limit: 1000

risk:
  max_order_value: 10000000
  max_daily_loss: 500000
  position_limit_lots: 500
  vega_limit: 50000
```

---

## Coming Soon

- [ ] Core C++ engine
- [ ] NEAT Plus connector
- [ ] Options pricing engine
- [ ] Market making strategy
- [ ] Delta hedging module
- [ ] Risk management

---

## Compliance

This system is designed to comply with:
- SEBI algorithmic trading guidelines
- NSE co-location requirements
- Pre-trade risk check mandates

---

## Risk Warning

**F&O trading involves substantial risk.** Options can expire worthless. Market making requires significant capital and expertise. Only for qualified institutional participants.

---

## License

MIT License

---

## Contact

**Pranay** - HFT Developer

[![GitHub](https://img.shields.io/badge/GitHub-pranay123--stack-181717?style=flat&logo=github)](https://github.com/pranay123-stack)
