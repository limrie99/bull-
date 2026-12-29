# Portfolio

**Last updated:** 2026-12-29 16:02 ET / 3:02 PM CT (**MARKET-CLOSE routine, Tue · NO trades — quiet flat day, beat SPY, all theses intact**). Clock gate: `market_clock.py --slot market-close --wait` → **DUE** (16:02 EST, 2 min after the 4:00 PM ET bell; winter cron `0 21 * * 1-5`, real winter ring — NOT an early summer `0 20` alarm), exit 0. `/v2/clock` **`is_open:false`** (bell rung 16:00 ET, next_open 2026-12-30 09:30 ET) → re-ran `--clock-is-open false --next-close` → **DUE** ("bell has rung, scorecard can run"), exit 0. **CLAIMED** (owner market-close, 2026-12-29); claim pushed HEAD:main BEFORE the scorecard. Inbox **no Pending**; Astra **no proposals**. 4 required keys non-empty; EQUIBLES empty (skip).

**Account (official close, Alpaca `/v2/account` 16:02 ET):** equity **$97,321.07** · cash **$10,663.71 (10.96%)** · long_mv $86,657.36 (89.04%) · last_equity (12/28 close) $97,300.56 → **day +$20.51 / +0.021%** (up on the day). status ACTIVE, trading_blocked false. Total since $100k inception **−2.68% (−$2,678.93)**.

## Official daily scorecard (close owns this number)
- **Book day +0.021%** vs **SPY day −0.328%** (12/28 close $738.63 → 12/29 close $736.21) → **alpha +0.35 pt today — AHEAD of the market.** On a flat-to-down tape we held flat while the index fell; NUE's +1.86% intraday lift did the lifting.
- **Week-to-date (baseline Thu 12/24 close $97,317.12; Fri 12/25 Christmas holiday):** book **+0.004% (+$3.95)** vs **SPY −0.523%** (12/24 $740.08 → 12/29 $736.21) → **week alpha +0.53 pt ahead.**
- **Action at close:** NONE. No trade (zero closed orders today). Risk checks all clean (below). No −7% position, no +5% hard→trailing conversion due, no sell signal. SPY sweep NOT run — the bell had rung (market closed); the standing sweep is handed to tomorrow's open (and cash is within one SPY share of the $10k cushion anyway). Weekly conviction buys **1 of 3** (NUE, Mon). Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at the cap).

## Positions (4 conviction stocks + 1 index-floor sleeve) — official EOD marks
| Symbol | Shares | Avg Cost | Last (EOD) | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 241.80 | −3.33% | $10,639.20 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~3.8% above 232.61).** Macro/rate weakness (10Y ~5%), thesis INTACT; WF Buy PT $295 (12/24). +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 283.85 | +2.53% | $9,367.05 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring/materials secular. Conviction ~71 (B). Day 2, best mover today (+1.86% intraday). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 175.31 | +18.41% | $11,395.15 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Dec-28 Piper Sandler upgrade→Overweight PT $194; BofA PT $205 (12/27). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 251.84 | +15.52% | $11,080.96 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS raised PT $255 (12/24), Neutral. HOLD. |
| SPY | 60 | 746.859 | 736.18 | −1.43% | $44,170.80 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.4% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; the SPY trim does NOT count). **Cash buffer: 10.96%** ($10,663.71 — above the $10k cushion; sweep excess ~$664 is < 1 SPY share ~$736). Largest non-index single name PG $11,395.15 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.4% of book. **Positions held overnight with their stops — NOT flattened at the close.**

## Today's trades
- **(market-close) NONE.** Zero closed orders today (`/v2/orders?status=closed&after=2026-12-29` → 0). Market-open and midday also no-trade. SPY sweep not run at close (bell already rung → handed to next open).

## Risk checks (CLOSE 2026-12-29 — all clean)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −3.33% (~3.8% above hard 232.61 — macro/rate), NUE +2.53% (hard stop 257.46), PG +18.41%, RSG +15.52%; SPY −1.43% (index sleeve, no stop by design — EXEMPT). No Perplexity-triggering drawdown.
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. The two hard-stop names FERG (−3.33%) and NUE (+2.53%) are both far below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing.
- **(c) Daily loss cap:** book **+0.021%** on the day — NOT breached (would need >−3% to block buys).
- **(d) Sell signals?** NONE. All four theses INTACT.
- **(e) SPY same-day sweep:** NOT run — bell had rung (market closed), so no forced trade; standing sweep handed to the 12/30 open. (Cash within one SPY share of the $10k cushion regardless.)

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-29 16:02 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24; today's $175.31 did not set a new high). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79; today's $251.84 did not set a new high). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (CLOSE 2026-12-29)
- **One open slot.** AVGO remains the lead candidate but is ~69 (below gate) with no fresh catalyst, and is near-vetoed on timing the day before FOMC minutes — stays on the watchlist, not in the book. Do NOT force a mediocre name into thin year-end liquidity.
- **Events runway:** ★ **Wed 12/30 2pm ET — FOMC minutes** (Dec 8–9 meeting) = the week's swing; keep fresh high-beta sizing conservative into it. Thu 12/31 jobless claims; **Fri Jan 1 CLOSED** (New Year). Backdrop: hawkish Fed (~85% Jan-27 hike priced), 10Y ~5%.

## Handoff → Wed 2026-12-30 pre-market (7:00 AM ET / 6:00 AM CT)
- **★ Dry slot held through Wed FOMC minutes.** Re-score AVGO at pre-market Wed ONLY if a genuine fresh catalyst lands; do NOT chase a semi into the 2pm minutes.
- **★ STANDING ACTION — SPY same-day sweep** (carried forward verbatim): at the 12/30 open (market open), if no qualifying stock buy and cash > $10k cushion, run `spy_floor.py` and place the SPY order it prints (no stop, not a weekly buy). Currently `none` (excess ~$664 < 1 SPY share).
- **★ FERG closest-to-stop** (~3.8% above hard 232.61) — macro/rate, thesis intact; if it breaks LET the hard stop work, do not pre-empt.
- **★ NUE green (+2.53%, best mover today)** — hold; hard stop $257.46 does the work; no conversion until +5% (~$290.68).
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Positions held overnight with stops — do NOT flatten.
- **★ One open conviction slot; next buy must clear 2-signal / ≥70 gate; non-defensive (beta≥1.0) required** (at defensive cap). Weekly buys 1/3.
- **Daily loss cap** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday (today closed +0.021%).
- **Wednesday research should resolve first:** does anything in the FOMC minutes (released 2pm ET) move the rate path enough to change our dry-slot / high-beta posture? And is there any genuine fresh AVGO catalyst, or does the slot stay dry into month/year-end?
