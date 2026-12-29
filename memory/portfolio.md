# Portfolio

**Last updated:** 2026-12-29 09:33 ET / 8:33 AM CT (**MARKET-OPEN routine, Tue · NO trades — AVGO failed the gate, held the dry slot**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST; winter cron `30 14 * * 1-5`, real winter ring — NOT an early summer `30 13` alarm), exit 0. `/v2/clock` **`is_open:true`, next_close 2026-12-29 16:00 ET** → market CONFIRMED open. Re-ran `--clock-is-open true` → DUE. **CLAIMED** (owner market-open, 2026-12-29); claim pushed HEAD:main BEFORE any order-decision work. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live open, Alpaca `/v2/account` 09:33 ET):** equity **$97,195.07** · cash **$10,663.71 (10.97%)** · long_mv $86,531.06 (89.03%) · last_equity (12/28 close of record) $97,300.56 → **intraday −$105.49 / −0.108%** (well under the −3% loss cap; buys allowed). status ACTIVE, trading_blocked false. Total since $100k inception **−2.80% (−$2,804.93)**.

## Open read (indicative — close owns the official number)
- **Book intraday −0.108%** vs **SPY −0.054%** (prev close $738.63 → ~$738.23 at the open) → **indicative alpha ~−0.05 pt** (a hair behind, on a quiet flat tape). Early minutes only; the 4 PM close sets the official daily alpha.
- **Action at the open:** NONE. AVGO re-scored live and failed the gate (below); no other candidate qualified; no sell; SPY sweep `none`. Weekly conviction buys **1 of 3** (NUE, Mon). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at the cap).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 242.245 | −3.15% | $10,658.78 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~4.1% above 232.61).** Macro/rate weakness (10Y ~5%), thesis INTACT; WF Buy PT $295 (12/24). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 279.49 | +0.96% | $9,223.17 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring/materials secular. Conviction ~71 (B). Day 2, green. Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 174.47 | +17.84% | $11,340.55 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Dec-28 Piper Sandler upgrade→Overweight PT $194; BofA PT $205 (12/27). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 250.39 | +14.86% | $11,017.16 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS raised PT $255 (12/24), Neutral. HOLD. |
| SPY | 60 | 746.859 | 738.19 | −1.16% | $44,291.40 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.6% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 10.97%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 is < 1 SPY share ~$738). Largest non-index single name PG $11,340.55 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.6% of book. **Positions held with stops — NOT flattened.**

## Today's trades
- **(open) NONE.** AVGO re-scored live (~$403, down ~0.26% on the day): 2 signals (#3 AI-semi secular + #4 Erste Hold→Buy upgrade) but **Conviction stays ~69, below the ≥70 gate** (no new catalyst overnight; Dec-10 BofA/Freedom PT cut offsets the upgrade), AND the entry-timing near-veto applies (fresh high-beta semiconductor the session before Wed FOMC minutes). Held the dry slot. No other candidate qualified. No sell. SPY sweep `none`.

## Risk checks (OPEN 2026-12-29 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.15% (~4.1% above hard 232.61 — macro/rate), NUE +0.96% (hard stop 257.46), PG +17.84%, RSG +14.86%; SPY −1.16% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−3.15%) and NUE (+0.96%) are the hard-stop names, both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book −0.108% on the day — NOT breached (>−3% would block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.
- **(e) SPY same-day sweep:** `spy_floor.py --equity 97203.16 --cash 10663.71 --spy-price 738.25 --spy-shares 60 --stock-market-value 42245.04 --stock-buy-dollars 0` → action **none** (cash within one SPY share of the $10k cushion; spy_target 46.25%). Did NOT size off buying power. No order placed.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-29 09:33 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (OPEN 2026-12-29)
- **One open slot.** AVGO is the lead candidate but sits ~69 (below gate) and is near-vetoed on timing the day before FOMC minutes — stays on the watchlist, not in the book. GEV one signal short; PAYX/DG defensive-capped. Do NOT force a mediocre name into thin year-end liquidity.
- **Events runway:** ★ **Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing; keep fresh high-beta sizing conservative into it. Today: 7Y Treasury auction ~1pm ET (yield watch). Thu jobless claims; **Fri Jan 1 CLOSED.** Backdrop: 10Y ~5%, hawkish Fed (~85% Jan-27 hike priced).

## Handoff → Tue 2026-12-29 midday (1:00 PM ET / 12:00 PM CT)
- **★ Re-score AVGO at midday** only if a genuine fresh catalyst lands; otherwise keep the dry slot through Wed's FOMC minutes. Do NOT chase a semi into the auction/minutes.
- **★ STANDING ACTION — SPY same-day sweep:** at midday, if no qualifying stock buy and cash > $10k cushion, run `spy_floor.py`. Currently `none` (excess < 1 SPY share).
- **★ FERG closest-to-stop** (~4.1% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ NUE green (+0.96%)** — hold above ~$270; hard stop $257.46 does the work; no conversion until +5% (~$290.68).
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders + SPY (60) unencumbered at the next run.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday (currently −0.108%).
- **Watch today's 7Y auction (~1pm ET)** for a yield/VIX reaction into the afternoon.
