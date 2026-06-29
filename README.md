# CLSS Framework

## Overview
CLSS (Consolidated Liquidity Sweep System) is a rule-based institutional trading framework designed around a deterministic 5-step execution model.

### Step 1 — FVG Formation Engine
- 3-candle ICT Fair Value Gap structure
- Candle 2 is displacement candle
- Minimum displacement threshold: configurable (default 4.5%)
- Candle 3 may wick beyond Candle 2 wick
- Candle 3 must NOT close beyond Candle 2 wick
- Candle 3 rejection wick becomes SL1

### Step 2 — Rejection & Consolidation Engine
- First FVG tap becomes Reference Rejection Candle (RRC)
- RRC must NOT close inside FVG
- After RRC:
  - Price may wick into FVG
  - Price may close inside FVG
- No candle may close beyond RRC High
- Max consolidation window: 7 candles
- If SL1 not swept within 7 candles → setup expires

### Step 3 — Liquidity Sweep Engine
- SL1 must be swept
- Sweep candle must reclaim and CLOSE above SL1
- Rejection low becomes SL2

### Step 4 — Entry Engine
- SL2 must be swept
- Same candle must reclaim and CLOSE above SL2
- Entry is confirmed ONLY after candle close

### Step 5 — Risk & Target Engine
- Stop Loss: below SL2 rejection low
- Take Profit: top of original FVG (Candle 1 High)

## Status
CLSS v0.1 — Strict rule engine implemented
