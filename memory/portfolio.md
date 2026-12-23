# Portfolio

**Last updated:** 2026-12-23 09:33 ET (**MARKET-OPEN routine**, Wed · week 12/21–12/24 day 3 — **★ PCE DAY; NO trades, no risk actions, no sweep**: in-line PCE, all three theses intact, no bench name cleared the gate, SPY sweep `none`). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, 2.8 min after the 9:30 AM bell; winter cron `30 14 * * 1-5`; real winter ring, NOT an early summer `30 13` alarm); `/v2/clock` `is_open:true` (next_close 12/23 16:00 ET) → market confirmed open; **CLAIMED** (2026-12-23, owner market-open). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (live open, 09:33 ET):** equity **$96,129.40** · cash **$10,233.96 (10.65%)** · long_mv $85,895.44 (89.35%) · last_equity (prior close Tue 12/22) $95,967.36 → **day +$162.04 (+0.169%)** — well under the −3% daily loss cap, buys not blocked. status ACTIVE, trading_blocked false. **★ PCE (8:30 ET): core +0.2% m/m (IN-LINE, not hot), +3.4% y/y; headline +0.1% m/m / +3.8% y/y** — a benign/relief print, not the hot number that would break FERG.

## Positions (3 conviction stocks + 1 index-floor sleeve) — OPEN marks 09:33 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 237.73 | −4.95% | $10,460.12 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~2.2% above 232.61).** Weakness purely macro/rate/risk-off (10Y ~5%), NO company news/downgrade, thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 175.32 | +18.41% | $11,395.80 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Net-constructive analyst picture (BofA $205 12/18). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 246.63 | +13.13% | $10,851.72 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight PT $274 (12/16) latest. HOLD. |
| SPY | 73 | 749.5411 | 728.62 | −2.79% | $53,189.26 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.3% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried.** **Conviction buys used this week (12/21–12/24): 0 of 3.** **Cash buffer: 10.65%** ($10,233.96 — ~$234 above the $10k cushion = <1 SPY share). Largest non-index single name PG $11,395.80 (~11.85% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.3% of book (spy_floor target 55.57% — on target).

## Today's trades
- **(open) NO trades.** No stock buy — no bench name cleared 2+ verified signals AND Conviction ≥70. **GM** (lead watch) got NO fresh hard 2nd signal; instead CFO Paul Jacobson **SOLD 75,000 sh on Dec 21** (insider SELLING, a Sentiment negative) + Dec-18 soft-guidance overhang unresolved → stays ~62–66, BELOW gate. Defense subcontract (Dec 22) + Google Cloud OnStar (Dec 22–23) are soft color, not hard signals. ORCL/JBL/WFC/C below gate (technicals/chase). No sells (all theses intact). No hard→trailing conversion (FERG the only hard-stop name, at −4.95%, far below +5% line $262.63). SPY sweep `none` (`spy_floor.py` action:none — cash within one SPY share of the $10k cushion).

## Risk checks (MARKET-OPEN 2026-12-23)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −4.95% (last 237.73, ~2.2% above hard stop 232.61), PG +18.41%, RSG +13.13%; SPY −2.79% (index-floor sleeve, no stop by design — EXEMPT). In-line PCE = mild relief, no hot-print break.
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −4.95% it is far below the +5% convert line $262.63. PG/RSG already trailing (lasts below their hwms → floors unchanged).
- **(c) Daily loss cap:** book +0.169% on the day — NOT breached; buys allowed (none placed).
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. FERG's proximity to its stop is macro/rate, not fundamental.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-23 open, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~2.2% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-23)
- **Two open slots carried. NO conviction buy** — no name cleared 2+ signals AND Conviction ≥70. GM's "fresh signal" turned out to be insider SELLING (CFO −75k sh 12/21) + unresolved soft guidance → score stays below gate; disciplined pass. ORCL still only #1 (no verified 2nd signal, no 30-day catalyst); JBL +14% chase; WFC/C below 50-day. Positions held overnight with stops — we do not flatten the book at the open.
- **SPY sweep:** `none` (cash within one SPY share of the cushion; spy_target 55.57% ≈ 55.3% held).
- **Events runway:** **★ PCE in-line this morning (benign).** Thu 12/24 early close 1 PM ET; **Fri 12/25 market CLOSED (Christmas).** 10Y ~5%, hawkish Fed (funds 4.00–4.25%); new US chip-export bill (Export Controls Modernization Act, House 331–0 Dec 21, awaiting signature) still pressuring semis/AI.

## Handoff → midday (Wed 2026-12-23, 12:00 PM CT / 1:00 PM ET)
- **Clock gate first:** `market_clock.py --slot midday` (winter cron `0 18 * * 1-5`); confirm `/v2/clock` is_open=true before any action.
- **★ FERG closest-to-stop watch** (~2.2% above hard 232.61) — macro/rate, thesis intact. PCE came in-line (relief), so less stop pressure than a hot print, but watch it. If it breaks, LET the hard stop work; do NOT pre-empt.
- **★ Two open conviction slots** — GM is a WATCH only (needs a verified 2nd HARD signal to clear ≥70; the Dec-21 CFO sale + soft-guidance overhang keep it capped). ORCL needs a confirmed 50-day reclaim/hold + fresh 2nd signal; JBL needs a pullback toward ~$275–285; WFC/C need 50-day reclaims. Do NOT force a mediocre name into a thin holiday tape.
- **★ SPY same-day sweep (standing):** cash at the cushion → `spy_floor.py` likely `none` unless a stop/trim frees cash above the cushion. Not a weekly stock buy.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
