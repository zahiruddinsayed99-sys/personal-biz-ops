## 3
Your normal daily workflow and commands are **unchanged**:

- **Pre-flight & Morning Launch:**
  - `python3 engines/liquidity_vwap/forward_test_runner.py`
  - `python3 morning_launch.py --dry-run`
  - `python3 morning_launch.py --attach`
- **Mid-day Recovery & Health Check:**
  - `python3 morning_launch.py --liq-vwap-only`
  - `python3 morning_launch.py --no-restart`
  - `python3 engines/liquidity_vwap/live_runner.py ...`
  - `./status.sh`
- **`tmux` Session & Window Names:**
  - Session `algo_sess0` with windows `options`, `equity`, and `liq_vwap` works identically—[morning_launch.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/morning_launch.py#L116-L118) automatically launches the moved scripts inside each pane.
- **Output Logs & State Files:**
  - `v3_paper_trades_log.csv`, `equity_paper_trades_log.csv`, `logs/liquidity_vwap_telemetry.jsonl`, `logs/active_options_config.json`, and `daily_targets.json` remain in the exact same locations (the only difference is `forward_test_runner.py` now writes to `logs/forward_test_telemetry.jsonl` so it no longer pollutes `logs/liquidity_vwap_telemetry.jsonl`).

The **only** difference is if you ever run the Options or Equity scripts **manually** outside `morning_launch.py`, in which case you pass their new `engines/...` paths (as updated in [docs/DAILY_LAUNCH_CHEATSHEET.md](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/DAILY_LAUNCH_CHEATSHEET.md)):
- `python3 engines/options_momentum/engine.py` / `screener.py`
- `python3 engines/equity_intraday/engine.py` / `screener.py`
---
## 2
No changes to your daily operational workflow or commands. Everything documented in `docs/DAILY_LAUNCH_CHEATSHEET.md` works identically—`morning_launch.py` and `./status.sh` handle the refactored `engines/` paths automatically behind the scenes.

### Daily Workflow Summary (Unchanged)

1. **Before `09:30 AM` IST:**
* Start `openalgo` in `tmux` and authenticate Fyers on `[http://127.0.0.1:5000](http://127.0.0.1:5000)` (keep **Analyzer Mode ON**).
* Seed tomorrow's (`2026-12-02`) `PDH` & `PDL` in `logs/pdh_pdl_cache.json` for `NIFTY` and `SENSEX`.


2. **Staggered Launch (`09:30 AM` IST):**
```bash
cd ~/trading-projects/option-trailing-algo && source venv/bin/activate
python3 morning_launch.py --liq-vwap-only
sleep 20
python3 morning_launch.py --no-restart
./status.sh

```


3. **Monitor & EOD:**
* Check live health anytime with `./status.sh` or `tmux capture-pane -pt algo_sess0:<window> -S -15`.
* Engines auto-exit at `13:30` (`options`, `equity`) and `15:15` (`liq_vwap`), followed by your EOD `./status.sh` and `logs/` audit.
---
## 1
Your telemetry log shows two distinct runs plus a clear insight into why `liq_vwap` detected 7 afternoon sweeps without pulling the trigger—and why your feature branch is ready to merge.

---

### 1. Telemetry Log Breakdown (`logs/liquidity_vwap_telemetry.jsonl`)

#### A. Morning Verification Run (`10:40:15` — `"mode": "FORWARD_TEST"`)

* Those first 10 lines (`T01` +`₹4,875.00` on `NIFTY03DEC2625500CE` and `T02` +`₹8,905.00` on `NIFTY03DEC2625500PE`) were written when Antigravity ran `forward_test_runner.py` to verify the engine after patching. They are synthetic test records, not live market fills.

#### B. Live Afternoon Paper Session (`10:45:48` to `15:15:00` — `"mode": "PAPER"`, `SENSEX`)

Look at how cleanly the state machine behaved during the `13:30–14:45` IST window:

| Time (IST) | Level Swept | Sweep Extreme | Outcome (`6 min` later) | Why It Expired Safely |
| --- | --- | --- | --- | --- |
| **13:31** | `FSL_1024` (`84432.04`) | `84399.05` | `SWEEP_EXPIRED` (`13:37`) | Price failed to reclaim back above `84432.04` within 5 bars (continued lower). |
| **13:38** | `FSH_1057` (`84419.17`) | `84459.84` | `SWEEP_EXPIRED` (`13:44`) | Rejected reclaim below `84419.17` within 5 bars. |
| **14:02** | `FSL_1031` (`84364.15`) | `84336.04` | `SWEEP_EXPIRED` (`14:08`) | No 1m confirmation close back above `84364.15`. |
| **14:09** | `FSH_1133` (`84353.61`) | `84422.38` | `SWEEP_EXPIRED` (`14:15`) | Price stayed above swept high (trending up toward VWAP `84709.70`, no reversal). |
| **14:16** | `FSH_1105` (`84407.83`) | `84464.32` | `SWEEP_EXPIRED` (`14:22`) | Continued drifting up without breaking back below `84407.83`. |
| **14:23** | `FSH_1158` (`84339.07`) | `84388.55` | `SWEEP_EXPIRED` (`14:29`) | No 1m confirmation close below `84339.07` within 5 bars. |
| **14:30** | `FSH_1117` (`84443.00`) | `84491.17` | Expired after `14:36` | Sensex grinded steadily higher (`84427` -> `84677`) instead of snapping back below swept highs. |

* **Key Takeaway:** Every single afternoon sweep occurred during a slow directional grind where price poked through a prior swing high (`FSH_1057` -> `FSH_1133` -> `FSH_1105` -> `FSH_1158` -> `FSH_1117`) and **kept grinding higher** rather than snapping back. The 5-bar `SWEEP_EXPIRED` filter did its exact job—preventing you from shorting (buying PEs) into a slow afternoon uptrend.

*(One minor hygiene improvement to add later: separate `forward_test_runner.py` telemetry to `logs/forward_test_telemetry.jsonl` so synthetic verification runs never mix into live `logs/liquidity_vwap_telemetry.jsonl`.)*

---

### 2. Merging `feat/vwap-ema-confluence-auto` Safely

You have completed a full zero-429 live paper session across all three engines (`v3_momentum_engine.py`, `equity_intraday_engine.py`, and `engines/liquidity_vwap/live_runner.py`). Merging `feat/vwap-ema-confluence-auto` into your main branch (`main` or `dev`) now is completely appropriate.

#### Step-by-Step Merge Commands (Run in WSL)

```bash
cd ~/trading-projects/option-trailing-algo

# 1. Verify tmux sessions are stopped and check untracked/modified files
tmux ls 2>/dev/null || echo "No tmux sessions running"
rm -rf liquidity_vwap_engine/
git status

```

```bash
# 2. Stage and commit all hardened code + unified cheatsheet on the feature branch
git add broker_adapter.py v3_momentum_engine.py equity_intraday_engine.py \
        strike_screener.py equity_screener.py morning_launch.py config.py \
        status.sh engines/liquidity_vwap/ docs/DAILY_LAUNCH_CHEATSHEET.md \
        logs/pdh_pdl_cache.json
git commit -m "Complete multi-engine Fyers 429 hardening, WS quote unwrapping, auto-rotation, and Liquidity VWAP engine"

```

```bash
# 3. Check your base branch name (main or dev) and merge cleanly
git branch -a
git checkout main   # (or 'git checkout dev' if dev is your active integration branch)
git pull origin main
git merge --no-ff feat/vwap-ema-confluence-auto -m "Merge feat/vwap-ema-confluence-auto: 3-engine zero-429 OpenAlgo architecture"
git push origin main

```

---

### 3. Before Tomorrow Morning's Session (Wednesday, Dec 2, 2026)

1. **Seed `2026-12-02` `PDH` / `PDL` in `logs/pdh_pdl_cache.json`:**
Save today's (`2026-12-01`) actual daily High and Low for **both `NIFTY` and `SENSEX**` under `"2026-12-02"`.
2. **Expect Automatic `NIFTY` Rotation Tomorrow:**
Tomorrow (`Dec 2`), `SENSEX03DEC26` drops to **1 DTE** (below `MIN_DTE = 2`), so `strike_screener.py --auto` and `live_runner.py --auto` will automatically select **`NIFTY` (`08DEC26` or next expiry >= 2 DTE, `NFO`, Qty `65`)**.
---
### End-of-Day Session Summary (Dec 1, 2026)

* **`liq_vwap` (`algo_sess0:2`):** Streamed `BSE_INDEX:SENSEX` (`03DEC26`, 2 DTE) smoothly through `15:14:27` (`SENSEX 84677.13 | VWAP 84709.70`) and exited cleanly at `[EOD] Reached 15:15 IST square-off. Exiting.` without triggering a low-probability afternoon trade.
* **`options` (`algo_sess0:0`):** Auto-rotated onto `SENSEX03DEC26` (`BFO`, Qty `20`), checked on-demand depth safely, filtered out low-volume / over-extended bounces (`Ext > +8%` or `Vol < 1.3x`), and exited cleanly at `13:30`.
* **`equity` (`algo_sess0:1`):** Tracked Freeze Box levels (`TECHM`, `POWERGRID`, `BAJFINANCE`) without false breakouts and exited cleanly at `13:30` (`0/2 trades`, `₹0.00`).

---

### Quick EOD Wrap-Up & Prep for Tomorrow (Wednesday, Dec 2, 2026)

1. **Inspect Today's Telemetry & Final Status:**
```bash
cd ~/trading-projects/option-trailing-algo && source venv/bin/activate
./status.sh
tail -n 20 logs/liquidity_vwap_telemetry.jsonl

```


2. **Pre-Seed Tomorrow's (`2026-12-02`) `PDH` & `PDL` in `logs/pdh_pdl_cache.json`:**
Update `logs/pdh_pdl_cache.json` with today's (`2026-12-01`) final daily High and Low for `SENSEX` (and `NIFTY`) so tomorrow morning's launch loads `PDH`/`PDL` from cache with zero REST history calls:
```json
{
  "2026-12-02": {
    "SENSEX": { "pdh": 84750.00, "pdl": 84350.00 },
    "NIFTY": { "pdh": 26020.00, "pdl": 25880.00 }
  }
}

```


*(Replace those figures with today's exact Dec 1 cash High/Low from TradingView or Zerodha Kite.)*
3. **Shut Down `tmux` Sessions Cleanly & Commit Today's Hardened Code:**
```bash
tmux kill-session -t algo_sess0
tmux kill-session -t openalgo
git status
git add broker_adapter.py v3_momentum_engine.py equity_intraday_engine.py strike_screener.py equity_screener.py morning_launch.py engines/liquidity_vwap/ docs/DAILY_LAUNCH_CHEATSHEET.md
git commit -m "Harden nested WS quote unwrapping, active_options_config rotation, and on-demand depth checks"

```



*(Note for tomorrow, Wednesday Dec 2: `SENSEX03DEC26` will have **1 DTE**, so `strike_screener.py` and `live_runner.py` will automatically rotate to **`NIFTY` (`08DEC26` or next expiry with `MIN_DTE >= 2`)**—verify `logs/pdh_pdl_cache.json` has `NIFTY` seeded for `2026-12-02` as well.)*
