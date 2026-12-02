I reviewed the four proposed fixes against the terminal evidence you shared and the previously established SwingPilot operating rules.

**My overall assessment: the four areas are worth addressing, but I would not give Antigravity an instruction to implement all four exactly as written.** Two need tighter technical definitions, one needs a safer risk calculation, and the Liquidity VWAP feed fix needs particular care because it could introduce unnecessary REST calls or change existing rate-limit behaviour.

I’ll keep this as an EOD review and implementation advisory. No code changes are being made here.

## **1. Review of the four proposed fixes**

### **Fix 1 — Equity Freeze Box lock**

Recommendation: Accept, with precise implementation conditions

The observed TCS sequence supports the concern: the displayed Base Low moved from ₹2,525 to ₹2,517. Your earlier output also showed the Freeze Box expanding as new candles closed.

The proposed rule is correct in principle:

```
FREEZE_START <= candle_ts < FREEZE_END
```

Where:

- `FREEZE_START = 10:15:00`
- `FREEZE_END = 11:00:00`
- Timezone = `Asia/Kolkata`

But I recommend three additional conditions:

1. Use the **candle's actual timestamp**, not the time at which the engine receives the candle.
2. Only finalized 3-minute candles should contribute to the range.
3. Once the 11:00 cutoff is reached, lock the range permanently for that trading day. Late-arriving candles must not modify it.

The engine should also handle a restart after 11:00 correctly: reconstruct the completed range from eligible historical candles and immediately mark it locked.

**Expected behaviour:** After 11:00, TCS Base Low must remain ₹2,525 if that was the lowest eligible candle low during the defined window. Later lows should not move the Freeze Box floor.

One important point: Freeze Box locking should not itself generate a trade. The existing breakdown and confirmation conditions must still apply.

### **Fix 2 — Options premium / capital cap**

Recommendation: Accept, but prefer skipping over automatic strike substitution

Your arithmetic is correct for NIFTY lot size 65:

| Item                      | Calculation  | Amount    |
| ------------------------- | ------------ | --------- |
| Minimum premium           | ₹4,000 ÷ 65  | ₹61.54    |
| Maximum premium           | ₹5,500 ÷ 65  | ₹84.62    |
| Premium in reported trade | ₹101.35 × 65 | ₹6,587.75 |

The reported entry therefore exceeded the intended capital band by approximately ₹1,088.

The fix should be applied at the final order-trigger stage, not just in the screener.

I recommend this sequence:

1. Identify the selected option contract.
2. Read its latest valid premium immediately before placing the order.
3. Calculate `premium × lot_size × quantity`.
4. Reject the entry if it exceeds ₹5,500 per lot or falls below ₹4,000.
5. Recheck the capital amount after applying the permitted order-price/slippage buffer.
6. Log the rejection reason clearly.

**About automatic OTM strike selection:** I would not automatically switch from 25300 PE to 25250 PE or 25200 PE without rechecking the new contract.

A replacement strike must independently pass:

- Premium band.
- Liquidity and spread/depth requirements.
- Existing directional and trend filters.
- Fresh option-chart entry confirmation.

My preference for V1 is: if the selected contract is outside the allowed premium band, skip the trade rather than force a substitute. This is safer and easier to validate.

### **Fix 3 — Remaining daily risk headroom**

Recommendation: Accept — important missing protection to investigate

The proposed formula needs correction because the daily loss cap is stored as a negative value.

For a loss cap of ₹1,200:

\\[ \text{Remaining Headroom} =1200-\max(0,-\text{Daily P\\&L}) \\]

For the reported loss:

\\[ 1200-1085.25=\text{₹114.75} \\]

The entry condition should be:

\\[ \text{Remaining Headroom} \geq \text{Planned Full 1R Risk} \\]

Example:

| Item                    | Amount    |
| ----------------------- | --------- |
| Daily loss cap          | ₹1,200    |
| Current realized loss   | ₹1,085.25 |
| Remaining headroom      | ₹114.75   |
| Next trade planned risk | ₹750      |
| Entry allowed?          | **No**    |

The guard should calculate planned risk using:

\\[ \text{Initial Risk} =(\text{Entry Price}-\text{Initial SL})\times\text{Quantity} \\]

For long options, add estimated charges and a reasonable slippage allowance when comparing against the remaining headroom.

Also ensure:

- Open positions and pending entry orders are included in exposure calculations.
- A cancelled or rejected order does not consume risk headroom permanently.
- A filled order cannot bypass the check due to concurrent signal processing.
- The daily kill switch still operates independently.

