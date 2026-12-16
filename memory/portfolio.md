# Portfolio

**Last updated:** 2026-12-16 07:03 ET (**PRE-MARKET routine**, Wed · week 12/14–12/18 day 3 — **research routine, NO TRADES, market closed**). Clock gate: `market_clock.py --slot pre-market --wait` → **DUE** (07:02 EST, 2.96 min into the 7:00 AM window; winter cron `0 12`, real ring — NOT an early summer `0 11` alarm), `wait_seconds`=0. `--claim --owner pre-market` → **CLAIMED** (date 2026-12-16), pushed HEAD:main 753e2a1→77906b9 before research. `/v2/clock` **is_open=false** (next_open 09:30 ET) → research only; no orders, no SPY sweep (market closed), no Telegram (pre-market scan, no trades). 4 required keys non-empty; EQUIBLES empty (skip). Inbox **no Pending**; Astra **no proposals**. Sub-agent fan-out 4/4 (macro, earnings, position, scout). **No actionable ≥70 clean non-defensive buy** (ITT the lead near-trigger but 2nd signal unconfirmed; PANW chase; MAR broke below 50-day). No sells, no conversions, no breaches. 4 stops intact.

**Account (live pre-market, 07:03 ET):** equity **$93,577.25** · cash $10,495.23 (11.22%) · long_mv $83,082.02 (88.78%) · last_equity (prior-close basis, Tue 12/15) $93,369.88 → **pre-market +$207.37 / +0.22%** (thin pre-market marks, not settled). status ACTIVE, trading_blocked false. (buying_power is a margin figure — book does not borrow.) Market **relief-bounce green** (Oracle +~10%) but fragile; Nov Retail Sales 8:30 ET sets the open. Loss cap not in play.

## Positions (4 conviction stocks + 1 index-floor sleeve) — PRE-MARKET marks (thin)
| Symbol | Shares | Avg Cost | Last | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 237.19 | −5.17% | $10,436.36 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Q1 FY27 beat+raise + onshoring/data-center demand; Buy consensus (BofA Buy PT $320, Nov 18). Beta ~1.11. **Sev-2 WATCH:** slide is MACRO/rate (Dec 9 hike + 7%+ mortgages), NO company catalyst (position analyst clean again; latest insider Form 4 a Nov 13 sale). Thesis INTACT. **Closest-to-stop (~1.9% above 232.61).** +5% convert line $262.63 (~10.7% away). Housing read tonight: LEN AMC. |
| NOC | 18 | 544.37 | 553.85 | +1.74% | $9,969.30 | **10% TRAILING (GTC)** floor `536.418` | 2026-10-23 | Northrop Grumman, defense/aerospace. STRENGTHENING — ~$245M fresh awards Dec 15 (B-2 repair, Dreadnought sub-launcher), NASA Castor 30B, $1.6B Army. Already on a trailing stop → protected. ★ defensive-classification flag (grandfathered). HOLD. |
| PG | 65 | 148.06 | 172.05 | +16.20% | $11,183.25 | **10% TRAILING (GTC)** floor `160.416` | 2026-10-08 | Procter & Gamble — staples diversifier. **UPGRADED Dec 15: Piper Sandler Neutral→Overweight, PT $167→$194.** Reaffirmed FY27 + 70th straight dividend hike. Biggest winner. HOLD. |
| RSG | 44 | 218.00 | 242.00 | +11.01% | $10,648.00 | **10% TRAILING (GTC)** floor `231.111` | 2026-09-18 | Republic Services — defensive waste. **UPGRADED Dec 16: Barclays to Buy, PT $254→$274.** Q3 beat + raised FY26, $5B buyback. HOLD. |
| SPY | 59 | 759.75 | 692.23 | −8.89% | $40,841.57 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→11-06 | S&P 500 market floor (Lauren-approved Option B + same-day sweep). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~43.6% of book. It IS the benchmark; green with the relief bounce. |

**Conviction sleeve: 4 of 5 — one open slot (carried, 8th+ week).** **Conviction buys used this week (12/14–12/18): 0 of 3.** **Cash buffer: 11.22%** ($10,495.23 — ~$495 above the $10k cushion, <1 SPY share). Largest non-index single name PG $11,183.25 (~11.95% of equity — well under the 20% cap). **Defensive count: 2 of 4** (PG, RSG) — NOC counts defensive per sleeve.py → effectively 3; grandfathered, flagged. Next buy must be NON-defensive (beta ≥1.0): ITT (~1.2) fits but needs a confirmed 2nd signal; PANW (~1.1) fits but is a chase.

