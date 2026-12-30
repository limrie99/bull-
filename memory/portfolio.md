# Portfolio

**Last updated:** 2026-12-30 13:03 ET / 12:03 PM CT (**MIDDAY routine, Wed · NO trades — steady, no changes; dry slot held into the 2:00 PM ET FOMC minutes; all 4 theses intact; SPY sweep none**). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (NY 13:03 EST, 3 min after the 1:00 PM ET bell time; winter cron `0 18 * * 1-5`, fired 18:03 UTC — the correct winter ring, NOT an early summer `0 17` alarm), exit 0. `/v2/clock` **`is_open:true`** → re-ran `--clock-is-open true` → **DUE** ("Alpaca clock says the market is open"), exit 0. No prior midday claim for 2026-12-30 (only pre-market + market-open claimed). **CLAIMED** (owner midday, 2026-12-30, 18:03 UTC); claim pushed HEAD:main BEFORE any order. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (live midday, Alpaca `/v2/account` 13:03 ET):** equity **$96,565.36** · cash **$10,663.71 (11.04%)** · long_mv $85,901.65 (88.96%) · last_equity (12/29 close) $97,322.27 → **day −$756.91 / −0.78%** (down on a risk-off drift into the 2pm minutes, well inside the −3% loss cap). status ACTIVE, trading_blocked false. Total since $100k inception **−3.43% (−$3,434.64)**.

## Midday-routine action summary
- **Action: NONE (no stock buy, no sell, no SPY sweep).** Dry conviction slot deliberately HELD into today's **2:00 PM ET FOMC minutes** (post-close routine inherits the rate-path read). Nothing cleared the 2-signal + Conviction ≥70 gate.
- **Day scorecard (preliminary, close owns the final):** book **−0.78%** on the day vs SPY **−0.79%** (736.21→730.36) → essentially EVEN on the day. On the WEEK book ≈ **−0.77%** vs SPY **−1.31%** (12/24 close 740.08 → 730.36) → **alpha ≈ +0.54%**, still ahead. The day's softness is mostly the SPY sleeve (−2.20%) + FERG (−4.70%) on the year-end risk-off tape into the minutes.
- **SPY same-day sweep:** `spy_floor.py` (live equity $96,565.36 / cash $10,663.71 / SPY $730.36) → **action: none** (cash within one SPY share ~$730 of the $10k cushion; excess ~$664 < 1 share). Standing sweep re-handed to close.
- **GM (lead 1-signal watch):** no new verified 2nd fundamental signal since the open re-check (~3.5h ago); stays on the watchlist, clean entry, rate-insensitive — unbought. No research fan-out run (not required in the tight midday slot; pre-market did the full fan-out, open re-checked GM specifically).
- Weekly conviction buys **1 of 3** (NUE, Mon). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at the cap; next buy must be non-defensive, beta ≥1.0).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live midday marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 238.37 | −4.70% | $10,488.28 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~2.5% above 232.61).** Weakness is macro/rate (10Y ~5%), thesis INTACT; fresh Buy reiterations (William Blair, a Buy initiation $267, WF $295). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 279.72 | +1.04% | $9,230.73 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring secular. Conviction ~71 (B). Day 3. Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 174.08 | +17.57% | $11,315.20 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Multiple raised PTs (Piper Overweight $194, BofA $205, Citi $205). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 250.96 | +15.12% | $11,042.24 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Barclays Overweight $274 (12/16), UBS $255 (12/24). HOLD. |
| SPY | 60 | 746.859 | 730.36 | −2.21% | $43,825.20 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.4% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 11.04%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 is < 1 SPY share ~$730). Largest non-index single name PG $11,315.20 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.4% of book. **Positions held with their stops.**

## Today's trades
- **(midday) NONE.** No qualifying stock buy (dry slot into 2pm FOMC minutes), no sell signal, SPY sweep action:none. Earlier today: market-open NONE, pre-market research-only.

## Risk checks (MIDDAY 2026-12-30 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −4.70% (~2.5% above hard 232.61 — macro/rate, softest), NUE +1.04% (hard 257.46), PG +17.57%, RSG +15.12%; SPY −2.21% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Hard-stop names FERG (−4.70%) and NUE (+1.04%) both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book **−0.78%** on the day — NOT breached (would need >−3% to block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.
- **(e) SPY same-day sweep:** `action: none` (cash within one SPY share of the $10k cushion).

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-30 13:03 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-30)
- **One open slot, held dry into the 2pm FOMC minutes.** No fresh high-beta/rate-sensitive buy before the minutes (binary-macro-print near-veto). GM is the lead 1-signal watch — rate-insensitive, clean entry — but still needs a VERIFIED 2nd signal AND ≥70 conviction.
- **Events runway:** ★ **Today Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing, lands ~1h after this routine. Thu 12/31 jobless claims; **Fri Jan 1 CLOSED** (New Year). Backdrop: hawkish Fed (~85% Jan-27 hike priced), 10Y ~5%.

## Handoff → market-close (Wed 2026-12-30, 4:00 PM ET / 3:00 PM CT)
- **★ The 2pm FOMC minutes land BEFORE the close** — the close routine owns the rate-path read: did the minutes change the dry-slot / high-beta posture into year-end? Score it in the close scorecard.
- **★ MANDATORY daily close scorecard + Telegram** — never skipped. Lead with plain-English up/down vs SPY. Preliminary midday marks: book day −0.78% ≈ SPY day −0.79% (even); week book ≈ −0.77% vs SPY −1.31% → alpha ≈ +0.54% (ahead). Recompute at the final close.
- **★ STANDING ACTION — SPY same-day sweep** (carried forward verbatim): if the close run is still before the bell AND no qualifying stock buy AND cash > $10k cushion, run `spy_floor.py` and place the SPY order it prints (no stop, not a weekly buy). Currently `none` (excess ~$664 < 1 SPY share).
- **★ GM = lead 1-signal watch.** Buy ONLY if a VERIFIED 2nd fundamental signal lands AND entry stays clean AND conviction ≥70; rate-insensitive (not blocked by the minutes) but still short the gate. Nasdaq-100 inclusion is single-source/flows — do not count it as the 2nd signal.
- **★ FERG closest-to-stop** (~2.5% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Do NOT flatten.
- **★ One open conviction slot; next buy must clear 2-signal / ≥70 gate AND be non-defensive (beta ≥1.0)** (at defensive cap). Weekly buys 1/3.
- **Daily loss cap** blocks ALL new buys (incl. SPY sweep) if the book turns down >3% intraday (midday −0.78%).