**Important distinction:** The daily kill switch at ₹1,200 and the remaining-risk guard are two different protections. Both should exist.

### **Fix 4 — Liquidity VWAP WebSocket starvation**

Recommendation: Accept the diagnosis as a hypothesis; redesign the proposed recovery carefully

This is the most technically sensitive fix.

The report says `NSE_INDEX:NIFTY` stopped delivering ticks after 10:42:35, leaving stale VWAP data until manual restart.

Your earlier terminal output is consistent with a feed-recovery concern: the first runner had 43 hydrated bars, while the restarted runner hydrated 148 bars and calculated a different VWAP. However, the supplied output alone does not prove that the exact cause was WebSocket starvation.

There is also a conflict with the previously documented rate-limit protection:

- WebSocket cache is the primary data source.
- REST fallback is throttled.
- A global 60-second REST cooldown applies after failure or invalid LTP.
- Stale data must never be used for order entry.

The proposed REST refresh every 15 seconds could violate the existing global cooldown.

**My recommended design:**

| Component        | Recommended rule                                      |
| ---------------- | ----------------------------------------------------- |
| Tick freshness   | Track last tick timestamp per subscribed symbol       |
| Stale threshold  | 30 seconds during active market hours                 |
| Warning          | Log `[FEED STALE]` with symbol and last tick age      |
| REST fallback    | Respect existing global rate-limit cooldown           |
| Re-subscription  | Throttled; no repeated subscription spam              |
| Recovery         | Confirm fresh WebSocket tick before normal processing |
| Entry safety     | No entry based on stale cache                         |
| VWAP calculation | No change to existing calculation logic               |

I would specifically ask Antigravity to verify whether `ws_connected=True` is only a connection-level flag. A connected WebSocket does not guarantee that every subscribed symbol is receiving fresh ticks.

Also verify the symbol mapping: the report uses `NSE_INDEX:NIFTY`, while the engine initialization showed `NIFTY (NFO)`. Confirm that the actual subscription identifier and quote-cache key match. This could be important.

**Do not implement a 15-second REST fallback until it has been reconciled with the existing 60-second cooldown.**

## **2. Additional issues I recommend covering**

These are not necessarily new bugs, but they should be included in the EOD audit so the four fixes don't leave related safety gaps.

| Area           | Additional check                                                                | Priority |
| -------------- | ------------------------------------------------------------------------------- | -------- |
| Equity         | Freeze Box reconstruction after restart                                         | High     |
| Equity         | Confirm no entries are permitted before the Freeze Box is locked                | High     |
| Equity         | Verify dead-feed timeout, recovery, and exit-price handling                     | High     |
| Options        | Recheck premium cap immediately before order placement                          | High     |
| Options        | Include pending/open position risk in daily headroom                            | High     |
| Options        | Validate actual order quantity and lot size against selected contract           | High     |
| Liquidity VWAP | Confirm one active runner per instrument                                        | High     |
| Liquidity VWAP | Confirm stale ticks cannot update swing levels or trigger entries               | High     |
| All engines    | Reconcile trade logs with broker Analyze Mode orders                            | High     |
| All engines    | Confirm daily counters and P&L reset only on a new trading day                  | Medium   |
| All engines    | Handle API failure, rejected orders, partial fills and duplicate order attempts | Medium   |
| All engines    | Ensure all timestamps use IST consistently                                      | Medium   |

One more important point: an engine process being alive does not prove its market data is healthy, and a successful Analyze Mode order response does not prove a real broker order was placed. Keep those states separate in monitoring.

## **3. Review of the EOD operational checklist**

Your specialist's checklist is sensible, but I would modify its order.

**Recommended EOD sequence**

1. Confirm the scheduled square-off has completed.
2. Verify all positions are flat in the broker/Analyze Mode interface.
3. Check for pending orders and reconcile the three engine logs.
4. Capture final telemetry and status outputs.
5. Stop the strategy engines.
6. Stop OpenAlgo only after the engines have stopped and no further broker communication is needed.
7. Create a backup and work on a separate development branch.
8. Implement each fix separately and run its own tests.
9. Run regression tests for unaffected strategy logic.
10. Prepare a paper-mode deployment for the next session.

Remember: stopping tmux does not close open broker positions. Position verification must happen separately.

### **Tomorrow's PDH/PDL preparation**

The December 3 expiry point is reasonable to flag, but verify it using the actual contract master and engine expiry-selection code.

