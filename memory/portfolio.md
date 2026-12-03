# Portfolio

**Last updated:** 2026-12-03 16:00 ET (**MARKET-CLOSE routine**, Thu — no trades, no fills; mandatory daily scorecard). Clock gate: `market_clock.py --slot market-close --claim` → **DUE** (16:00 EST, 0.9 min after the bell, winter cron, real ring) → **CLAIMED** (owner bull); `/v2/clock` is_open=false (bell just rang; next_open 12/04 09:30 ET). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Closing scorecard: equity $98,336.08 · day +0.36% (+$357.49) · SPY +0.03% · day alpha +0.34 pp (beat the market).** No conversions at the close (FERG closed +4.2%, below its +5% line $262.63 → hard stop stands; NOC/PG/RSG already trail). No sells (all 4 theses INTACT). No buy (WMB still deferred past Fri NFP). Market closed → no SPY sweep this run.

---
**Prior update:** 2026-12-03 13:01 ET (MIDDAY, Thu — NOC hard→trailing conversion at +7.34%). See research-log 2026-12-03 / portfolio history.

## Snapshot (2026-12-03 CLOSE — official closing marks)
- **Equity:** **$98,336.08** · cash $10,495.23 (10.67%) · long_mv $87,840.85 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/02):** $97,978.59. Today **+0.3649%** (**+$357.49**) — green on the day; book finished at its intraday high.
- **SPY:** 738.845 (12/02 close) → **739.03 (12/03 close)** → today **+0.0250%** (essentially flat). Our **day alpha = +0.34 pp** — we beat the market today.
- **Week-to-date** (week 11/30–12/04, day 4 of 5): baseline Fri 11/27 close equity $97,475.95 / SPY 728.86. Equity **+0.8824%** vs SPY **+1.3953%** → **WTD alpha ≈ −0.51 pp** (still behind on the week, but narrowed from −0.73 pp at midday — we gained today while SPY was flat).
- **Daily loss cap:** day +0.36% (up). NOT in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — official closing marks
| Symbol | Shares | Avg Cost | Close | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 260.63 | +4.20% | $11,467.72 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320, Argus $285. Beta ~1.11. **+5% convert line $262.63 — ~$2.00 away at the close.** INTACT. |
| NOC | 18 | 544.37 | 585.63 | +7.58% | $10,541.34 | **10% TRAILING (GTC)** floor `529.20` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J; ~$1.6B PAC-3; Buy PT $635. Converted to trailing at midday. INTACT. |
| PG | 65 | 148.06 | 174.35 | +17.76% | $11,332.75 | **10% TRAILING (GTC)** floor `157.833` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. HOLD. |
| RSG | 44 | 218.00 | 247.20 | +13.39% | $10,876.80 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 739.36 | −2.68% | $43,622.24 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.67%** ($10,495.23 — ~$495 above the $10k cushion). Largest non-index single name FERG $11,467.72 (~11.66% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (CLOSE 2026-12-03)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +4.20%, NOC +7.58%, PG +17.76%, RSG +13.39% (from entry); SPY −2.68% (index, no stop by design).
- **(b) Any position +5%+ needing hard→trailing conversion?** FERG closed +4.20% — still below its $262.63 line → hard stop 232.61 stands. NOC/PG/RSG already trail (converted earlier). No conversion at the close.
- **(c) Daily loss cap:** not in play (day +0.36%, up).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-03 close, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **529.20**, trail 10%, GTC, resting. qty 18. (Floor ratcheted up intraday with the price from the midday 525.81.)
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.833**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered. Zero fills today.

## Strategy status (CLOSE 2026-12-03)
- **One open slot. NO clean gate-clearer bought this week.** WMB (~71 B+, 3 signals: #3 gas/LNG/data-center demand, #4 director insider buy ~$979K 11/25, #6 clean uptrend) is the lead bench idea but DEFERRED past Fri NFP (binary-macro near-veto on fresh beta; also pending live-beta sleeve check). DELL/HPE below 50-day (falling knives) → WATCH. PANW above 50-day (chase; high-multiple SaaS into the binaries) → WATCH-ONLY.
- **Events runway:** ★ Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE). Keep a high bar on fresh single-name beta.

## Handoff → Friday weekly-review + pre-market (Fri 2026-12-04)
- **Clock gate first:** pre-market `market_clock.py --slot pre-market --claim`; weekly-review `--slot weekly-review --claim` (Fri 5:00 PM ET). A close/weekly run is not due while Alpaca says the bell is far off.
- **★ Fri 12/4 is November NFP day** — the week's biggest binary print (pre-market). Re-read WMB after the print clears: if the tape is orderly and WMB still clears the gate, it's the lead candidate for the open slot (verify live beta for the sleeve cap first). No fresh single-name beta *before* the print.
- Re-verify exactly 4 open orders + SPY (59) unencumbered. FERG convert at ≥$262.63 (~$2.00 away at the close) if it crosses and holds.
- **SPY same-day sweep (standing):** if the market is open and no stop freed cash, expect `action:none` (cash ~$495 above cushion).
- **★ Carry the NOC defensive-classification flag** into the Friday weekly review (do not force-sell NOC — grandfathered).
- **WTD alpha −0.51 pp going into Friday** — the calmer, defensive-tilted book trailed SPY's week-long rally. Friday review owns the full weekly alpha reconciliation vs SPY.
