# NASDAQ Intraday SMC & Risk Engine (MNQ / NQ)

An open-source quantitative framework, session scheduler, and mechanical risk management toolkit designed for intraday trading on **NASDAQ-100 Futures (MNQ / NQ)**. Built around Smart Money Concepts (SMC), multi-timeframe liquidity sweeps, and strict prop firm drawdown guardrails.

## Core Architecture

1. **Multi-Timeframe Market Structure**
   - **15m:** Higher-timeframe bias, institutional supply/demand zones, and major liquidity pools (Asia/London highs & lows).
   - **5m:** Liquidity sweep confirmation and displacement / Fair Value Gap (FVG) identification.
   - **1m:** Precision entry execution on EMA pullbacks and Order Block retests.

2. **Session Timing Matrix (IST & EST)**
   - **London Session:** 1:30 PM – 5:30 PM IST (Liquidity build-up & initial sweep)
   - **NY Pre-Market & Open:** 6:00 PM – 9:30 PM IST (High-volume displacement & opening range breakouts)
   - **NY Afternoon Session:** 11:30 PM – 1:30 AM IST (Late-day trend continuation or reversal)

3. **Mechanical Risk Guardrails**
   - **Max Daily Loss Circuit Breaker:** Hard stop at `$300` per day.
   - **Trade Frequency Cap:** Maximum `3` trades per session/day to eliminate overtrading.
   - **Cool-Down Protocol:** Mandatory 15-minute screen lock after any full stop-loss (`1R`) event.

## Planned Modules
- `/scripts/session_timer.py` — Automated IST/EST killzone alerts and session range tracker.
- `/scripts/risk_calculator.py` — Dynamic MNQ/NQ contract sizing based on stop-loss ticks and remaining drawdown buffer.
- `/pinescript/liquidity_sweeps.pine` — TradingView indicator marking Asia/London highs, lows, and 5m FVGs.

## Disclaimer
This repository is strictly for educational, quantitative research, and software development purposes. Nothing in this codebase constitutes financial advice, investment recommendations, or live trade signals.

## License
Distributed under the MIT License. See `LICENSE` for more information.