- SENSEX 03DEC26 would be expiry day on December 3, assuming that is the valid listed contract.
- NIFTY 08DEC26 would be five calendar days from December 3.
- If `MIN_DTE >= 2` is applied to both engines, the December 3 SENSEX expiry should be excluded.

For the PDH/PDL cache, use verified December 2 cash-index session highs and lows, with the correct date and symbol keys. Do not manually overwrite the cache until you inspect its schema and normal refresh mechanism.

## **4. Recommended implementation order for Antigravity**

I would use this order:

1. **Equity Freeze Box lock**

   Correct candle-window filtering and immutable lock after 11:00.
2. **Options capital cap**

   Validate the final contract's premium and total lot capital at order-trigger time.
3. **Options daily risk headroom**

   Prevent entries whose planned risk exceeds remaining daily loss capacity.
4. **Liquidity VWAP feed health**

   Diagnose and recover stale per-symbol feeds without weakening the existing rate-limit controls or changing trading logic.

Each fix should have its own commit and tests. That makes it much easier to identify which change causes a regression.

## **5. Testing criteria — don't stop at compilation**

`py_compile` is necessary but insufficient.

| Fix           | Minimum targeted tests                                                                                           |
| ------------- | ---------------------------------------------------------------------------------------------------------------- |
| Freeze Box    | 10:14 excluded; 10:15 included; 10:57 included; 11:00 excluded; late candle cannot alter locked range            |
| Capital cap   | ₹61.54 accepted; ₹84.62 accepted within rounding tolerance; ₹84.63 rejected; ₹101.35 rejected                    |
| Risk headroom | ₹114.75 remaining vs ₹750 risk rejected; risk within available headroom accepted; cap reached blocks all entries |
| WebSocket     | Fresh tick, 30-second stale tick, REST cooldown, resubscription, recovered feed, and stale-entry prevention      |

Also run a regression test to confirm the existing strategy filters and exit rules remain unchanged.

## **6. My final recommendation**

**I approve all four as audit/fix workstreams, with these conditions:**

- Fix 1: lock by candle timestamp and never allow post-lock changes.
- Fix 2: reject an out-of-band option contract by default; don't blindly switch strikes.
- Fix 3: correct the negative-cap formula and include the full planned trade risk.
- Fix 4: preserve the existing 60-second REST cooldown and verify the actual symbol subscription before implementing fallback.

The one additional requirement I would make mandatory is a **no-regression audit of Liquidity VWAP's trading logic**. Its sweep detection, fractal levels, reclaim, entry confirmation, VWAP and exit rules must remain unchanged. Only feed-health monitoring and recovery should be considered.

I'm not a financial advisor; these are technical and operational safeguards for your paper-trading system.

## **7. A clear instruction you can give Antigravity**

Please review and implement the four EOD fixes identified for SwingPilot, but do not start coding until you have inspected the current source and documented the root cause of each issue.

Important constraints:

1. Preserve existing strategy logic unless a specific correction is required and approved.
2. Equity Freeze Box: use finalized candle timestamps, include only 10:15:00 <= candle_ts < 11:00:00 IST, and make the range immutable after 11:00. Ensure restart reconstruction works correctly.
3. Options capital cap: validate premium × quantity at final order-trigger time. Default to skipping an out-of-band contract. Do not automatically substitute strikes unless the replacement independently passes all existing filters and receives fresh entry confirmation.
4. Options daily risk guard: calculate remaining headroom correctly from the negative daily loss limit. Compare it with the complete planned 1R risk, including estimated charges/slippage. Include open and pending exposure.
5. Liquidity VWAP feed recovery: first verify symbol subscription and per-symbol tick freshness. Preserve the existing global 60-second REST cooldown and rate-limit handling. Do not introduce a 15-second REST call that bypasses existing protections.
6. Liquidity VWAP trading logic must remain unchanged: sweep detection, fractal levels, reclaim, entry confirmation, VWAP and exits are out of scope.
7. Add targeted unit tests, regression tests, compilation checks and paper-mode validation.
8. Implement each fix in a separate commit on the development branch. Do not deploy directly to the main branch.
9. Before implementation, report the exact source-code locations, root causes, proposed changes and any unresolved assumptions.
10. After implementation, provide changed-file list, commit IDs, test results and any remaining risks.

No live trading. Paper/Analyze Mode only.

This should give Antigravity a clear scope without accidentally authorizing a redesign of your existing engines.
