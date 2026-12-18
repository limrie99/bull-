# Portfolio

**Last updated:** 2026-12-18 09:35 ET (**MARKET-OPEN routine**, Fri · week 12/14–12/18 day 5 — **no trades**: ETN re-validated live and DECLINED on entry quality; no sells, no stop edits, no SPY sweep). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, 3 min after the 9:30 ET bell; winter cron `30 14 * * 1-5`, real winter ring), `wait_seconds`=0. `/v2/clock` **is_open=true** (next_close 16:00 ET). Slot-stamp: market-open `--claim --owner market-open` **CLAIMED** (2026-12-18). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **SPY sweep: action:none** — cash at the $10k cushion, nothing idle. **No Telegram** (no conviction trade / stop event; mandatory push is the close).

**Account (live, 09:35 ET):** equity **$94,834.85** · cash **$10,233.96 (10.79%)** · long_mv $84,600.89 (89.21%) · last_equity (prior close Thu 12/17) $95,019.40 → **day −$184.55 / −0.19%**. status ACTIVE, trading_blocked false. Loss cap NOT in play (mild risk-off open, far from −3%). **Week-to-date** (vs Fri 12/11 close base $95,331.22): **−0.52%**; SPY week (vs 705.35, live ~716.24) **+1.54%** → **alpha week −2.06%** (relief/oversold-bounce tape favors higher-beta names we don't hold; our defensive tilt + big SPY sleeve lags the up-move).

## Positions (3 conviction stocks + 1 index-floor sleeve) — LIVE marks 09:35 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 239.50 | −4.25% | $10,537.78 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; raised outlook on the call. Beta ~1.11. **Closest-to-stop (~2.75% above 232.61).** Weakness purely macro/rate (10Y ~4.97%), thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 172.03 | +16.19% | $11,181.62 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Dec 15–16 upgrades (Piper OW $194; Citi top pick $205); Dec 16 Wells Fargo trim $196→$188 kept Buy; Jefferies Buy $196. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 241.88 | +10.96% | $10,642.94 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Dec 16 Barclays Overweight PT $274. HOLD. |
| SPY | 73 | 749.5411 | 716.235 | −4.44% | $52,262.16 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.1% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried** (NOC exit + long-carried). **Conviction buys used this week (12/14–12/18): 0 of 3.** **Cash buffer: 10.79%** ($10,233.96 — at the $10k cushion; nothing to sweep). Largest non-index single name PG $11,181.62 (~11.79% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.1% of book.

## Today's realized trades
- **(market-open) NO trades.** ETN (lead candidate) re-validated live → **DECLINED on entry quality** (signals/thesis intact, but ~6.6% below its 50-day = fresh breakdown, + a fresh Dec 15 Wells Fargo downgrade, into a risk-off/quad-witching tape — knife-catch on a beta-1.17 name). Stays #1 watchlist, buy on a 50-day reclaim/stabilization. No sells, no +5% conversions, SPY sweep action:none (cash at cushion).

## Risk checks (MARKET-OPEN 2026-12-18)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −4.25% (~2.75% above hard stop 232.61), PG +16.19%, RSG +10.96%; SPY −4.44% (index-floor sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −4.25% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. PG/RSG already on trailing stops (server-managed auto-ratchet).
- **(c) Daily loss cap:** NOT triggered (book −0.19% on the day).
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-18 open, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~2.75% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-18)
- **Two open slots carried. NO conviction buy (0/3 this week).** ETN was the live lead and the first non-defensive ≥70-on-the-math name in weeks, but the entry failed cleanliness (breakdown below the 50-day + Dec 15 WF downgrade into a risk-off tape). Did NOT chase. Did NOT manufacture a signal.
- **SPY sweep: action:none** — cash at the $10k cushion; SPY ~on target (55.1% held vs 55.33% target).
- **Events runway:** Fed funds 4.00–4.25% (chair Warsh), hawkish; **Jan-hike odds ~87%**. 10Y ~4.97% keeps rate pressure on FERG. Today risk-off/hawkish + **quad-witching** (quarterly options expiry → intraday volatility). MU/NKE reported AMC Thu → today's reaction story (neither a holding). Fed VC Bowman speaks ~11:00 ET.

## Handoff → midday (Fri 2026-12-18, 12:00 PM CT / 1:00 PM ET)
- **Clock gate first:** `market_clock.py --slot midday --wait` (winter cron `0 18 * * 1-5`); verify `/v2/clock` is_open=true; claim + push before any order.
- **★ ETN — #1 watchlist, DECLINED today on entry.** Re-check live at midday ONLY if it reclaims/holds the 50-day (~$358) or clearly stabilizes AND the tape calms; otherwise it stays benched. Do NOT chase the breakdown. Thesis INTACT. If bought later: 1/3 weekly, sleeve 3→4, defensive unchanged, −7% hard stop ~$311.
- **★ FERG — closest-to-stop WATCH** (~2.75% above hard 232.61). Macro/rate weakness, thesis intact. If it breaks intraday, LET the hard stop work — do NOT pre-empt.
- **★ SPY same-day sweep (standing):** cash AT cushion → likely `action:none` unless a stop/trim frees cash above it. Re-run live; SPY market order only if it says buy. Not a weekly stock buy.
- **★ +5% convert check:** only FERG carries a hard stop; convert only if it crosses ~$262.63 (far off). PG/RSG trailing floors ratchet server-side — re-read live.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered. Quad-witching → wider spreads, confirm any fill.
- **Week scorecard (Fri weekly-review owes it):** base Fri 12/11 — portfolio $95,331.22, SPY 705.35. Into Fri 12/18 we trail: portfolio −0.52% WTD vs SPY +1.54%, alpha −2.06%. The gap is the relief rally favoring higher-beta names we don't hold.
