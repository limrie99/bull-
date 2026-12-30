# Portfolio

**Last updated:** 2026-12-30 09:33 ET / 8:33 AM CT (**MARKET-OPEN routine, Wed · NO trades — dry slot held into 2pm FOMC minutes; all theses intact; SPY sweep none**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (NY 09:33 EST, 3 min after the 9:30 AM ET bell; winter cron `30 14 * * 1-5`, the correct winter ring — NOT an early summer `30 13` alarm), exit 0. `/v2/clock` **`is_open:true`** → re-ran `--clock-is-open true` → **DUE** ("Alpaca clock says the market is open"), exit 0. **CLAIMED** (owner market-open, 2026-12-30); claim pushed HEAD:main BEFORE any order. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live open, Alpaca `/v2/account` 09:33 ET):** equity **$97,251.11** · cash **$10,663.71 (10.97%)** · long_mv $86,587.40 (89.03%) · last_equity (12/29 close) $97,322.27 → **day −$71.16 / −0.073%** (slightly down, well inside the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−2.75% (−$2,748.89)**.

## Open-routine action summary
- **Action: NONE (no stock buy, no sell, no SPY sweep).** Dry conviction slot deliberately HELD into today's **2:00 PM ET FOMC minutes**. Nothing cleared the 2-signal + Conviction ≥70 gate.
- **GM live re-check (lead 1-signal watch):** only new item = single-source Nasdaq-100 inclusion (a flows event, NOT a fundamentals catalyst) + a Dec-22 Morgan Stanley MAINTAIN (not an upgrade). **No verified 2nd signal; conviction ~55-60 stays below 70 → stays on the watchlist.** AVGO still a chase (~+17% above 50-day); ORCL wrong rate-profile into the minutes.
- **SPY same-day sweep:** `spy_floor.py` → **action: none** (cash $10,663.71 within one SPY share ~$736.52 of the $10k cushion; excess ~$664 < 1 share). Standing sweep re-handed to midday/close.
- Weekly conviction buys **1 of 3** (NUE, Mon). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at the cap; next buy must be non-defensive, beta ≥1.0).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 241.26 | −3.54% | $10,615.44 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~3.6% above 232.61).** Weakness is macro/rate (10Y ~5%), thesis INTACT; fresh Buy reiterations (William Blair, a Buy initiation $267, WF $295). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 283.44 | +2.39% | $9,353.68 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring secular. Conviction ~71 (B). Day 3. Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 175.31 | +18.41% | $11,395.48 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Multiple raised PTs (Piper Overweight $194, BofA $205, Citi $205). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 251.25 | +15.25% | $11,055.00 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight $274 (12/16), UBS $255 (12/24). HOLD. |
| SPY | 60 | 746.859 | 736.13 | −1.44% | $44,167.80 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.4% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 10.97%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 is < 1 SPY share ~$736.52). Largest non-index single name PG $11,395.48 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.4% of book. **Positions held with their stops.**

## Today's trades
- **(market-open) NONE.** No qualifying stock buy (dry slot into 2pm FOMC minutes), no sell signal, SPY sweep action:none. Pre-market was research-only.

## Risk checks (OPEN 2026-12-30 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.54% (~3.6% above hard 232.61 — macro/rate), NUE +2.39% (hard 257.46), PG +18.41%, RSG +15.25%; SPY −1.44% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Hard-stop names FERG (−3.54%) and NUE (+2.39%) both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book **−0.073%** on the day — NOT breached (would need >−3% to block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.
- **(e) SPY same-day sweep:** `action: none` (cash within one SPY share of the $10k cushion).

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-30 09:33 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (OPEN 2026-12-30)
- **One open slot, held dry into the 2pm FOMC minutes.** No fresh high-beta/rate-sensitive buy before the minutes (binary-macro-print near-veto). GM is the lead 1-signal watch — rate-insensitive, clean entry — but still needs a VERIFIED 2nd signal AND ≥70 conviction.
- **Events runway:** ★ **Today Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing. Thu 12/31 jobless claims; **Fri Jan 1 CLOSED** (New Year). Backdrop: hawkish Fed (~85% Jan-27 hike priced), 10Y ~5%.

## Handoff → midday (Wed 2026-12-30, 1:00 PM ET / 12:00 PM CT)
- **★ The 2pm FOMC minutes land AFTER midday.** Keep the slot dry and high-beta/rate-sensitive sizing conservative into them; the real rate-path read is inherited by the market-close routine. Do NOT initiate fresh rate-sensitive beta before 2pm.
- **★ STANDING ACTION — SPY same-day sweep** (carried forward verbatim): at midday, if no qualifying stock buy and cash > $10k cushion, run `spy_floor.py` and place the SPY order it prints (no stop, not a weekly buy). Currently `none` (excess ~$664 < 1 SPY share).
- **★ GM = lead 1-signal watch.** Buy ONLY if a VERIFIED 2nd signal lands AND entry stays clean AND conviction ≥70; GM is the one name NOT blocked by the minutes timing (rate-insensitive), but it still needs the 2nd signal. The Nasdaq-100 inclusion is single-source/flows — do not count it as the 2nd fundamental signal without verification.
- **★ FERG closest-to-stop** (~3.6% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Do NOT flatten.
- **★ One open conviction slot; next buy must clear 2-signal / ≥70 gate AND be non-defensive (beta ≥1.0)** (at defensive cap). Weekly buys 1/3.
- **Daily loss cap** blocks ALL new buys (incl. SPY sweep) if the book turns down >3% intraday (open −0.073%).
