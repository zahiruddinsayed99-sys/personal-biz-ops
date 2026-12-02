Makes complete sense—at 2:32 PM IST, `liq_vwap`'s afternoon sweep window (`13:30–14:45` IST) is nearly done anyway, and starting the 9-commit refactor now gives you a clean runway before tomorrow's session.

### 1. Safe Shutdown & EOD Reconciliation (`WSL Ubuntu`)

Run these commands in order so `liq_vwap` shuts down gracefully before OpenAlgo stops, and confirm no open positions or pending orders remain:

```bash
cd ~/trading-projects/option-trailing-algo

# 1. Check current engine status & capture final liq_vwap pane
./status.sh
tmux capture-pane -pt algo_sess0:liq_vwap -S -20

# 2. Gracefully stop liq_vwap first, then kill algo_sess0, then openalgo
tmux send-keys -t algo_sess0:liq_vwap C-c
sleep 2
tmux kill-session -t algo_sess0
tmux send-keys -t openalgo C-c
sleep 2
tmux kill-session -t openalgo

# 3. Back up config and today's logs before editing code
mkdir -p backups/2026-12-02_pre_refactor
cp config.py backups/2026-12-02_pre_refactor/
cp -r logs backups/2026-12-02_pre_refactor/

# 4. Confirm clean git state on feat/eod-hardening-and-strategy-v2
git status -s
git branch -v

```

*(Also verify in your OpenAlgo / Fyers dashboard that Analyze/Paper positions and pending orders are completely flat.)*

---

### 2. Ready-to-Paste Implementation Prompt for Antigravity

Once `tmux` is stopped and backups are saved, paste this prompt directly into Antigravity to execute all **9 commits** on `feat/eod-hardening-and-strategy-v2` with pre-coding root-cause analysis, unit tests, and regression validation:

