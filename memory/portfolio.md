# Portfolio

**Last updated:** 2026-12-03 13:01 ET (**MIDDAY routine**, Thu — 1 stop-management action, market open). Clock gate: `market_clock.py --slot midday --claim --owner midday` → **DUE** (13:01 EST, 1.13 min after bell, winter cron, real ring) → **CLAIMED** (owner midday); `/v2/clock` is_open=true. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **★ NOC CONVERTED: +7.34% (well past +5%) → cancelled −7% hard stop (506.26), placed 10% trailing stop (floor 525.81, hwm 584.235, qty 18, GTC).** No other conversions (FERG +3.93%, below its +5% line). No sells (all 4 theses INTACT). No buy (WMB still deferred past Fri NFP — binary-macro near-veto). SPY sweep `action:none` (cash ~$495 above cushion).

---
**Prior update:** 2026-12-03 09:33 ET (MARKET-OPEN, Thu — no trades). See research-log 2026-12-03 / portfolio history.

## Snapshot (2026-12-03 MIDDAY — live intraday marks)
- **Equity:** **$98,219.62** · cash $10,495.23 (10.69%) · long_mv $87,724.39 · status ACTIVE, trading_blocked false. (buying_power is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/02):** $97,978.59. Intraday **+0.246%** (+$241.03) — book recovered from the morning down-tape; now green on the day.
- **SPY:** 738.845 (12/02 close) → ~739.76 (live) → today **+0.124%**. (At open it was ~733.3 / −0.75%; it has rallied back.)
- **Week-to-date** (week 11/30–12/04, day 4 of 5): baseline Fri 11/27 close equity $97,475.95 / SPY 728.86. Equity +0.763% vs SPY +1.496% → **WTD alpha ≈ −0.73 pp** (behind — SPY's rally this week outran our calmer book). Intraday indicative; reconcile at close.
- **Daily loss cap:** intraday +0.246% (up). NOT in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Live | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 259.94 | +3.93% | $11,437.36 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; BofA PT $320, Argus $285. Beta ~1.11. **+5% convert line $262.63 — ~$2.69 away.** INTACT. |
| NOC | 18 | 544.37 | 584.33 | +7.34% | $10,517.94 | **10% TRAILING (GTC)** floor `525.8115` (hwm 584.235) | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy E-130J; ~$1.6B PAC-3; Buy PT $635. **CONVERTED to trailing at midday (+7.34%).** INTACT. |
| PG | 65 | 148.06 | 174.19 | +17.65% | $11,322.35 | **10% TRAILING (GTC)** floor `157.104` (hwm 174.56) | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193, BNP $197. HOLD. |
| RSG | 44 | 218.00 | 245.47 | +12.60% | $10,800.90 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 739.76 | −2.63% | $43,645.84 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.69%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,437.36 (~11.65% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (MIDDAY 2026-12-03)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.93%, NOC +7.34%, PG +17.65%, RSG +12.60% (from entry); SPY −2.63% (index, no stop by design). No 4-hour-news check needed (no position near/under −7%).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** ✅ **NOC +7.34% → CONVERTED** (cancelled hard `59a67c62` @ 506.26, placed trailing `b8612a89` floor 525.8115 / hwm 584.235, qty 18, GTC — verified resting). FERG +3.93% still below its $262.63 line (hard stop stands). PG/RSG already trail.
- **(c) Daily loss cap:** not in play (day +0.246%, up).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-03 midday, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **525.8115**, hwm 584.235, trail 10%, GTC, resting. qty 18. (Converted this run from the −7% hard stop.)
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, hwm 174.56, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, hwm 256.79, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-03)
- **One open slot. NO clean gate-clearer bought.** WMB (~71 B+, 3 signals: #3 gas/LNG/data-center demand, #4 director insider buy ~$979K 11/25, #6 clean uptrend) is the lead bench idea but DEFERRED past Fri NFP (binary-macro near-veto on fresh beta; also pending live-beta sleeve check). DELL/HPE below 50-day (falling knives) → WATCH. PANW above 50-day (chase; high-multiple SaaS into the binaries) → WATCH-ONLY.
- **Events runway:** ★ Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE). Keep a high bar on fresh single-name beta all week.

## Handoff → market-close (Thu 2026-12-03, 4:00 PM ET)
- **Clock gate first:** `market_clock.py --slot market-close --claim --owner market-close`; a close run is not the close while Alpaca says the bell is >20 min away.
- **Daily close message is MANDATORY** (plain-English scorecard + Telegram) — never skipped.
- Re-verify exactly 4 open orders + SPY (59) unencumbered. NOC now trails (floor 525.81) — PG/RSG/NOC trailing, FERG hard.
- FERG convert at ≥$262.63 (~$2.69 away at midday) if it crosses and holds into the close.
- **SPY same-day sweep (standing):** if the market is still open at the close run and no stop freed cash, expect `action:none` (cash ~$495 above cushion). Reconcile WTD alpha at the official close.
- **No fresh single-name beta into Fri NFP** (WMB waits — revisit after the print; verify live beta for the sleeve cap before any buy).
- **★ Carry the NOC defensive-classification flag** into the Friday weekly review (do not force-sell NOC — grandfathered).
