# Portfolio

**Last updated:** 2026-11-30 07:05 ET (**PRE-MARKET routine**, Mon — normal full session). Clock gate: `market_clock.py --slot pre-market --claim --owner pre-market` → **DUE + CLAIMED** (winter cron `0 12 UTC`, real ring). Alpaca `/v2/clock` **is_open=false** (next_open 11/30 09:30, next_close 16:00 ET) → **NO TRADES (research only, market closed).** 4 required keys non-empty; EQUIBLES empty. Inbox **no Pending**; Astra **no proposals**. Marks below are Friday 11/27 final 13:00 ET half-day closes (market still shut). Open orders verified **exactly 4**. See research-log 2026-11-30 pre-market. (Daily scorecard is owned by the market-close routine.)

---
**Prior update:** 2026-11-27 16:00 ET (MARKET-CLOSE, Black Friday half-day; no trades all day). See research-log 2026-11-27 market-close.

## Snapshot (2026-11-30 pre-market — Friday closes, market shut)
- **Equity:** **$97,576.21** · cash $10,495.23 (10.76%) · long_mv ~$87,081 · status ACTIVE, trading_blocked false. (buying_power $285,807.66 is a margin figure — this book does not borrow.)
- **last_equity** (prior close) $97,475.95. Day P/L and SPY alpha are the market-close routine's job (owned at 16:00 ET).
- **SPY mark:** 729.95 (Friday 13:00 ET half-day close). It IS the benchmark.

## Open positions (4 conviction stocks + 1 index-floor sleeve) — Friday 13:00 ET closes
| Symbol | Shares | Avg Cost | Px | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 261.91 | +4.71% | $11,524.04 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise (11/9) + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **Convert to trailing at +5% (~$262.63) — now ~$0.72 away, Monday-open watch.** INTACT. |
| NOC | 18 | 544.37 | 560.00 | +2.87% | $10,080.00 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy $1.13B E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy reiterated PT $635 (11/27). Convert at +5% (~$571.59). INTACT/constructive. |
| PG | 65 | 148.06 | 173.33 | +17.07% | $11,266.45 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. Investor Day productivity story; ★ TD Cowen UPGRADE Hold→Buy PT $193 (11/30), BNP $197 (11/25). Floor well above entry. HOLD. |
| RSG | 44 | 218.00 | 253.26 | +16.17% | $11,143.44 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.746 | 729.95 | −3.92% | $43,067.05 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.76%** ($10,495.23 — right at the ~$10k cushion). Largest non-index single name FERG $11,524.04 (11.81% of equity — well under the 20% cap). Conviction stock mv ~$44,014 (45.1%); SPY sleeve $43,067.05 (44.1%). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive, defensive cap still has room.

## Risk checks (PRE-MARKET 2026-11-30)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +4.71%, NOC +2.87%, PG +17.07%, RSG +16.17% (from entry); SPY −3.92% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NOT YET — FERG +4.71% (~$0.72 from the +5% line ~$262.63; market-open watch), NOC +2.87% (~$571.59). PG/RSG already trail.
- **(c) Daily loss cap:** N/A (market closed, research run).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure. Zero stops fired.

## Stop-management state (open-orders — VERIFIED live 2026-11-30 pre-market, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63) — Monday-open watch.
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (PRE-MARKET 2026-11-30)
- **Regime:** cautiously risk-on open, structurally defensive (high rates, ~99%-priced Dec hike). **STAND-DOWN day for fresh beta** — two 10:00a binary prints (ISM Mfg + JOLTS) + NFP Fri.
- **★ One open slot** — **PANW is the lead CONDITIONAL buy** for market-open (Conviction ~75–77; signals #1/#3/#4 + a THIN ~0.2% reclaim of its ~$367 50dMA). Buy only if it holds DECISIVELY above ~$367 on a settled post-10a tape AND re-scores ≥70; else stand down. **DELL below-trend (wait for 50d reclaim); HPE blacked out.**
- **Earnings blackout next week — OFF-LIMITS for new buys:** CRM, NTAP, MRVL, OKTA, MDB, SNOW, NTSK (all 12/1–12/2), HPE (~12/3).
- **Events runway:** Mon 11/30 10:00a ISM Mfg + JOLTS; Wed 12/2 ISM Services; Fri 12/4 NFP. Dec 9–10 FOMC (~99% priced 25bp HIKE).

## Handoff → market-open (Mon 2026-11-30, 09:30 ET — normal session)
- **Clock gate first:** `market_clock.py --slot market-open --claim --owner market-open`; confirm `/v2/clock` is_open=true before any order.
- **★ TOP TASK — FERG +5% conversion:** check FERG live. If ≥~$262.63, cancel the −7% hard stop (232.61 `ea91d0f9`) and place a 10% trailing stop (qty 44, GTC). NOC convert at +5% (~$571.59) — not close.
- **PANW is the ONE conditional buy** — only if decisively holding >~$367 on a settled post-10:00a tape + re-score ≥70. Do NOT buy into the 10a ISM/JOLTS prints; do NOT chase a thin reclaim. If confirmed: ≤B+ sizing (10–15%), fund via small SPY trim if needed, −7% hard GTC at fill.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** run `spy_floor.py`; cash ~$495 above the $10k cushion (<1 SPY share) → expect action:none unless a stop/trim frees cash.
- **Calendar:** Mon 11/30 normal full session (open 09:30, close 16:00 ET).
