# Portfolio

**Last updated:** 2026-12-21 09:35 ET (**MARKET-OPEN routine**, Mon · week 12/21–12/24 day 1 — **no trades**: no name clears the buy-gate, no sells, no stop edits, no SPY sweep). Clock gate: `market_clock.py --slot market-open --claim` → **DUE** (09:32 EST, 2.57 min after the 9:30 ET bell; winter cron `30 14 * * 1-5`; fired 14:32 UTC — real winter ring, not an early summer alarm), `wait_seconds`=0. `/v2/clock` **is_open=true** (next_close 2026-12-21T16:00 ET) → open genuinely due. Slot `--claim --owner bull` **CLAIMED** (2026-12-21). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (live, 09:35 ET):** equity **$96,163.05** · cash **$10,233.96 (10.64%)** · long_mv $85,929.09 (89.36%) · last_equity (prior close Fri 12/18) $95,873.59 → **day +$289.46 / +0.30%**. status ACTIVE, trading_blocked false. Loss cap NOT in play (book UP on the day). **Day-alpha ~−0.38%** (SPY ~+0.68% [727.31→732.23] vs book +0.30% — the stock sleeve lagged a modest up-open; the large SPY sleeve kept us close). Week-to-date base = Fri 12/18 close $95,848.04.

## Positions (3 conviction stocks + 1 index-floor sleeve) — LIVE marks 09:35 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 239.41 | −4.28% | $10,533.82 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; raised outlook on the call. Beta ~1.11. **Closest-to-stop (~2.9% above 232.61).** Weakness purely macro/rate (10Y ~4.98%), thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 174.53 | +17.88% | $11,344.45 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Dec 15–18 upgrades (Piper OW $194; Citi top pick $205; BofA Buy PT raised to $205 on Dec 18). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 240.72 | +10.42% | $10,591.46 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Dec 16 Barclays Overweight PT $274. HOLD. |
| SPY | 73 | 749.5411 | 732.23 | −2.31% | $53,452.79 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.6% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried** (NOC exit + long-carried). **Conviction buys used this week (12/21–12/24): 0 of 3.** **Cash buffer: 10.64%** ($10,233.96 — at the $10k cushion; nothing to sweep). Largest non-index single name PG $11,344.45 (~11.80% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.6% of book.

## Today's realized trades
- **(market-open) NO trades.** No conviction buy (no name clears 2+ verified signals AND Conviction ≥70 — GM only 1 signal + a soft-guidance flag; JBL +19.5% extended). No sells, no +5% conversions. **SPY sweep NOT placed** — `spy_floor.py` returned `action: none` (cash at the $10k cushion, within one SPY share; SPY ~on target at ~55.6% vs 55.84% target).

## Risk checks (MARKET-OPEN 2026-12-21)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −4.28% (last 239.41, ~2.9% above hard stop 232.61), PG +17.88%, RSG +10.42%; SPY −2.31% (index-floor sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −4.28% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. PG/RSG already on trailing stops (server-managed auto-ratchet).
- **(c) Daily loss cap:** NOT triggered (book +0.30% on the day — up, not down).
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. FERG's proximity to its stop is macro, not fundamental.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-21 open, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~2.9% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-21)
- **Two open slots carried. NO conviction buy (0/3 this week).** Gate check: no name clears 2+ verified signals AND Conviction ≥70. GM (NEAR-TRIGGER) has only the HSBC Dec 16 upgrade (1 signal) and a fresh Dec 18 soft-guidance flag → PASS. JBL has 2 signals but is +19.5% extended (chase risk) → PASS. No forced entry; parking stays in SPY.
- **SPY sweep: not run (cash at the $10k cushion, within one SPY share).** SPY ~on target (~55.6% of book).
- **Events runway:** thin holiday week; no US data Mon. **★ Wed 12/23 8:30 ET PCE (Fed's preferred inflation gauge) + Q3 GDP 3rd est + durable goods = the week's pivot.** Thu 12/24 early close 1 PM ET; **Fri 12/25 market CLOSED (Christmas).** 10Y ~4.98% keeps rate pressure on FERG; oil spiked to ~$80–82 on Mideast tensions. Standing read: Fed funds 4.00–4.25%, hawkish, ~87% Jan-hike odds (Wed PCE is the swing).

## Handoff → midday (Mon 2026-12-21, 12:00 PM CT / 1:00 PM ET)
- **Clock gate first:** `market_clock.py --slot midday --claim` (winter cron `0 18 * * 1-5`); verify `/v2/clock` is_open=true; claim + push before any order.
- **★ GM — NEAR-TRIGGER but still 1 signal + soft-guidance flag.** Re-score only on a verified 2nd bullish signal AND clarification of the Dec 18 guidance item. Do NOT force a single-signal entry.
- **★ JBL — watch for a pullback toward the 50d; do NOT chase the +19.5% gap.**
- **★ FERG — closest-to-stop WATCH** (~2.9% above hard 232.61). Macro/rate weakness, thesis intact. If it breaks, LET the hard stop work — do NOT pre-empt.
- **★ SPY same-day sweep (standing):** cash at the cushion → `spy_floor.py` returns `none` unless a stop/trim frees cash above the cushion. Re-run live; SPY market order ONLY if it says buy. Not a weekly stock buy.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered.
