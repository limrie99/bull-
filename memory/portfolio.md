# Portfolio

**Last updated:** 2026-12-29 13:03 ET / 12:03 PM CT (**MIDDAY routine, Tue · NO trades — steady, all theses intact, dry slot held**). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (13:03 EST; winter cron `0 18 * * 1-5`, real winter ring — NOT an early summer `0 17` alarm), exit 0. `/v2/clock` **`is_open:true`, next_close 2026-12-29 16:00 ET** → market CONFIRMED open. Re-ran `--clock-is-open true` → DUE. **CLAIMED** (owner midday, 2026-12-29); claim pushed HEAD:main BEFORE any order-decision work. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live midday, Alpaca `/v2/account` 13:03 ET):** equity **$97,115.44** · cash **$10,663.71 (10.98%)** · long_mv $86,451.73 (89.02%) · last_equity (12/28 close of record) $97,300.56 → **intraday −$185.12 / −0.190%** (well under the −3% loss cap; buys allowed). status ACTIVE, trading_blocked false. Total since $100k inception **−2.88% (−$2,884.56)**.

## Midday read (indicative — close owns the official number)
- **Book intraday −0.190%** vs **SPY −0.407%** (12/28 close $738.63 → $735.625 now) → **indicative alpha ~+0.22 pt** (a hair ahead, on a quiet flat-to-down tape; 10Y above 5% into Wed's FOMC minutes). Mid-session only; the 4 PM close sets the official daily alpha.
- **Action at midday:** NONE. Risk checks all clean (below). No −7% position, no +5% hard→trailing conversion due, no sell signal. AVGO still ~69 (below gate) with no fresh catalyst — dry slot held through Wed FOMC minutes. SPY sweep `none`. Weekly conviction buys **1 of 3** (NUE, Mon). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at the cap).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live midday marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 241.18 | −3.57% | $10,611.92 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~3.7% above 232.61).** Macro/rate weakness (10Y ~5%), thesis INTACT; WF Buy PT $295 (12/24). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 281.59 | +1.72% | $9,292.47 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring/materials secular. Conviction ~71 (B). Day 2, green. Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 174.70 | +17.99% | $11,355.50 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Dec-28 Piper Sandler upgrade→Overweight PT $194; BofA PT $205 (12/27). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 251.235 | +15.25% | $11,054.34 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS raised PT $255 (12/24), Neutral. HOLD. |
| SPY | 60 | 746.859 | 735.625 | −1.50% | $44,137.50 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.4% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 10.98%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 is < 1 SPY share ~$736). Largest non-index single name PG $11,355.50 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.4% of book. **Positions held with stops — NOT flattened.**

## Today's trades
- **(midday) NONE.** No −7% position, no +5% conversion due, no sell signal, no qualifying breaking catalyst. AVGO re-checked: no fresh company-specific catalyst in the last 4 hours (Perplexity), still ~69 below the ≥70 gate, and the fresh-high-beta-semi-before-FOMC-minutes near-veto still applies → dry slot held. SPY sweep `none`.

## Risk checks (MIDDAY 2026-12-29 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.57% (~3.7% above hard 232.61 — macro/rate), NUE +1.72% (hard stop 257.46), PG +17.99%, RSG +15.25%; SPY −1.50% (index sleeve, no stop by design — EXEMPT). No Perplexity-triggering drawdown.
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. The two hard-stop names FERG (−3.57%) and NUE (+1.72%) are both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book −0.190% on the day — NOT breached (>−3% would block buys).
- **(d) Sell signals?** NONE. All four theses INTACT (Perplexity: no adverse stock-specific news on FERG/NUE/PG/RSG in the last 4 hours).
- **(e) SPY same-day sweep:** `spy_floor.py --equity 97115.44 --cash 10663.71 --spy-price 735.625 --spy-shares 60 --stock-market-value 42314.23 --stock-buy-dollars 0` → action **none** (cash within one SPY share of the $10k cushion; spy_target 46.13%). Did NOT size off buying power. No order placed.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-29 13:03 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-29)
- **One open slot.** AVGO remains the lead candidate but is ~69 (below gate) with no fresh catalyst, and is near-vetoed on timing the day before FOMC minutes — stays on the watchlist, not in the book. Do NOT force a mediocre name into thin year-end liquidity.
- **Events runway:** ★ **Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing; keep fresh high-beta sizing conservative into it. Today: 7Y Treasury auction ~1pm ET (10Y above 5%). Thu jobless claims; **Fri Jan 1 CLOSED.** Backdrop: hawkish Fed (~85% Jan-27 hike priced).

## Handoff → Tue 2026-12-29 market-close (4:00 PM ET / 3:00 PM CT)
- **★ Mandatory daily close scorecard + Telegram** (never skipped): official book vs SPY alpha for 12/29. Indicative mid-session read was book −0.190% vs SPY −0.407% (~+0.22 pt ahead) — a hair; confirm at the official close.
- **★ Re-verify exactly 4 open orders + SPY (60) unencumbered.** Positions held with stops — do NOT flatten.
- **★ FERG closest-to-stop** (~3.7% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ NUE green (+1.72%)** — hold; hard stop $257.46 does the work; no conversion until +5% (~$290.68).
- **★ Dry slot held through Wed FOMC minutes.** Re-score AVGO at pre-market Wed only if a genuine fresh catalyst lands; do NOT chase a semi into the minutes.
- **★ STANDING ACTION — SPY same-day sweep:** at the close (market still open), if no qualifying stock buy and cash > $10k cushion, run `spy_floor.py`. Currently `none` (excess < 1 SPY share).
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday (currently −0.190%).
