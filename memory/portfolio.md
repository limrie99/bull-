# Portfolio

**Last updated:** 2026-12-25 09:32 ET / 8:32 AM CT (**MARKET-OPEN routine, Fri · ★ CHRISTMAS DAY — US MARKET CLOSED, full holiday · HOLIDAY STANDDOWN**). Opening-bell alarm stood down: clock gate → HOLIDAY (exit 2), `/v2/clock` is_open=false, next_open Mon 2026-12-28 09:30 ET. **NO trades / NO risk actions / NO SPY sweep / NO Telegram** (market closed; all theses intact; positions & 3 open orders unchanged since the 07:03 pre-market pull). Prior pre-market note below. The winter pre-market cron (`0 12 * * 1-5`) includes Friday and fired despite the holiday — handled as a **holiday no-trade day** (CLOCKS.md rule #3). Clock gate: `market_clock.py --slot pre-market` → **DUE** (07:03 EST; winter cron, real winter ring) **BUT** `/v2/clock` **`is_open:false`, next_open Mon 2026-12-28 09:30 ET**; `/v2/calendar` has **no 12/25 entry** → Dec 25 confirmed a full market holiday. Ran a **light single-Perplexity check** (not the full 4-agent fan-out) — equities + futures closed, zero earnings on Christmas. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (live pre-market, Alpaca `/v2/account` 07:03 ET; market closed → indicative marks):** equity **$97,317.12** · cash **$10,233.96 (10.52%)** · long_mv $87,083.16 (89.48%) · last_equity $97,317.12 (Alpaca rolled last_equity=equity on the holiday) → **day P/L $0.00 / 0.00%** (closed day). status ACTIVE, trading_blocked false. Total since $100k inception **−2.683% (−$2,682.88)**.

## SCORECARD (no official scorecard this routine — holiday, market closed)
- **TODAY:** market CLOSED (Christmas) → no daily move, no scorecard, no Telegram. The last official scorecard was Thu 12/24 (Christmas-Eve early close): book +0.594% vs SPY +0.762%.
- **WEEK:** last completed 4-day week (Fri 12/18 close $95,873.59 → Thu 12/24 close): book **+1.454%** vs **SPY +1.756%** → alpha −0.30 pt (non-beat up-tape). New trading week 12/28–01/01 begins Monday; weekly conviction buys reset to 0/3.

## Positions (3 conviction stocks + 1 index-floor sleeve) — indicative marks 07:03 ET (market closed)
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 241.89 | −3.29% | $10,643.16 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~4.0% above 232.61).** NO company news/downgrade in 48h — weakness macro/rate (10Y ~5%), thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 176.49 | +19.20% | $11,471.85 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA $205 (12/18) stands; no new action 48h. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 248.44 | +13.96% | $10,931.36 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight PT $274 (12/16) latest; no new action 48h. HOLD. |
| SPY | 73 | 749.5411 | 740.23 | −1.24% | $54,036.79 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.5% of book. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried.** **Conviction buys used this week (new week starts Mon 12/28): 0 of 3.** **Cash buffer: 10.52%** ($10,233.96 — ~$234 above the $10k cushion = <1 SPY share). Largest non-index single name PG $11,471.85 (~11.79% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.5% of book (on target).

## Today's trades
- **NO trades** (Christmas holiday — market closed, no trades possible; pre-market is research-only regardless). No buy, no sell, no hard→trailing conversion, **no SPY sweep** (market closed; cash within <1 SPY share of the $10k cushion). Astra: no proposals.

## Risk checks (PRE-MARKET 2026-12-25 — all clean; market closed)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.29% (last 241.89, ~4.0% above hard 232.61 — macro/rate), PG +19.20%, RSG +13.96%; SPY −1.24% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −3.29% it is far below the +5% convert line $262.63. PG/RSG already trailing (lasts below hwms → floors unchanged).
- **(c) Daily loss cap:** n/a — market closed, no intraday move.
- **(d) Sell signals?** NONE. All three theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-25 07:03 ET, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~4.0% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (PRE-MARKET 2026-12-25)
- **Two open slots carried. NO buy-ready name** — nothing clears 2+ verified signals AND Conviction ≥70 on a clean, non-defensive entry (no fresh data on a closed holiday tape). PANW extended (+28%, chase); ORCL 1 verified signal; NUE unverified vs 50-day; GM sub-gate (insider-sale flag). Positions held with stops — we do not flatten.
- **Events runway:** ★ Fri 12/25 CLOSED (Christmas). Next session **Mon 12/28** (full-day cadence resumes, close at 4:00 PM ET). Backdrop unchanged: 10Y ~5%, hawkish Fed (~85% Jan-27 hike priced), chip-export bill overhang (unsigned), US–China truce extended 6 months; thin post-holiday liquidity + year-end/January-effect seasonality into the new week.

## Handoff → Mon 2026-12-28 pre-market (full-day cadence resumes)
- **★ New trading week begins Monday** (12/28–01/01). Weekly conviction buys reset to 0/3.
- **★ FERG closest-to-stop** (~4.0% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ Two open conviction slots; next buy must be NON-defensive (beta ≥1.0).** No name buy-ready. Watch PANW (needs a pullback that holds) / ORCL (needs a verified 2nd signal) / NUE (verify vs 50-day) / GM (sub-gate) for a clean, non-extended entry clearing 2+ verified signals AND Conviction ≥70. Do NOT force a mediocre name.
- **★ SPY same-day sweep (standing):** cash $10,233.96 at the cushion → `none` unless a stop/trim frees cash (then sweep same session).
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered Monday.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
