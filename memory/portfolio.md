# Portfolio

**Last updated:** 2026-12-22 13:03 ET (**MIDDAY routine**, Tue · week 12/21–12/24 day 2 — **NO trades, no risk actions, no sweep**: steady hold, all three theses intact). Clock gate: `market_clock.py --slot midday --wait --claim --owner midday` → **DUE** (13:03 EST, 3.0 min after the 1:00 PM slot bell; winter cron `0 18 * * 1-5`; fired 18:03 UTC — real winter ring, NOT an early summer `0 17` alarm) and **CLAIMED** (2026-12-22, pushed before any order). `/v2/clock` `is_open:true` (next_close 16:00 ET). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (live, ~13:03 ET):** equity **$95,850.59** · cash **$10,233.96 (10.68%)** · long_mv $85,616.63 (89.32%) · last_equity (prior close Mon 12/21) $96,065.58 → **intraday −$214.99 (−0.224%)** — well under the −3% daily loss cap, buys not blocked. status ACTIVE, trading_blocked false. Day scorecard (midday snapshot): book −0.224% vs **SPY −0.73%** (726.23 vs prev close 731.55) → **+~0.51 pt intraday alpha** (defensive sleeve shining on a down-tape); the official scorecard is owned by the close routine.

## Positions (3 conviction stocks + 1 index-floor sleeve) — LIVE marks ~13:03 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 237.67 | −4.98% | $10,457.48 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~2.1% above 232.61).** Weakness purely macro/rate/risk-off (10Y ~5%), NO company news/downgrade, thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 174.48 | +17.84% | $11,341.20 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Net-constructive analyst picture (BofA $205 12/18, Jefferies Buy $196 12/17). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 245.46 | +12.60% | $10,800.24 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight PT $274 (12/16) latest. HOLD. |
| SPY | 73 | 749.5411 | 726.30 | −3.10% | $53,019.94 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.3% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried.** **Conviction buys used this week (12/21–12/24): 0 of 3.** **Cash buffer: 10.68%** ($10,233.96 — ~$234 above the $10k cushion = <1 SPY share). Largest non-index single name PG $11,341.20 (~11.83% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.3% of book.

## Today's realized trades
- **(midday) NO trades.** No sells (all theses intact). No hard→trailing conversion needed (only FERG carries a hard stop, at −4.98%, far from the +5% convert line). SPY sweep `none` (cash within one SPY share of the $10k cushion; `spy_floor.py` → action `none`, spy_target $53,251.67).

## Risk checks (MIDDAY 2026-12-22)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −4.98% (last 237.67, ~2.1% above hard stop 232.61), PG +17.84%, RSG +12.60%; SPY −3.10% (index-floor sleeve, no stop by design — EXEMPT). No mandatory 4-hour news check triggered (nothing at −7%).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −4.98% it is far below the +5% convert line $262.63. PG/RSG already trailing (today's lasts below their hwms → floors unchanged).
- **(c) Daily loss cap:** book −0.224% intraday — NOT breached; buys allowed (none placed).
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. FERG's proximity to its stop is macro/rate, not fundamental.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-22 midday, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~2.1% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-22)
- **Two open slots carried. NO conviction buy — midday is manage-what's-on, not originate.** No high-conviction breaking catalyst appeared; ORCL setup stays broken (slipped below its 50-day at the open into a melting semis tape pre-PCE, Conviction <70) → WAIT through Wed PCE. Do NOT chase a falling knife. JBL still extended (PASS); GM still 1 signal (PASS).
- **SPY sweep:** `none` at midday (cash within one SPY share of the cushion).
- **Events runway:** thin holiday week. Today Tue 12/22 Consumer Confidence (10:00 ET, already out). **★ Wed 12/23 8:30 ET PCE + Q3 GDP 3rd est + durable goods = the week's pivot.** Thu 12/24 early close 1 PM ET; **Fri 12/25 market CLOSED (Christmas).** 10Y ~5%, hawkish Fed (funds 4.00–4.25%); new US chip-export bill vs China pressuring semis/AI.

## Handoff → market-close (Tue 2026-12-22, 4:00 PM ET / 3:00 PM CT)
- **Clock gate first:** `market_clock.py --slot market-close --wait --claim` (winter cron `0 21 * * 1-5`); a close is NOT the close while `/v2/clock` says the bell is >20 min away. **The daily plain-English scorecard vs SPY is MANDATORY and pushes to Telegram — never skipped**, trade or no trade.
- **★ Scorecard:** compute book day % vs SPY day % (midday mark: book −0.224% vs SPY −0.73% → +~0.51 pt alpha; re-verify at the close). Defensive sleeve out-defending a down-tape.
- **★ FERG — closest-to-stop WATCH** (~2.1% above hard 232.61). Macro/rate weakness, thesis intact. If it breaks into the close, LET the hard stop work — do NOT pre-empt.
- **★ SPY same-day sweep (standing):** cash at the cushion → `spy_floor.py` likely `none` unless a stop/trim frees cash. Not a weekly stock buy.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
- **★ Wed 12/23 PCE is the pivot** — a hot print pressures FERG/rate-sensitives and ORCL; a cool one could unlock a cleaner non-defensive entry for an open slot.
