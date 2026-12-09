# Portfolio

**Last updated:** 2026-12-09 09:33 ET (**MARKET-OPEN routine**, Wed · week 12/07–12/11, day 3 — **NO TRADES**). Clock gate: `market_clock.py --slot market-open --wait` → **DUE** (09:32 EST, ~3 min after the 9:30 AM ET bell; winter cron `30 14`, real ring — not an early summer alarm), re-confirmed with `--clock-is-open true` → "Alpaca clock says the market is open", **CLAIMED** (owner market-open). `/v2/clock` **is_open=true** (next_open 12/10 09:30 ET) → genuine open. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. **Opening equity ~$97,222 · intraday −$213 / −0.22% vs yesterday's close (last_equity $97,434.97).** NO buys (standing near-veto on fresh single-name beta into today's 2pm FOMC + AVGO/ADBE AMC + Thu CPI), NO sells (zero sell signals, all 4 theses intact), NO stop conversion (FERG $257.32 < $262.63 convert line), NO SPY sweep (cash within one SPY share of the $10k cushion → `spy_floor.py` action:none).

---
**Prior update:** 2026-12-08 16:01 ET (MARKET-CLOSE, Tue · NO TRADES). Close equity $97,257.58, day +0.19%, SPY +0.48%, alpha −0.30%. See research-log 2026-12-08.

## Snapshot (2026-12-09 OPEN — live opening Alpaca marks ~09:33 ET)
- **Equity:** **~$97,221.92** · cash $10,495.23 (10.80%) · long_mv ~$86,666 · status ACTIVE, trading_blocked false. (buying_power $284,645 is a margin figure — this book does not borrow.)
- **Yesterday's close (Alpaca last_equity):** $97,434.97. **Intraday −$213.05 / −0.22%** (giving a little back into the Fed; risk-off pre-FOMC tape — not a signal).
- **SPY:** 724.36 (prior close) → **~723.81 (open)** = ~−0.08% so far. Benchmark tracked at the close scorecard.
- **Week-to-date** (week 12/07–12/11, day 3 of 5): baseline 12/04 close equity $97,892.27 / SPY 728.16. Friday weekly review owns the official reconciliation.
- **Daily loss cap:** not triggered (intraday −0.22%, nowhere near the −3% line). No buy-block from it.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live opening marks
| Symbol | Shares | Avg Cost | Price | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 257.32 | +2.88% | $11,322.08 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Argus $285, WF $295, BofA $320. Beta ~1.11. **+5% convert line $262.63 — ~$5.31 away.** INTACT. |
| NOC | 18 | 544.37 | 570.37 | +4.78% | $10,266.57 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; fresh contract flow. Trailing. INTACT. ★ defensive-classification flag. |
| PG | 65 | 148.06 | 176.29 | +19.07% | $11,458.85 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. Reaffirmed FY27 + 70th straight dividend hike; RBC reiterated Buy 12/09. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 248.04 | +13.78% | $10,913.54 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Stifel raised $262→$274 Buy (12/08); Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 723.81 | −4.73% | $42,704.79 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.9% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (12/07–12/11): 0 of 3.** **Cash buffer: 10.80%** ($10,495.23 — within one SPY share of the $10k cushion). Largest non-index single name PG $11,458.85 (~11.79% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be non-defensive (beta ≥1.0).

## Risk checks (OPEN 2026-12-09)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +2.88%, NOC +4.78%, PG +19.07%, RSG +13.78% (from entry); SPY −4.73% (index, no stop by design, above −7%).
- **(b) Any position +5%+ needing hard→trailing conversion?** Only FERG carries a hard stop; +2.88% ($257.32) < convert line $262.63 (~$5.31 short) → hard stop 232.61 stands. NOC +4.78% (just under +5%, already trailing anyway). No conversion today.
- **(c) Daily loss cap:** not in play (intraday −0.22%).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-09 open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (OPEN 2026-12-09)
- **One open slot. NO buy (0/3 this week).** ULTA (~72, lead post-event gate-clearer) + MAR (~68–70, momentum-only) HELD behind today's 2pm FOMC + AVGO/ADBE AMC + Thu CPI — re-verify live POST-event, prefer a pullback not a chase. PANW extended → WATCH-ONLY. Next buy must be non-defensive (beta ≥1.0).
- **Events runway:** ★ TODAY Wed 12/9 FOMC decision + SEP/dots 2:00 ET + presser (~98% priced 25bp HIKE — market trades the dots/guidance), AVGO earnings Wed AMC (~±10.8% implied), ADBE AMC (~±9–10%); Thu 12/10 Nov CPI 8:30 ET (the real path-setter). Keep the near-veto on fresh single-name beta into both. ★ DATE/RANGE/CHAIR nits flagged for Friday weekly review (binary is WEDNESDAY regardless).

## Handoff → midday (Wed 2026-12-09, 1:00 PM ET)
- **Clock gate first:** midday `market_clock.py --slot midday --claim` + `/v2/clock` is_open=true before any order.
- **★ FOMC decision lands 2:00 PM ET — AFTER the 1:00 PM midday run.** So midday is still PRE-decision: hold the near-veto on fresh single-name beta. Do NOT chase ULTA/MAR at midday; the event has not cleared.
- **★ FERG +5% conversion (standing TOP TASK):** if FERG reclaims ≥$262.63 and holds, convert the −7% hard stop (232.61, `ea91d0f9`) → 10% trailing (qty 44, GTC). ~$5.31 away at the open ($257.32) — closest it's been; could trigger intraday.
- **SPY same-day sweep (standing):** re-run `spy_floor.py` at midday if a stop/trim frees cash; cash on the $10k cushion → likely action:none again.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered.
- The real post-event buy window is tomorrow/Friday once the FOMC + CPI clear and a non-defensive gate-clearer (ULTA) confirms on a pullback, not a gap.
