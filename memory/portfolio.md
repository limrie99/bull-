# Portfolio

**Last updated:** 2026-12-03 09:33 ET (**MARKET-OPEN routine**, Thu — no trades, market open). Clock gate: `market_clock.py --slot market-open --claim --owner market-open` → **DUE** (09:32 EST, 2.68 min after bell, winter cron, real ring) → **CLAIMED** (owner market-open); `/v2/clock` is_open=true. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. No conversions (FERG +3.09% and NOC +4.85% both below their +5% lines — NOC spiked to +5.06% on one print then settled, treated as a spike, NOT converted), no sells (all 4 theses INTACT), no buy (WMB deferred past Fri NFP — binary-macro near-veto). SPY sweep `action:none` (cash ~$495 above cushion). **★ NOC on the cusp of +5% conversion — midday converts if it reclaims ≥~$571.59.**

---
**Prior update:** 2026-12-03 07:05 ET (PRE-MARKET, Thu — no trades, market closed, research only). See research-log 2026-12-02 / portfolio history.

## Snapshot (2026-12-03 MARKET-OPEN — live intraday marks)
- **Equity:** **$97,627.48** · cash $10,495.23 (10.75%) · long_mv $87,132.25 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/02):** $97,978.59. Intraday **−0.358%** (−$351.11) — SPY-led down-tape, our calmer book down less.
- **SPY:** 738.845 (12/02 close) → ~733.3 (live) → today **−0.75%**.
- **Week-to-date** (week 11/30–12/04, day 4 of 5): baseline Fri 11/27 close equity $97,475.95 / SPY 728.86. Equity +0.155% vs SPY +0.609% → **WTD alpha ≈ −0.45 pp** (behind — SPY out-rallied our calmer book). Intraday indicative; reconcile at close.
- **Daily loss cap:** intraday −0.358%, far from −3%. NOT in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Live | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 257.86 | +3.09% | $11,345.62 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320, Argus $285. Beta ~1.11. **+5% convert line $262.63 — ~$4.77 away.** INTACT. |
| NOC | 18 | 544.37 | 570.78 | +4.85% | $10,278.00 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J; ~$1.6B PAC-3; Buy PT $635. **+5% convert line $571.59 — ~$0.80 away (spiked to +5.06% intra-run then settled).** INTACT. |
| PG | 65 | 148.06 | 173.89 | +17.44% | $11,302.53 | **10% TRAILING (GTC)** floor `157.104` (hwm 174.56) | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. HOLD. |
| RSG | 44 | 218.00 | 248.32 | +13.91% | $10,926.08 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 733.26 | −3.49% | $43,262.34 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.75%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,345.62 (~11.62% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (MARKET-OPEN 2026-12-03 — no trades)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.09%, NOC +4.85%, PG +17.44%, RSG +13.91% (from entry); SPY −3.49% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO (on a stable mark) — FERG +3.09% (line 262.63, ~$4.77 away), NOC +4.85% ($570.78 vs line 571.59, ~$0.80 away; touched 571.90/+5.06% on one print then retraced — NOT a sustained +5%, so hard stop stands). PG/RSG already trail (both VERIFIED active live). **★ NOC conversion carries to midday if it reclaims ≥~$571.59 and holds.**
- **(c) Daily loss cap:** not in play (day −0.358%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-03 market-open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, hwm 174.56, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, hwm 256.79, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-03)
- **One open slot. NO clean gate-clearer bought.** WMB (~71 B+, 3 signals: #3 gas/LNG/data-center demand, #4 director insider buy ~$979K 11/25, #6 clean uptrend) is the lead bench idea but DEFERRED past Fri NFP (binary-macro near-veto on fresh beta; also pending live-beta sleeve check). DELL/HPE below 50-day (falling knives) → WATCH. PANW above 50-day (chase; high-multiple SaaS into the binaries) → WATCH-ONLY.
- **Events runway:** ★ Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE). Keep a high bar on fresh single-name beta all week.

## Handoff → midday (Thu 2026-12-03, 1:00 PM ET)
- **Clock gate first:** `market_clock.py --slot midday --claim --owner midday`; confirm `/v2/clock` is_open=true before any order.
- Re-verify exactly 4 open orders + SPY (59) unencumbered.
- **★ NOC +5% conversion watch (TOP TASK, carries):** NOC +4.85% (~$0.80 under the $571.59 line). If it reclaims ≥~$571.59 and holds, convert the −7% hard stop (506.26 `59a67c62`) → 10% trailing (qty 18, GTC). FERG convert at ≥$262.63 (~$4.77 away).
- **SPY same-day sweep (standing):** if no stop freed cash, expect `action:none` (cash ~$495 above cushion).
- **No fresh single-name beta into Fri NFP** (WMB waits — revisit after the print; verify live beta for the sleeve cap before any buy). Higher bar into the ~99%-priced Dec hike.
- **★ Carry the NOC defensive-classification flag** into the Friday weekly review (do not force-sell NOC — grandfathered).
