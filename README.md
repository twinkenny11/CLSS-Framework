# CLSS Framework

CLSS (Candle Liquidity Sweep Structure) Framework is a modular trading strategy and analysis system designed for building, testing, and optimizing rule-based price action strategies, particularly around liquidity sweeps, market structure shifts, and fair value gaps (FVGs).

---

## Overview

The CLSS Framework provides a structured way to:

- Identify liquidity sweeps (stop hunts)
- Detect market structure shifts (MSS/CHOCH)
- Build entry models based on FVG confluence
- Define structured Stop Loss (SL) and Take Profit (TP) logic
- Track performance metrics such as win rate, risk-reward, and expectancy

---

## Core Features

### 1. Liquidity Sweep Detection
- Detects candles that sweep above/below key swing highs and lows
- Validates sweep conditions to avoid false signals

### 2. Structure-Based Entries
- Uses market structure breaks (MSS/CHOCH) for confirmation
- Entry signals only trigger after valid structure conditions

### 3. FVG-Based Targeting
- First Fair Value Gap (FVG) candle high/low used as primary TP target
- Improves probabilistic exit modeling

### 4. Stop Loss Logic
- SL is dynamically placed based on liquidity structure
- Prevents invalid entries from executing trades

### 5. Performance Optimization Layer
- Tracks win rate
- Measures risk-to-reward ratio (RR)
- Calculates expectancy over backtested trades

### 6. Reset System
- Includes a reset-to-default function to restore all settings
- Prevents configuration errors during optimization or testing

---

## Roadmap

- [x] Step 1–5 core framework design
- [x] Liquidity sweep + FVG logic
- [ ] Full TradingView Pine Script implementation
- [ ] GitHub version control + releases
- [ ] UI dashboard for performance tracking
- [ ] Advanced optimization engine

---

## Tech Stack

- TradingView Pine Script (v5)
- GitHub for version control
- Optional Python analytics module (future expansion)

---

## Usage Concept

1. Load CLSS script on TradingView
2. Enable liquidity sweep detection
3. Wait for structure confirmation
4. Enter on valid CLSS setup
5. Exit at FVG or structure invalidation

---

## Disclaimer

This framework is for educational and research purposes only. Trading involves risk, and no strategy guarantees profit.
