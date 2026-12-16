# Portfolio

**Last updated:** 2026-12-16 13:03 ET (**MIDDAY routine**, Wed · week 12/14–12/18 day 3 — **NO TRADES, quiet midday, open slot carried**). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (13:03 EST, ~3 min into the 1:00 PM ET window; winter cron `0 18`, real ring), `wait_seconds`=0. `/v2/clock` **is_open=true**. `--claim --owner midday` → **CLAIMED** (2026-12-16), pushed HEAD:main before any order. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **No qualifying buy** (ITT 2nd hard signal still UNCONFIRMED; no breaking midday catalyst). No sells, no conversions, no breaches. SPY sweep `action: none` (cash <1 share above cushion). 4 stops intact.

**Account (live midday, 13:03 ET):** equity **$93,618.81** · cash $10,495.23 (11.21%) · long_mv $83,123.58 (88.79%) · last_equity (prior-close basis, Tue 12/15) $93,369.88 → **intraday +$248.93 / +0.27%** (up-day). status ACTIVE, trading_blocked false. (buying_power is a margin figure — book does not borrow.) Loss cap NOT in play (book UP +0.27%).

**Intraday benchmark read (not the scorecard — close routine owns that):** SPY 688.52 → ~692.9 = **+0.64%** vs book **+0.27%** → **lagging ~0.37 pp on an up-day** (the familiar defensive up-day lag; close routine will mark the official number).

## Positions (4 conviction stocks + 1 index-floor sleeve) — MIDDAY live marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 236.09 | −5.61% | $10,387.74 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Buy consensus. Beta ~1.11. **Sev-2 WATCH:** slide is MACRO/rate (Dec 9 hike + 7%+ mortgages), NO company catalyst (Perplexity 24-hr re-check 12/16 midday: no downgrade/guidance cut/litigation; no new insider sale). Thesis INTACT. **Closest-to-stop (~1.5% above 232.61).** +5% convert line $262.63. **LEN reports AMC TONIGHT 12/16** — housing read comes after the close. |
| NOC | 18 | 544.37 | 545.30 | +0.17% | $9,815.49 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. ~$245M fresh awards Dec 15. On trailing stop → protected. ★ defensive-classification flag (grandfathered). HOLD. |
| PG | 65 | 148.06 | 174.36 | +17.76% | $11,333.40 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Upgraded Dec 15 (Piper Sandler Overweight, PT $194). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 243.55 | +11.72% | $10,716.20 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Upgraded Dec 16 (Barclays Buy, PT $274). HOLD. |
| SPY | 59 | 759.75 | 692.73 | −8.82% | $40,871.07 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.7% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot (carried, 8th+ week).** **Conviction buys used this week (12/14–12/18): 0 of 3.** **Cash buffer: 11.21%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share). Largest non-index single name PG $11,333.40 (~12.1% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be NON-defensive (beta ≥1.0).

## Risk checks (MIDDAY 2026-12-16)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −5.61% (~1.5% above hard stop 232.61), NOC +0.17%, PG +17.76%, RSG +11.72%; SPY −8.82% (index-floor sleeve, no stop by design — EXEMPT). FERG weakness = macro/rate, thesis intact (24-hr news re-check clean).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −5.61% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. NOC/PG/RSG already on trailing stops.
- **(c) Daily loss cap:** not triggered (book UP +0.27% intraday).
- **(d) Sell signals?** NONE. All four theses INTACT. No −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-16 midday, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63). Closest-to-stop name.
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-16)
- **One open slot. NO buy (0/3 this week) — carried.** No breaking midday catalyst. ITT 2nd HARD signal still UNCONFIRMED (Nov 4 beat+raise 6 wks stale; no fresh upgrade/insider verified) → stays WATCH. PANW chase (~16% over 50-day). MAR below 50-day = knife. ULTA beta-disputed/sleeve-risk.
- **SPY same-day sweep:** `action: none` (cash $10,495 <1 SPY share above the $10k cushion; spy_target ~$41.4k / ~44.2%). No order.
- **Events runway:** ★ LEN earnings AMC TONIGHT 12/16 (housing/building-products read for FERG). ★ Thu 12/17 jobless claims + MU earnings (semis binary). Fed funds 4.00–4.25% (chair Warsh).

## Handoff → market-close (Wed 2026-12-16, 4:00 PM ET / 3:00 PM CT)
- **Clock gate first:** `market_clock.py --slot market-close --wait` — do NOT write the scorecard while Alpaca says the bell is >20 min away. Claim + push before the scorecard/Telegram.
- **MANDATORY daily close scorecard + Telegram** — plain-English, lead with up/down $ & % vs SPY and whether we're ahead. Never skipped.
- **★ FERG (sev-2 WATCH, closest-to-stop).** ~1.5% above hard stop 232.61 at midday. If it breaks intraday, it's macro — let the stop work, HOLD while thesis intact. **LEN reports AMC tonight** — note any after-hours housing read in the close message's "watching tomorrow."
- **★ Open-slot lead still WATCH.** Buyable only on a REAL verified 2nd hard signal + clean non-extended entry + live ≥70. Do NOT manufacture the 2nd signal.
- **SPY same-day sweep (standing):** re-run `spy_floor.py`; place SPY market order ONLY if a stop/trim freed cash above the $10k cushion while open. Not a weekly stock buy.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered. Trailing floors ratchet up on new highs — re-read live.
- **Daily loss cap:** blocks all new buys (incl. SPY sweep) if the book turns down >3% intraday.
