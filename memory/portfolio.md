# Portfolio

**Last updated:** 2026-12-28 16:02 ET / 3:02 PM CT (**MARKET-CLOSE routine, Mon · closing snapshot · NO close trades**). Clock gate: `market_clock.py --slot market-close` → **DUE** (16:02 EST; winter cron `0 21 * * 1-5`, real winter ring — NOT an early summer `0 20` alarm), exit 0. `/v2/clock` **`is_open:false`, next_close 2026-12-29 16:00 ET** → the 4 PM bell has rung, today's close is done. Re-ran with `--clock-is-open false` → DUE ("scorecard can run"). **CLAIMED** (owner market-close, 2026-12-28); claim pushed HEAD:main BEFORE the scorecard. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (closing, Alpaca `/v2/account` 16:02 ET):** equity **$97,303.12** · cash **$10,663.92 (10.96%)** · long_mv $86,639.20 (89.04%) · last_equity (12/24 close of record; 12/25 Christmas holiday) $97,317.12 → **day −$14.00 / −0.01%**. status ACTIVE, trading_blocked false. Total since $100k inception **−2.70% (−$2,696.88)**.

## DAILY SCORECARD (official close)
- **Day: −$14.00 / −0.01%** (book essentially flat) vs **SPY −0.20%** (12/24 close $740.08 → 12/28 close $738.63) → **AHEAD +0.18 pt (positive alpha).** On a red tape the defensive sleeve + winners held, so we out-captured the index.
- **Week-to-date (new week, day 1 of 12/28–01/01):** book −0.01%, SPY −0.20%, **week alpha +0.18 pt** (= today; first trading day of the week).
- **Action today:** NONE at the close. Today's only trades were at the open (BUY NUE 33 @ 276.84; SELL SPY 13 @ 735.82 to fund it). No stop fired, no conversion due, no sell, no close buy. Weekly conviction buys **1 of 3** (NUE). Sleeve **4 of 5** (one open slot). SPY sweep **none** — market already closed at the 4 PM wake (handed to next open as a standing action; and excess cash < one SPY share anyway).

## Positions (4 conviction stocks + 1 index-floor sleeve) — closing marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 243.02 | −2.84% | $10,692.88 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~4.3% above 232.61).** Macro/rate weakness (10Y ~5%), thesis INTACT; WF reaffirmed Buy PT $295 (12/24). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 278.66 | +0.66% | $9,195.78 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring/infrastructure/materials secular. Conviction ~71 (B). NEW today, sized low B band (~9.4%); closed green same-day. Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 175.34 | +18.43% | $11,397.10 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA raised PT $205 (12/27). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 250.81 | +15.05% | $11,035.64 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS raised PT $255 (12/24), Neutral. HOLD. |
| SPY | 60 | 749.5411 | 738.63 | −1.46% | $44,317.80 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.5% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 10.96%** ($10,663.92 — above the $10k cushion; sweep excess is < 1 SPY share). Largest non-index single name PG $11,397.10 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.5% of book. **Positions held overnight with stops — NOT flattened.**

## Today's trades
- **(close) NONE.** All action was at the open: BUY NUE 33 @ 276.84 (`6d570916`) + SELL SPY 13 @ 735.821539 (`2ef05bad`, funding trim). No stop triggered, no hard→trailing conversion, no sell, no qualifying close buy, no SPY sweep (market closed).

## Risk checks (CLOSE 2026-12-28 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −2.84% (~4.3% above hard 232.61 — macro/rate), NUE +0.66% (fresh, hard stop 257.46), PG +18.43%, RSG +15.05%; SPY −1.46% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−2.84%) and NUE (+0.66%) are the hard-stop names, both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book −0.01% on the day — NOT breached.
- **(d) Sell signals?** NONE. All theses INTACT.
- **(e) SPY same-day sweep:** market closed at the wake → not forced; `spy_floor.py` → action **none** anyway (cash within one SPY share of the $10k cushion). Handed to next open as a standing action. Do NOT size off buying power.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-28 16:02 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (CLOSE 2026-12-28)
- **One open slot.** NUE filled the first slot at the open and closed green. Last slot stays open — watch PANW (needs a pullback that holds), ORCL (needs a verified 2nd signal), GM (sub-gate, insider-sale flag). Do NOT force a mediocre name into thin year-end liquidity.
- **Events runway:** ★ **Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing; keep fresh high-beta sizing conservative into it. Tue Case-Shiller + Consumer Confidence; Thu jobless claims; **Fri Jan 1 CLOSED.** Backdrop: 10Y ~5%, hawkish Fed (~85% Jan-27 hike priced).

## Handoff → Tue 2026-12-29 pre-market (7:00 AM ET / 6:00 AM CT)
- **★ STANDING ACTION — SPY same-day sweep (deferred from this close, market was shut):** at the Tue open, if no qualifying stock buy and cash > $10k cushion, run `spy_floor.py` and sweep the excess into SPY (no stop; not a weekly stock buy). Currently `none`.
- **★ FERG closest-to-stop** (~4.3% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ NUE new & green (+0.66%)** — hold above ~$270; hard stop $257.46 does the work; no conversion until +5% (~$290.68).
- **★ One open conviction slot; next buy must still clear the 2-signal / ≥70 gate.** Weekly buys 1/3; defensive 2/3; non-defensive beta≥1.0 preferred.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders + SPY (60) unencumbered at the next run.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
