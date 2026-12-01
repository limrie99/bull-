# Portfolio

**Last updated:** 2026-12-01 09:33 ET (**MARKET-OPEN routine**, Tue — normal full session). Clock gate: `market_clock.py --slot market-open --claim` → **DUE + CLAIMED** (NY 09:33 EST, 3 min after bell, winter cron `30 14`). Claim pushed `HEAD:main` (06714fb) BEFORE any order. Market **OPEN** (`/v2/clock` is_open=true, next_close 16:00 ET). **NO TRADES** — no buy, no sell, no +5% conversion, no SPY sweep. 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. Marks below are live Alpaca @ ~09:33 ET.

---
**Prior update:** 2026-12-01 07:05 ET (PRE-MARKET, Tue — research only, market closed). See research-log 2026-12-01 pre-market.

## Snapshot (2026-12-01 market-open — live)
- **Equity:** **$97,584.22** · cash $10,495.23 (10.76%) · long_mv $87,088.99 · status ACTIVE, trading_blocked false. (buying_power $285,830.09 is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 11/30):** $97,372.01. **Day P/L so far: +$212.21 (+0.22%).** Official daily scorecard is the market-close routine's.
- **Week-to-date** (week 11/30–12/04, day 2 of 5): baseline Fri 11/27 close book $97,514.04 / SPY 728.86 → equity ≈ +$70 (+0.07%); SPY $736.19 ≈ +1.01% → WTD alpha ≈ −0.94 pp (indicative, open marks).
- **Daily loss cap:** not near — book is UP +0.22% intraday.

## Positions (4 conviction stocks + 1 index-floor sleeve) — live open marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 256.50 | +2.55% | $11,286.00 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise (11/9) + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — $256.50, ~$6.13 away.** INTACT. |
| NOC | 18 | 544.37 | 560.41 | +2.95% | $10,087.47 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy $1.13B E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy PT $635 (11/27). **+5% convert line ~$571.59 — $560.41, ~$11 away.** INTACT. |
| PG | 65 | 148.06 | 172.54 | +16.54% | $11,215.42 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193 (11/30), BNP $197 (11/25). HOLD. |
| RSG | 44 | 218.00 | 251.53 | +15.38% | $11,067.10 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 736.19 | −3.10% | $43,435.21 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44.5% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.76%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,286.00 (~11.6% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (MARKET-OPEN 2026-12-01 — live)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +2.55%, NOC +2.95%, PG +16.54%, RSG +15.38% (from entry); SPY −3.10% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +2.55% ($256.50 vs +5% line ~$262.63, ~$6.13 away), NOC +2.95% ($560.41 vs ~$571.59). PG/RSG already trail.
- **(c) Daily loss cap:** not near — book UP +0.22% intraday.
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure. Zero stops fired.

## Stop-management state (open-orders — VERIFIED live 2026-12-01 market-open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-12-01)
- **One open slot. No gate-clearer today.** PANW still WATCH-ONLY (a chase: +10% above 50-day after a one-day spike into NFP/FOMC). **HPE scored live and REJECTED** — reported beat+raise 11/23 BUT the stock sits well below its 50-day (post-earnings selloff on FY27 margin-guidance concerns), high beta ~1.5–1.7; that is a falling knife into NFP/FOMC, fails the clean-entry/uptrend test. HPE → watch, not a buy.
- **Earnings blackout — OFF-LIMITS for new buys:** NTAP/MRVL/OKTA/MDB (12/1 AMC), CRM/SNOW (12/2 AMC).
- **Events runway:** Wed 12/2 ISM Services (binary 10:00 ET); Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE). Higher bar on fresh single-name beta all week.

## Handoff → midday (Tue 2026-12-01, ~13:00 ET)
- **Clock gate first:** `market_clock.py --slot midday --claim --owner midday`; the summer alarm (`0 17`) rings ~1h early in winter — stand down on EARLY; the winter alarm (`0 18`) runs the real midday. Confirm `/v2/clock` is_open=true before any order.
- **★ FERG +5% conversion:** if FERG reclaims ≥~$262.63, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — ~$11 away.
- **PANW** — WATCH-ONLY, do NOT chase. Only a genuine pullback toward $367–380 that holds + re-scores ≥70 is actionable.
- **HPE** — rejected today (below 50-day, margin concerns, high beta). Keep on watch; revisit only on a base + clean ≥70.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** cash ~$495 above cushion → expect action:none unless a stop/trim frees cash.
- **No fresh single-name beta into the week's binaries** (ISM Svcs Wed, NFP Fri); higher bar into the ~99%-priced Dec hike.
