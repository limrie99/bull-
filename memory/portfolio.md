# Portfolio

**Last updated:** 2026-12-22 16:02 ET (**MARKET-CLOSE routine**, Tue · week 12/21–12/24 day 2 — **NO trades, no risk actions, no sweep**: steady hold, all three theses intact; book out-defended a down-tape for +0.31pt alpha). Clock gate: `market_clock.py --slot market-close --wait` → **DUE** (16:01 EST, 1.95 min after the 4:00 PM bell; winter cron `0 21 * * 1-5`; fired 21:01 UTC — real winter ring, NOT an early summer `0 20` alarm); `/v2/clock` `is_open:false` (next_open 12/23 09:30 ET) → bell rung, re-ran `--clock-is-open false` → scorecard can run; **CLAIMED** (2026-12-22, pushed before the scorecard). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (closing, 16:02 ET):** equity **$95,979.04** · cash **$10,233.96 (10.66%)** · long_mv $85,745.08 (89.34%) · last_equity (prior close Mon 12/21) $96,065.58 → **day −$86.54 (−0.090%)** — well under the −3% daily loss cap, buys not blocked. status ACTIVE, trading_blocked false. **Day scorecard (official close):** book **−0.090%** vs **SPY −0.401%** (728.62 vs prior close 731.55) → **+0.31pt day-alpha** (defensive sleeve out-defending a down tape). **WTD (day 2, base Fri 12/18 close $95,873.59):** book **+0.110%** · SPY **+0.180%** · **WTD alpha −0.070pt** (lagged −0.34 Mon up-day, beat +0.31 Tue down-day → essentially even).

## Positions (3 conviction stocks + 1 index-floor sleeve) — CLOSING marks 16:02 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 237.61 | −5.00% | $10,454.84 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~2.15% above 232.61).** Weakness purely macro/rate/risk-off (10Y ~5%), NO company news/downgrade today, thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 173.94 | +17.48% | $11,306.10 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Net-constructive analyst picture (BofA $205 12/18, Jefferies Buy $196 12/17). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 244.94 | +12.36% | $10,777.36 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight PT $274 (12/16) latest. HOLD. |
| SPY | 73 | 749.5411 | 728.86 | −2.76% | $53,206.78 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.4% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried.** **Conviction buys used this week (12/21–12/24): 0 of 3.** **Cash buffer: 10.66%** ($10,233.96 — ~$234 above the $10k cushion = <1 SPY share). Largest non-index single name PG $11,306.10 (~11.78% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.4% of book.

## Today's realized trades
- **(close) NO trades.** Closed-orders after 2026-12-22T00:00Z = **0**. No sells (all theses intact). No hard→trailing conversion needed (only FERG carries a hard stop, at −5.00%, far from the +5% convert line $262.63). SPY sweep `none` — bell already rung (`is_open:false`) and cash within one SPY share of the $10k cushion; standing action handed to the Wed open.

## Risk checks (MARKET-CLOSE 2026-12-22)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −5.00% (last 237.61, ~2.15% above hard stop 232.61), PG +17.48%, RSG +12.36%; SPY −2.76% (index-floor sleeve, no stop by design — EXEMPT). No mandatory news check triggered by a −7% breach; a voluntary FERG news pass found nothing company-specific (thesis intact, weakness macro/rate).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −5.00% it is far below the +5% convert line $262.63. PG/RSG already trailing (today's lasts below their hwms → floors unchanged).
- **(c) Daily loss cap:** book −0.090% on the day — NOT breached; buys allowed (none placed).
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. FERG's proximity to its stop is macro/rate, not fundamental.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-22 close, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~2.15% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MARKET-CLOSE 2026-12-22)
- **Two open slots carried. NO conviction buy all day** — no name cleared 2+ signals AND Conviction ≥70. ORCL setup stayed broken (below its 50-day into a melting semis tape pre-PCE) → WAIT through Wed PCE; JBL extended (PASS); GM still 1 signal + Dec-18 soft-guidance flag (PASS). Positions held overnight with stops — we do not flatten the book at the close.
- **SPY sweep:** `none` all day (cash within one SPY share of the cushion; bell rung at the close).
- **Events runway:** thin holiday week. **★ Wed 12/23 8:30 ET PCE + Q3 GDP 3rd est + durable goods = the week's pivot.** Thu 12/24 early close 1 PM ET; **Fri 12/25 market CLOSED (Christmas).** 10Y ~5%, hawkish Fed (funds 4.00–4.25%); new US chip-export bill vs China pressuring semis/AI.

## Handoff → pre-market (Wed 2026-12-23, 6:00 AM CT / 7:00 AM ET)
- **Clock gate first:** `market_clock.py --slot pre-market` (winter cron `0 12 * * 1-5`); `/v2/clock` should be is_open=false pre-bell.
- **★ Wed 12/23 is PCE day — the week's macro pivot.** Read the 8:30 ET print (PCE + Q3 GDP 3rd est + durables) BEFORE sizing any entry. Thu 12/24 early close 1 PM ET; Fri 12/25 CLOSED.
- **★ FERG closest-to-stop watch** (~2.15% above hard 232.61) — macro/rate weakness, thesis intact. If it breaks on a hot PCE, LET the hard stop work; do NOT pre-empt.
- **★ Two open conviction slots** — hunt a NON-defensive (beta ≥1.0) name clearing 2+ verified signals AND Conviction ≥70 on a clean entry. ORCL re-opens only on a 50-day reclaim after a cool PCE; GM needs a verified 2nd signal; JBL needs a pullback toward its 50d.
- **★ SPY same-day sweep (standing):** cash at the cushion → `spy_floor.py` likely `none` unless a stop/trim frees cash. Not a weekly stock buy.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
