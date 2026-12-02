# SwingPilot — EOD Technical Audit & Fix Implementation Brief

**Review date:** 02 December 2026  
**Target implementation:** Development branch only  
**Deployment:** Paper / Analyze Mode only  
**Objective:** Correct identified operational and risk-control issues across the three trading engines without redesigning existing trading strategies.

---

# 1. OVERALL INSTRUCTIONS

Perform a complete source-code audit and implement the five approved workstreams described below.

Before coding:

1. Inspect the existing source code, configuration and relevant logs.
2. Identify the exact root cause of each reported issue.
3. Document the current implementation and the proposed correction.
4. Identify dependencies and possible side effects.
5. Report any unresolved assumptions before changing code.

Important constraints:

- Do not redesign or optimize existing trading strategies.
- Do not change entry signals, indicators, trading time windows, lot sizes or exit rules unless explicitly approved.
- Preserve existing configuration values unless a specific correction is approved.
- Keep all changes on the development branch.
- Implement each workstream separately with an independent commit.
- Do not deploy live.
- Preserve the Liquidity VWAP strategy logic completely.

# 2. WORKSTREAM 1 — EQUITY FREEZE BOX LOCK

**Priority: HIGH**

File:
`engines/equity_intraday/engine.py`

## Observed issue

TCS Freeze Box Base Low continued moving down:

- Earlier: ₹2,525.00
- Later: ₹2,518.60
- Later: ₹2,517.00

This suggests that the range continued expanding instead of becoming fixed at 11:00 AM.

## Required correction

Freeze Box calculation window:

- Start: 10:15:00 IST
- End: 11:00:00 IST
- Include candles where `10:15:00 <= candle_ts < 11:00:00`.

Requirements:

1. Use the actual candle timestamp, not processing time.
2. Use finalized 3-minute candles only.
3. Update Base High and Base Low only from eligible candles.
4. Lock both values immediately when the 11:00 cutoff is reached.
5. Never modify the locked range after 11:00.
6. Late-arriving historical candles must not modify an already locked range.
7. Handle engine restart after 11:00 by reconstructing the correct range from eligible historical candles.
8. If valid historical data is insufficient, do not invent a Freeze Box. Log the failure and block dependent entries.
9. Preserve existing breakdown, confirmation and entry conditions.

## Required tests

- 10:14 candle excluded.
- 10:15 candle included.
- 10:57 candle included.
- 11:00 candle excluded.
- Base High/Low remain unchanged after locking.
- Restart after 11:00 reconstructs the correct range.
- Duplicate or late candle cannot change the locked range.

# 3. WORKSTREAM 2 — EQUITY DEAD-FEED FAILSAFE

**Priority: HIGH**

File:
`engines/equity_intraday/engine.py`

## Observed issue

INFY trade on 30 November 2026:

- Entry: ₹1,179.70
- Exit: ₹1,179.10
- Quantity: 21
- Gross P&L: -₹12.60
- Net P&L: -₹47.60
- Exit reason: `FAILSAFE_DEAD_FEED`

The trigger is confirmed in the trade log, but its root cause is not yet established.

## Required audit

Identify:

1. Exact dead-feed detection condition.
2. Existing timeout and its configuration.
3. Whether freshness is measured per symbol or globally.
4. Whether exchange timestamp and local receive timestamp are both tracked.
5. Whether a connected WebSocket is incorrectly treated as proof of fresh symbol data.
6. Whether invalid or zero LTP can trigger the failsafe.
7. Whether a temporary interruption is incorrectly treated as a persistent dead feed.

## Required correction

Implement a clear feed-health state machine:

- `FEED_LIVE`
- `FEED_STALE`
- `FEED_RECOVERING`
- `FEED_DEAD`

Requirements:

