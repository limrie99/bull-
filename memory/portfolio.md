# Portfolio

**Last updated:** 2026-12-22 09:33 ET (**MARKET-OPEN routine**, Tue · week 12/21–12/24 day 2 — **NO trades**: ORCL lost its clean setup into a melting semis tape pre-PCE). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, 2.86 min after the 9:30 bell; winter cron `30 14 * * 1-5`; fired 14:32 UTC — real winter ring, NOT an early summer `30 13` alarm); `/v2/clock` `is_open:true`; `--clock-is-open true` → DUE "Alpaca clock says the market is open"; `--claim --owner market-open` → **CLAIMED** (2026-12-22), pushed before any order. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (live open, ~09:33 ET):** equity **$95,914.51** · cash **$10,233.96 (10.67%)** · long_mv $85,680.55 (89.33%) · last_equity (prior close Mon 12/21) $96,065.58 → **intraday −$151.07 (−0.157%)** — well under the −3% daily loss cap, buys not blocked. status ACTIVE, trading_blocked false. Day scorecard (open snapshot): book −0.157% vs **SPY −0.57%** → **+~0.41 pt intraday alpha** (defensive sleeve shining on a down-tape); the official scorecard is owned by the close routine.

## Positions (3 conviction stocks + 1 index-floor sleeve) — LIVE marks ~09:33 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 237.99 | −4.85% | $10,471.56 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~2.3% above 232.61).** Weakness purely macro/rate/risk-off (10Y ~5%), NO company news/downgrade 24h, thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 174.35 | +17.76% | $11,332.75 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Net-constructive analyst picture (BofA $205 12/18, Jefferies Buy $196 12/17). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 245.05 | +12.41% | $10,782.20 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight PT $274 (12/16) latest. HOLD. |
| SPY | 73 | 749.5411 | 727.32 | −2.97% | $53,094.36 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.4% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried.** **Conviction buys used this week (12/21–12/24): 0 of 3.** **Cash buffer: 10.67%** ($10,233.96 — ~$234 above the $10k cushion = <1 SPY share). Largest non-index single name PG $11,332.75 (~11.82% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.4% of book.

## Today's realized trades
- **(market-open) NO trades.** ORCL re-score failed live (below 50-day, melting semis tape pre-PCE, conviction <70). No sells (all theses intact). SPY sweep `none` (cash at cushion).

## Risk checks (MARKET-OPEN 2026-12-22)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −4.85% (last 237.99, ~2.3% above hard stop 232.61), PG +17.76%, RSG +12.41%; SPY −2.97% (index-floor sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −4.85% it is far below the +5% convert line $262.63. PG/RSG already trailing (today's lasts below their hwms → floors unchanged).
- **(c) Daily loss cap:** book −0.157% intraday — NOT breached; buys allowed.
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. FERG's proximity to its stop is macro/rate, not fundamental.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-22 market-open, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~2.3% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-22)
- **Two open slots carried. NO conviction buy — ORCL setup broke live.** ORCL fell ~2.8% this morning to **$117.645**, slipping **below its 50-day (~$117.96)** → clean-uptrend signal compromised, Conviction re-scores **<70**, into a **melting semis/AI tape** (SOX −4.5%, NVDA/AMD −5%+, NQ −1.2–1.6% on the China chip-export bill) the day before PCE. WAIT — re-evaluate after Wed 12/23 PCE. Do NOT chase a falling knife. JBL still extended (PASS); GM still 1 signal (PASS).
- **SPY sweep:** `none` at open (cash within one SPY share of the cushion).
- **Events runway:** thin holiday week. Today Tue 12/22 Consumer Confidence (10:00 ET). **★ Wed 12/23 8:30 ET PCE + Q3 GDP 3rd est + durable goods = the week's pivot.** Thu 12/24 early close 1 PM ET; **Fri 12/25 market CLOSED (Christmas).** 10Y ~5%, hawkish Fed (funds 4.00–4.25%); new US chip-export bill vs China pressuring semis/AI.

## Handoff → midday (Tue 2026-12-22, 1:00 PM ET / 12:00 PM CT)
- **Clock gate first:** `market_clock.py --slot midday --wait --claim` (winter cron `0 18 * * 1-5`); verify `/v2/clock` is_open=true before any order.
- **★ ORCL re-watch** — only a candidate again if the semis/AI tape calms AND ORCL reclaims a clean hold above its 50-day (~$118) with Conviction back ≥70; otherwise wait through PCE. Do NOT chase.
- **★ FERG — closest-to-stop WATCH** (~2.3% above hard 232.61). Macro/rate weakness, thesis intact. If it breaks, LET the hard stop work — do NOT pre-empt.
- **★ SPY same-day sweep (standing):** cash at the cushion → `spy_floor.py` likely `none` unless a stop/trim frees cash. Not a weekly stock buy.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
- **★ Wed 12/23 PCE is the pivot** — a hot print pressures FERG/rate-sensitives and ORCL; a cool one could unlock a cleaner non-defensive entry.
