# Portfolio

**Last updated:** 2026-12-07 07:05 ET (**PRE-MARKET routine**, Mon · NEW week 12/07–12/11 — research only, no trades, market closed). Clock gate: `market_clock.py --slot pre-market --wait` → **DUE** (07:03 EST, 3 min into the 7 AM ET window; winter cron `0 12`, real ring) → `/v2/clock` **is_open=false** (next_open 12/07 09:30) → **CLAIMED** (owner pre-market), claim pushed HEAD:main (5884ca4→a521786) before the research fan-out. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Pre-market equity $97,950.93 (indicative) · +$58.66 / +0.06% vs 12/04 close ($97,892.27).** 4-agent fan-out (macro/earnings/position/scout, all returned; data confirmed genuinely 2026 — no stale-year caveat). **Regime: STRONG RISK-OFF (global AI/semi selloff; FOMC hike 1–2 days out).** All 4 theses INTACT (NOC strengthening — 3 new contracts). **NO buy for the open** (MAR ~70 held behind FOMC; WMB defensive-blocked). FERG +5% conversion still armed (~$3.80 away). SPY sweep → action:none (market closed; re-check at open).

---
**Prior update:** 2026-12-04 16:02 ET (MARKET-CLOSE, Fri · NFP day — no trades). CLOSE equity $97,861.00, day −0.525%, SPY −1.47%, day alpha ≈ +0.95 pp. See research-log 2026-12-04.

## Snapshot (2026-12-07 PRE-MARKET — indicative marks, market closed)
- **Equity:** **$97,950.93** (pre-market indicative) · cash $10,495.23 (10.72%) · long_mv ~$87,455.70 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/04):** $97,892.27. Pre-market **+$58.66 / +0.06%** (thin indicative mark).
- **SPY:** 728.16 (12/04 close) → **727.82 (pre-market mark)**. Thin — real read comes at the open.
- **Week-to-date** (week 12/07–12/11, day 1 of 5): baseline Fri 12/04 close equity $97,861.00 / SPY 728.16. Day-1 pre-market read ~flat. The Friday 5 PM weekly review owns the official reconciliation.
- **Daily loss cap:** not in play (pre-market +0.06%).

## Positions (4 conviction stocks + 1 index-floor sleeve) — pre-market marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 258.83 | +3.48% | $11,388.52 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Argus $285, WF $295, BofA $320. Beta ~1.11. **+5% convert line $262.63 — ~$3.80 away.** INTACT. |
| NOC | 18 | 544.37 | 586.00 | +7.65% | $10,548.00 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; **3 NEW contracts this week (E-130J $1.13B, MDA $508.5M, AQS-24B sonar).** Trailing. INTACT/strengthening. ★ defensive-classification flag. |
| PG | 65 | 148.06 | 177.24 | +19.71% | $11,520.60 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; TD Cowen Buy $193. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 251.30 | +15.28% | $11,057.20 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 727.82 | −4.20% | $42,941.38 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (12/07–12/11): 0 of 3.** **Cash buffer: 10.72%** ($10,495.23 — ~$495 above the $10k cushion, within one SPY share). Largest non-index single name PG $11,520.60 (~11.76% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive.

## Risk checks (PRE-MARKET 2026-12-07)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.48%, NOC +7.65%, PG +19.71%, RSG +15.28% (from entry); SPY −4.20% (index, no stop by design).
- **(b) Any position +5%+ needing hard→trailing conversion?** FERG +3.48% — still below its $262.63 line → hard stop 232.61 stands. NOC/PG/RSG already trail. No conversion (market closed anyway).
- **(c) Daily loss cap:** not in play (pre-market +0.06%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-07 pre-market, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (PRE-MARKET 2026-12-07)
- **One open slot. NO buy planned (0/3 this week).** MAR (~70, the only gate-clearer) **held behind Dec 9–10 FOMC** per Friday's weekly-review decision — re-verify live POST-FOMC. WMB (~71) defensive-blocked. UPS (~69)/ITT (~66) below gate; ITT also has a liquidity flag. PANW extended → WATCH-ONLY. ALLY rejected.
- **Events runway:** ★ Dec 9–10 FOMC (~97–98% priced 25bp HIKE). AVGO earnings Wed 12/9 AMC (AI/semi read-through). Keep a high bar on fresh single-name beta into both.

## Handoff → market-open (Mon 2026-12-07, 9:30 AM ET)
- **Clock gate first:** market-open `market_clock.py --slot market-open --claim` (9:30 AM ET). `/v2/clock` must be is_open=true before any order.
- **NO stock buy planned.** MAR held behind the FOMC; no fresh single-name beta into the hike / AVGO print. One slot stays open; weekly buys 0/3.
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$3.80 away at pre-market.
- **SPY same-day sweep (standing):** expect action:none (cash ~$495 above cushion, <1 SPY share) unless a stop/trim frees cash. Re-run `spy_floor.py` live at the open.
- Re-verify exactly 4 open orders + SPY (59) unencumbered each run.
