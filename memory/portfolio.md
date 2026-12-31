# Portfolio

**Last updated:** 2026-12-31 09:33 ET / 8:33 AM CT (**MARKET-OPEN routine, Thu · NO trades — nothing cleared the buy-gate, SPY sweep = none. Regime RISK-OFF: 10Y ~5.14% cycle high, oil +4-5% on Iran headlines, hawkish Fed, thin year-end tape. All 4 theses intact; one open conviction slot held dry. Market OPEN, full session, close 16:00 ET.**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (NY 09:32 EST, winter cron `30 14 * * 1-5`, fired 14:32 UTC — correct winter ring), exit 0; then **CLAIMED** (owner market-open, 2026-12-31). `/v2/clock` **`is_open:true`**, next_close 16:00 ET (FULL session), next_open 2027-01-04. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live at open, Alpaca `/v2/account` 09:32 ET):** equity **$96,189.21** · cash **$10,663.71 (11.09%)** · long_mv $85,525.50 (88.91%) · last_equity (12/30 close) $96,482.15 → intraday **−$292.94 / −0.30%** (not near the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−3.81% (−$3,810.79)**.

## Open plan (executed)
- **No stock buy.** Pre-market fan-out found nothing clearing 2 signals AND Conviction ≥70; re-validated live at the open — unchanged. GM remains the lead 1-signal watch (short the 2nd fundamental signal); DELL a soft watch. Risk-off, thin year-end tape — did not chase.
- **SPY same-day sweep: `action: none`.** Ran `spy_floor.py` with live equity/cash (SPY $727.36). Cash excess ~$664 is < 1 SPY share (~$727), so nothing to sweep. One open conviction slot held dry.
- Weekly conviction buys **1 of 3** (NUE, Mon 12/28). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at cap; next buy must be non-defensive, beta ≥1.0).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live marks at the open
| Symbol | Shares | Avg Cost | Last (open) | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 237.29 | −5.13% | $10,440.76 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~2.0% above 232.61)** — macro/rate drift (10Y ~5.14%), NO company news 48h, thesis INTACT. +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 278.395 | +0.56% | $9,187.04 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring; UBS $309/BMO $310 Buy. Conviction ~71 (B). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 172.985 | +16.83% | $11,244.03 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA Buy $205. Biggest winner; defensive cushion. HOLD. |
| RSG | 44 | 218.00 | 250.32 | +14.83% | $11,014.08 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS $255, Barclays OW $274. HOLD. |
| SPY | 60 | 746.859 | 727.68 | −2.57% | $43,660.80 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.4% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; SPY trims/top-ups do NOT count). **Cash buffer: 11.09%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 < 1 SPY share ~$727). Largest non-index single name PG $11,244.03 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.4% of book.

## Today's trades
- **(market-open) NONE.** No name cleared 2-signal + Conviction ≥70; SPY sweep = none (excess < 1 share). Slot claimed, no orders placed.

## Risk checks (MARKET-OPEN 2026-12-31 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −5.13% (last $237.29, ~2.0% above hard 232.61 — macro/rate drift, softest), NUE +0.56% (hard 257.46), PG +16.83%, RSG +14.83%; SPY −2.57% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−5.13%) and NUE (+0.56%) both below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** intraday −0.30% — not breached (needs >−3% to block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-31 09:32 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-31)
- **One open slot stays dry** — nothing clears 2-signal + ≥70. GM is the lead near-trigger (1 verified signal, rate-insensitive cyclical) but short the 2nd signal. DELL a soft WATCH (below 50-day).
- **Events runway:** ★ **Thu 12/31 — year-end FULL session (close 16:00 ET).** **★ Fri Jan 1 CLOSED (New Year) — no routines fire.** Next full week starts Mon Jan 4. First earnings cluster: banks Jan 14–15. Backdrop: hawkish Fed (~85% Jan-27 hike priced), 10Y ~5.14%, oil shock, year-end thin liquidity.

## Handoff → midday (Thu 2026-12-31, 1:00 PM ET / 12:00 PM CT)
- **★ FULL session today (next_close 16:00 ET). ★ Fri Jan 1 CLOSED — today is 2026's last trading day.**
- **★ Regime RISK-OFF (10Y ~5.14% cycle high, oil +4-5%, hawkish Fed, thin year-end) — do NOT chase; thin liquidity can whipsaw marks.**
- **★ STANDING ACTION — SPY same-day sweep** (verbatim): if the midday run has no qualifying stock buy AND cash > $10k cushion AND loss cap not hit, run `spy_floor.py` on live prices and place the SPY order it prints (no stop, not a weekly buy). Currently expect ~0 (excess ~$664 < 1 SPY share) unless equity/cash shifts.
- **★ FERG closest-to-stop** (~2.0% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work. Watch 232.61.
- **★ NUE** just above water (+0.56%); convert hard→trailing only at +5% (~$290.68) — nowhere close.
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Do NOT flatten.
- **★ GM = lead 1-signal watch** (rate-insensitive). Buy ONLY on a VERIFIED 2nd fundamental signal AND clean entry AND ≥70, AND it must be non-defensive (at defensive cap 2/3). Weekly buys 1/3.
- **Daily loss cap** blocks ALL new buys (incl. SPY sweep) if the book turns down >3% intraday.
