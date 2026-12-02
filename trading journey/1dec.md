**No—your daily launch, monitoring, and shutdown commands (`./morning_launch.py`, `./status.sh`, `tmux`, and OpenAlgo startup) stay exactly the same**, with only **three small operational habits** to keep in mind during your forward-testing sessions on `dev`:

---

### 1. Daily Operational Commands (Unchanged vs. What's New Behind the Scenes)

| Step | Command / Action | Any Change? | What Happens Automatically Now |
| --- | --- | --- | --- |
| **1. Pre-Market (`~09:15 AM`)** | Start `openalgo` in `tmux` and verify Fyers token login in Analyze/Paper Mode. | **No change** | — |
| **2. Seed `PDH`/`PDL` (`~09:20 AM` or EOD)** | Update `logs/pdh_pdl_cache.json` for the trading date (`2026-12-03`). | **Same schema** *(see values below)* | `liquidity_vwap` uses `PDH`/`PDL` + pure spot fractal swings (`FSH`/`FSL`) without synthetic spot VWAP. |
| **3. Morning Launch (`09:25 AM`)** | `python3 morning_launch.py` *(on branch `dev`)* | **No command change** | Automatically selects `NIFTY 08DEC26` (`5 DTE`, Lot `65`) tomorrow over `0-DTE` `SENSEX 03DEC26` (`MIN_DTE >= 2`). |
| **4. Live Monitoring (`09:30–15:15`)** | `./status.sh` or `tmux attach -t algo_sess0` | **New log tags to watch for** | • `[FEED STALE]` / `[FEED RECOVERING]` if a symbol goes silent for `> 30s` (auto-recovers cleanly).<br>

<br>• `[CAPITAL BAND SKIP]` if an option runs above `₹5,500/lot` (`₹84.62`).<br>

<br>• `[HEADROOM GUARD]` if remaining daily loss cap is less than 1R risk.<br>

<br>• `[FREEZE BOX LOCKED]` strictly at `11:00:00` IST on equity. |
| **5. EOD Shutdown (`15:15+`)** | `./status.sh` $\rightarrow$ stop `algo_sess0` first $\rightarrow$ stop `openalgo` second. | **No change** | Reconcile flat positions in OpenAlgo/Fyers before killing `tmux`. |

---

### 2. Seed `logs/pdh_pdl_cache.json` Right Now for Tomorrow (`2026-12-03`)

Today's (`Dec 2, 2026`) cash index session closed with:

* **NIFTY 50:** High **`25813.85`** | Low **`25536.80`** (Close: `25670.00`)
* **BSE SENSEX:** High **`84122.10`** | Low **`83215.06`** (Close: `83630.69`)

*(Double-check those two High/Low numbers against your Fyers/Kite daily chart and add them under `"2026-12-03"` in `logs/pdh_pdl_cache.json` matching the existing file schema.)*

---

### 3. Two Rules to Follow During Your Forward-Test Batch on `dev`

1. **Stay on `dev` in Analyze/Paper Mode:** Keep `OPENALGO_MODE` in Paper/Analyze mode and keep `main` untouched until you have **3–5 clean forward-testing sessions** on `dev` verifying zero cap overshoots, locked `11:00 AM` Freeze Boxes, and clean stale-feed recoveries.
2. **Do Not Restart `equity` After `11:00 AM` Without Historical Bars:** Although WS-1 now reconstructs the `10:15–11:00` Freeze Box from historical candles if restarted after `11:00 AM` (and safely blocks entries if history is missing), launching once at `09:25 AM` via `./morning_launch.py` remains the cleanest path.
