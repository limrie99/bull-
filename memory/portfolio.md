# Portfolio

**Last updated:** 2026-12-02 09:33 ET (**MARKET-OPEN routine**, Wed — no trades, live marks). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:33 EST, real winter ring, exit 0); `/v2/clock` **is_open=true** (next_close 16:00 ET). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. No stop conversions triggered (FERG/NOC below their +5% lines), no sells, no buy (no clean gate-clearer into the binaries), SPY sweep `action:none`.

---
**Prior update:** 2026-12-02 07:05 ET (PRE-MARKET, Wed — research only, no trades). See research-log 2026-12-02 pre-market.

## Snapshot (2026-12-02 market-open — live intraday)
- **Equity:** **$97,645.18** · cash $10,495.23 (10.75%) · long_mv ~$87,136 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/01):** $97,529.62 → intraday **+$115.56 / +0.12%** (daily loss cap NOT in play).
- **SPY:** 739.16 (12/01 close) → $738.76 live mark.
- **Week-to-date** (week 11/30–12/04, day 3 of 5): baseline Fri 11/27 close (Alpaca) $97,475.95 / SPY 728.86. (Intraday; WTD alpha computed at the close.)
- **Daily loss cap:** not in play (intraday +0.12%).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live intraday marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 256.94 | +2.73% | $11,305.36 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — $256.94, ~$5.69 away.** INTACT. |
| NOC | 18 | 544.37 | 559.76 | +2.83% | $10,075.68 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy PT $635. **+5% convert line ~$571.59 — $559.76, ~$11.83 away.** INTACT. |
| PG | 65 | 148.06 | 172.36 | +16.41% | $11,203.40 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. HOLD. |
| RSG | 44 | 218.00 | 249.21 | +14.31% | $10,965.02 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 738.76 | −2.76% | $43,586.84 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44.6% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.75%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,305.36 (~11.6% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (MARKET-OPEN 2026-12-02 — no trades)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +2.73%, NOC +2.83%, PG +16.41%, RSG +14.31% (from entry); SPY −2.76% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +2.73% ($256.94 vs +5% line ~$262.63, ~$5.69 away), NOC +2.83% ($559.76 vs ~$571.59, ~$11.83 away). PG/RSG already trail (both VERIFIED active live). **★ FERG conversion is the midday/close top task if it reclaims ≥~$262.63.**
- **(c) Daily loss cap:** not in play (intraday +0.12%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — VERIFIED live 2026-12-02 market-open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-02)
- **One open slot. NO clean gate-clearer bought.** DELL −20% below its 50-day (falling knife, #6 fails) → WATCH. PANW +8% above its 50-day (chase; high-multiple SaaS into the binaries) → WATCH-ONLY. HPE −16% below its 50-day → WATCH.
- **Earnings blackout — OFF-LIMITS for new buys:** CRM + SNOW (report tonight 12/2 AMC).
- **Events runway:** Wed 12/2 ISM Services 10:00 ET (binary) + Bowman testimony ~10:00; ★ Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~96–99% priced 25bp HIKE). 10Y >5%, NQ weak → higher bar on fresh single-name beta all week.

## Handoff → midday (Wed 2026-12-02, ~13:00 ET)
- **Clock gate first:** `market_clock.py --slot midday --wait`; confirm `/v2/clock` is_open=true.
- **★ FERG +5% conversion watch (TOP TASK, carries):** FERG at $256.94 (~$5.69 under the $262.63 line). If it reclaims ≥~$262.63, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — ~$11.83 away.
- **Read the 10:00 ISM Services + Bowman reaction** before any discretionary move. **NO fresh single-name beta into the binaries** (ISM today, NFP Fri); higher bar into the ~99%-priced Dec hike.
- **PANW** — WATCH-ONLY, do NOT chase (pullback to $367–380 that holds + re-scores ≥70 only). **DELL / HPE** — WATCH, NOT buys (both well below their 50-day).
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** cash ~$495 above cushion → expect action:none unless a stop/trim frees cash.
