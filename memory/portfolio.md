# Portfolio

**Last updated:** 2026-12-08 13:03 ET (**MIDDAY routine**, Tue · week 12/07–12/11, day 2 — **NO TRADES**). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (13:03 EST, +3.0 min into the 1:00 PM ET window; winter cron `0 18`, real ring), **CLAIMED** (owner bull). `/v2/clock` **is_open=true** (next_close 12/08 16:00). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Live equity $97,186.35 · intraday +$109.47 / +0.11% vs Alpaca last_equity ($97,076.88).** No stock buy (MAR/ULTA held behind Wed FOMC/AVGO/ADBE + Thu CPI), no FERG stop conversion (below $262.63), no SPY sweep (cash on cushion → `spy_floor.py` action:none), no sells (all 4 theses INTACT).

---
**Prior update:** 2026-12-08 09:33 ET (MARKET-OPEN, Tue · NO TRADES). Intraday +$57.55 / +0.06%. See research-log 2026-12-08 open.

## Snapshot (2026-12-08 MIDDAY — live Alpaca marks)
- **Equity:** **$97,186.35** · cash $10,495.23 (10.80%) · long_mv $86,691.12 · status ACTIVE, trading_blocked false. (buying_power $284,716 is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity):** $97,076.88. **Intraday +$109.47 / +0.11%.**
- **SPY:** 721.09 (12/07 close) → **723.74 (live)** = +0.37% intraday. We +0.11% → lag the bounce by ~0.26 pp (defensive book muted on a green day); early/mid-session noise, not a signal.
- **Week-to-date** (week 12/07–12/11, day 2 of 5): baseline 12/04 close equity $97,892.27 / SPY 728.16. Indicative WTD **−0.72% vs SPY −0.61%** (Friday weekly review owns the official reconciliation).
- **Daily loss cap:** not in play (intraday +0.11%, nowhere near the −3% line).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live marks
| Symbol | Shares | Avg Cost | Live | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 255.15 | +2.01% | $11,226.60 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Argus $285, WF $295, BofA $320. Beta ~1.11. **+5% convert line $262.63 — ~$7.48 away.** INTACT. |
| NOC | 18 | 544.37 | 573.21 | +5.30% | $10,317.69 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; fresh contract flow (MDA BMD, Navy Virginia-class, E-130J). Trailing. INTACT/strengthening. ★ defensive-classification flag. |
| PG | 65 | 148.06 | 176.62 | +19.29% | $11,480.49 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; TD Cowen/RBC Buy. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 249.22 | +14.32% | $10,965.68 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 723.74 | −4.74% | $42,700.66 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (12/07–12/11): 0 of 3.** **Cash buffer: 10.80%** ($10,495.23 — within one SPY share of the $10k cushion). Largest non-index single name PG $11,480.49 (~11.81% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive (beta ≥1.0).

## Risk checks (MIDDAY 2026-12-08)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +2.01%, NOC +5.30%, PG +19.29%, RSG +14.32% (from entry); SPY −4.74% (index, no stop by design, above −7%).
- **(b) Any position +5%+ needing hard→trailing conversion?** Only FERG carries a hard stop; +2.01% ($255.15) < convert line $262.63 → hard stop 232.61 stands. NOC (+5.30%)/PG/RSG already trail; no new high-water demanded a floor change. No conversion today.
- **(c) Daily loss cap:** not in play (intraday +0.11%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-08 midday, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-08)
- **One open slot. NO buy (0/3 this week).** MAR (~70) and ULTA (~71) both HELD behind the Wed FOMC + AVGO/ADBE AMC + Thu CPI — re-verify live POST-event. WMB (~71) defensive-blocked. UPS/ITT below gate; ITT liquidity flag. PANW extended → WATCH-ONLY. MRVL falling knife → AVOID.
- **Events runway:** ★ Wed 12/9 FOMC decision + SEP/dots 2:00 ET + presser (~98% priced 25bp HIKE), AVGO earnings Wed AMC (~9.8% implied), ADBE AMC; Thu 12/10 Nov CPI 8:30 ET. Keep a near-veto on fresh single-name beta into both. ★ DATE-FLAG: memory says "Dec 9–10 FOMC"; Perplexity sources say Dec 8–9 w/ decision Wed 12/9 — either way the binary is WEDNESDAY. Flagged for Friday weekly review.

## Handoff → market-close (Tue 2026-12-08, 4:00 PM ET)
- **Clock gate first:** market-close `market_clock.py --slot market-close --claim`. `/v2/clock` not the close until the bell is within 20 min.
- **Mandatory daily "How we're doing" scorecard + Telegram** — plain-English, up/down vs SPY, even on a quiet no-trade day. Never skipped.
- **Positions vs stops (none near breach):** NOC nearest (~6.4% above floor), RSG ~8.7%, FERG ~9.3%, PG ~9.9%. Held with stops — do NOT flatten.
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$7.48 away at midday ($255.15).
- **MAR + ULTA held behind the Wed binary (standing):** re-verify live POST-event. No fresh single-name beta before the FOMC resolves.
- **SPY same-day sweep (standing):** action:none at midday (cash on the $10k cushion). Re-run `spy_floor.py` live if a stop/trim frees cash.
- Re-verify exactly 4 open orders + SPY (59) unencumbered each run.
