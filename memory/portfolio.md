# Portfolio

**Last updated:** 2026-12-01 16:00 ET (**MARKET-CLOSE routine**, Tue — normal full session, final EOD marks). Clock gate: summer alarm `0 20` rang early (20:02 UTC = 15:02 ET) → `market_clock.py --slot market-close` **EARLY (exit 4)**, 57 min before the 16:00 ET anchor; ran `--wait` (backgrounded ~57 min to 16:00 ET) → **DUE**. Alpaca `/v2/clock` **is_open=false** (bell rang 16:00 ET; next_open 12/02 09:30) → scorecard can run. `--claim --owner market-close` → **CLAIMED** (no competing winter-alarm claim; prior claims only pre-market + market-open). Claim pushed `HEAD:main` (5ea03cc→6a600d0) BEFORE the scorecard. **NO TRADES** — no buy, no sell, no +5% conversion, no SPY sweep (market closed when slot came due). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. Marks below are final Alpaca EOD.

---
**Prior update:** 2026-12-01 09:33 ET (MARKET-OPEN, Tue — no trades). See research-log 2026-12-01 market-open.

## Snapshot (2026-12-01 market-close — final EOD)
- **Equity:** **$97,552.75** · cash $10,495.23 (10.76%) · long_mv $87,057.52 · status ACTIVE, trading_blocked false. (buying_power $285,741.98 is a margin figure — this book does not borrow.)
- **Prior close (Alpaca last_equity, 11/30):** $97,372.01. **Day P/L: +$180.74 (+0.19%).**
- **SPY day:** 732.13 (11/30 close) → **739.16** (12/01 close) = **+0.96%**. **Alpha today: −0.77 pp** (lagged a strong index up-day).
- **Week-to-date** (week 11/30–12/04, day 2 of 5): baseline Fri 11/27 close (Alpaca) $97,475.95 / SPY 728.86 → book +0.08%; SPY +1.41% → **WTD alpha −1.33 pp**.
- **Daily loss cap:** never in play — book UP +0.19% on the day.

## Positions (4 conviction stocks + 1 index-floor sleeve) — final EOD marks
| Symbol | Shares | Avg Cost | Mark | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 258.72 | +3.44% | $11,383.68 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise (11/9) + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — $258.72, ~$3.91 away.** INTACT. |
| NOC | 18 | 544.37 | 554.95 | +1.94% | $9,989.10 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy $1.13B E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy PT $635 (11/27). **+5% convert line ~$571.59 — $554.95, ~$16.6 away.** INTACT. |
| PG | 65 | 148.06 | 172.04 | +16.20% | $11,182.60 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193 (11/30), BNP $197 (11/25). HOLD. |
| RSG | 44 | 218.00 | 247.19 | +13.39% | $10,876.36 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 739.40 | −2.68% | $43,624.60 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44.7% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.76%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share → sweep `action:none`). Largest non-index single name FERG $11,383.68 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive; next buy should be non-defensive.

## Risk checks (MARKET-CLOSE 2026-12-01 — final EOD)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +3.44%, NOC +1.94%, PG +16.20%, RSG +13.39% (from entry); SPY −2.68% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +3.44% ($258.72 vs +5% line ~$262.63, ~$3.91 away), NOC +1.94% ($554.95 vs ~$571.59). PG/RSG already trail.
- **(c) Daily loss cap:** never in play — book UP +0.19% on the day.
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure. Zero stops fired. Today's closed orders: NONE.

## Stop-management state (open-orders — VERIFIED live 2026-12-01 market-close, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63).
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (MARKET-CLOSE 2026-12-01)
- **One open slot. No gate-clearer today.** PANW still WATCH-ONLY (a chase: ~+10% above 50-day after a one-day spike into NFP/FOMC). HPE REJECTED earlier (below 50-day post-earnings, high beta — falling knife into NFP/FOMC).
- **Earnings blackout — OFF-LIMITS for new buys:** NTAP/MRVL/OKTA/MDB (12/1 AMC, reporting tonight), CRM/SNOW (12/2 AMC).
- **Events runway:** Wed 12/2 ISM Services (binary 10:00 ET); Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE). Higher bar on fresh single-name beta all week.

## Handoff → pre-market (Wed 2026-12-02, ~07:00 ET)
- **Clock gate first:** `market_clock.py --slot pre-market --claim --owner pre-market` (winter cron `0 12 UTC`); pre-market is research-only, no trades regardless.
- **★ FERG +5% conversion watch:** FERG closed $258.72 (~$3.91 under the $262.63 line). If it reclaims ≥~$262.63 at the Wed open, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — ~$16.6 away.
- **Digest overnight earnings:** NTAP/MRVL/OKTA/MDB report tonight (12/1 AMC) — read reactions; still in blackout for new buys regardless.
- **PANW** — WATCH-ONLY, do NOT chase. Only a genuine pullback toward $367–380 that holds + re-scores ≥70 is actionable.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** cash ~$495 above cushion → expect action:none unless a stop/trim frees cash.
- **No fresh single-name beta into the week's binaries** (ISM Svcs Wed 10:00 ET, NFP Fri); higher bar into the ~99%-priced Dec hike.
