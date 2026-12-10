# Portfolio

**Last updated:** 2026-12-10 09:33 ET (**MARKET-OPEN routine**, Thu · week 12/07–12/11, day 4 — **NO TRADES**). Clock gate: `market_clock.py --slot market-open --claim` → **DUE** (09:32 EST, ~2.5 min after the 9:30 bell; winter cron `30 14`, real ring — not the summer `30 13` alarm), `--claim` → **CLAIMED** (owner bull), claim pushed HEAD:main before any order. `/v2/clock` **is_open=true** → genuine open. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **★ Nov CPI (8:30 ET) printed IN-LINE-to-cool:** headline −0.1% m/m / 3.7% y/y (in line), core +0.2% m/m / 2.9% y/y (in line, NOT the hot ≥0.3%/≥3.0% trigger) → binary near-veto lifted, no hawkish shock. Tape still mildly risk-off (SPY ~722, −0.3%; NQ led the overnight downside). **No buy:** ULTA (sole gate-clearer ~72) trading ~$644.95 (Alpaca tape; open 653.06 → intraday low 644.25), **DOWN ~2% from the $658 pre-market ref, sitting at its low in a risk-off tape — NOT a clean entry that holds**; held for a stabilize/reclaim (midday or later), not chased lower. FERG +5% conversion **NOT triggered** ($256.68 < convert line $262.63). SPY sweep **action:none** (cash within one share of the $10k cushion). No orders placed, cancelled, or converted.

**Account (live, ~09:33 ET):** equity **$96,983.62** · cash $10,495.23 (10.82%) · long_mv $86,488.39 · last_equity (12/09 official close) $97,436.15 → **intraday −$452.53 / −0.46%** (loss cap NOT in play vs −3% line; SPY ~−0.3% to −0.5% intraday, book roughly tracking — SPY sleeve is 44% of the book). status ACTIVE, trading_blocked false. (buying_power $284,148 is a margin figure — book does not borrow.)

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Cur | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 256.675 | +2.62% | $11,293.70 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; consensus PT ~$291. Beta ~1.11. **+5% convert line $262.63 — ~$5.96 away (pulled back from pre-mkt $259.67).** INTACT. |
| NOC | 18 | 544.37 | 571.54 | +4.99% | $10,287.72 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; fresh contract flow. Already trailing (converted 12/03). INTACT. ★ defensive-classification flag. |
| PG | 65 | 148.06 | 175.37 | +18.45% | $11,399.05 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; RBC Buy PT→$195 (12/8). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 248.67 | +14.07% | $10,941.48 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Stifel raised $274 Buy (12/8), MS $228→$230 (12/9); Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 721.465 | −5.04% | $42,566.44 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.9% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (12/07–12/11): 0 of 3.** **Cash buffer: 10.82%** ($10,495.23 — within one SPY share of the $10k cushion). Largest non-index single name PG $11,399.05 (~11.75% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive (beta ≥1.0); ULTA (beta ~1.1) qualifies on that test.

## Risk checks (MARKET-OPEN 2026-12-10)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +2.62%, NOC +4.99%, PG +18.45%, RSG +14.07% (from entry); SPY −5.04% (index, no stop by design, above −7%).
- **(b) Any position +5%+ needing hard→trailing conversion?** Only FERG carries a hard stop; +2.62% ($256.675) < convert line $262.63 (~$5.96 short) → hard stop 232.61 stands. NOC +4.99% is already on a 10% trailing stop (converted 12/03) and is a hair under +5% on price alone — no action (already trailing). No conversion today.
- **(c) Daily loss cap:** not in play (intraday −0.46%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-10 at open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-10)
- **One open slot. NO buy (0/3 this week).** CPI cleared benign → the macro near-veto is lifted, but the lead gate-clearer ULTA (~72, 3 signals, non-defensive beta ~1.1) is NOT offering a clean entry: it is DOWN ~2% at its intraday low in a risk-off tape, not a base that holds. The plan was explicit — buy only on a clean non-extended entry that holds, never a knife-catch into weakness. Re-score ULTA live at midday; buy only if it stabilizes/reclaims and re-scores ≥70.
- **Events runway:** ✔ Wed 12/9 FOMC — 25bp hike, flat close. ✔ AVGO (big AI beat, +guide) + ADBE (beat, light guide) AMC 12/9 — AI haves/have-nots divergence intact; AVGO not lifting the broad tape. ✔ Thu 12/10 Nov CPI 8:30 — in-line-to-cool, no shock. Next: Fri 12/11 weekly review.

## Handoff → midday (Thu 2026-12-10, 1:00 PM ET)
- **Clock gate first:** `market_clock.py --slot midday --claim` + `/v2/clock` is_open=true before any order.
- **★ ULTA re-score (lead task):** CPI is behind us. If ULTA stabilizes and reclaims (holds a base, re-scores ≥70, non-defensive, one slot open, 0/3 weekly), it may take the open slot on a clean entry — NOT a chase lower and NOT a knife-catch. If it keeps bleeding in a weak tape, stand down.
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims **≥$262.63** and holds → cancel −7% hard stop (232.61, `ea91d0f9`) → place 10% trailing (qty 44, GTC). ~$5.96 away at the open.
- **SPY same-day sweep (standing):** re-run `spy_floor.py` if a stop/trim frees cash; cash on the $10k cushion → likely action:none.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered.
- STANDING for Friday weekly review: reconcile the FOMC target-range label (4.00–4.25% vs memory 4.25–4.50%) + the chair-name / date-span nits logged 12/08–12/10 pre-market.
