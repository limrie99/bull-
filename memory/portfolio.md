# Portfolio

**Last updated:** 2026-12-01 07:05 ET (**PRE-MARKET routine**, Tue — normal full session, research only). Clock gate: `market_clock.py --slot pre-market --claim --owner pre-market` → **DUE + CLAIMED** (NY 07:03 EST, real winter ring, winter cron `0 12`). Claim pushed `HEAD:main` (f5e414f→c91a9ff) BEFORE the research fan-out. Market **CLOSED** (`/v2/clock` is_open=false 07:03 ET, next_open 09:30) → **NO TRADES** (no buy, no sell, no conversion, no sweep — market closed). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. Marks below are pre-market indicative / Alpaca 11/30 close marks. See research-log 2026-12-01 pre-market.

---
**Prior update:** 2026-11-30 16:01 ET (MARKET-CLOSE, Mon — NO TRADES, final EOD marks). See research-log 2026-11-30 Day summary.

## Snapshot (2026-12-01 pre-market — indicative, market closed)
- **Equity:** **$97,511.26** (pre-market mark) · cash $10,495.23 (10.76%) · long_mv $87,016.03 · status ACTIVE, trading_blocked false. (buying_power $285,625.80 is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 11/30):** $97,372.01. Pre-market indicative drift +$139.25 (+0.143%) — informational only; the market-close routine owns the official daily scorecard.
- **Week-to-date** (week 11/30–12/04, day 2 of 5): baseline Fri 11/27 close book $97,514.04 / SPY 728.86 → equity ≈ flat; SPY indicative $732.95 ≈ +0.56% → WTD alpha ≈ −0.56 pp (indicative, pre-market).
- **Daily loss cap:** N/A (market closed, no intraday).

## Positions (4 conviction stocks + 1 index-floor sleeve) — pre-market marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 255.94 | +2.33% | $11,261.36 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise (11/9) + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — close $256.05, ~$6.58 away. Re-check at open.** INTACT. |
| NOC | 18 | 544.37 | 558.59 | +2.61% | $10,054.62 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy $1.13B E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy reiterated PT $635 (11/27). Convert at +5% (~$571.59). INTACT. |
| PG | 65 | 148.06 | 171.88 | +16.09% | $11,172.20 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193 (11/30), BNP $197 (11/25). Mild staples sector down-day = rotation headwind, not a crack. HOLD. |
| RSG | 44 | 218.00 | 251.73 | +15.47% | $11,076.12 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 736.51 | −3.06% | $43,454.09 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.76%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share). Largest non-index single name FERG $11,261.36 (~11.5% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; defensive cap has room, but next buy should be non-defensive.

## Risk checks (PRE-MARKET 2026-12-01 — market closed, no orders)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +2.33%, NOC +2.61%, PG +16.09%, RSG +15.47% (from entry); SPY −3.06% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +2.33% ($256.05 vs +5% line ~$262.63), NOC +2.61% (~$571.59). PG/RSG already trail. **★ FERG conversion is the market-open top task if it reclaims ≥~$262.63.**
- **(c) Daily loss cap:** N/A (market closed).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure. Zero stops fired.

## Stop-management state (open-orders — VERIFIED live 2026-12-01 pre-market, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63) — ~$6.58 away.
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (PRE-MARKET 2026-12-01)
- **Regime:** cautiously risk-on on the surface, structurally defensive (10Y ~4.98% cycle highs, oil spiking, ~99%-priced Dec hike). NO tier-1 US print today; binaries Wed ISM Services + Fri NFP.
- **One open slot — PANW DOWNGRADED to WATCH-ONLY.** PANW's price gate ($367 50-day) is technically cleared ($403.76 close) but it's now a CHASE: +10.1% above the 50-day after a one-day +10% spike, high-multiple rate-sensitive software into NFP/FOMC = SNPS near-veto. Buy only on a pullback toward $367–380 that holds + re-scores ≥70. Do NOT chase.
- **HPE newly tradeable** — reported Nov 23 (beat), out of blackout; the prior ~12/3 blackout flag was a stale hallucination. Score live next run before treating as a candidate.
- **Earnings blackout — OFF-LIMITS for new buys:** NTAP/MRVL/OKTA/MDB (12/1 AMC), CRM/SNOW (12/2 AMC).
- **Events runway:** Wed 12/2 ISM Services (binary 10:00 ET); Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE).

## Handoff → market-open (Tue 2026-12-01, ~09:30 ET)
- **Clock gate first:** `market_clock.py --slot market-open --claim --owner market-open`; confirm `/v2/clock` is_open=true before any order.
- **★ FERG +5% conversion:** if FERG reclaims ≥~$262.63 at/after the open, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — not close.
- **PANW** — WATCH-ONLY, do NOT chase (+10% above 50d after a one-day spike into NFP/FOMC). Only a genuine pullback toward $367–380 that holds + re-scores ≥70 is actionable.
- **HPE** — score live (guidance quality, trend vs 50d, beta/non-defensive) before treating as a candidate.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** cash ~$495 above cushion → expect action:none unless a stop/trim frees cash.
- **No fresh single-name beta into the week's binaries** (ISM Svcs Wed, NFP Fri); higher bar all week into the ~99%-priced Dec hike.
