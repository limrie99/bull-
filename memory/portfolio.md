# Portfolio

**Last updated:** 2026-12-04 13:03 ET (**MIDDAY routine**, Fri · NFP day — no trades, no fills, no conversions). Clock gate: `market_clock.py --slot midday --claim` → **DUE** (13:03 EST, 3 min after the 1 PM window) → **CLAIMED** (owner bull). `/v2/clock` is_open=true (next_close 16:00 ET). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Intraday: equity $97,900.98 · day −0.48% (−$476.48) · SPY −1.46% · day alpha ≈ +0.98 pp (falling less than the market — beating it today).** No conversions (FERG +3.56%, ~$3.61 below its $262.63 convert line → hard stop stands; NOC/PG/RSG already trail). No sells (all 4 theses INTACT; nothing at −7%). No buy (WMB-vs-MAR open-slot fork deferred to today's 5 PM weekly review; no fresh beta post-NFP, Dec 9–10 FOMC). SPY sweep → action:none (cash ~$495 above cushion, within one SPY share).

---
**Prior update:** 2026-12-04 09:33 ET (MARKET-OPEN, Fri — no trades; intraday equity $98,575.51, day +0.20%, SPY −0.44%, alpha +0.64). See research-log 2026-12-04 / portfolio history.

## Snapshot (2026-12-04 MIDDAY — live intraday marks)
- **Equity:** **$97,900.98** · cash $10,495.23 (10.72%) · long_mv $87,405.75 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/03):** $98,377.46. Today **−0.484%** (**−$476.48**) — red on the day (slipped from +0.20% green at the open as SPY gave back more of its week-long rally).
- **SPY:** 739.03 (12/03 close) → **728.41 (live)** → today **−1.46%**. Our **day alpha ≈ +0.98 pp** — beating the market this afternoon (we fall less because ~44% is the index but the stock sleeve is holding up).
- **Week-to-date** (week 11/30–12/04, day 5 of 5): baseline Fri 11/27 close equity $97,475.95 / SPY 728.86. Equity **+0.44%** vs SPY **−0.06%** → **WTD alpha ≈ +0.50 pp** (improved from +0.18 pp at the open; intraday + noisy — the Friday 5 PM weekly review owns the official reconciliation).
- **Daily loss cap:** day −0.48% (down, but well short of −3%). NOT in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live intraday marks
| Symbol | Shares | Avg Cost | Live | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 259.02 | +3.56% | $11,396.88 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320, Argus $285. Beta ~1.11. **+5% convert line $262.63 — ~$3.61 away.** INTACT. |
| NOC | 18 | 544.37 | 584.88 | +7.44% | $10,527.85 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J; ~$1.6B PAC-3; Buy PT $635. Trailing (floor ratcheted up intraday). INTACT. ★ defensive-classification flag → weekly review. |
| PG | 65 | 148.06 | 176.39 | +19.13% | $11,465.35 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 250.73 | +15.01% | $11,032.00 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 728.41 | −4.12% | $42,976.19 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.72%** ($10,495.23 — ~$495 above the $10k cushion, within one SPY share → no sweep). Largest non-index single name PG $11,465.35 (~11.71% of equity — well under the 20% cap). **Defensive count: 2 of 4** per prior notes (PG, RSG) — NOC classification under review (sleeve.py counts it defensive → effectively 3; grandfathered, flagged for weekly review). Next buy should be non-defensive.

## Risk checks (MIDDAY 2026-12-04)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.56%, NOC +7.44%, PG +19.13%, RSG +15.01% (from entry); SPY −4.12% (index, no stop by design).
- **(b) Any position +5%+ needing hard→trailing conversion?** FERG +3.56% — still below its $262.63 line → hard stop 232.61 stands. NOC/PG/RSG already trail. No conversion this run.
- **(c) Daily loss cap:** not in play (day −0.48%, down but short of −3%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-04 midday, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18. (Floor ratcheted up intraday with the price.)
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65. (Floor ratcheted up intraday.)
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered. Zero fills this run.

## Strategy status (MIDDAY 2026-12-04)
- **One open slot. NO clean gate-clearer bought this week.** Open-slot fork (WMB vs MAR) deferred to today's 5 PM weekly review by the pre-market plan. WMB (~71 B+, 3 signals) best raw conviction but beta ~0.66 defensive → sleeve-cap conflict; MAR (~70, 2 signals) non-defensive beta ~1.14, no near-term earnings → cleanest diversifier. DELL/HPE below 50-day (falling knives) → WATCH. PANW extended (chase) → WATCH-ONLY. AVGO uninvestable (earnings Dec 9).
- **Events runway:** Fri 12/4 November NFP printed pre-open. ★ Dec 9–10 FOMC (~99% priced 25bp HIKE). Keep a high bar on fresh single-name beta.

## Handoff → weekly-review (Fri 2026-12-04, 5 PM)
- **Clock gate first:** weekly-review `market_clock.py --slot weekly-review --claim` (5:00 PM ET). Confirm `/v2/clock` is_open at that time (close is 16:00 ET, so the 5 PM review runs after the bell — close scorecard is owned by the market-close run at 4 PM).
- **★ WEEKLY REVIEW OWNS (today, 5 PM):** (a) NOC defensive-classification reconciliation (do NOT force-sell — grandfathered); (b) WMB-vs-MAR open-slot / sleeve-tilt decision; (c) full WTD alpha reconciliation vs SPY (improved to ~+0.50 pp at midday from +0.18 at the open; verify at close).
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$3.61 away at midday.
- **NO fresh single-name beta before the weekly review resolves the slot;** Dec 9–10 FOMC keeps the bar high.
- **SPY same-day sweep (standing):** if the market is open and no stop freed cash, expect `action:none` (cash ~$495 above cushion, within one SPY share).
- Re-verify exactly 4 open orders + SPY (59) unencumbered each run.
