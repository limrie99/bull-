# Portfolio

**Last updated:** 2026-12-31 07:03 ET / 6:03 AM CT (**PRE-MARKET routine, Thu · research only, NO trades — market closed. Regime RISK-OFF: 10Y at a fresh cycle high 5.14%, oil +4-5% on Iran headlines, hawkish Fed, thin year-end tape. All 4 theses intact; nothing cleared the gate; one open slot held dry.**). Clock gate: `market_clock.py --slot pre-market --claim --owner pre-market` → **DUE** (NY 07:03 EST, winter cron `0 12 * * 1-5`, fired 12:03 UTC — correct winter ring), exit 0. `/v2/clock` **`is_open:false`**, next_open 09:30, **next_close 16:00 ET → FULL session today (NOT a half-day)**. **CLAIMED** (owner pre-market, 2026-12-31, 12:03 UTC); claim pushed HEAD:main BEFORE research. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live pre-market, Alpaca `/v2/account` 07:03 ET):** equity **$96,258.23** · cash **$10,663.71 (11.08%)** · long_mv $85,594.52 (88.92%) · last_equity (12/30 close) $96,482.15 → pre-open mark **−$223.92 / −0.23%** (thin pre-market marks — indicative only; the close owns the official daily number). status ACTIVE, trading_blocked false. Total since $100k inception **−3.74% (−$3,741.77)**.

## Pre-market plan (research routine — no trades placed)
- **Regime: RISK-OFF into a thin year-end tape.** 10Y 5.14% (+8.8bp, fresh cycle high), 2Y 4.91%; oil WTI ~$79.81 (+4.5%) on reported US–Iran strike risk (UNVERIFIED); DXY 107.06 (22-mo high); hawkish Dec minutes + ~85% Jan-27 hike priced. Data: 8:30 ET jobless claims. **Do NOT chase gaps or initiate fresh rate-sensitive/high-beta beta into strength.**
- **Action at the open:** run the SPY same-day sweep (expect ~0 shares — cash excess ~$664 < 1 SPY share ~$727); HOLD the dry conviction slot; no buy unless a non-defensive name clears 2 signals AND ≥70 on a clean entry.
- Weekly conviction buys **1 of 3** (NUE, Mon). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at cap; next buy must be non-defensive, beta ≥1.0).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live pre-market marks
| Symbol | Shares | Avg Cost | Last (pre-mkt) | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 238.90 | −4.49% | $10,511.60 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~2.7% above 232.61)** — macro/rate drift (10Y 5.14%), NO company news 48h, thesis INTACT. +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 275.90 | −0.34% | $9,104.70 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring; UBS $309/BMO $310 Buy maintained. Conviction ~71 (B). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 173.85 | +17.42% | $11,300.25 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA Buy $205. Biggest winner; defensive cushion. HOLD. |
| RSG | 44 | 218.00 | 251.17 | +15.22% | $11,051.48 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS $255, Barclays OW $274. HOLD. |
| SPY | 60 | 746.859 | 727.11 | −2.65% | $43,626.49 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.3% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 11.08%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 is < 1 SPY share ~$727). Largest non-index single name PG $11,300.25 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.3% of book.

## Today's trades
- **(pre-market) NONE.** Research routine, market closed. 4-agent fan-out ran; nothing cleared 2-signal + Conviction ≥70.

## Risk checks (PRE-MARKET 2026-12-31 — all clean, informational; no action possible, market closed)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −4.49% (last $238.90, ~2.7% above hard 232.61 — macro/rate, softest), NUE −0.34% (hard 257.46), PG +17.42%, RSG +15.22%; SPY −2.65% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−4.49%) and NUE (−0.34%) both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** pre-open −0.23% — not breached (needs >−3% to block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-31 07:03 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (PRE-MARKET 2026-12-31)
- **One open slot stays dry** — nothing clears 2-signal + ≥70. GM is the lead near-trigger (1 verified signal, clean ~+7% entry, rate-insensitive cyclical — the right profile for a rate-spike day) but short the 2nd signal. DELL added as a new WATCH (beta ~1.51, non-def, but below 50-day on a soft signal).
- **Events runway:** ★ **Thu 12/31 — year-end FULL session; 8:30 ET jobless claims (year's final US data).** **★ Fri Jan 1 CLOSED (New Year) — no routines fire.** Next full week starts Mon Jan 4. First earnings cluster: banks Jan 14–15. Backdrop: hawkish Fed (~85% Jan-27 hike), 10Y 5.14%, oil shock, year-end thin liquidity.

## Handoff → market-open (Thu 2026-12-31, 9:30 AM ET / 8:30 AM CT)
- **★ FULL session today (next_close 16:00 ET), NOT a half-day. ★ Fri Jan 1 CLOSED.**
- **★ Regime RISK-OFF (10Y 5.14% fresh cycle high, oil +4-5%, hawkish Fed, thin year-end) — do NOT chase the gap or initiate fresh rate-sensitive/high-beta beta.**
- **★ STANDING ACTION — SPY same-day sweep** (verbatim): if the open run has no qualifying stock buy AND cash > $10k cushion AND loss cap not hit, run `spy_floor.py` and place the SPY order it prints (no stop, not a weekly buy). Currently expect ~0 (excess ~$664 < 1 SPY share).
- **★ GM = lead 1-signal watch** (rate-insensitive). Buy ONLY on a VERIFIED 2nd fundamental signal AND clean entry AND ≥70. CFO 10b5-1 sale = low-signal.
- **★ DELL = new WATCH** — needs a verified beat/raise or real upgrade AND to reclaim its 50-day.
- **★ FERG closest-to-stop** (~2.7% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work.
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Do NOT flatten.
- **★ One open conviction slot; next buy must clear 2-signal / ≥70 gate AND be non-defensive (beta ≥1.0)** (at defensive cap). Weekly buys 1/3.
- **Daily loss cap** blocks ALL new buys (incl. SPY sweep) if the book turns down >3% intraday.
