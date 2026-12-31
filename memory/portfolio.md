# Portfolio

**Last updated:** 2026-12-31 16:02 ET / 3:02 PM CT (**MARKET-CLOSE routine, Thu · ★ LAST TRADING DAY OF 2026 · NO trades, NO stop changes — quiet year-end risk-off close. All 4 theses intact; 4 stops resting; one open conviction slot held dry. SPY sweep = N/A (bell already rung — handed to next open). Fri Jan 1 CLOSED; next wake Mon Jan 4 pre-market.**). Clock gate: `market_clock.py --slot market-close --wait` → **DUE** (NY 16:01 EST, winter cron `0 21 * * 1-5`, fired 21:01 UTC — correct winter ring), exit 0; `/v2/clock` **`is_open:false`** (bell rung 16:00 ET, next_open 2027-01-04) → re-run `--clock-is-open false` confirmed DUE ("scorecard can run"); then **CLAIMED** (owner market-close, 2026-12-31) and pushed `HEAD:main` before the scorecard. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (official close, Alpaca `/v2/account` 16:02 ET):** equity **$95,664.59** · cash **$10,663.71 (11.15%)** · long_mv $85,000.88 (88.85%) · last_equity (12/30 close) $96,482.15 → day **−$817.56 / −0.847%** (not near the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−4.335% (−$4,335.41)**.

**Benchmark (official close):** SPY 12/30 close 729.58 → 12/31 close 723.07 = **−0.892%**; our book **−0.847%** → **alpha today +0.045 pt** (a hair ahead on a down day — defensive sleeve + cash cushion). **Week-to-date** (base Thu 12/24 close of record $97,317.12 / SPY 740.08; 4-session week): book **−1.698%** vs SPY **−2.298%** → **alpha WTD +0.600 pt** (a down-week beat).

## Close plan (executed)
- **No stock buy.** Nothing cleared 2-signal + Conviction ≥70; Astra no proposals; thin year-end risk-off tape — did not chase. One open conviction slot held dry.
- **No stop changes.** No position at −7% or worse un-stopped; no position newly ≥+5% needing a hard→trailing conversion (PG/RSG already trailing; FERG/NUE below water).
- **SPY same-day sweep: N/A.** Routine ran at 16:02 ET, after the 16:00 bell (`/v2/clock is_open:false`) → no same-day trade forced; sweep carried to next open as a standing action.
- Weekly conviction buys **1 of 3** (NUE, Mon 12/28) — resets to **0 of 3** Mon 1/4. Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at cap; next buy must be non-defensive, beta ≥1.0).

## Positions (4 conviction stocks + 1 index-floor sleeve) — official closing marks
| Symbol | Shares | Avg Cost | Last (close) | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 235.18 | −5.97% | $10,347.92 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~1.1% above 232.61)** — broad risk-off drift (SPY −0.89% today, 10Y ~5.14%); midday 6h Perplexity check = NO company news/downgrade, Nov guidance RAISED. Thesis INTACT — let the hard stop work, do NOT pre-empt. +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 273.97 | −1.04% | $9,041.01 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring; UBS $309/BMO $310 Buy. Conviction ~71 (B). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 172.59 | +16.57% | $11,218.35 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA Buy $205. Biggest winner; defensive cushion. HOLD. |
| RSG | 44 | 218.00 | 250.05 | +14.70% | $11,002.20 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS $255, Barclays OW $274. HOLD. |
| SPY | 60 | 746.859 | 723.19 | −3.17% | $43,391.40 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.4% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; resets 0/3 Mon 1/4; SPY trims/top-ups do NOT count). **Cash buffer: 11.15%** ($10,663.71 — above the $10k cushion). Largest non-index single name PG $11,218.35 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.4% of book.

## Today's trades
- **(market-open) NONE.** No name cleared 2-signal + Conviction ≥70; SPY sweep = none.
- **(midday) NONE.** No buy, no sell, no stop change, no SPY sweep.
- **(market-close) NONE.** No buy, no sell, no stop change. SPY sweep N/A (bell already rung). Slot claimed, no orders placed. ZERO trades all day.

## Risk checks (MARKET-CLOSE 2026-12-31 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −5.97% (last $235.18, ~1.1% above hard 232.61 — broad risk-off, NO company news per midday check, Nov guidance raised), NUE −1.04% (hard 257.46), PG +16.57%, RSG +14.70%; SPY −3.17% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−5.97%) and NUE (−1.04%) both below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing, lasts below hwms → floors unchanged.
- **(c) Daily loss cap:** day −0.847% — not breached (needs >−3% to block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-31 16:02 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered. Positions held overnight — did NOT flatten.

## Strategy status (MARKET-CLOSE 2026-12-31)
- **One open slot stays dry** — nothing clears 2-signal + ≥70. GM is the lead near-trigger (1 verified signal, rate-insensitive cyclical) but short the 2nd signal. DELL a soft WATCH (below 50-day).
- **Events runway:** ★ **Thu 12/31 CLOSE — 2026's last trading day DONE.** **★ Fri Jan 1 CLOSED (New Year) — no routines fire; weekend follows. Next wake Mon Jan 4 pre-market; buys reset 0/3.** First earnings cluster: banks Jan 14–15. Backdrop: hawkish Fed (~85% Jan-27 hike priced), 10Y ~5.14%, oil shock, year-end thin liquidity.

## Handoff → next pre-market (Mon 2027-01-04, 7:00 AM ET / 6:00 AM CT)
- **★ New week → conviction buys reset 0/3.** No routines Fri 1/1 or the weekend.
- **★ FERG closest-to-stop** (−5.97%, ~1.1% above hard 232.61) — broad risk-off, NO company news (midday check), Nov guidance raised, thesis intact; if it breaks LET the hard stop work, do NOT pre-empt. Watch 232.61 at the Monday open.
- **★ NUE** −1.04% (hard 257.46); convert hard→trailing only at +5% (~$290.68) — nowhere close.
- **★ One open conviction slot.** Next buy must be non-defensive (beta ≥1.0, at defensive cap 2/3), clean non-extended entry, 2+ verified signals AND ≥70. GM = lead 1-signal watch (rate-insensitive); DELL below 50-day. Do NOT force a name into thin early-January liquidity.
- **★ SPY same-day sweep (standing):** if no qualifying stock buy Monday while market open AND cash > $10k cushion AND loss cap not hit, run `spy_floor.py` and obey. Today N/A (bell already rung).
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Do NOT flatten.
- **Daily loss cap** blocks ALL new buys (incl. SPY sweep) if the book turns down >3% intraday.