1. Track last valid tick separately for every subscribed symbol.
2. Detect stale data using a configurable, market-session-aware timeout.
3. Do not immediately classify a temporary interruption as a permanent feed failure.
4. Block new entries while the required feed is stale.
5. Never use stale LTP for stop-loss, trailing-stop or exit calculations.
6. Attempt recovery through the approved data-feed mechanism.
7. Resume signal generation only after fresh and valid ticks are confirmed.
8. If persistent feed failure occurs with an open position, invoke the approved protective-exit procedure.
9. Verify the exit order response and final position status.
10. If exit cannot be confirmed, raise a critical alert and reconcile broker position status.
11. Never mark a position closed merely because an exit request was sent.
12. Record the complete event sequence in logs.

Do not simply increase the timeout to suppress the INFY event. Determine whether the original trigger was justified or a false positive.

## Required logging

Include:

- Symbol
- Last exchange tick timestamp
- Last local receive timestamp
- Tick age
- Feed state
- Timeout
- Recovery attempt
- Exit request
- Order response
- Final position status

## Required tests

- Temporary interruption followed by recovery.
- Persistent dead feed.
- One symbol stale while other symbols remain live.
- WebSocket connected but symbol receives no ticks.
- Invalid LTP.
- Old exchange timestamp.
- Feed recovery while a position is open.
- Protective exit rejected.
- API failure.
- No open position when feed becomes stale.

# 4. WORKSTREAM 3 — OPTIONS PREMIUM / CAPITAL CAP

**Priority: HIGH**

File:
`engines/options_momentum/engine.py`

Also inspect relevant screener and configuration files.

## Observed issue

Reported NIFTY option:

`NIFTY08DEC2625300PE`

Premium at entry: ₹101.35

Lot size: 65

Capital deployed:

`₹101.35 × 65 = ₹6,587.75`

Configured capital band:

₹4,000–₹5,500 per lot.

Premium limits for a 65-unit lot:

- Lower limit: ₹61.54 approximately.
- Upper limit: ₹84.62 approximately.

The reported entry exceeded the upper limit.

## Required correction

Implement a final order-trigger capital validation inside the execution path, not only in the screener.

Before submitting an entry:

1. Read the latest valid premium.
2. Confirm the correct contract and lot size.
3. Calculate premium × quantity.
4. Validate the total capital against the configured range.
5. Apply the existing approved slippage and order-price rules.
6. Reject the entry if the final capital requirement exceeds the permitted cap.
7. Log the rejection reason.

## Strike substitution policy

Default behaviour: SKIP the trade if the selected strike is outside the premium band.

Do not automatically substitute an OTM strike.

If automatic substitution is proposed separately, the replacement must independently pass:

- Capital band.
- Valid liquidity and spread/depth.
- Existing trend and directional filters.
- Fresh option-chart entry confirmation.

No forced substitution or weakening of existing entry filters.

## Required tests

- ₹61.54: accept within rounding tolerance.
- ₹84.62: accept within rounding tolerance.
- ₹84.63: reject.
- ₹101.35: reject.
- Incorrect lot size: reject.
- Invalid or stale LTP: reject.
- Price movement between signal and order trigger: revalidate.

# 5. WORKSTREAM 4 — OPTIONS DAILY LOSS HEADROOM GUARD

**Priority: HIGH**

File:
`engines/options_momentum/engine.py`

## Observed issue

Reported trade result:

- Daily loss cap: -₹1,200.
- Realized daily P&L: -₹1,085.25.
- Remaining headroom: ₹114.75.

A normal second trade with ₹750–₹1,100 planned risk could exceed the daily loss limit.

The existing daily kill switch does not necessarily protect against this situation.

## Required correction

Calculate remaining loss headroom correctly.

For a negative daily loss cap:

`Remaining Headroom = Daily Loss Limit - max(0, -Daily P&L)`

Example:

`₹1,200 - ₹1,085.25 = ₹114.75`

Before every new entry:

`Remaining Headroom >= Planned Full 1R Risk`

Calculate planned initial risk using:

`(Entry Price - Initial Stop Loss) × Quantity`

Include estimated charges and reasonable slippage allowance.

Requirements:

1. Check the guard immediately before order submission.
2. Include existing open-position risk.
3. Include pending entry orders where applicable.
4. Prevent concurrent signals from bypassing the guard.
5. Recalculate after order fills, cancellations and exits.
6. Do not permanently consume risk allowance for rejected or cancelled orders.
7. Preserve the existing daily kill switch independently.
8. Halt new entries when remaining headroom is insufficient.
9. Log the calculation and rejection reason.