```text
You are working in ~/trading-projects/option-trailing-algo on branch `feat/eod-hardening-and-strategy-v2` in Paper / Analyze Mode ONLY (do NOT deploy live).

First, verify `git status` and `git branch -v` (confirm we are on `feat/eod-hardening-and-strategy-v2`, NOT `feat/vwap-ema-confluence-auto`).

Before writing code, inspect the relevant files and produce a concise pre-coding audit covering exact root cause, file/line references, existing behavior, proposed fix, side-effect risks, and test plan for each workstream.

Then implement the following 9 atomic commits sequentially on `feat/eod-hardening-and-strategy-v2` (one separate git commit per item, each compiled with `python3 -m py_compile` and verified with targeted unit + regression tests):

### TRACK A — OPERATIONAL, RISK-CONTROL & FEED-HEALTH HARDENING (Commits 1–5)
1. **Commit 1 (WS-1 — Equity Freeze Box Timestamp Lock | `engines/equity_intraday/engine.py`):**
   - Build Freeze Box strictly from finalized 3m candles where `10:15:00 <= candle_ts < 11:00:00` (using actual Asia/Kolkata candle timestamp, never wall-clock processing time).
   - Lock `Base High` and `Base Low` immediately at `11:00:00` IST; ignore late or duplicate candles once locked.
   - Reconstruct the Freeze Box from eligible historical bars on post-11:00 restart; if historical data is insufficient, log the failure and block dependent entries.

2. **Commit 2 (WS-2 — Equity Dead-Feed Failsafe State Machine | `engines/equity_intraday/engine.py`):**
   - Audit the 30 Nov 2026 `INFY` `FAILSAFE_DEAD_FEED` exit first.
   - Implement a per-symbol 4-state feed-health machine (`FEED_LIVE`, `FEED_STALE`, `FEED_RECOVERING`, `FEED_DEAD`) tracking both exchange tick timestamp and local receive timestamp.
   - Reject zero/negative/invalid LTP; block new entries and SL/trailing-stop calculations on stale ticks; recover via the approved feed path; if persistent dead feed occurs with an open position, invoke protective exit and verify order response + broker position status before marking closed.

3. **Commit 3 (WS-3 — Options Final Order-Trigger Capital Band Cap | `engines/options_momentum/engine.py`):**
   - Re-validate `latest_valid_ltp * qty` against `[₹4,000, ₹5,500]` (`₹61.54–₹84.62` for 65 qty) inside the final order-execution path immediately before submitting an entry order (not only in `screener.py`).
   - Default policy: SKIP the trade and log the rejection reason if out of band (do NOT perform forced/unfiltered OTM strike substitution).

4. **Commit 4 (WS-4 — Options Pre-Trade Daily Loss Headroom Guard | `engines/options_momentum/engine.py`):**
   - Compute `Remaining Headroom = abs(DAILY_LOSS_CAP) - max(0, -Daily P&L)` immediately before order submission.
   - Require `Remaining Headroom >= Planned Full 1R Risk` (`(Entry - Initial SL) * Qty + estimated charges/slippage`), accounting for open-position and pending-order risk, releasing reserved risk if an order is rejected or cancelled, and preserving the existing daily kill switch independently.

5. **Commit 5 (WS-5 — Liquidity VWAP WebSocket Feed Health Watchdog | `broker_adapter.py`, `engines/liquidity_vwap/live_runner.py`):**
   - Track per-symbol last valid tick timestamp (`30s` initial stale threshold during active market hours); log `[FEED STALE]` with symbol and tick age.
   - Block stale cache values from updating levels or entry decisions; attempt controlled resubscription and REST fallback STRICTLY respecting the existing 60-second global REST cooldown (do NOT add a 15s REST poll bypass); confirm fresh WebSocket ticks before resuming normal processing.

### TRACK B — STRATEGY PRECISION & CALENDAR UPGRADES (Commits 6–9)
6. **Commit 6 (Options Midday Volume Calibration | `engines/options_momentum/engine.py`):**
   - Keep strike-chart VWAP (`Close > Option VWAP`), `9 EMA > 21 EMA`, and `Close > Open`; keep `Vol >= 1.3x` SMA20 in Morning (`09:30–11:00` IST) and relax to `Vol >= 0.95x` SMA20 during Midday (`11:00–13:30` IST).

7. **Commit 7 (Equity Bi-Directional Breakouts, Volume & ATR Filter | `engines/equity_intraday/engine.py`, `engines/equity_intraday/screener.py`):**
   - Allow bi-directional breakout evaluation after `11:00` IST: `LONG` if `Close > Base High` and `Close > VWAP`; `SHORT` if `Close < Base Low` and `Close < VWAP`.
   - Require `Breakout Candle Vol >= 1.2x` 20-bar Vol SMA on the 3m breakout close.
   - In `screener.py`, filter out stocks that already exhausted `> 1.5x` 14-day ATR before `10:15` IST.

8. **Commit 8 (Liquidity VWAP Strike-Chart VWAP, 6–7 Bar Reclaim & Capital Band | `engines/liquidity_vwap/live_runner.py`, `engines/liquidity_vwap/engine.py`):**
   - Replace synthetic equal-weight spot VWAP with pure spot liquidity levels (`PDH`, `PDL`, `FSH`, `FSL`) on the index chart, and validate strike-chart VWAP (`Close > Option VWAP`) on the chosen option strike before entry.
   - Extend the sweep reclaim window from 5 to `6–7` 1m bars when sweep penetration exceeds the level by `>= 0.05%`.
   - Select the closest-to-ATM option strike inside the `₹4,000–₹5,500/lot` capital band and enforce a `₹1,200` daily loss cap.

9. **Commit 9 (Lot-Size Calendar Rollover Guard | `config.py`, `engines/options_momentum/screener.py`):**
   - Keep `SENSEX = 20` for all December 2026 expiries and automatically switch `SENSEX` lot size to `25` for expiries dated `>= 2027-01-01` (keeping `NIFTY = 65` unchanged).

After completing all 9 commits, run full compilation (`python3 -m py_compile`), unit tests, regression tests, and a Paper/Analyze Mode smoke validation, and output a final report with all 9 commit SHAs and test results.

```

Once markets close at `15:30 IST`, we can also grab today's final `NIFTY` and `SENSEX` cash High/Low and seed `logs/pdh_pdl_cache.json` for **`2026-12-03`** so tomorrow morning starts cleanly on `NIFTY 08DEC26` (`MIN_DTE >= 2`).
