Your attached brief (`recomm.md`) is sharp, disciplined, and materially stronger than a broad strategy overhaul because it enforces **strategy-preservation guardrails** ("fix operational and risk-control issues without redesigning existing trading strategies").

Several items in `recomm.md` directly superseding or refining our earlier list (for instance: **skipping out-of-band options trades by default instead of auto-substituting OTM strikes**, **respecting the global 60s REST cooldown rather than adding a 15s REST poll**, **targeting `dev` since `feat/vwap-ema-confluence-auto` was already merged & deleted**, and **adding the `INFY` `FAILSAFE_DEAD_FEED` audit**) give us a locked-in **Consolidated EOD Master Fix List**.

---

### Consolidated EOD Master Fix List (Reconciled with `recomm.md`)

| # | Workstream & Target File(s) | Priority | Exact Issue Observed | Consolidated Correction & Guardrail |
| --- | --- | --- | --- | --- |
| **1** | **Equity Freeze Box Lock**<br>

<br>`engines/equity_intraday/engine.py` | **P0** | `TCS` Base Low kept expanding after `11:00 AM` (`₹2,525.00` $\rightarrow$ `₹2,518.60` $\rightarrow$ `₹2,517.00`).

 | Include only finalized 3m candles with `10:15:00 <= candle_ts < 11:00:00` (using candle timestamp, not wall-clock processing time); lock immediately at `11:00:00` IST; reconstruct from historical bars on post-11:00 restart; block entries if insufficient history.

 |
| **2** | **Equity Dead-Feed Failsafe**<br>

<br>`engines/equity_intraday/engine.py` | **P0** | `INFY` exited prematurely on Nov 30 (`-₹47.60` net) via `FAILSAFE_DEAD_FEED` without distinguishing transient hiccups from true dead feeds.

 | Audit root cause first; implement per-symbol 4-state health machine (`FEED_LIVE`, `FEED_STALE`, `FEED_RECOVERING`, `FEED_DEAD`) tracking both exchange & local receive timestamps; block entries/SL math on stale ticks; verify exit order response & broker position before marking closed.

 |
| **3** | **Options Capital Band Cap**<br>

<br>`engines/options_momentum/engine.py` | **P0** | `NIFTY08DEC2625300PE` entered at `₹101.35` (`₹6,587.75` deployed) and `₹99.15` (`₹6,444.75`), breaching the `₹4,000–₹5,500/lot` (`₹61.54–₹84.62`) ceiling.

 | Re-validate `latest_valid_ltp * qty` against `[₹4,000, ₹5,500]` immediately before order submission; **default policy: SKIP the trade** when out of band (no automatic OTM strike substitution).

 |
| **4** | **Options Daily Risk Headroom**<br>

<br>`engines/options_momentum/engine.py` | **P0** | After T1 (`-₹1,085.25`), only `₹114.75` remained under the `-₹1,200` cap, yet T2 entered and pushed net daily loss to `-₹1,855.25`.

 | Compute `Remaining Headroom = 1200 - max(0, -Daily P&L)` before order submission; require `Remaining Headroom >= Planned 1R Risk` (`(Entry - SL) * Qty + charges/slippage`), accounting for open/pending risk and releasing cancelled reservations.

 |
| **5** | **Liquidity VWAP Feed Health**<br>

<br>`broker_adapter.py`, `engines/liquidity_vwap/live_runner.py` | **P0** | `NSE_INDEX:NIFTY` ticks stopped at `10:42:35`, leaving `live_runner.py` stale (`43` bars) until restarted (`148` bars).

 | Track per-symbol tick age (`30s` stale threshold); log `[FEED STALE]`; block stale ticks from updating levels/VWAP/entries; attempt controlled resubscription and REST fallback **strictly respecting the existing 60s global REST cooldown** (no 15s bypass); **zero changes to Liquidity VWAP strategy rules**.

 |
| **6** | **Cross-Engine Safety & Hygiene**<br>

<br>`config.py`, `morning_launch.py`, all engines | **P1** | Potential duplicate runners, timezone/naive datetime mismatches, or state resets on mid-day restart.

 | Verify single-instance lock per engine/instrument, strict `Asia/Kolkata` timezone-aware timestamps, persistent daily P&L/trade counters across restarts, and zero/negative LTP rejection.

 |
| **7** | **Optional Strategy Refinements**<br>

<br>*(Separate future PR — held out of `recomm.md`)* | **Deferred** | Midday `0.95x` volume relaxation, bi-directional equity breakouts, and Jan 2027 `SENSEX` lot size (`20` $\rightarrow$ `25`). | **Held back from today's 5 commits** per `recomm.md`'s strict rule: *"Do not redesign or optimize existing trading strategies... Implement each workstream separately with an independent commit"*.

 |

---

### Two Important Corrections to Note in `recomm.md` Before Passing to Antigravity

1. **Branch Name (`dev`, not `feat/vwap-ema-confluence-auto`):**
* Section 8 of `recomm.md` references `feat/vwap-ema-confluence-auto`, which you already merged into `dev` and deleted locally and on GitHub earlier today. Instruct Antigravity to execute all 5 workstream commits directly on **`dev`** (with a safety checkpoint tag/branch before starting).




2. **Keep Strategy Parameters Untouched Today:**
* Keep `recomm.md`'s strict scope for tonight's 5 commits (no changes to `1.3x` volume, `9/21` EMA, `5-bar` sweep reclaim, or `10:15–11:00` / `11:00–13:30` windows) so every regression test validates pure operational & risk-control hardening without confounding strategy changes.





---

### Summary

* **What changes tonight:** Only **risk controls, Freeze Box timestamp locking, feed-health state machines, and pre-order capital/headroom gates** across **5 isolated commits on `dev**`.


* **What stays completely unchanged:** All entry signals, indicators (`9/21` EMA, strike-chart VWAP, `1.3x` volume), Liquidity VWAP sweep/reclaim rules, time windows, and Analyze/Paper-mode deployment.


* **Next step:** After `15:15 IST` EOD square-off, run the Section 11 EOD reconciliation (`./status.sh`, flat position check, trade log audit, stop engines then OpenAlgo), update `logs/pdh_pdl_cache.json` for `2026-12-03` (`NIFTY` & `SENSEX`), and hand `recomm.md` (pointing to branch `dev`) to Antigravity for its pre-coding audit report.