## Required tests

- ₹114.75 headroom versus ₹750 planned risk: reject.
- Sufficient headroom versus valid planned risk: accept.
- Daily loss cap reached: reject all new entries.
- Open-position risk included.
- Pending-order risk included.
- Cancelled order releases reserved risk.
- Concurrent entry attempts cannot bypass the guard.

# 6. WORKSTREAM 5 — LIQUIDITY VWAP WEBSOCKET FEED HEALTH

**Priority: HIGH**

Files:

- `broker_adapter.py`
- `engines/liquidity_vwap/live_runner.py`

## Observed issue

Reported index-feed starvation:

- NIFTY WebSocket ticks reportedly stopped after 10:42:35.
- Runner continued with outdated market data/VWAP.
- Manual restart restored data hydration.
- Restarted runner hydrated 148 one-minute bars compared with the earlier 43-bar state.

The exact root cause must be verified. A connected WebSocket does not guarantee that each subscribed symbol receives fresh ticks.

## Required audit

Verify:

1. Actual subscribed symbol identifier.
2. Quote-cache key.
3. Whether `NSE_INDEX:NIFTY` is consistent with the runner's configured NIFTY instrument.
4. Whether freshness is tracked per symbol.
5. Whether `ws_connected=True` is incorrectly treated as proof of symbol-level health.
6. Whether silent subscription failure can leave stale cached values available.

## Required correction

Implement feed-health monitoring and recovery without changing trading strategy logic.

Requirements:

1. Track last valid tick timestamp per subscribed symbol.
2. Use a configurable stale threshold; 30 seconds may be used as an initial test threshold during active market hours.
3. Log `[FEED STALE]` with symbol and tick age.
4. Block new entries when the required data is stale.
5. Prevent stale cache data from updating VWAP, fractal levels, swing levels or entry decisions.
6. Attempt controlled resubscription.
7. Use REST fallback only when permitted by the existing global rate-limit controls.
8. Preserve the existing global 60-second REST cooldown.
9. Do not introduce a 15-second REST refresh that bypasses the existing cooldown.
10. Confirm fresh WebSocket ticks before returning to normal processing.
11. Keep the runner alive during temporary feed interruptions.
12. Log recovery and unresolved failures.

## Critical scope restriction

Do not modify the Liquidity VWAP strategy:

- Sweep detection.
- PDH/PDL logic.
- Fractal marking.
- Sweep/reclaim conditions.
- Entry confirmation.
- VWAP calculation rules.
- Stop-loss.
- Break-even.
- Target.
- Holding periods.
- Daily halt logic.

Only feed-health monitoring, stale-data protection and recovery are in scope.

## Required tests

- Normal fresh WebSocket ticks.
- No tick for 30 seconds.
- WebSocket connected but symbol feed silent.
- Symbol resubscription.
- REST fallback while cooldown is active.
- REST fallback after cooldown expires.
- REST request failure.
- Fresh tick after recovery.
- Stale tick cannot trigger an entry.
- No duplicate runner or repeated subscription loop.

# 7. ADDITIONAL CROSS-ENGINE SAFETY AUDIT

Perform these checks across all three engines.

## A. Process and instance control

- Verify only one active runner per intended strategy/instrument.
- Check standalone and tmux-launched process handling.
- Avoid duplicate engine launches.
- Ensure restart does not create multiple active instances.

## B. Order execution and position reconciliation

- Distinguish signal generated, order submitted, order accepted, order filled and position closed.
- Handle rejected orders and partial fills.
- Prevent duplicate order submissions.
- Reconcile trade logs with Analyze Mode/broker order records.
- Never report a position closed without confirmation.

## C. Daily risk and state reset

- Confirm P&L and trade counters reset only on a new trading day.
- Confirm restart does not unintentionally reset daily risk limits.
- Preserve open-position state and reconcile it after restart.
- Ensure daily kill switches remain active.

## D. Time handling

