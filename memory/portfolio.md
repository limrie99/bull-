# Portfolio

**Last updated:** 2026-12-21 13:03 ET (**MIDDAY routine**, Mon · week 12/21–12/24 day 1 — **no trades**: no position needs risk action, no sells, no stop edits, no SPY sweep). Clock gate: `market_clock.py --slot midday --claim` → **DUE** (13:03 EST, 3.17 min after the 1:00 PM ET slot start; winter cron `0 18 * * 1-5`; fired 18:03 UTC — real winter ring). `/v2/clock` **is_open=true** (next_close 2026-12-21T16:00 ET) → market genuinely open. Slot `--claim --owner bull` **CLAIMED** (2026-12-21). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**.

**Account (live, 13:03 ET):** equity **$95,952.19** · cash **$10,233.96 (10.67%)** · long_mv $85,718.23 (89.33%) · last_equity (prior close Fri 12/18) $95,873.59 → **day +$78.60 / +0.08%**. status ACTIVE, trading_blocked false. Loss cap NOT in play (book UP on the day, +0.08%). **Day-alpha ~−0.36%** (SPY ~+0.44% [727.39→730.595] vs book +0.08% — the stock sleeve lagged a modest up-tape; the large SPY sleeve kept us close). Week-to-date base = Fri 12/18 close $95,848.04. (Book ticked down ~$211 vs the 09:35 open snapshot as the morning bid faded, but stayed green on the day.)

## Positions (3 conviction stocks + 1 index-floor sleeve) — LIVE marks 13:03 ET
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 238.185 | −4.77% | $10,480.14 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; raised outlook on the call. Beta ~1.11. **Closest-to-stop (~2.3% above 232.61).** Weakness purely macro/rate (10Y ~4.98%), thesis INTACT. +5% convert line $262.63 (far off). |
| PG | 65 | 148.06 | 173.1522 | +16.95% | $11,254.89 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. Dec 15–18 upgrades (Piper OW $194; Citi top pick $205; BofA Buy PT $205). Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 242.07 | +11.04% | $10,651.08 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. Dec 16 Barclays Overweight PT $274. HOLD. |
| SPY | 73 | 749.5411 | 730.66 | −2.52% | $53,338.18 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~55.6% of book, on target. It IS the benchmark. |

**Conviction sleeve: 3 of 5 — TWO open slots carried.** **Conviction buys used this week (12/21–12/24): 0 of 3.** **Cash buffer: 10.67%** ($10,233.96 — at the $10k cushion; nothing to sweep). Largest non-index single name PG $11,254.89 (~11.73% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG) — next conviction buy must be NON-defensive (beta ≥1.0). SPY ~55.6% of book.

## Today's realized trades
- **(midday) NO trades.** No position needs risk action (none −7%+, none crossed +5% needing a hard→trailing conversion, loss cap not in play). No sell triggers. No conviction buy (no breaking catalyst; GM still 1 signal). **SPY sweep NOT placed** — `spy_floor.py` returned `action: none` (cash at the $10k cushion, within one SPY share; spy_target 55.83% vs ~55.6% held).

## Risk checks (MIDDAY 2026-12-21)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −4.77% (last 238.185, ~2.3% above hard stop 232.61), PG +16.95%, RSG +11.04%; SPY −2.52% (index-floor sleeve, no stop by design — EXEMPT). No 4-hour news check triggered (nothing at the −7% threshold).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −4.77% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. PG/RSG already on trailing stops (server-managed auto-ratchet).
- **(c) Daily loss cap:** NOT triggered (book +0.08% on the day — up, not down).
- **(d) Sell signals?** NONE. All three theses INTACT — no −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. FERG's proximity to its stop is macro/rate, not fundamental.

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-21 midday, exactly 3)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Closest-to-stop (~2.3% above). Convert at +5% (~$262.63).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 73 unencumbered.
- Confirmed **exactly 3 open orders total** — 1 hard stop (FERG) + 2 trailing (PG, RSG). SPY unencumbered.

## Strategy status (MIDDAY 2026-12-21)
- **Two open slots carried. NO conviction buy (0/3 this week).** No breaking midday catalyst; GM still only 1 signal (HSBC Dec 16 upgrade) + a Dec 18 soft-guidance flag → PASS. JBL +19.5% extended → PASS. No forced entry; parking stays in SPY.
- **SPY sweep: not run (cash at the $10k cushion, within one SPY share).** SPY ~on target (~55.6% of book vs 55.83% target).
- **Events runway:** thin holiday week; no US data Mon. **★ Wed 12/23 8:30 ET PCE (Fed's preferred inflation gauge) + Q3 GDP 3rd est + durable goods = the week's pivot.** Thu 12/24 early close 1 PM ET; **Fri 12/25 market CLOSED (Christmas).** 10Y ~4.98% keeps rate pressure on FERG; oil ~$80–82 on Mideast tensions. Standing read: Fed funds 4.00–4.25%, hawkish, ~87% Jan-hike odds (Wed PCE is the swing).

## Handoff → market-close (Mon 2026-12-21, 3:00 PM CT / 4:00 PM ET)
- **Clock gate first:** `market_clock.py --slot market-close --claim` (winter cron `0 21 * * 1-5`); confirm `/v2/clock` shows the bell is NOT >20 min away before writing the scorecard.
- **★ MANDATORY daily close scorecard + Telegram push** — plain-English up/down vs SPY, ahead-or-behind in the first two lines. Never skipped, even on a no-trade day.
- **★ FERG — closest-to-stop WATCH** (~2.3% above hard 232.61). Macro/rate weakness, thesis intact. If it breaks, LET the hard stop work — do NOT pre-empt.
- **★ GM — NEAR-TRIGGER but still 1 signal + soft-guidance flag.** Re-score only on a verified 2nd bullish signal AND clarification of the Dec 18 guidance item. Do NOT force a single-signal entry.
- **★ JBL — do NOT chase the +19.5% gap; watch for a pullback toward the 50d.**
- **★ SPY same-day sweep (standing):** cash at the cushion → `spy_floor.py` returns `none` unless a stop/trim frees cash above the cushion. The close bell usually rings before a fresh sweep; carry any freed cash to the next open.
- **★ Positions held with stops — do NOT flatten.** Re-verify exactly 3 open orders + SPY (73) unencumbered.
