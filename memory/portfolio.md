# Portfolio

**Last updated:** 2026-12-15 09:32 ET (**MARKET-OPEN routine**, Tue · week 12/14–12/18 day 2 — **NO TRADES**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, ~2.5 min after the 9:30 bell; winter cron `30 14`, real ring — NOT an early summer `30 13` alarm), `wait_seconds`=0. `/v2/clock` **is_open=true** → genuine open. `--claim --owner market-open` → **CLAIMED** (date 2026-12-15), pushed before any order. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **No stock buy — PANW (lead candidate) was DOWN −1.76% while SPY +0.42% → failed the pre-market "confirmed strength at a clean non-chase price" test → NO buy, stays on watchlist.** No sells, no conversions (FERG far from +5% line; NOC already trailing). **SPY sweep `action:none`** — cash within one SPY share of the $10k cushion. 4 stops intact.

**Account (live open, 09:32 ET):** equity **$94,745.87** · cash $10,495.23 (11.08%) · long_mv $84,250.64 (88.92%) · last_equity (prior-close basis) $94,586.86 → **intraday +$159.01 / +0.17%.** status ACTIVE, trading_blocked false. (buying_power $277,882.70 is a margin figure — book does not borrow.) SPY day +0.42% → book lagging the up-open by ~0.25 pp (defensive sleeve lags up-tapes by design; it is the open, not the scorecard). Loss cap NOT in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live OPEN marks
| Symbol | Shares | Avg Cost | Last | P/L % | Day % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 242.94 | −2.87% | +0.65% | $10,689.58 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Buy consensus. Beta ~1.11. **Sev-2 WATCH:** 3-session slide is MACRO/rate-sensitive (Dec 9 hike + 7%+ mortgages), NO company catalyst (Perplexity clean). Thesis INTACT. Recovering slightly today. **+5% convert line $262.63 — ~8.1% away.** Hard stop ~4.3% below the last. |
| NOC | 18 | 544.37 | 574.87 | +5.60% | +0.07% | $10,347.66 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; flood of fresh awards 12/10–14. Crossed +5% from entry but **already on a trailing stop** (converted 12/03) → no conversion. ★ defensive-classification flag (grandfathered). |
| PG | 65 | 148.06 | 172.24 | +16.33% | −0.28% | $11,195.60 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; TD Cowen Buy $193, RBC Buy $195. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 243.14 | +11.53% | −0.53% | $10,698.16 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy $275, Wells Fargo Buy $270, Stifel $274; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 699.99 | −7.87% | +0.37% | $41,299.41 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.6% of book. It IS the benchmark; green with the relief bounce. |

**Conviction sleeve: 4 of 5 — one open slot (carried, 8th+ week).** **Conviction buys used this week (12/14–12/18): 0 of 3.** **Cash buffer: 11.08%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share). Largest non-index single name PG $11,195.60 (~11.82% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive (beta ≥1.0); PANW (beta ~1.1) fits but failed the clean-entry/confirmed-strength test at the open.

## Performance (OPEN 2026-12-15, live)
- **Intraday:** equity $94,745.87 vs prior-close basis $94,586.86 → **+$159.01 / +0.17%.**
- **SPY day:** last 700.31 vs Mon 12/14 close 697.40 → **+0.42%.** Alpha intraday ~−0.25 pp (designed-in up-tape lag; the close owns the official scorecard).
- **Week-to-date (day 2 of 5):** rough WTD vs Fri 12/11 close $95,347.24 → ~−0.63%; SPY WTD vs 705.35 → ~−0.71%; alpha WTD ~+0.08 pp (intraday-rough; close reconciles).

## Risk checks (OPEN 2026-12-15)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −2.87%, NOC +5.60%, PG +16.33%, RSG +11.53% (from entry); SPY −7.87% (index-floor sleeve, no stop by design — EXEMPT, conviction-stocks-only).
- **(b) Any position +5%+ needing hard→trailing conversion?** NOC is +5.60% but **already on a 10% trailing stop** (converted 12/03) → no action. Only FERG carries a hard stop; at −2.87% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. No conversion today.
- **(c) Daily loss cap:** not triggered (intraday +0.17%, well inside the −3% line).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. (FERG weakness has no catalyst — macro/rate pressure, not a break.)

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-15 at open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (OPEN 2026-12-15)
- **One open slot. NO buy (0/3 this week) — carried.** PANW (lead) was −1.76% at the open vs SPY +0.42% → no confirmed strength, ~14% over its 50-day = chase risk → WATCH-only, actionable only on a confirmed reclaim that holds. AVGO AI-capex-scare-capped (~65); MA/V/META no clean ≥70 non-def entry; ULTA/HON sleeve-/gate-blocked.
- **PPI (Nov, 8:30 ET):** headline −0.1% m/m (in line) / +5.7% y/y (cool vs ~6.0%); **core +0.4% m/m hotter than +0.2%** → mildly hawkish on core, higher-for-longer intact. Tape held green through it.
- **SPY same-day sweep:** `action:none` — cash within one SPY share of the cushion. Re-run at midday only if a stop/trim frees cash.
- **Events runway:** ★ Wed 12/16 Retail Sales (Nov) 8:30 ET · Thu 12/17 jobless claims. Fed funds 4.00–4.25% (chair Warsh).

## Handoff → next midday (2026-12-15, 1:00 PM ET)
- **Clock gate first:** `market_clock.py --slot midday --wait` then `/v2/clock` is_open. Manage-what's-on slot.
- **★ PANW — re-check live.** Only actionable on a confirmed reclaim that holds (−1.76% at the open on hot core PPI). Still the lead for the open slot; NO chase. Keep the slot.
- **★ FERG (sev-2 WATCH).** ~8% below the +5% convert line; watch whether it holds above/returns to entry or drifts toward hard stop 232.61. Re-check for any delayed catalyst and whether PPI pressure resumes.
- **SPY same-day sweep (standing):** re-run `spy_floor.py`; place the plain SPY market order ONLY if cash is above the $10k cushion while the market is open. Not a weekly stock buy.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered. Trailing floors ratchet up on new highs — re-read live.
- **Daily loss cap:** blocks all new buys (incl. the SPY sweep) if the book turns down >3% intraday.