- Use Asia/Kolkata consistently.
- Avoid comparing naive and timezone-aware timestamps.
- Verify candle timestamps and market-session boundaries.
- Handle delayed and out-of-order data safely.

## E. Data integrity

- Reject zero, negative, invalid and stale LTP.
- Do not mix data from different instruments or sessions.
- Verify symbol-to-token mappings.
- Preserve existing cache and REST cooldown behaviour.

# 8. IMPLEMENTATION AND GIT WORKFLOW

Use the existing development branch:

`feat/vwap-ema-confluence-auto`

Before starting:

1. Check `git status`.
2. Check current branch.
3. Create a backup or checkpoint.
4. Do not overwrite uncommitted user changes.

Implement five separate workstreams and commits:

1. Equity Freeze Box.
2. Equity dead-feed failsafe.
3. Options capital cap.
4. Options daily risk headroom.
5. Liquidity VWAP feed health.

Each commit must include relevant tests.

Do not combine unrelated changes into one large commit.

# 9. TESTING AND ACCEPTANCE CRITERIA

Run:

- Python compilation checks.
- Targeted unit tests.
- Regression tests.
- Mocked feed interruption tests.
- Mocked order failure tests.
- Daily risk boundary tests.
- Restart and state-reconstruction tests.
- Paper/Analyze Mode validation.

Compilation command:

`python3 -m py_compile <changed_python_files>`

Compilation success alone is not acceptance.

## Acceptance requirements

A workstream is complete only when:

1. Root cause is documented.
2. Correction is implemented.
3. Targeted tests pass.
4. Existing strategy behaviour is preserved.
5. Relevant regression tests pass.
6. Logs show correct state transitions.
7. Paper-mode validation is successful.
8. Git commit is created and identified.

# 10. PDH/PDL PREPARATION FOR 03 DECEMBER 2026

After confirming the December 2 cash session is complete:

1. Obtain verified NIFTY cash-index High and Low.
2. Obtain verified SENSEX cash-index High and Low.
3. Validate date, symbol and numerical values.
4. Inspect the existing `logs/pdh_pdl_cache.json` schema.
5. Update through the approved cache mechanism.
6. Verify the next-day runner reads the correct values.

Do not manually overwrite cache structure without checking its current schema.

Verify expiry selection using the actual instrument master and engine configuration.

For December 3:
- SENSEX 03DEC26 is expected to be expiry day if the contract is listed as assumed.
- NIFTY 08DEC26 is the candidate expiry.
- `MIN_DTE >= 2` should exclude a 0-DTE contract.

Do not hardcode an expiry if the existing expiry-selection mechanism can determine it reliably.

# 11. EOD OPERATIONAL SEQUENCE

After the configured square-off:

1. Run `./status.sh`.
2. Verify all positions are flat.
3. Check pending orders.
4. Reconcile the three trade logs.
5. Review Liquidity VWAP telemetry.
6. Capture final engine status.
7. Stop strategy engines.
8. Stop OpenAlgo after the engines have stopped.
9. Back up source, configuration and logs.
10. Perform changes on the development branch.
11. Run tests and prepare paper-mode deployment.

Stopping tmux does not close broker positions. Position reconciliation is mandatory.

# 12. FINAL REPORT REQUIRED FROM ANTIGRAVITY

Before coding, provide:

- Root cause for each issue.
- Exact source file and line references.
- Existing behaviour.
- Proposed correction.
- Configuration impact.
- Risk of side effects.
- Test plan.

After implementation, provide:

1. Summary of each completed fix.
2. Files changed.
3. Exact code changes.
4. Five separate commit IDs.
5. Compilation results.
6. Unit-test results.
7. Regression-test results.
8. Paper-mode validation results.
9. Any unresolved issues.
10. Explicit confirmation that Liquidity VWAP trading strategy logic was not changed.

If any test fails, report it honestly. Do not mark a fix complete merely because the code compiles.

**FINAL DEPLOYMENT RULE:**

Paper/Analyze Mode only. No live trading deployment until all five workstreams pass their acceptance criteria and receive explicit user approval.
