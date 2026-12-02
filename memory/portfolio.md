# Portfolio

**Last updated:** 2026-12-02 16:00 ET (**MARKET-CLOSE routine**, Wed — no trades, closing marks). Clock gate: woke on the summer UTC alarm ringing ~56 min early (status EARLY at 15:04 EST), used `--wait` (under the 75-min window) → slept to 21:00 UTC: **DUE**; Alpaca `/v2/clock` is_open=false @ 16:00:13 ET (bell rung) → re-ran with clock flags → DUE, **CLAIMED** (owner market-close); claim pushed HEAD:main before the scorecard. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. No stop conversions triggered (FERG/NOC below their +5% lines), no sells, no buy (into Fri NFP / FOMC, nothing clears the gate), market closed → no SPY sweep.

---
**Prior update:** 2026-12-02 13:00 ET (MIDDAY, Wed — no trades). See research-log 2026-12-02 midday.

## Snapshot (2026-12-02 CLOSE — closing marks)
- **Equity:** **$97,983.68** · cash $10,495.23 (10.71%) · long_mv $87,488.45 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/01):** $97,529.62 → **day +$454.06 / +0.466%** (daily loss cap NOT in play — book is UP).
- **SPY:** 739.16 (12/01 close) → **738.845 (12/02 close)** = **−0.043%**. **Day alpha +0.51 pp** (ahead on the day).
- **Week-to-date** (week 11/30–12/04, day 3 of 5): baseline Fri 11/27 close (Alpaca) equity $97,475.95 / SPY 728.86 → equity **+$507.73 / +0.521%** vs **SPY +1.370%** → **WTD alpha −0.85 pp** (behind — SPY out-rallied our calmer book).
- **Daily loss cap:** not in play (day +0.466%).

## Positions (4 conviction stocks + 1 index-floor sleeve) — closing marks
| Symbol | Shares | Avg Cost | Close | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 259.83 | +3.88% | $11,432.52 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — $259.83, ~$2.80 away.** INTACT. |
| NOC | 18 | 544.37 | 565.61 | +3.90% | $10,180.98 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy PT $635. **+5% convert line ~$571.59 — $565.61, ~$5.98 away.** INTACT. |
| PG | 65 | 148.06 | 174.48 | +17.84% | $11,341.20 | **10% TRAILING (GTC)** floor `157.104` (hwm 174.56) | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. HOLD. |
| RSG | 44 | 218.00 | 248.78 | +14.12% | $10,946.32 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 738.82 | −2.75% | $43,590.38 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44.5% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.71%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,432.52 (~11.67% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (CLOSE 2026-12-02 — no trades)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.88%, NOC +3.90%, PG +17.84%, RSG +14.12% (from entry); SPY −2.75% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +3.88% ($259.83 vs +5% line ~$262.63, ~$2.80 away — crept up but did NOT reach the line), NOC +3.90% ($565.61 vs ~$571.59, ~$5.98 away). PG/RSG already trail (both VERIFIED active live). **★ FERG conversion carries to pre-market if it reclaims ≥~$262.63.**
- **(c) Daily loss cap:** not in play (day +0.466%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — VERIFIED live 2026-12-02 close, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, hwm 174.56, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, hwm 256.79, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (CLOSE 2026-12-02)
- **One open slot. NO clean gate-clearer bought.** DELL below its 50-day (falling knife, #6 fails) → WATCH. PANW above its 50-day (chase; high-multiple SaaS into the binaries) → WATCH-ONLY. HPE below its 50-day → WATCH (rejected 12/1 — below 50-day knife + beta ~1.5–1.7).
- **Events runway:** ★ Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE). Keep a high bar on fresh single-name beta all week.

## Handoff → pre-market (Thu 2026-12-03, 7:00 AM ET)
- **Clock gate first:** `market_clock.py --slot pre-market --wait --claim`.
- Re-verify exactly 4 open orders + SPY (59) unencumbered.
- **★ FERG +5% conversion watch (carries):** FERG $259.83 (~$2.80 under the $262.63 line). If it reclaims ≥~$262.63, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — ~$5.98 away.
- **SPY same-day sweep (standing):** if no stop freed cash, expect `action:none` (cash ~$495 above cushion).
- One open 5th slot — need a clean non-defensive ≥70 entry (none yet: DELL/HPE below 50-day, PANW a chase).
- **No fresh single-name beta into Fri NFP**; higher bar into the ~99%-priced Dec hike.
