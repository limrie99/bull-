# Portfolio

**Last updated:** 2026-12-02 07:05 ET (**PRE-MARKET routine**, Wed — research only, no trades, market closed). Clock gate: `market_clock.py --slot pre-market --claim --owner pre-market` → **DUE** (07:03 EST, real winter ring) → **CLAIMED**; claim pushed `HEAD:main` (7c3328a→1d99a44) BEFORE the research fan-out. Alpaca `/v2/clock` **is_open=false** (next_open 12/02 09:30) → research only. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. Marks below are live pre-market indicative.

---
**Prior update:** 2026-12-01 16:00 ET (MARKET-CLOSE, Tue — no trades, final EOD marks). See research-log 2026-12-01 market-close.

## Snapshot (2026-12-02 pre-market — live indicative)
- **Equity:** **$97,595.57** · cash $10,495.23 (10.76%) · long_mv $87,100.34 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/01):** $97,529.62.
- **SPY:** 739.16 (12/01 close) → $738.35 pre-market indicative mark.
- **Week-to-date** (week 11/30–12/04, day 3 of 5): baseline Fri 11/27 close (Alpaca) $97,475.95 / SPY 728.86. (Pre-market; WTD alpha computed at the close.)
- **Daily loss cap:** not in play (pre-market, market closed).

## Positions (4 conviction stocks + 1 index-floor sleeve) — pre-market indicative marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 258.72 | +3.44% | $11,383.68 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — $258.72, ~$3.91 away.** INTACT. |
| NOC | 18 | 544.37 | 554.95 | +1.94% | $9,989.10 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy PT $635. **+5% convert line ~$571.59 — $554.95, ~$16.6 away.** INTACT. |
| PG | 65 | 148.06 | 173.67 | +17.30% | $11,288.55 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. HOLD. |
| RSG | 44 | 218.00 | 247.19 | +13.39% | $10,876.36 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 738.35 | −2.82% | $43,562.78 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44.6% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.76%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,383.68 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (PRE-MARKET 2026-12-02 — research only)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.44%, NOC +1.94%, PG +17.30%, RSG +13.39% (from entry); SPY −2.82% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +3.44% ($258.72 vs +5% line ~$262.63, ~$3.91 away), NOC +1.94% ($554.95 vs ~$571.59). PG/RSG already trail (both VERIFIED active live). **★ FERG conversion is the market-open top task if it reclaims ≥~$262.63.**
- **(c) Daily loss cap:** not in play (pre-market, market closed).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — VERIFIED live 2026-12-02 pre-market, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (PRE-MARKET 2026-12-02)
- **One open slot. NO clean gate-clearer.** ★ My independent Alpaca 50-day check overturned the scout's DELL pick: DELL −20.2% BELOW its 50-day (falling knife, #6 fails) → WATCH, not a buy. PANW still WATCH-ONLY (+8.2% above the 50-day = chase into the binaries). HPE −16.5% below its 50-day → WATCH, below gate.
- **Earnings blackout — OFF-LIMITS for new buys:** CRM + SNOW (report tonight 12/2 AMC, confirmed). NTAP/MRVL/OKTA/MDB reported 12/1 AMC (now behind them; no clean gate-clearer).
- **Events runway:** Wed 12/2 ADP 8:15 + ★ ISM Services 10:00 ET (binary) + Bowman testimony; ★ Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~96–99% priced 25bp HIKE). 10Y >5%, NQ −1% → higher bar on fresh single-name beta all week.

## Handoff → market-open (Wed 2026-12-02, ~09:30 ET)
- **Clock gate first:** `market_clock.py --slot market-open --claim --owner market-open`; confirm `/v2/clock` is_open=true before any order.
- **★ FERG +5% conversion watch (TOP TASK):** FERG at $258.72 (~$3.91 under the $262.63 line). If it reclaims ≥~$262.63 at the open, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — ~$16.6 away.
- **NO fresh single-name beta into the binaries** (ADP 8:15, ISM Services 10:00 ET, NFP Fri); read the 10:00 ISM + Bowman before any discretionary move; higher bar into the ~99%-priced Dec hike.
- **PANW** — WATCH-ONLY, do NOT chase. Only a genuine pullback into $367–380 that holds + re-scores ≥70 is actionable.
- **DELL / HPE** — WATCH, NOT buys (both well below their 50-day). Need a decisive 50-day reclaim before re-scoring.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** cash ~$495 above cushion → expect action:none unless a stop/trim frees cash.
