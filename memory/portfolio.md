# Portfolio

**Last updated:** 2026-12-18 13:03 ET (**MIDDAY routine**, Fri · week 12/14–12/18 day 5 — **no trades**: steady, all theses intact; no sells, no stop edits, no SPY sweep, no buys). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (13:03 EST, 3 min after the 1:00 PM ET bell time; winter cron `0 18 * * 1-5`), `wait_seconds`=0. `/v2/clock` **is_open=true** (next_close 16:00 ET). Slot-stamp: midday `--claim --owner midday` **CLAIMED** (2026-12-18). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **SPY sweep: action:none** — cash at the $10k cushion, nothing idle. **No Telegram** (quiet midday, no conviction trade / stop event; mandatory push is the close).

**Account (live, 13:03 ET):** equity **$95,832.51** · cash **$10,233.96 (10.68%)** · long_mv $85,598.55 (89.32%) · last_equity (prior close Thu 12/17) $95,019.40 → **day +$813.11 / +0.86%**. status ACTIVE, trading_blocked false. Loss cap NOT in play (book UP on the day). **Week-to-date** (vs Fri 12/11 close base $95,331.22): **+0.53%**; SPY week (vs 705.35, live ~725.95) **+2.92%** → **alpha week −2.39%** (relief/oversold-bounce tape keeps favoring higher-beta names we don't hold; our defensive tilt + big SPY sleeve tracks but lags the up-move). Day-alpha today ≈ −0.10% (nearly matched SPY's +0.96% intraday thanks to the large index sleeve).

## Positions (3 conviction stocks + 1 index-floor sleeve) — LIVE marks 13:03 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 240.20 | −3.97% | $10,568.80 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; raised outlook on the call. Beta ~1.11. **Closest-to-stop (~3.26% above 232.61).** Weakness purely macro/rate (10Y ~4.97%), thesis INTACT. Recovered intraday vs the open. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 174.22 | +17.67% | $11,324.62 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Dec 15–16 upgrades (Piper OW $194; Citi top pick $205); Dec 16 Wells Fargo trim $196→$188 kept Buy; Jefferies Buy $196. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 243.44 | +11.67% | $10,711.14 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Dec 16 Barclays Overweight PT $274. HOLD. |
| SPY | 73 | 749.5411 | 725.95 | −3.15% | $52,993.99 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.3% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried** (NOC exit + long-carried). **Conviction buys used this week (12/14–12/18): 0 of 3.** **Cash buffer: 10.68%** ($10,233.96 — at the $10k cushion; nothing to sweep). Largest non-index single name PG $11,324.62 (~11.82% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.3% of book.

## Today's realized trades
- **(midday) NO trades.** Steady check — all three theses intact, no risk trigger. No sells, no +5% conversions, no new buys, SPY sweep action:none (cash at cushion). ETN re-checked live at $335.85 — still ~6% below its 50-day (~$358), NO reclaim (actually lower than the open), so it stays benched exactly as the open handoff specified. Did not chase.

## Risk checks (MIDDAY 2026-12-18)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −3.97% (~3.26% above hard stop 232.61, recovered from the open's −4.25%), PG +17.67%, RSG +11.67%; SPY −3.15% (index-floor sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −3.97% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. PG/RSG already on trailing stops (server-managed auto-ratchet).
- **(c) Daily loss cap:** NOT triggered (book +0.86% on the day — up, not down).
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-18 midday, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~3.26% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-18)
- **Two open slots carried. NO conviction buy (0/3 this week).** ETN (the open's declined lead) re-checked live at midday → still below the 50-day, no reclaim → stays benched. No other high-conviction breaking catalyst at midday → NO new buy, correct per the midday mandate.
- **SPY sweep: action:none** — cash at the $10k cushion; SPY ~on target (held $52,994 vs target $53,228, within one share).
- **Events runway:** Fed funds 4.00–4.25% (chair Warsh), hawkish; **Jan-hike odds ~87%**. 10Y ~4.97% keeps rate pressure on FERG. Today risk-on relief bounce + **quad-witching** (quarterly options expiry → intraday volatility). MU/NKE reported AMC Thu → today's reaction story (neither a holding). Fed VC Bowman spoke ~11:00 ET.

## Handoff → market-close (Fri 2026-12-18, 3:00 PM CT / 4:00 PM ET)
- **Clock gate first:** `market_clock.py --slot market-close --wait` (winter cron `0 21 * * 1-5`); a close is NOT the close while Alpaca says the bell is >20 min away; claim + push before the scorecard.
- **★ MANDATORY daily close scorecard + Telegram push** — never skipped. Lead with plain-English up/down $ and %, vs SPY, ahead-or-behind. Base Fri 12/11: portfolio $95,331.22, SPY 705.35. Mid-session read: portfolio +0.53% WTD vs SPY +2.92%, alpha −2.39% (relief rally favors higher-beta names we don't hold).
- **★ Friday = FULL WEEKLY REVIEW owed** (separate weekly-review slot at 4:00 PM CT / 5:00 PM ET). Honest retro, alpha vs SPY, any dated changelog entry. Note the structural A/B (Option A diversified sleeve vs Option B more-SPY) is still open with Lauren — default Option A; an up-tape week like this is the designed-in cost of the defensive tilt, NOT a reason to switch unilaterally.
- **★ ETN — #1 watchlist, DECLINED twice today on entry** ($335.85 midday, still below 50-day ~$358). Buy only on a 50-day reclaim/stabilization. Thesis INTACT. Do NOT chase the breakdown.
- **★ FERG — closest-to-stop WATCH** (~3.26% above hard 232.61, recovered intraday). Macro/rate weakness, thesis intact. If it breaks, LET the hard stop work — do NOT pre-empt.
- **★ SPY same-day sweep (standing):** cash AT cushion → likely `action:none` unless a stop/trim frees cash. Re-run live at the close only if the market is still open.
- **★ +5% convert check:** only FERG carries a hard stop; convert only if it crosses ~$262.63 (far off). PG/RSG trailing floors ratchet server-side — re-read live.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered. Quad-witching → wider spreads, confirm any fill.
