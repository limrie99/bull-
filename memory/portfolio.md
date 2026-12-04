# Portfolio

**Last updated:** 2026-12-04 09:33 ET (**MARKET-OPEN routine**, Fri · NFP day — no trades, no fills). Clock gate: `market_clock.py --slot market-open --claim` → **DUE** (09:32 EST, 2.6 min after the bell, winter cron, real ring) → **CLAIMED** (owner bull); claim pushed `HEAD:main` before any order. `/v2/clock` is_open=true (next_close 16:00 ET). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Intraday: equity $98,575.51 · day +0.20% (+$198.05) · SPY −0.44% · day alpha ≈ +0.64 pp (beating the market this morning).** No conversions (FERG +3.78%, ~$3.07 below its $262.63 convert line → hard stop stands; NOC/PG/RSG already trail). No sells (all 4 theses INTACT). No buy (WMB-vs-MAR open-slot fork deferred to today's 5 PM weekly review; no fresh beta post-NFP). SPY sweep → action:none (cash ~$495 above cushion).

---
**Prior update:** 2026-12-03 16:00 ET (MARKET-CLOSE, Thu — no trades; closing scorecard equity $98,336.08, day +0.36%, SPY +0.03%, alpha +0.34). See research-log 2026-12-03 / portfolio history.

## Snapshot (2026-12-04 MARKET-OPEN — live intraday marks)
- **Equity:** **$98,575.51** · cash $10,495.23 (10.65%) · long_mv $88,080.28 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/03):** $98,377.46. Today **+0.2013%** (**+$198.05**) — green on the day.
- **SPY:** 739.03 (12/03 close) → **735.77 (live)** → today **−0.44%**. Our **day alpha ≈ +0.64 pp** — beating the market this morning (SPY giving back part of its week-long rally).
- **Week-to-date** (week 11/30–12/04, day 5 of 5): baseline Fri 11/27 close equity $97,475.95 / SPY 728.86. Equity **+1.13%** vs SPY **+0.95%** → **WTD alpha ≈ +0.18 pp** (flipped positive from −0.51 pp at pre-market; intraday + noisy — the Friday 5 PM weekly review owns the official reconciliation).
- **Daily loss cap:** day +0.20% (up). NOT in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live intraday marks
| Symbol | Shares | Avg Cost | Live | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 259.56 | +3.78% | $11,420.86 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320, Argus $285. Beta ~1.11. **+5% convert line $262.63 — ~$3.07 away.** INTACT. |
| NOC | 18 | 544.37 | 592.77 | +8.89% | $10,669.95 | **10% TRAILING (GTC)** floor `535.65` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J; ~$1.6B PAC-3; Buy PT $635. Trailing (floor ratcheted up intraday). INTACT. ★ defensive-classification flag → weekly review. |
| PG | 65 | 148.06 | 177.72 | +20.03% | $11,551.80 | **10% TRAILING (GTC)** floor `160.137` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 251.01 | +15.14% | $11,044.44 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 735.77 | −3.16% | $43,410.72 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.65%** ($10,495.23 — ~$495 above the $10k cushion). Largest non-index single name PG $11,551.80 (~11.72% of equity — well under the 20% cap). **Defensive count: 2 of 4** per prior notes (PG, RSG) — NOC classification under review (sleeve.py counts it defensive → effectively 3; grandfathered, flagged for weekly review). Next buy should be non-defensive.

## Risk checks (MARKET-OPEN 2026-12-04)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.78%, NOC +8.89%, PG +20.03%, RSG +15.14% (from entry); SPY −3.16% (index, no stop by design).
- **(b) Any position +5%+ needing hard→trailing conversion?** FERG +3.78% — still below its $262.63 line → hard stop 232.61 stands. NOC/PG/RSG already trail. No conversion this run.
- **(c) Daily loss cap:** not in play (day +0.20%, up).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-04 open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **535.65**, trail 10%, GTC, resting. qty 18. (Floor ratcheted up intraday with the price.)
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.137**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered. Zero fills this run.

## Strategy status (MARKET-OPEN 2026-12-04)
- **One open slot. NO clean gate-clearer bought this week.** Open-slot fork (WMB vs MAR) deferred to today's 5 PM weekly review by the pre-market plan. WMB (~71 B+, 3 signals) best raw conviction but beta ~0.66 defensive → sleeve-cap conflict; MAR (~70, 2 signals) non-defensive beta ~1.14, no near-term earnings → cleanest diversifier. DELL/HPE below 50-day (falling knives) → WATCH. PANW extended (chase) → WATCH-ONLY. AVGO uninvestable (earnings Dec 9).
- **Events runway:** Fri 12/4 November NFP printed pre-open (confirm live at midday). ★ Dec 9–10 FOMC (~99% priced 25bp HIKE). Keep a high bar on fresh single-name beta.

## Handoff → midday + weekly-review (Fri 2026-12-04)
- **Clock gate first:** midday `market_clock.py --slot midday --claim` (1:00 PM ET); weekly-review `--slot weekly-review --claim` (5:00 PM ET). Confirm `/v2/clock` is_open before any order.
- **★ WEEKLY REVIEW OWNS (today, 5 PM):** (a) NOC defensive-classification reconciliation (do NOT force-sell — grandfathered); (b) WMB-vs-MAR open-slot / sleeve-tilt decision; (c) full WTD alpha reconciliation vs SPY (flipped ~+0.18 pp at the open from −0.51 at pre-market — verify at close).
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$3.07 away at the open.
- **NO fresh single-name beta before the weekly review resolves the slot;** Dec 9–10 FOMC keeps the bar high.
- **SPY same-day sweep (standing):** if the market is open and no stop freed cash, expect `action:none` (cash ~$495 above cushion).
- Re-verify exactly 4 open orders + SPY (59) unencumbered each run.
