# Portfolio

**Last updated:** 2026-12-28 09:40 ET / 8:40 AM CT (**MARKET-OPEN routine, Mon · ★ NEW TRADING WEEK 12/28–01/01 · BOUGHT NUE, trimmed SPY to fund it**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST; winter cron `30 14 * * 1-5`, real winter ring — fired 14:32 UTC, NOT an early summer `30 13` alarm), exit 0. `/v2/clock` **`is_open:true`, next_close 2026-12-28 16:00 ET** → market CONFIRMED open. Re-ran with `--clock-is-open true` → still DUE. Slot **CLAIMED** (owner market-open, 14:35 UTC); claim pushed HEAD:main (8f9223e→1a24c18) before any order. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live open, Alpaca `/v2/account` 09:40 ET, post-trades):** equity **$96,999.95** · cash **$10,663.92 (10.99%)** · long_mv $86,336.03 (89.01%) · last_equity $97,317.12 → **intraday −$317.17 / −0.326%** (well under the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−3.00% (−$3,000.05)**.

## OPEN SCORECARD (intraday, indicative — the CLOSE owns the official daily move)
- **Book intraday −0.326%** vs **SPY −0.665%** (prev close $740.08 → $735.16) → **AHEAD +0.34 pt** on a mildly risk-off red tape (defensive sleeve + winners holding up better than the index). Early read only; the close confirms.
- **Action today:** opened **NUE** (33 sh @ $276.84, ~9.4%) — first non-defensive conviction add in weeks — funded by a **13-share SPY trim** (73→60). Weekly conviction buys now **1 of 3**. Sleeve **4 of 5** (one open slot).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 242.45 | −3.07% | $10,667.80 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~4.2% above 232.61).** Weakness macro/rate (10Y ~5%), thesis INTACT; WF reaffirmed Buy PT $295 (12/24). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 275.92 | −0.33% | $9,105.19 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring/infrastructure/materials secular. Conviction ~71 (B). NEW today, sized low B band (~9.4%). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 176.04 | +18.90% | $11,442.44 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA raised PT $205 (12/27). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 249.80 | +14.59% | $10,991.20 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS raised PT $255 (12/24), Neutral. HOLD. |
| SPY | 60 | 749.5411 | 735.49 | −1.88% | $44,129.40 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.5% of book after today's 13-share funding trim. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 10.99%** ($10,663.92 — above the $10k cushion). Largest non-index single name PG $11,442.44 (~11.8% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.5% of book.

## Today's trades
- **SELL SPY 13 @ $735.82** (`2ef05bad`, 09:39 ET) — index-floor funding trim; filled in pieces over ~90s into thin opening liquidity. Does NOT count as a weekly buy. SPY 73→60, remains unencumbered (no stop).
- **BUY NUE 33 @ $276.84** (`6d570916`, 09:39 ET) — $9,135.72 (~9.4%); **−7% hard GTC stop $257.46 resting** (`c3d34d16`). 1 of 3 weekly buys. Astra: no proposals.

## Risk checks (OPEN 2026-12-28 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.07% (~4.2% above hard 232.61 — macro/rate), NUE −0.33% (fresh, hard stop 257.46), PG +18.90%, RSG +14.59%; SPY −1.88% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−3.07%) and NUE (−0.33%) are the hard-stop names, both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book −0.326% intraday — NOT breached; buys allowed (and the one qualifying buy was made).
- **(d) Sell signals?** NONE. All theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-28 09:40 ET via `/v2/orders`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (OPEN 2026-12-28)
- **One open slot.** NUE filled the first of the two slots carried from Friday — the first non-defensive name in weeks to clear 2 verified signals AND Conviction ≥70 on a clean (non-gapping) above-50-day entry. Watch list for the last slot: PANW (needs a pullback that holds), ORCL (needs a verified 2nd signal), GM (sub-gate, insider-sale flag). Do NOT force a mediocre name into thin year-end liquidity.
- **Events runway:** ★ **Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing; keep fresh high-beta sizing conservative into it. Tue Case-Shiller + Consumer Confidence; Thu jobless claims; **Fri Jan 1 CLOSED.** Backdrop: 10Y ~5.03%, hawkish Fed (~85% Jan-27 hike priced), chip-export bill unsigned (auto-effect ~Jan 1–2), US–China truce strained.

## Handoff → Mon 2026-12-28 midday (1:00 PM ET / 12:00 PM CT)
- **★ NUE is new and near entry (−0.33%)** — watch it hold above ~$270; hard stop $257.46 does the work if it breaks. No conversion until +5% (~$290.68).
- **★ FERG closest-to-stop** (~4.2% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work.
- **★ One open conviction slot; next buy must still be clean + clear the gate.** Weekly buys 1/3; defensive 2/3.
- **★ SPY same-day sweep (standing):** cash $10,663.92 above the cushion → midday should re-run `spy_floor.py` with live numbers; likely `none` or a small top-up (NOT off buying power). Do not re-trim.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders + SPY (60) unencumbered at midday.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday (currently −0.33%).
