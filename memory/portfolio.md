# Portfolio

**Last updated:** 2026-12-31 13:04 ET / 12:04 PM CT (**MIDDAY routine, Thu · NO trades, NO stop changes — quiet risk-off midday. All 4 theses intact; 4 stops resting; one open conviction slot held dry. SPY sweep = none (excess < 1 share). Market OPEN, full session, close 16:00 ET — today is 2026's last trading day; Fri Jan 1 CLOSED.**). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (NY 13:03 EST, winter cron `0 18 * * 1-5`, fired 18:03 UTC — correct winter ring), exit 0; `/v2/clock` **`is_open:true`** → re-run `--clock-is-open true` confirmed DUE; then **CLAIMED** (owner midday, 2026-12-31) and pushed `HEAD:main` before any order. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live at midday, Alpaca `/v2/account` 13:03 ET):** equity **$95,413.26** · cash **$10,663.71 (11.18%)** · long_mv $84,749.55 (88.82%) · last_equity (12/30 close) $96,482.15 → intraday **−$1,068.89 / −1.11%** (not near the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−4.59% (−$4,586.74)**.

**Benchmark note (intraday):** SPY 12/30 close 729.58 → midday 720.25 = **−1.28%**; our book **−1.11%** → **ahead of SPY by ~0.17 pt on a down day** (defensive sleeve + cash cushion softening the fall — the mirror image of our up-day lag). Official benchmark reconciliation is the market-close routine's job off the 16:00 print.

## Midday plan (executed)
- **No stock buy.** Nothing cleared 2-signal + Conviction ≥70; Astra no proposals; no high-conviction breaking catalyst to justify a midday deviation from the pre-market/open plan. Risk-off, thin year-end tape — did not chase.
- **No stop changes.** No position at −7% or worse un-stopped; no position newly ≥+5% needing a hard→trailing conversion (PG/RSG already trailing; FERG/NUE below water).
- **SPY same-day sweep: `action: none`.** Ran `spy_floor.py` (equity 95,413.26 / cash 10,663.71 / SPY 720.25 / 60 sh): cash excess ~$664 is < 1 SPY share (~$720), nothing to sweep. One open conviction slot held dry.
- Weekly conviction buys **1 of 3** (NUE, Mon 12/28). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at cap; next buy must be non-defensive, beta ≥1.0).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live marks at midday
| Symbol | Shares | Avg Cost | Last (midday) | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 234.87 | −6.10% | $10,334.28 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~1.0% above 232.61)** — broad risk-off drift (SPY −1.28% today, 10Y ~5.14%); Perplexity 6h check = NO company news/downgrade, Nov guidance RAISED. Thesis INTACT — let the hard stop work, do NOT pre-empt. +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 273.06 | −1.36% | $9,010.98 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring; UBS $309/BMO $310 Buy. Conviction ~71 (B). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 172.29 | +16.37% | $11,199.17 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA Buy $205. Biggest winner; defensive cushion. HOLD. |
| RSG | 44 | 218.00 | 249.84 | +14.60% | $10,992.74 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS $255, Barclays OW $274. HOLD. |
| SPY | 60 | 746.859 | 720.25 | −3.56% | $43,215.00 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.3% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; SPY trims/top-ups do NOT count). **Cash buffer: 11.18%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 < 1 SPY share ~$720). Largest non-index single name PG $11,199.17 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.3% of book.

## Today's trades
- **(market-open) NONE.** No name cleared 2-signal + Conviction ≥70; SPY sweep = none.
- **(midday) NONE.** No buy, no sell, no stop change, no SPY sweep. Slot claimed, no orders placed.

## Risk checks (MIDDAY 2026-12-31 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −6.10% (last $234.87, ~1.0% above hard 232.61 — broad risk-off, NO company news per 6h Perplexity check, Nov guidance raised), NUE −1.36% (hard 257.46), PG +16.37%, RSG +14.60%; SPY −3.56% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−6.10%) and NUE (−1.36%) both below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing, lasts below hwms → floors unchanged.
- **(c) Daily loss cap:** intraday −1.11% — not breached (needs >−3% to block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-31 13:03 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-31)
- **One open slot stays dry** — nothing clears 2-signal + ≥70. GM is the lead near-trigger (1 verified signal, rate-insensitive cyclical) but short the 2nd signal. DELL a soft WATCH (below 50-day).
- **Events runway:** ★ **Thu 12/31 — year-end FULL session (close 16:00 ET), 2026's last trading day.** **★ Fri Jan 1 CLOSED (New Year) — no routines fire.** Next full week starts Mon Jan 4. First earnings cluster: banks Jan 14–15. Backdrop: hawkish Fed (~85% Jan-27 hike priced), 10Y ~5.14%, oil shock, year-end thin liquidity.

## Handoff → market-close (Thu 2026-12-31, 4:00 PM ET / 3:00 PM CT)
- **★ FULL session today (next_close 16:00 ET). ★ MANDATORY year-end daily close scorecard + Telegram push** (never skipped) — and it's the last trading day of 2026, so frame the day AND a quick year-to-date line for Lauren.
- **★ Benchmark at close:** compute off the official 16:00 SPY print. At midday we were −1.11% vs SPY −1.28% (ahead ~0.17 pt on a down day — defensive/cash cushion). Confirm at the bell.
- **★ FERG closest-to-stop** (~1.0% above hard 232.61 at midday) — broad risk-off, NO company news (6h Perplexity check), Nov guidance raised, thesis intact; if it breaks LET the hard stop work, do NOT pre-empt. Watch 232.61 into the close.
- **★ NUE** −1.36% (hard 257.46); convert hard→trailing only at +5% (~$290.68) — nowhere close.
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Do NOT flatten.
- **★ SPY same-day sweep (standing):** if no qualifying stock buy at close while market still open AND cash > $10k cushion AND loss cap not hit, run `spy_floor.py` and obey. At midday = none (excess ~$664 < 1 share).
- **★ GM = lead 1-signal watch** (rate-insensitive). Next buy must be non-defensive (beta ≥1.0, at defensive cap 2/3), clean entry, 2+ verified signals AND ≥70. Weekly buys 1/3.
- **Daily loss cap** blocks ALL new buys (incl. SPY sweep) if the book turns down >3% intraday.
