# Portfolio

**Last updated:** 2026-12-07 09:35 ET (**MARKET-OPEN routine**, Mon · week 12/07–12/11, day 1 — **NO TRADES**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, ~3 min into the 9:30 AM ET window; winter cron `30 14`, real ring) → `/v2/clock` **is_open=true** (next_close 12/07 16:00) → **CLAIMED** (owner market-open), claim pushed HEAD:main before any order. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Open equity $97,816.74 · −$75.53 / −0.08% vs 12/04 close ($97,892.27).** NO stock buy (MAR held behind Dec 9–10 FOMC). FERG +3.19% — below its $262.63 convert line (~$4.52 away) → hard stop stands, no conversion. SPY sweep → **action:none** (cash $495 above the $10k cushion, <1 SPY share). All 4 theses INTACT.

---
**Prior update:** 2026-12-07 07:05 ET (PRE-MARKET, Mon · research only, market closed). Indicative equity $97,950.93. Regime STRONG RISK-OFF (AI/semi selloff; FOMC 1–2 days out). NO buy planned for the open; MAR held behind FOMC. See research-log 2026-12-07.

## Snapshot (2026-12-07 MARKET-OPEN — live Alpaca marks)
- **Equity:** **$97,816.74** · cash $10,495.23 (10.73%) · long_mv $87,321.51 · status ACTIVE, trading_blocked false. (buying_power $286,481 is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/04):** $97,892.27. Open **−$75.53 / −0.08%**.
- **SPY:** 728.16 (12/04 close) → **723.70 (live open)** = −0.61%. We're down less than the market at the open.
- **Week-to-date** (week 12/07–12/11, day 1 of 5): baseline Fri 12/04 close equity $97,861.00 / SPY 728.16. Day-1 open ≈ −0.05% vs SPY −0.61% → ahead ~0.56 pp (indicative; the Friday weekly review owns the official reconciliation).
- **Daily loss cap:** not in play (open −0.08%).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 258.11 | +3.19% | $11,356.84 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Argus $285, WF $295, BofA $320. Beta ~1.11. **+5% convert line $262.63 — ~$4.52 away.** INTACT. |
| NOC | 18 | 544.37 | 587.86 | +7.99% | $10,581.48 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; 3 new contracts last week (E-130J $1.13B, MDA $508.5M, AQS-24B sonar). Trailing. INTACT/strengthening. ★ defensive-classification flag. |
| PG | 65 | 148.06 | 177.18 | +19.67% | $11,516.70 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; TD Cowen Buy $193. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 253.81 | +16.43% | $11,167.86 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 723.70 | −4.75% | $42,698.30 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (12/07–12/11): 0 of 3.** **Cash buffer: 10.73%** ($10,495.23 — ~$495 above the $10k cushion, within one SPY share). Largest non-index single name FERG $11,356.84 (~11.61% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive.

## Risk checks (MARKET-OPEN 2026-12-07)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.19%, NOC +7.99%, PG +19.67%, RSG +16.43% (from entry); SPY −4.75% (index, no stop by design).
- **(b) Any position +5%+ needing hard→trailing conversion?** FERG +3.19% — still below its $262.63 line → hard stop 232.61 stands. NOC/PG/RSG already trail. No conversion today.
- **(c) Daily loss cap:** not in play (open −0.08%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-07 market-open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-07)
- **One open slot. NO buy (0/3 this week).** MAR (~70, the only gate-clearer) **held behind Dec 9–10 FOMC** per Friday's weekly-review decision — re-verify live POST-FOMC. WMB (~71) defensive-blocked. UPS (~69)/ITT (~66) below gate; ITT also has a liquidity flag. PANW extended → WATCH-ONLY. ALLY rejected.
- **Events runway:** ★ Dec 9–10 FOMC (~97–98% priced 25bp HIKE). AVGO earnings Wed 12/9 AMC (AI/semi read-through). Keep a high bar on fresh single-name beta into both.

## Handoff → midday (Mon 2026-12-07, 1:00 PM ET)
- **Clock gate first:** midday `market_clock.py --slot midday --claim` (1:00 PM ET). `/v2/clock` must be is_open=true before any order.
- **NO stock buy planned.** MAR held behind the FOMC; no fresh single-name beta into the hike / AVGO print. One slot stays open; weekly buys 0/3.
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$4.52 away at the open ($258.11).
- **SPY same-day sweep (standing):** action:none at the open (cash ~$495 above cushion, <1 SPY share). Re-run `spy_floor.py` live at midday; sweep only if a stop/trim frees cash.
- Re-verify exactly 4 open orders + SPY (59) unencumbered each run.
