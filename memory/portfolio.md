# Portfolio

**Last updated:** 2026-12-04 16:02 ET (**MARKET-CLOSE routine**, Fri · NFP day — no trades, no fills, no conversions). Clock gate: `market_clock.py --slot market-close` → **DUE** (16:02 EST, 2 min after the 4 PM bell; winter cron `0 21`, real ring not an early summer alarm) → re-checked with `--clock-is-open false --next-close 2026-12-07T16:00` → "bell has rung, scorecard can run" → **CLAIMED** (owner market-close), claim pushed before the scorecard. `/v2/clock` **is_open=false** (bell closed 16:00 ET; next_open 12/07 09:30). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **CLOSE: equity $97,861.00 · day −0.525% (−$516.46) · SPY −1.47% · day alpha ≈ +0.95 pp (we fell less than the market — beat it today).** No conversions (FERG +3.48%, ~$3.80 below its $262.63 convert line → hard stop stands; NOC/PG/RSG already trail). No sells (all 4 theses INTACT; nothing at −7%). No buy (open-slot WMB-vs-MAR fork → today's 5 PM weekly review). Market closed → **no SPY sweep** (bell already rang).

---
**Prior update:** 2026-12-04 13:03 ET (MIDDAY, Fri — no trades; intraday equity $97,900.98, day −0.48%, SPY −1.46%, alpha +0.98). See research-log 2026-12-04.

## Snapshot (2026-12-04 MARKET CLOSE — final closing marks)
- **Equity:** **$97,861.00** · cash $10,495.23 (10.72%) · long_mv $87,365.77 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/03):** $98,377.46. Today **−0.525%** (**−$516.46**) — red on the day (slipped from +0.20% green at the open as SPY gave back most of its week-long rally).
- **SPY:** 739.03 (12/03 close) → **728.16 (12/04 close)** → today **−1.47%**. Our **day alpha ≈ +0.95 pp** — beat the market today (we fell less; ~44% is the index but the stock sleeve held up).
- **Week-to-date** (week 11/30–12/04, day 5 of 5): baseline Fri 11/27 close equity $97,475.95 / SPY 728.86. Equity **+0.40%** vs SPY **−0.10%** → **WTD alpha ≈ +0.49 pp**. The **Friday 5 PM weekly review owns the official reconciliation**; this is the close read.
- **Daily loss cap:** day −0.525% (down, but well short of −3%). NOT in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — final closing marks
| Symbol | Shares | Avg Cost | Close | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 258.83 | +3.48% | $11,388.52 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320, Argus $285. Beta ~1.11. **+5% convert line $262.63 — ~$3.80 away.** INTACT. |
| NOC | 18 | 544.37 | 586.80 | +7.79% | $10,562.40 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J; ~$1.6B PAC-3; Buy PT $635. Trailing. INTACT. ★ defensive-classification flag → weekly review. |
| PG | 65 | 148.06 | 175.88 | +18.79% | $11,432.20 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 251.30 | +15.28% | $11,057.20 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 727.55 | −4.24% | $42,925.45 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.72%** ($10,495.23 — ~$495 above the $10k cushion, within one SPY share). Largest non-index single name PG $11,432.20 (~11.68% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC under review (sleeve.py counts it defensive → effectively 3; grandfathered, flagged for weekly review). Next buy should be non-defensive.

## Risk checks (CLOSE 2026-12-04)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.48%, NOC +7.79%, PG +18.79%, RSG +15.28% (from entry); SPY −4.24% (index, no stop by design).
- **(b) Any position +5%+ needing hard→trailing conversion?** FERG +3.48% — still below its $262.63 line → hard stop 232.61 stands. NOC/PG/RSG already trail. No conversion this run.
- **(c) Daily loss cap:** not in play (day −0.525%, down but short of −3%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-04 close, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered. **Zero fills today (0 closed orders 12/04).**

## Strategy status (CLOSE 2026-12-04)
- **One open slot. NO buy this week (0/3).** Open-slot fork (WMB vs MAR) deferred to today's 5 PM weekly review. WMB (~71 B+, 3 signals) best raw conviction but beta ~0.66 defensive → sleeve-cap conflict; MAR (~70, 2 signals) non-defensive beta ~1.14, no near-term earnings → cleanest diversifier. DELL/HPE below 50-day → WATCH. PANW extended → WATCH-ONLY. AVGO uninvestable (earnings Dec 9).
- **Events runway:** Fri 12/4 November NFP is behind us. ★ Dec 9–10 FOMC (~99% priced 25bp HIKE). Keep a high bar on fresh single-name beta.

## Handoff → weekly-review (Fri 2026-12-04, 5 PM)
- **Clock gate first:** weekly-review `market_clock.py --slot weekly-review --claim` (5:00 PM ET). `/v2/clock` will be is_open=false (bell closed 16:00) — the 5 PM review runs after the bell; the close scorecard is already done (owned by this 4 PM run).
- **★ WEEKLY REVIEW OWNS (today, 5 PM):** (a) NOC defensive-classification reconciliation (do NOT force-sell — grandfathered); (b) WMB-vs-MAR open-slot / sleeve-tilt decision; (c) full WTD alpha reconciliation vs SPY (close read ~+0.49 pp).
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$3.80 away at the close.
- **NO fresh single-name beta before the weekly review resolves the slot;** Dec 9–10 FOMC keeps the bar high.
- **SPY same-day sweep (standing):** market now closed → no sweep; next window is Mon 12/07 open.
- Re-verify exactly 4 open orders + SPY (59) unencumbered each run.
