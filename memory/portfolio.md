# Portfolio

**Last updated:** 2026-12-07 16:02 ET (**MARKET-CLOSE routine**, Mon · week 12/07–12/11, day 1 — **NO TRADES**). Clock gate: `market_clock.py --slot market-close --wait` → **DUE** (16:01 EST, ~2 min after the 4:00 PM bell; winter cron `0 21`, real ring) → `/v2/clock` **is_open=false** (bell rang 16:00, next_close 12/08 16:00) → re-ran `--clock-is-open false` → scorecard can run → **CLAIMED** (owner market-close), claim pushed HEAD:main (4513b9e) before the scorecard. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Closing equity $96,951.79 · day −$940.48 / −0.961% vs 12/04 close ($97,892.27).** SPY −0.971% today → **alpha +0.010 pp (dead heat)**. Broad risk-off day into the FOMC; we matched the market. All 4 theses INTACT; no stock buy, no stop conversion, SPY sweep action:none.

---
**Prior update:** 2026-12-07 13:05 ET (MIDDAY, Mon · NO TRADES). Open equity $97,150.23, −0.76% vs 12/04 close. SPY sweep action:none. See research-log 2026-12-07.

## Snapshot (2026-12-07 MARKET-CLOSE — closing Alpaca marks)
- **Equity:** **$96,951.79** · cash $10,495.23 (10.83%) · long_mv $86,456.56 · status ACTIVE, trading_blocked false. (buying_power $284,059 is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 12/04):** $97,892.27. **Day −$940.48 / −0.961%.**
- **SPY:** 728.16 (12/04 close) → **721.09 (12/07 close)** = −0.971%. **Alpha today +0.010 pp** — essentially a dead heat; we moved with the market on a broad down day.
- **Week-to-date** (week 12/07–12/11, day 1 of 5): baseline 12/04 close equity $97,892.27 / SPY 728.16. WTD **−0.961% vs SPY −0.971% → alpha +0.010 pp** (indicative; the Friday weekly review owns the official reconciliation).
- **Daily loss cap:** not in play (day −0.96%, under the −3% line).

## Positions (4 conviction stocks + 1 index-floor sleeve) — closing marks
| Symbol | Shares | Avg Cost | Close | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 253.37 | +1.30% | $11,148.28 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Argus $285, WF $295, BofA $320. Beta ~1.11. **+5% convert line $262.63 — ~$9.26 away (fell today).** INTACT. |
| NOC | 18 | 544.37 | 570.14 | +4.73% | $10,262.52 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; 3 new contracts last week. Trailing. INTACT/strengthening. ★ defensive-classification flag. |
| PG | 65 | 148.06 | 176.77 | +19.39% | $11,490.05 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; TD Cowen Buy $193. Biggest winner + lone green today. HOLD. |
| RSG | 44 | 218.00 | 251.01 | +15.14% | $11,044.44 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 720.53 | −5.16% | $42,511.27 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (12/07–12/11): 0 of 3.** **Cash buffer: 10.83%** ($10,495.23 — within one SPY share of the $10k cushion). Largest non-index single name PG $11,490.05 (~11.85% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive.

## Risk checks (MARKET-CLOSE 2026-12-07)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +1.30%, NOC +4.73%, PG +19.39%, RSG +15.14% (from entry); SPY −5.16% (index, no stop by design, above −7%).
- **(b) Any position +5%+ needing hard→trailing conversion?** FERG +1.30% ($253.37) — below its $262.63 line → hard stop 232.61 stands. NOC/PG/RSG already trail. No conversion today.
- **(c) Daily loss cap:** not in play (day −0.96%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-07 close, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MARKET-CLOSE 2026-12-07)
- **One open slot. NO buy (0/3 this week).** MAR (~70, the only gate-clearer) **held behind Dec 9–10 FOMC** per Friday's weekly-review decision — re-verify live POST-FOMC. WMB (~71) defensive-blocked. UPS (~69)/ITT (~66) below gate; ITT also has a liquidity flag. PANW extended → WATCH-ONLY. ALLY rejected.
- **Events runway:** ★ Dec 9–10 FOMC (~97–98% priced 25bp HIKE). AVGO earnings Wed 12/9 AMC (AI/semi read-through). Keep a high bar on fresh single-name beta into both.

## Handoff → next pre-market (Tue 2026-12-08, 7:00 AM ET)
- **Clock gate first:** pre-market `market_clock.py --slot pre-market --claim` (7:00 AM ET). `/v2/clock` before any order.
- **Positions vs stops (none near breach):** NOC nearest (~6.3% above floor), RSG ~8.6%, FERG ~8.9%, PG ~10.2%. Held overnight with stops — do NOT flatten.
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$9.26 away at the close ($253.37).
- **MAR held behind the FOMC (standing):** re-verify live POST-FOMC. One slot open; weekly buys 0/3. No fresh single-name beta before the FOMC resolves.
- **SPY same-day sweep (standing):** action:none at close (cash on the $10k cushion). Re-run `spy_floor.py` live at the open if a stop/trim frees cash.
- Re-verify exactly 4 open orders + SPY (59) unencumbered each run.
