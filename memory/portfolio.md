# Portfolio

**Last updated:** 2026-11-30 16:01 ET (**MARKET-CLOSE routine**, Mon — normal full session, final EOD marks). Clock gate: summer UTC alarm `0 20` rang early (20:02 UTC = 15:02 ET) → `market_clock.py --slot market-close` **EARLY (exit 4)**, 57 min before 16:00 ET. Ran `--wait` (backgrounded, slept ~57 min to 16:00 ET New York) → **DUE**. Alpaca `/v2/clock` is_open=false (bell rang 16:00:19 ET) → re-ran `--clock-is-open false --next-close 2026-12-01T16:00` → exchange "bell has rung, scorecard can run". `--claim --owner market-close` → **CLAIMED** (no competing winter-alarm claim). Claim pushed `HEAD:main` (72b9880→285d5dc) BEFORE the scorecard. 4 required keys non-empty; EQUIBLES empty. Inbox **no Pending**; Astra **no proposals**. **NO TRADES this run** (no buy, no sell, no conversion, no sweep — market closed). Marks below are FINAL EOD 16:00 ET. See research-log 2026-11-30 Day summary.

---
**Prior update:** 2026-11-30 09:33 ET (MARKET-OPEN, Mon — NO TRADES). See research-log 2026-11-30 market-open.

## Daily scorecard (2026-11-30 market-close — FINAL)
- **Closing equity:** **$97,336.62** · cash $10,495.23 (10.78%) · long_mv $86,841.39 · status ACTIVE, trading_blocked false. (buying_power $285,136.81 is a margin figure — this book does not borrow.)
- **Day P/L:** prior close (Alpaca last_equity, 11/27) $97,475.95 → **−$139.33 (−0.143%)**. (Note: the 11/27 research-log close snapshot read $97,514.04; Alpaca's official last_equity mark is $97,475.95, a ~$38 EOD-mark difference — day return uses Alpaca's last_equity.)
- **SPY day:** 728.86 (11/27 close) → **732.13** (11/30 close) = **+0.449%**. It IS the benchmark.
- **Alpha today:** −0.143% − 0.449% = **−0.59 pp** (lagged a mild up-day).
- **Week-to-date** (new week 11/30–12/04, day 1 of 5): from Fri 11/27 close ($97,514.04 book / SPY 728.86) → equity −0.182% vs SPY +0.449% → **WTD alpha −0.63 pp** (essentially just today).
- **Daily loss cap:** NOT hit (−0.143% intraday, far inside −3%).

## Closing positions (4 conviction stocks + 1 index-floor sleeve) — FINAL 16:00 ET
| Symbol | Shares | Avg Cost | Close Px | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 255.94 | +2.33% | $11,261.36 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise (11/9) + onshoring/data-center demand; BofA PT $320 Buy. Beta ~1.11. Fell back from the open ($260.25); **+5% convert line ~$262.63 — now ~$6.69 away. Watch again tomorrow.** INTACT. |
| NOC | 18 | 544.37 | 558.59 | +2.61% | $10,054.67 | **−7% HARD (GTC)** `506.26` | 2026-10-23 | Northrop Grumman, defense/aerospace. Q3 beat+raise + record backlog; Navy $1.13B E-130J (11/25); ~$1.6B PAC-3 (11/16); Buy reiterated PT $635 (11/27). Convert at +5% (~$571.59). INTACT/constructive. |
| PG | 65 | 148.06 | 172.925 | +16.79% | $11,240.13 | **10% TRAILING (GTC)** floor `157.104` | 2026-10-08 | Procter & Gamble — staples diversifier. TD Cowen UPGRADE Hold→Buy PT $193 (11/30), BNP $197 (11/25). Floor well above entry. HOLD. |
| RSG | 44 | 218.00 | 251.73 | +15.47% | $11,075.99 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. Argus Buy PT $275 + JPM OW $295; Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.746 | 732.09 | −3.64% | $43,193.31 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~44% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — one open slot.** **Conviction buys used this week (11/30–12/04): 0 of 3.** **Cash buffer: 10.78%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share). Largest non-index single name FERG $11,261.36 (11.57% of equity — well under the 20% cap). Conviction stock mv ~$43,632 (44.8%); SPY sleeve $43,193.31 (44.4%). **Defensive count: 2 of 4** (PG, RSG) — FERG and NOC non-defensive, defensive cap still has room.

## Risk checks (MARKET-CLOSE 2026-11-30 16:00 ET)
- **(a) Any position −7% or worse un-stopped?** NO. FERG +2.33%, NOC +2.61%, PG +16.79%, RSG +15.47% (from entry); SPY −3.64% (index, no stop by design).
- **(b) Any position +5%+ (from entry) needing hard→trailing conversion?** NO — FERG +2.33% ($255.94 vs the +5% line ~$262.63, fell back from the open), NOC +2.61% (~$571.59). PG/RSG already trail. No conversion this run.
- **(c) Daily loss cap:** NOT hit (−0.143% on the day).
- **(d) Sell signals?** NONE. All four theses INTACT; no −7% breach, no thesis break, no guidance cut, no downgrade, no litigation, no exec departure. Zero stops fired. Today's closed orders: NONE.

## Stop-management state (open-orders — VERIFIED live 2026-11-30 market-close, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63) — not close.
- **NOC −7% HARD** `59a67c62-0ec7-4d59-8315-66d94b9d3d7c` — stop **506.26**, GTC, resting. qty 18. Convert at +5% (~$571.59).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **157.104**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NOC) + 2 trailing (PG/RSG). SPY unencumbered.

## Strategy status (MARKET-CLOSE 2026-11-30)
- **Regime:** cautiously risk-on but structurally defensive (high rates, ~99%-priced Dec hike). Mild up-day for the index; our defensive-tilted stock sleeve and the below-cost SPY sleeve lagged slightly → −0.59pp daily alpha.
- **One open slot — PANW NOT bought today.** PANW gapped up and became a chase (~$385 vs the ~$367 50dMA reclaim line); the plan forbade chasing into the 10:00a ISM/JOLTS prints. Stays on watch for a clean, non-extended ≥70 entry.
- **Earnings blackout — OFF-LIMITS for new buys:** CRM, NTAP, MRVL, OKTA, MDB, SNOW, NTSK (all 12/1–12/2), HPE (~12/3).
- **Events runway:** Wed 12/2 ISM Services (binary 10:00a); Fri 12/4 November NFP (the week's biggest binary). Dec 9–10 FOMC (~99% priced 25bp HIKE).

## Handoff → pre-market (Tue 2026-12-01, ~07:00 ET)
- **Clock gate first:** `market_clock.py --slot pre-market --claim --owner pre-market`; market shut, research only.
- **★ FERG +5% conversion:** re-check FERG; if it reclaims ≥~$262.63 at/after the open, convert the −7% hard stop (232.61 `ea91d0f9`) → 10% trailing (qty 44, GTC). NOC convert at +5% (~$571.59) — not close.
- **PANW** — only a clean, non-extended ≥70 entry (NOT a chase); earnings-blackout names off-limits.
- **Re-verify live:** account/positions/open-orders/clock; confirm **exactly 4** open orders; SPY (59) unencumbered.
- **SPY same-day sweep (standing):** cash ~$495 above cushion → expect action:none unless a stop/trim frees cash.
- **Calendar:** Tue 12/1 normal full session; CRM-cluster earnings + NTAP (12/1). Data-heavy week into Fri NFP.
