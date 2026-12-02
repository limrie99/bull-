# Portfolio

**Last updated:** 2026-12-02 13:00 ET (**MIDDAY routine**, Wed — no trades, live marks). Clock gate: woke on the summer UTC alarm ringing early (status EARLY, ~54 min), used `--wait` (under the 75-min window) → re-checked at 18:00 UTC: **DUE + CLAIMED** (owner bull); the winter alarm will find the slot claimed and stand down. `/v2/clock` **is_open=true** (next_close 16:00 ET). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. No stop conversions triggered (FERG/NOC below their +5% lines), no sells, no buy (into the binaries, nothing clears the gate), SPY sweep `action:none`.

---
**Prior update:** 2026-12-02 09:33 ET (MARKET-OPEN, Wed — no trades). See research-log 2026-12-02 market-open.

## Snapshot (2026-12-02 midday — live intraday)
- **Equity:** **$98,099.74** · cash $10,495.23 (10.70%) · long_mv ~$87,604.51 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/01):** $97,529.62 → intraday **+$570.12 / +0.585%** (daily loss cap NOT in play — book is UP).
- **SPY:** 739.16 (12/01 close) → $740.27 live mark.
- **Week-to-date** (week 11/30–12/04, day 3 of 5): baseline Fri 11/27 close (Alpaca) $97,475.95 / SPY 728.86 → equity +$623.79 / +0.64% WTD (intraday; WTD alpha computed at the close).
- **Daily loss cap:** not in play (intraday +0.585%).

## Positions (4 conviction stocks + 1 index-floor sleeve) — live intraday marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 259.63 | +3.80% | $11,423.72 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — $259.63, ~$3.00 away.** INTACT. |
| NOC | 18 | 544.37 | 566.43 | +4.05% | $10,195.74 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy PT $635. **+5% convert line ~$571.59 — $566.43, ~$5.16 away.** INTACT. |
| PG | 65 | 148.06 | 174.00 | +17.52% | $11,310.00 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. HOLD. |
| RSG | 44 | 218.00 | 249.98 | +14.67% | $10,999.12 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 740.27 | −2.56% | $43,675.93 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44.5% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.70%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,423.72 (~11.6% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (MIDDAY 2026-12-02 — no trades)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.80%, NOC +4.05%, PG +17.52%, RSG +14.67% (from entry); SPY −2.56% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +3.80% ($259.63 vs +5% line ~$262.63, ~$3.00 away — crept up from +2.73% at the open but did NOT reach the line), NOC +4.05% ($566.43 vs ~$571.59, ~$5.16 away). PG/RSG already trail (both VERIFIED active live). **★ FERG conversion is the close top task if it reclaims ≥~$262.63.**
- **(c) Daily loss cap:** not in play (intraday +0.585%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — VERIFIED live 2026-12-02 midday, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-02)
- **One open slot. NO clean gate-clearer bought.** DELL −20% below its 50-day (falling knife, #6 fails) → WATCH. PANW above its 50-day (chase; high-multiple SaaS into the binaries) → WATCH-ONLY. HPE below its 50-day → WATCH.
- **Earnings blackout — OFF-LIMITS for new buys:** CRM + SNOW (report tonight 12/2 AMC).
- **Events runway:** Wed 12/2 ISM Services 10:00 ET (done — digest at close) + Bowman testimony; ★ Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~96–99% priced 25bp HIKE). 10Y >5%, NQ weak → higher bar on fresh single-name beta all week.

## Handoff → market-close (Wed 2026-12-02, 4:00 PM ET / 3:00 PM CT)
- **Clock gate first:** `market_clock.py --slot market-close --wait --claim`; Alpaca `/v2/clock` bell must be ≤20 min away (not a "close" while next_close >20 min out).
- **★ MANDATORY daily "How we're doing" scorecard + Telegram push (never skipped)** — lead with today's $/% vs SPY and whether we're ahead; compute WTD alpha (baseline Fri 11/27 close $97,475.95 / SPY 728.86).
- **★ FERG +5% conversion watch (carries):** FERG $259.63 (~$3.00 under the $262.63 line). If it reclaims ≥~$262.63 by the close, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — ~$5.16 away.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** if close run is still open and no stop freed cash, expect `action:none` (cash ~$495 above cushion).
- **No fresh single-name beta into Fri NFP**; higher bar into the ~99%-priced Dec hike.
