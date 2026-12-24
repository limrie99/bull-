# Portfolio

**Last updated:** 2026-12-24 16:02 ET / 3:02 PM CT (**MARKET-CLOSE routine, 4 PM slot — formal close reconciliation**, Thu · ★ **CHRISTMAS EVE: the 1 PM ET early close is DONE; market has been CLOSED ~3 hrs**). Today's **mandatory daily + 4-day-week scorecard + Telegram were already delivered at the true 1 PM close by the MIDDAY-AS-CLOSE run** (per the market-open handoff) — this 4 PM slot reconciles the final Alpaca marks and formally closes the day; **no second Telegram** (daily push already sent — not skipping, not duplicating). **NO trades / NO risk actions / NO SPY sweep** (market closed; all theses intact). Clock gate: `market_clock.py --slot market-close --wait` → **DUE** (16:02 EST; winter cron `0 21 * * 1-5`; real winter ring), `/v2/clock` **`is_open:false`, next_open Mon 12/28 09:30 ET**; re-run with `--clock-is-open false` → "bell has rung … scorecard can run"; **slot CLAIMED + pushed** (owner market-close) before writing. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (final close marks, Alpaca `/v2/account` 16:02 ET):** equity **$97,267.48** · cash **$10,233.96 (10.52%)** · long_mv $87,033.52 (89.48%) · last_equity (Wed 12/23 close) $96,693.41 → **day +$574.07 / +0.594%** (well under the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−2.733% (−$2,732.52)**.
> Reconciliation note: the midday-as-close scorecard caught equity at **$97,301.79** (+0.629%); the final Alpaca mark is **$97,267.48** (+0.594%). The ~$34 difference is the post-close SPY mark settling from 740.08 to 739.55 (73 sh × ~$0.53) — pure mark drift on a closed tape, not a real move. Both are correct snapshots a few hours apart; this is the official end-of-day number.

## SCORECARD (official close — delivered to Lauren at the 1 PM ET close; reconciled here)
- **TODAY:** book **+0.594%** (+$574.07) vs **SPY +0.762%** (734.48 → 740.08 close) → **alpha −0.17 pt** (lagged a green up-day; defensive sleeve + 10% cash underparticipation — the designed-in cost).
- **4-DAY WEEK (Fri 12/18 close $95,873.59 → Thu 12/24 close; SPY 727.31 → 740.08):** book **+1.454%** (+$1,393.89) vs **SPY +1.756%** → **week alpha −0.30 pt (NON-BEAT)**. Real dollar gain on an up-tape, lagged the index's pace. Fri 12/25 CLOSED → no weekly-review this week; this Thu close carries week-to-date.

## Positions (3 conviction stocks + 1 index-floor sleeve) — final close marks 16:02 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 241.89 | −3.29% | $10,643.16 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~4.0% above 232.61).** NO company news/downgrade in 48h — weakness macro/rate (10Y ~5%), thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 176.49 | +19.20% | $11,471.85 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA $205 (12/18) stands; no new action 48h. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 248.44 | +13.96% | $10,931.36 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight PT $274 (12/16) latest; no new action 48h. HOLD. |
| SPY | 73 | 749.5411 | 739.55 | −1.33% | $53,987.15 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.50% of book. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried.** **Conviction buys used this week (12/21–12/24): 0 of 3.** **Cash buffer: 10.52%** ($10,233.96 — ~$234 above the $10k cushion = <1 SPY share). Largest non-index single name PG $11,471.85 (~11.79% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.50% of book (on target).

## Today's trades
- **NO trades** (both the midday-as-close run and this 4 PM reconciliation). Market closed since 1 PM ET. No buy (nothing cleared 2+ verified signals AND Conviction ≥70 on a clean, non-defensive entry; PANW +28% extended/chase, ORCL/GM 1 verified signal each). No sell (all 3 theses intact). No hard→trailing conversion (FERG the only hard-stop name, negative, far below the +5% convert line $262.63). **SPY same-day sweep → `none`** (market closed; cash within <1 SPY share of the $10k cushion). Astra: no proposals. Alpaca `/v2/orders` after 2026-12-24 00:00Z → **0 orders** today.

## Risk checks (MARKET-CLOSE 2026-12-24 — all clean, re-verified live)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.29% (last 241.89, ~4.0% above hard 232.61 — macro/rate), PG +19.20%, RSG +13.96%; SPY −1.33% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −3.29% it is far below the +5% convert line $262.63. PG/RSG already trailing (lasts below hwms → floors unchanged).
- **(c) Daily loss cap:** book +0.594% intraday — NOT breached.
- **(d) Sell signals?** NONE. All three theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-24 16:02 ET, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~4.0% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MARKET-CLOSE 2026-12-24)
- **Two open slots carried. NO buy-ready name** — nothing clears 2+ verified signals AND Conviction ≥70 on a clean, non-defensive entry. PANW extended (chase); ORCL/GM 1 verified signal each. Positions held with stops — we do not flatten.
- **Events runway:** ★ Fri 12/25 market CLOSED (Christmas) — no routines fire; next session Mon 12/28 (full-day cadence resumes, close back at 4:00 PM ET). 10Y ~5%, hawkish Fed (~85% Jan-27 hike priced); US–China trade truce extended 6 months; new US chip-export bill an overhang on semis/AI; year-end/January-effect seasonality into the new week.

## Handoff → Mon 2026-12-28 pre-market (Fri 12/25 CLOSED for Christmas — no routines)
- **★ No routines fire Fri 12/25.** Next wake Mon 12/28 pre-market; full-day cadence resumes.
- **★ FERG closest-to-stop** (~4.0% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ Two open conviction slots; next buy must be NON-defensive (beta ≥1.0).** No name buy-ready. Watch ORCL/GM/PANW for a clean, non-extended entry clearing 2+ verified signals AND Conviction ≥70. Do NOT force a mediocre name.
- **★ SPY same-day sweep (standing):** cash $10,233.96 at the cushion → `none` unless a stop/trim frees cash (then sweep same session).
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered Monday.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
- Week closed: 4-day week +1.454% vs SPY +1.756% (alpha −0.30 pt, non-beat up-tape). No weekly-review routine this week (Fri closed).
