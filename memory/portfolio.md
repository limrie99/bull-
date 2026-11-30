# Portfolio

**Last updated:** 2026-11-30 09:33 ET (**MARKET-OPEN routine**, Mon — normal full session). Clock gate: `market_clock.py --slot market-open --claim` → **DUE + CLAIMED** (winter cron `30 14 UTC`, real ring, 3 min after the bell). Alpaca `/v2/clock` **is_open=true** (next_close 16:00 ET) → trading allowed. 4 required keys non-empty; EQUIBLES empty. Inbox **no Pending**; Astra **no proposals**. **NO TRADES this run** (FERG +4.05% below the +5% conversion line; PANW not actionable pre-10a; SPY sweep action:none). Open orders verified **exactly 4**. Marks below are LIVE 09:33 ET. See research-log 2026-11-30 market-open. (Daily scorecard is owned by the market-close routine.)

---
**Prior update:** 2026-11-30 07:05 ET (PRE-MARKET, research only, market was shut). See research-log 2026-11-30 pre-market.

## Snapshot (2026-11-30 market-open — LIVE 09:33 ET)
- **Equity:** **$97,545.06** · cash $10,495.23 (10.76%) · long_mv $87,049.83 · status ACTIVE, trading_blocked false. (buying_power $285,720.44 is a margin figure — this book does not borrow.)
- **last_equity** (prior close) $97,475.95 → intraday **+$69.11 (+0.07%)**, well above the −3% daily loss cap (not hit; new buys would be allowed on that count). Day P/L and SPY alpha are the market-close routine's job (owned at 16:00 ET).
- **SPY mark:** 732.23 (live 09:33 ET). It IS the benchmark.

## Open positions (4 conviction stocks + 1 index-floor sleeve) — LIVE 09:33 ET
| Symbol | Shares | Avg Cost | Px | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 260.25 | +4.05% | $11,451.00 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise (11/9) + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. **+5% convert line ~$262.63 — now ~$2.38 away (opened lower than Fri). Watch midday/close.** INTACT. |
| NOC | 18 | 544.37 | 557.40 | +2.40% | $10,033.29 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy $1.13B E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy reiterated PT $635 (11/27). Convert at +5% (~$571.59). INTACT/constructive. |
| PG | 65 | 148.06 | 172.99 | +16.84% | $11,244.35 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. ★ TD Cowen UPGRADE Hold→Buy PT $193 (11/30), BNP $197 (11/25). Floor well above entry. HOLD. |
| RSG | 44 | 218.00 | 252.63 | +15.88% | $11,115.72 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.746 | 732.23 | −3.62% | $43,201.57 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.76%** ($10,495.23 — right at the ~$10k cushion, ~$495 above = <1 SPY share). Largest non-index single name FERG $11,451.00 (11.74% of equity — well under the 20% cap). Conviction stock mv ~$43,844 (44.9%); SPY sleeve $43,201.57 (44.3%). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive, defensive cap still has room.

## Risk checks (MARKET-OPEN 2026-11-30 09:33 ET)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +4.05%, NOC +2.40%, PG +16.84%, RSG +15.88% (from entry); SPY −3.62% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NOT YET — FERG +4.05% ($260.25 vs the +5% line ~$262.63, ~$2.38 away; opened below Fri's $261.91), NOC +2.40% (~$571.59). PG/RSG already trail. No conversion this run.
- **(c) Daily loss cap:** NOT hit (intraday +0.07%). New buys allowed on that count.
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure. Zero stops fired.

## Stop-management state (open-orders — VERIFIED live 2026-11-30 market-open, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63) — watch later slots.
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (MARKET-OPEN 2026-11-30)
- **Regime:** cautiously risk-on open, structurally defensive (high rates, ~99%-priced Dec hike). **STAND-DOWN day for fresh beta** — two 10:00a binary prints (ISM Mfg + JOLTS) + NFP Fri.
- **★ One open slot — PANW NOT bought this run.** At 09:33 ET (pre-10a prints) the plan forbids buying into the ISM/JOLTS prints. PANW also GAPPED UP to a ~$385.78 last trade (well above the ~$367 50dMA line = now a chase, not a thin reclaim) on a wide/thin opening quote (bid 375 / ask 386). Re-assess at midday on a SETTLED post-10a tape: buy ONLY on a clean, non-extended hold with a ≥70 re-score — do NOT chase ~$385.
- **Earnings blackout — OFF-LIMITS for new buys:** CRM, NTAP, MRVL, OKTA, MDB, SNOW, NTSK (all 12/1–12/2), HPE (~12/3).
- **Events runway:** Mon 11/30 10:00a ISM Mfg + JOLTS; Wed 12/2 ISM Services; Fri 12/4 NFP. Dec 9–10 FOMC (~99% priced 25bp HIKE).

## Handoff → midday (Mon 2026-11-30, ~13:00 ET)
- **Clock gate first:** `market_clock.py --slot midday --claim`; confirm `/v2/clock` is_open=true before any order.
- **★ FERG +5% conversion:** re-check FERG live. If ≥~$262.63, cancel the −7% hard stop (232.61 `ea91d0f9`) and place a 10% trailing stop (qty 44, GTC). NOC convert at +5% (~$571.59) — not close.
- **★ PANW — the ONE conditional buy, now on a SETTLED post-10a tape.** Buy ONLY if it holds a clean, non-extended entry above ~$367 (NOT a chase near $385), re-scores ≥70, quote is tight. If it ran away to ~$385+, stand down and keep on watch. If confirmed: ≤B+ sizing (10–15%), fund via small SPY trim if needed, −7% hard GTC at fill.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** run `spy_floor.py`; cash ~$495 above the $10k cushion (<1 SPY share) → expect action:none unless a stop/trim frees cash.
- **Calendar:** Mon 11/30 normal full session (open 09:30, close 16:00 ET).
