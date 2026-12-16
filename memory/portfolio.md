# Portfolio

**Last updated:** 2026-12-16 09:32 ET (**MARKET-OPEN routine**, Wed · week 12/14–12/18 day 3 — **NO TRADES, open slot carried**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, 2.56 min into the 9:30 AM window; winter cron `30 14`, real ring), `wait_seconds`=0. `/v2/clock` **is_open=true**. `--claim --owner market-open` → **CLAIMED** (2026-12-16), pushed HEAD:main before any order. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **No qualifying buy** (ITT 2nd hard signal still UNCONFIRMED — Nov 4 beat+raise is 6 wks stale, no fresh upgrade/insider verified; Retail Sales firm → no fresh beta into a hawkish-leaning print). No sells, no conversions, no breaches. SPY sweep `action: none` (cash <1 share above cushion). 4 stops intact.

**Account (live market-open, 09:32 ET):** equity **$93,238.95** · cash $10,495.23 (11.26%) · long_mv $82,743.72 (88.74%) · last_equity (prior-close basis, Tue 12/15) $93,369.88 → **intraday −$130.93 / −0.14%** (early marks). status ACTIVE, trading_blocked false. (buying_power is a margin figure — book does not borrow.) Loss cap NOT in play (−0.14%).

## Positions (4 conviction stocks + 1 index-floor sleeve) — MARKET-OPEN live marks
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 238.19 | −4.77% | $10,480.36 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Buy consensus (BofA Buy PT $320, Nov 18). Beta ~1.11. **Sev-2 WATCH:** slide is MACRO/rate (Dec 9 hike + 7%+ mortgages), NO company catalyst; latest insider Form 4 a Nov 13 sale. Thesis INTACT. **Closest-to-stop (~2.3% above 232.61).** +5% convert line $262.63 (~10.3% away). Housing read: LEN reported AMC 12/15. |
| NOC | 18 | 544.37 | 547.33 | +0.54% | $9,851.94 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. STRENGTHENING — ~$245M fresh awards Dec 15 (B-2 repair, Dreadnought sub-launcher), NASA Castor 30B, $1.6B Army. On trailing stop → protected. ★ defensive-classification flag (grandfathered). HOLD. |
| PG | 65 | 148.06 | 170.41 | +15.10% | $11,076.98 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Upgraded Dec 15: Piper Sandler Neutral→Overweight, PT $167→$194. Reaffirmed FY27 + 70th straight dividend hike. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 239.48 | +9.85% | $10,537.12 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Upgraded Dec 16: Barclays to Buy, PT $254→$274. Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 691.46 | −8.99% | $40,796.14 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.8% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot (carried, 8th+ week).** **Conviction buys used this week (12/14–12/18): 0 of 3.** **Cash buffer: 11.26%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share). Largest non-index single name PG $11,076.98 (~11.88% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be NON-defensive (beta ≥1.0).

## Risk checks (MARKET-OPEN 2026-12-16)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −4.77% (~2.3% above hard stop 232.61), NOC +0.54%, PG +15.10%, RSG +9.85%; SPY −8.99% (index-floor sleeve, no stop by design — EXEMPT). FERG weakness = macro/rate, thesis intact.
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −4.77% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. NOC/PG/RSG already on trailing stops.
- **(c) Daily loss cap:** not triggered (intraday −0.14%).
- **(d) Sell signals?** NONE. All four theses INTACT. No −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. (FERG weakness = macro/rate, not a break.)

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-16 market-open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63). Closest-to-stop name.
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-16)
- **One open slot. NO buy (0/3 this week) — carried.** ITT (industrials, beta ~1.2, non-def) lead near-trigger but 2nd HARD signal UNCONFIRMED: its beat+raise dates to **Nov 4** (6 wks stale, fails signal #1's "last week"), and no fresh analyst upgrade or open-market insider Form-4 buy in the last 2 wks could be verified → does NOT clear the gate; stays WATCH. PANW ~16% over 50-day = chase. MAR broke below 50-day = knife. ULTA beta-disputed/sleeve-risk.
- **Nov Retail Sales (8:30 ET):** headline 0.0% (in line), ex-autos flat (beat −0.1%), control group +0.7% (beat +0.4%) → **firm/resilient consumer, modestly hawkish** → keeps rate pressure on FERG; reinforces no-fresh-beta-into-a-hot-print discipline.
- **SPY same-day sweep:** run → `action: none` (cash $10,495 <1 SPY share above the $10k cushion; spy_target ~$41.3k / ~44.3%). No order.
- **Events runway:** ★ Thu 12/17 jobless claims + MU earnings (semis binary). Fed funds 4.00–4.25% (chair Warsh).

## Handoff → midday (Wed 2026-12-16, 1:00 PM ET / 12:00 PM CT)
- **Clock gate first:** `market_clock.py --slot midday --wait` then `/v2/clock` is_open=true. Claim + push before any order.
- **★ FERG (sev-2 WATCH, closest-to-stop).** ~2.3% above hard stop 232.61. If it breaks intraday, it's macro — let the stop work, HOLD while thesis intact. Re-check for any delayed LEN-driven housing read (LEN reported AMC 12/15).
- **★ ITT — open-slot lead, still WATCH.** Buyable only on a REAL verified 2nd hard signal (a fresh dated upgrade or an EDGAR open-market insider Form-4) AND a clean non-extended entry AND live ≥70. The Nov 4 beat+raise alone is stale and does not count. Do NOT manufacture the 2nd signal.
- **★ PANW — WATCH only.** Chase at ~$440; alert on a pullback-and-reclaim toward 50-day (~$377–400).
- **SPY same-day sweep (standing):** re-run `spy_floor.py`; place the SPY market order ONLY if a stop/trim frees cash above the $10k cushion while open. Not a weekly stock buy.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered. Trailing floors ratchet up on new highs — re-read live.
- **Daily loss cap:** blocks all new buys (incl. the SPY sweep) if the book turns down >3% intraday.
