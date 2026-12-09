# Portfolio

**Last updated:** 2026-12-09 13:03 ET (**MIDDAY routine**, Wed · week 12/07–12/11, day 3 — **NO TRADES**). Clock gate: `market_clock.py --slot midday --wait` → **DUE** (13:03 EST, +3.06 min into the 1:00 PM ET window; winter cron `0 18`, real ring — not the summer `0 17` alarm), **CLAIMED** (owner bull), `/v2/clock` **is_open=true** (next_close 12/09 16:00 ET, next_open 12/10 09:30 ET) → genuine open. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Midday equity $97,198.86 · intraday −$236.11 / −0.24% vs yesterday's close (last_equity $97,434.97).** NO buys (standing near-veto on fresh single-name beta — FOMC decision/dots land 2:00 PM ET, AFTER this run; plus AVGO/ADBE AMC + Thu CPI), NO sells (zero sell signals, all 4 theses intact), NO stop conversion (FERG $258.54 < $262.63 convert line, ~$4.09 short), NO SPY sweep (cash within one SPY share of the $10k cushion → `spy_floor.py` action:none).

---
**Prior update:** 2026-12-09 09:33 ET (MARKET-OPEN, Wed · NO TRADES). Opening equity ~$97,222, intraday −0.22%. See research-log 2026-12-09.

## Snapshot (2026-12-09 MIDDAY — live Alpaca marks ~13:03 ET)
- **Equity:** **$97,198.86** · cash $10,495.23 (10.80%) · long_mv $86,703.63 · status ACTIVE, trading_blocked false. (buying_power $284,751 is a margin figure — this book does not borrow.)
- **Yesterday's close (Alpaca last_equity):** $97,434.97. **Intraday −$236.11 / −0.24%** (quiet risk-off hold into the 2pm Fed decision — not a signal).
- **SPY:** 724.36 (prior close) → **722.83 (midday)** = ~−0.21% so far. We −0.24%, essentially in line. Benchmark tracked officially at the close scorecard.
- **Week-to-date** (week 12/07–12/11, day 3 of 5): baseline 12/04 close equity $97,892.27 / SPY 728.16 → indicative **−0.71% vs SPY −0.73%** (~dead heat, a shade ahead). Friday weekly review owns the official reconciliation.
- **Daily loss cap:** not triggered (intraday −0.24%, nowhere near the −3% line). No buy-block from it.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live midday marks
| Symbol | Shares | Avg Cost | Price | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 258.54 | +3.37% | $11,375.76 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Argus $285, WF $295, BofA $320. Beta ~1.11. **+5% convert line $262.63 — ~$4.09 away.** INTACT. |
| NOC | 18 | 544.37 | 570.13 | +4.73% | $10,262.34 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; fresh contract flow. Trailing. INTACT. ★ defensive-classification flag. |
| PG | 65 | 148.06 | 176.03 | +18.89% | $11,441.62 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; RBC reiterated Buy 12/09. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 249.47 | +14.44% | $10,976.90 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Stifel raised $262→$274 Buy (12/08); Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 722.83 | −4.86% | $42,646.68 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.9% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (12/07–12/11): 0 of 3.** **Cash buffer: 10.80%** ($10,495.23 — within one SPY share of the $10k cushion). Largest non-index single name PG $11,441.62 (~11.77% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive (beta ≥1.0).

## Risk checks (MIDDAY 2026-12-09)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.37%, NOC +4.73%, PG +18.89%, RSG +14.44% (from entry); SPY −4.86% (index, no stop by design, above −7%).
- **(b) Any position +5%+ needing hard→trailing conversion?** Only FERG carries a hard stop; +3.37% ($258.54) < convert line $262.63 (~$4.09 short) → hard stop 232.61 stands. NOC +4.73% (just under +5%, already trailing anyway). No conversion today.
- **(c) Daily loss cap:** not in play (intraday −0.24%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-09 midday, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-09)
- **One open slot. NO buy (0/3 this week).** Midday is still PRE-decision (FOMC 2:00 PM ET lands after the 1:00 PM run). ULTA (~72, lead post-event gate-clearer) + MAR (~68–70, momentum-only) HELD behind today's 2pm FOMC + AVGO/ADBE AMC + Thu CPI. Re-verify live POST-event, prefer a pullback not a chase. PANW extended → WATCH-ONLY. Next buy must be non-defensive (beta ≥1.0).
- **Events runway:** ★ TODAY Wed 12/9 FOMC decision + SEP/dots 2:00 ET + presser (~98% priced 25bp HIKE — market trades the dots/guidance), AVGO earnings Wed AMC (~±10.8% implied), ADBE AMC (~±9–10%); Thu 12/10 Nov CPI 8:30 ET (the real path-setter). Keep the near-veto on fresh single-name beta into both.

## Handoff → market-close (Wed 2026-12-09, 4:00 PM ET)
- **Clock gate first:** close `market_clock.py --slot market-close --claim` + `/v2/clock`; not the close until the bell is within 20 min.
- **Mandatory daily "How we're doing" scorecard + Telegram** — plain-English, up/down vs SPY, even on a quiet no-trade day. ★ Close runs ~4:00 PM, AFTER the 2:00 PM FOMC decision — reconcile the dots/guidance reaction into the scorecard.
- **NO stock buy** unless a POST-FOMC gate-clearer confirms (ULTA lead, prefer a pullback not a gap; still PRE-CPI Thu, be deliberate). One slot open, 0/3 weekly buys.
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61, `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$4.09 away at midday ($258.54) — closest yet; could trigger on an FOMC-relief pop.
- **SPY same-day sweep (standing):** re-run `spy_floor.py` at close if a stop/trim frees cash; cash on the $10k cushion → likely action:none again.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered.
