# Portfolio

**Last updated:** 2026-12-28 13:05 ET / 12:05 PM CT (**MIDDAY routine, Mon · steady — NO changes**). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (13:03 EST; winter cron `0 18 * * 1-5`, real winter ring — NOT an early summer `0 17` alarm), exit 0. `/v2/clock` **`is_open:true`, next_close 2026-12-28 16:00 ET** → market CONFIRMED open. Re-ran with `--claim --clock-is-open true` → **CLAIMED** (owner bull, midday, 2026-12-28); no prior midday claim existed. Inbox **no Pending**; Astra **no proposals** (file still "No proposals yet"). 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live midday, Alpaca `/v2/account` 13:03 ET):** equity **$97,200.80** · cash **$10,663.92 (10.97%)** · long_mv $86,536.88 (89.03%) · last_equity (12/24 close of record) $97,317.12 → **intraday −$116.32 / −0.120%** (well under the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−2.80% (−$2,799.20)**.

## MIDDAY SCORECARD (intraday, indicative — the CLOSE owns the official daily move)
- **Book intraday −0.120%** vs **SPY −0.396%** (prev close $740.08 → $737.15) → **AHEAD +0.28 pt** on a mildly risk-off red tape (defensive sleeve + winners holding better than the index). Early read only; the close confirms.
- **Action today:** none at midday. NUE (opened at the bell, 33 sh @ $276.84) sits flat (+0.10%). SPY sweep = **none** (`spy_floor.py` → action none; cash within one SPY share of the $10k cushion). Weekly conviction buys **1 of 3** (NUE). Sleeve **4 of 5** (one open slot).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live midday marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 242.31 | −3.12% | $10,661.64 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~4.2% above 232.61).** Weakness macro/rate (10Y ~5%), thesis INTACT; WF reaffirmed Buy PT $295 (12/24). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 277.12 | +0.10% | $9,144.80 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring/infrastructure/materials secular. Conviction ~71 (B). NEW today, sized low B band (~9.4%). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 176.16 | +18.98% | $11,450.41 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA raised PT $205 (12/27). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 251.16 | +15.21% | $11,051.04 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS raised PT $255 (12/24), Neutral. HOLD. |
| SPY | 60 | 749.5411 | 737.15 | −1.65% | $44,229.00 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.5% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 10.97%** ($10,663.92 — above the $10k cushion; sweep excess is < 1 SPY share). Largest non-index single name PG $11,450.41 (~11.8% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.5% of book.

## Today's trades
- **(midday) NONE.** No stop triggered, no hard→trailing conversion due, no sell, no qualifying stock buy, no SPY sweep. All action was at the open (NUE buy + 13-SPY funding trim — see market-open snapshot / trade-log).

## Risk checks (MIDDAY 2026-12-28 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.12% (~4.2% above hard 232.61 — macro/rate), NUE +0.10% (fresh, hard stop 257.46), PG +18.98%, RSG +15.21%; SPY −1.65% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−3.12%) and NUE (+0.10%) are the hard-stop names, both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book −0.120% intraday — NOT breached; buys allowed (none qualified at midday).
- **(d) Sell signals?** NONE. All theses INTACT.
- **(e) SPY same-day sweep:** cash $10,663.92 vs $10,000 cushion → `spy_floor.py` action **none** ("within one SPY share of the cushion"). Nothing to sweep. Do NOT size off buying power.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-28 13:03 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-28)
- **One open slot.** NUE filled the first slot at the open. Last slot stays open — watch PANW (needs a pullback that holds), ORCL (needs a verified 2nd signal), GM (sub-gate, insider-sale flag). Do NOT force a mediocre name into thin year-end liquidity.
- **Events runway:** ★ **Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing; keep fresh high-beta sizing conservative into it. Tue Case-Shiller + Consumer Confidence; Thu jobless claims; **Fri Jan 1 CLOSED.** Backdrop: 10Y ~5.03%, hawkish Fed (~85% Jan-27 hike priced), chip-export bill unsigned, US–China truce strained.

## Handoff → Mon 2026-12-28 market-close (4:00 PM ET / 3:00 PM CT)
- **★ Close owns the mandatory daily scorecard + Telegram** — plain-English, up/down in $ and %, vs SPY, ahead-or-behind in the first two lines. Never skipped. Compute off the official SPY close print.
- **★ NUE is new and flat (+0.10%)** — watch it hold above ~$270; hard stop $257.46 does the work if it breaks. No conversion until +5% (~$290.68).
- **★ FERG closest-to-stop** (~4.2% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ One open conviction slot; next buy must still be clean + clear the gate.** Weekly buys 1/3; defensive 2/3.
- **★ SPY same-day sweep (standing):** cash $10,663.92 is within one SPY share of the cushion → `none` unless a stop/trim frees cash; sweep the same session if it does.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders + SPY (60) unencumbered at the close.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday (currently −0.12%).
