Including the **Phase 2 strategy & calendar refinements** in tonight's EOD session on a fresh feature branch branched off `dev` (for example, `feat/eod-hardening-and-strategy-v2`) makes complete sense—if you are going to run a clean forward-testing batch before deploying live capital, testing the **exact final production rules** in one pass saves an entire extra forward-test cycle.

To keep every change clean, reviewable, and easy to isolate if any test fails, structure the branch as **9 separate atomic commits** (Part A's 5 operational/risk workstreams first, followed immediately by Part B's 4 strategy/calendar commits on the same branch).

---

### Complete 9-Commit Master Blueprint (New Branch off `dev`: `feat/eod-hardening-and-strategy-v2`)

#### Track A — Operational, Risk-Control & Feed-Health Hardening (Commits 1–5)

| Commit | Workstream & File(s) | Exact Implementation Scope |
| --- | --- | --- |
| **1** | **WS-1: Equity Freeze Box Timestamp Lock**<br>

<br>`engines/equity_intraday/engine.py` | Build Freeze Box strictly from finalized `3m` candles where `10:15:00 <= candle_ts < 11:00:00` (using candle timestamp, not processing time); lock `Base High` / `Base Low` immediately at `11:00:00` IST; ignore late/duplicate candles once locked; reconstruct from historical bars on post-11:00 restart (or log & block entries if insufficient history). |
| **2** | **WS-2: Equity Dead-Feed Failsafe State Machine**<br>

<br>`engines/equity_intraday/engine.py` | Audit Nov 30 `INFY` `FAILSAFE_DEAD_FEED` trigger first; implement per-symbol 4-state health machine (`FEED_LIVE`, `FEED_STALE`, `FEED_RECOVERING`, `FEED_DEAD`) tracking both exchange & local receive timestamps; reject zero/invalid LTP; block entries and SL/trailing math on stale ticks; recover via approved feed path; if persistent dead feed occurs with an open position, run protective exit and verify order response + broker position before marking closed. |
| **3** | **WS-3: Options Final Order-Trigger Capital Band Cap**<br>

<br>`engines/options_momentum/engine.py` | Re-validate `latest_valid_ltp * qty` against `[₹4,000, ₹5,500]` (`₹61.54–₹84.62` for 65 qty) inside the final execution path immediately before order submission; **SKIP the trade** if out of band (no forced/unfiltered OTM substitution). |
| **4** | **WS-4: Options Pre-Trade Daily Loss Headroom Guard**<br>

<br>`engines/options_momentum/engine.py` | Compute `Remaining Headroom = 1200 - max(0, -Daily P&L)` immediately before order submission; require `Remaining Headroom >= Planned Full 1R Risk` (`(Entry - Initial SL) * Qty + charges/slippage`), including open/pending position risk, releasing reserved risk if an order is rejected/cancelled, and preserving the existing daily kill switch independently. |
| **5** | **WS-5: Liquidity VWAP WebSocket Feed Health Watchdog**<br>

<br>`broker_adapter.py`, `engines/liquidity_vwap/live_runner.py` | Track per-symbol tick age (`30s` initial stale threshold during active hours); log `[FEED STALE]` with symbol & age; block stale cache ticks from updating levels or entries; attempt controlled resubscription and REST fallback **strictly respecting the existing 60s global REST cooldown**; confirm fresh WS ticks before resuming normal processing. |

---

#### Track B — Strategy Precision & Calendar Upgrades (Commits 6–9 on the Same Branch)

| Commit | Upgrade & File(s) | Exact Implementation Scope |
| --- | --- | --- |
| **6** | **Options Midday Volume Calibration (`11:00–13:30` IST)**<br>

<br>`engines/options_momentum/engine.py` | Keep strike-chart `VWAP` (`Close > Option VWAP`), `9 EMA > 21 EMA`, and `Close > Open`; keep `Vol >= 1.3x` SMA20 in Morning (`09:30–11:00`) and relax to **`Vol >= 0.95x` SMA20** during Midday (`11:00–13:30`) so early `9 EMA` reclaims aren't skipped until late exhaustion spikes. |
| **7** | **Equity Bi-Directional Breakouts, Volume & ATR Filter**<br>

<br>`engines/equity_intraday/engine.py`, `screener.py` | **(a)** Allow bi-directional breakout evaluation after `11:00 AM`: go `LONG` if `Close > Base High` and `Close > VWAP`; go `SHORT` if `Close < Base Low` and `Close < VWAP`. **(b)** Require `Breakout Candle Vol >= 1.2x` 20-bar Vol SMA. **(c)** Filter out stocks in `screener.py` that already exhausted `> 1.5x` 14-day ATR before `10:15 AM`. |
| **8** | **Liquidity VWAP Strike-Chart VWAP, `6–7` Bar Reclaim & Capital Band**<br>

<br>`engines/liquidity_vwap/live_runner.py`, `engine.py` | **(a)** Remove equal-weight synthetic spot VWAP; use pure spot liquidity structure (`PDH`, `PDL`, `FSH`, `FSL`) on the index chart and validate **strike-chart VWAP** (`Close > Option VWAP`) on the chosen option strike before entry. **(b)** Extend reclaim window from `5` to **`6–7` 1m bars** when sweep penetration is `>= 0.05%` (`~12–15 pts` Nifty / `~40 pts` Sensex). **(c)** Select the closest-to-ATM strike inside **`₹4,000–₹5,500/lot`** with a `₹1,200` daily loss cap. |
| **9** | **Lot-Size Calendar Rollover Guard (`SENSEX 20 -> 25` in Jan 2027)**<br>

<br>`config.py`, `engines/options_momentum/screener.py` | Keep `SENSEX = 20` for all December 2026 expiries and automatically switch `SENSEX` lot size to **`25`** for expiries dated `>= 2027-01-01` (keeping `NIFTY = 65` unchanged). |

---

### EOD Workflow & Tomorrow's Forward-Test Launch Plan

1. **Today's Afternoon (`12:54–15:15` IST):** Let `equity` (`13:30` auto-exit) and `liq_vwap` (`13:30–14:45` sweep window, `15:15` auto-exit) finish today's run untouched.
2. **EOD Audit & Cleanup (`15:15–15:30` IST):**
* Run `./status.sh`, verify all positions are flat, check pending orders, audit all 3 trade logs + `logs/liquidity_vwap_telemetry.jsonl`, stop `algo_sess0` first and `openalgo` second, and back up `config.py` and `logs/`.
* Seed **`2026-12-03`** `PDH`/`PDL` in `logs/pdh_pdl_cache.json` for **`NIFTY`** and **`SENSEX`** (tomorrow is Thursday Dec 3—`SENSEX 03DEC26` is `0 DTE`, so `MIN_DTE >= 2` will keep both engines on **`NIFTY 08DEC26`**).


3. **Branch & Implement (`feat/eod-hardening-and-strategy-v2` off `dev`):**
* Create `feat/eod-hardening-and-strategy-v2` from clean `dev`, implement **Commits 1–9** sequentially with `py_compile`, unit tests, regression tests, and Paper/Analyze Mode verification, then merge into `dev` once all tests pass so tomorrow morning (`Dec 3`) starts your clean forward-testing batch on the complete production rule set.
