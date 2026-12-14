# Portfolio

**Last updated:** 2026-12-14 09:33 ET (**MARKET-OPEN routine**, Mon · week 12/14–12/18 day 1 — **NO TRADES**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, 2.98 min after the 9:30 bell; winter cron `30 14`, real ring — NOT an early summer `30 13` alarm), `wait_seconds`=0; `--claim --owner market-open` → **CLAIMED** (2026-12-14). `/v2/clock` **is_open=true** (next_close 16:00 ET) → genuine open. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Tape opened GREEN (SPY +0.41%) — the Asian-chip risk-off did NOT carry into the US cash open, removing the "melting open" veto.** **GE (lead buy candidate) NOT BOUGHT:** down −1.97% near session lows on a green tape after a fresh Dec 13 GE9X/777X engine setback headline = weakness on bad news, not confirmed strength → WATCH, re-check midday (keep the slot). No sells, no conversion, no SPY sweep (action:none). Positions UNCHANGED.

**OPEN SCORECARD (intraday, ~09:33 ET) — equity $95,497.75 · day +$150.51 / +0.16% (vs Fri 12/11 official close $95,347.24) · SPY day +0.41% · ALPHA today ≈ −0.25 pp (defensive tilt lags on a green up-day; FERG red).** Loss cap NOT in play. Today's orders: **0**.

**Account (live open, 09:33 ET):** equity **$95,497.75** · cash $10,495.23 (10.99%) · long_mv $85,002.52 (89.01%) · last_equity (thin after-hrs mark) $95,331.22; official Fri close of record $95,347.24 → **day +$150.51 / +0.16%**. status ACTIVE, trading_blocked false. (buying_power $279,987.96 is a margin figure — book does not borrow.)

## Positions (4 conviction stocks + 1 index-floor sleeve) — live OPEN marks
| Symbol | Shares | Avg Cost | Last | P/L % | Day % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 247.84 | −0.91% | −0.19% | $10,905.18 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; consensus PT ~$296. Beta ~1.11. Slowly recovering from the unexplained Thu 12/10 slide; still ~−0.9% under entry. **+5% convert line $262.63 — ~6.0% away.** sev-2 WATCH, INTACT. |
| NOC | 18 | 544.37 | 568.59 | +4.45% | +0.02% | $10,234.62 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; fresh ~$245M awards ~12/14 incl. $141M sole-source B-2 tailpipe repair, on top of the 12/10–11 flow. STRENGTHENING. Trailing (converted 12/03). ★ defensive-classification flag. |
| PG | 65 | 148.06 | 173.46 | +17.15% | +0.23% | $11,274.58 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; TD Cowen Buy $193 (12/11) on top of RBC Buy $195 (12/8). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 245.58 | +12.65% | −0.09% | $10,805.52 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy $275 (12/11), Wells Fargo Buy $270 (12/13), Stifel $274 (12/8); Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 708.14 | −6.79% | +0.40% | $41,780.26 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.7% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot (carried).** **Conviction buys used this week (12/14–12/18): 0 of 3.** **Cash buffer: 10.99%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share). Largest non-index single name PG $11,274.58 (~11.81% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive (beta ≥1.0); GE (beta 1.36) fits the profile but failed the clean-entry test today.

## Performance (OPEN 2026-12-14, intraday)
- **Day:** equity $95,497.75 vs Fri 12/11 official close $95,347.24 → **+$150.51 / +0.16%**.
- **SPY day:** last 708.22 vs Fri close 705.35 → **+0.41%**. **Alpha today ≈ −0.25 pp** (slight intraday lag — defensive tilt costs us on a green up-day; FERG red).
- Close routine owns the official day/WTD reconciliation vs SPY.

## Risk checks (OPEN 2026-12-14)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −0.91%, NOC +4.45%, PG +17.15%, RSG +12.65% (from entry); SPY −6.79% (index-floor sleeve, no stop by design — EXEMPT from the −7% rule, conviction-stocks-only).
- **(b) Any position +5%+ needing hard→trailing conversion?** Only FERG carries a hard stop; at −0.91% ($247.84) it is far below the +5% convert line $262.63 → hard stop 232.61 stands. NOC +4.45% already on a 10% trailing stop. No conversion today.
- **(c) Daily loss cap:** not triggered (day +0.16%, well inside the −3% line).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-14 at open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (OPEN 2026-12-14)
- **One open slot. NO buy (0/3 this week) — carried.** GE Aerospace is the lead non-defensive candidate (beta 1.36, Conviction ~70–72, signals #1/#3/#4, earnings Jan 21 clear, insider sale routine 10b5-1) BUT failed the clean-entry test: −1.97% near session lows on a green tape after a fresh Dec 13 GE9X/777X engine-fix setback. Chasing weakness into a bad headline = knife-catch → WATCH, re-check midday; actionable only on confirmed strength (reclaim ~$343+ and hold), size ≤15% for the GE9X caveat.
- **SPY same-day sweep:** `spy_floor.py` → **action:none** (cash within one SPY share of the $10k cushion). No sweep.
- **Events runway:** Mon 12/14 no tier-1 US data (tape on overseas risk-off + AI headlines). ★ Tue 12/15 PPI (Nov) 8:30 ET · Wed 12/16 Retail Sales (Nov) 8:30 ET (key consumer read) · Thu 12/17 jobless claims. AI-capex financing scare (Nscale) STABILIZED not resolved — avoid adding AI-levered beta until financing closes. Fed funds 4.00–4.25% (chair Warsh).

## Handoff → midday (2026-12-14, 1:00 PM ET)
- **Clock gate first:** `market_clock.py --slot midday --wait` then `/v2/clock` is_open check. Trade only if due + open.
- **★ GE — re-check live (top task).** Did it stabilize/reclaim (~$343+) or keep sliding on the GE9X headline? Actionable only on confirmed strength at a clean price; size ≤15% (GE9X caveat); next buy must be non-defensive (GE beta 1.36 qualifies). If it keeps sliding, waiting was correct — hold the slot.
- **★ FERG +5% conversion (standing TOP TASK):** ~6.0% away ($247.84 vs $262.63). Only if FERG reclaims **≥$262.63** and holds → cancel −7% hard stop (232.61, `ea91d0f9`) → place 10% trailing (qty 44, GTC). Also watch for any delayed cause of the Thu 12/10 slide (sev-2 watch) and whether it reclaims entry $250.12.
- **SPY same-day sweep (standing):** re-run `spy_floor.py` at midday; sweep idle cash above the ~$10k cushion the same session. Cash at the cushion now → likely no sweep unless a stop frees cash.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered. Trailing floors ratchet up on new highs — re-read live.
- **Daily loss cap:** blocks all new buys (incl. the SPY sweep) if the book turns down >3% intraday.