## Risk checks (PRE-MARKET 2026-12-16)
- **(a) Any position −7% or worse un-stopped?** NO. FERG −5.17% (~1.9% above hard stop 232.61), NOC +1.74%, PG +16.20%, RSG +11.01%; SPY −8.89% (index-floor sleeve, no stop by design — EXEMPT). FERG re-checked → no catalyst, macro/rate drift, thesis intact.
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. Only FERG carries a hard stop; at −5.17% it is far below the +5% convert line $262.63 → hard stop 232.61 stands. NOC/PG/RSG already on trailing stops.
- **(c) Daily loss cap:** not triggered (pre-market +0.22%).
- **(d) Sell signals?** NONE. All four theses INTACT; NOC/PG/RSG actively reinforced (awards/upgrades). No −7% breach, thesis break, guidance cut, downgrade, litigation, or exec departure. (FERG weakness = macro/rate, not a break.)

## Stop-management state (open-orders — RE-VERIFIED live 2026-12-16 pre-market, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44. Convert at +5% (~$262.63). Closest-to-stop name.
- **NOC 10% TRAILING** `b8612a89-cf81-4118-b656-8ab2817601ef` — floor **536.418**, trail 10%, GTC, resting. qty 18.
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting. qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting. qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 59 unencumbered.
- Confirmed **exactly 4 open orders total** — 1 hard stop (FERG) + 3 trailing (NOC, PG, RSG). SPY unencumbered.

## Strategy status (PRE-MARKET 2026-12-16)
- **One open slot. NO buy (0/3 this week) — carried.** ITT (industrials, beta ~1.2, ~68–72) is the lead NON-defensive near-trigger but its 2nd hard signal is UNCONFIRMED (+ liquidity flag) → market-open must verify a dated beat+raise or insider Form-4 before acting, else no buy. PANW ~16% over 50-day = chase. MAR broke below 50-day = knife. ULTA beta-disputed/sleeve-risk. AVGO/MU semis-veto.
- **SPY same-day sweep:** NOT run — market closed. At the open expect `action: none` (cash <1 share above the $10k cushion) unless a stop/trim frees cash while open.
- **Events runway:** ★ Wed 12/16 Retail Sales (Nov) 8:30 ET (sets the open; hot = more FERG rate pressure) · LEN AMC tonight (FERG housing read) · Thu 12/17 jobless claims + MU earnings. Fed funds 4.00–4.25% (chair Warsh).

## Handoff → market-open (Wed 2026-12-16, 9:30 AM ET / 8:30 AM CT)
- **Clock gate first:** `market_clock.py --slot market-open --wait` then `/v2/clock` is_open=true (winter cron `30 14`). Claim + push before any order.
- **★ Nov Retail Sales 8:30 ET lands BEFORE the open** — read it first; HOT = rate pressure on FERG + high-multiple growth; do NOT initiate fresh single-name beta into a hot print.
- **★ FERG (sev-2 WATCH, closest-to-stop).** ~1.9% above hard stop 232.61. If it breaks, it's macro — let the stop work, HOLD while thesis intact.
- **★ ITT — open-slot lead.** Only actionable on a verified real 2nd HARD signal (dated earnings beat+raise or insider Form-4 via EDGAR) AND a clean non-extended entry (~$218, above 50-day ~$209) AND a live ≥70. Else NO buy — do not manufacture the 2nd signal. NON-defensive (satisfies sleeve rule).
- **★ PANW — re-check live.** Only on a confirmed pullback-and-reclaim toward 50-day (~$377–400); NO chase at ~$440.
- **SPY same-day sweep (standing):** re-run `spy_floor.py`; place the plain SPY market order ONLY if cash is above the $10k cushion while open. Not a weekly stock buy.
- **Positions held with stops — do NOT flatten.** Re-verify exactly 4 open orders (FERG hard 232.61; NOC/PG/RSG trailing) + SPY (59) unencumbered. Trailing floors ratchet up on new highs — re-read live.
- **Daily loss cap:** blocks all new buys (incl. the SPY sweep) if the book turns down >3% intraday.
