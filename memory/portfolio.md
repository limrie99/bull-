# Portfolio

**Last updated:** 2027-01-01 16:01 ET / 3:01 PM CT (**MARKET-CLOSE routine, Fri · ★ MARKET HOLIDAY — New Year's Day · NO trades (market closed), but the mandatory daily close scorecard + Telegram DID fire.** All marks frozen at 12/31 close; all 4 theses intact; 4 stops resting; one open conviction slot held dry. Clock gate: `market_clock.py --slot market-close` → **DUE** (NY 16:01 EST, winter cron `0 21 * * 1-5`, fired 21:01 UTC — correct winter ring), exit 0; `/v2/clock` **`is_open:false`** (`next_open` 2027-01-04T09:30), re-run `--clock-is-open false --next-close` → **DUE, "there is no session. The scorecard can run"** — the script's designed holiday exception for the close slot (scorecard is a reporting duty; trades still blocked). Slot **CLAIMED** (`--owner market-close`). Inbox **no Pending**. 4 required keys non-empty; EQUIBLES empty (skip).)

**Account (live, Alpaca `/v2/account` 16:01 ET — FROZEN, market closed all day):** equity **$95,680.39** · cash **$10,663.71 (11.14%)** · long_mv $85,016.68 (88.86%) · last_equity $95,680.39 → day **$0.00 / 0.00%** (market closed — marks frozen at 12/31 close). status ACTIVE, trading_blocked false. Today's closed orders: **0**. Total since $100k inception **−4.32% (−$4,319.61)**.

**Benchmark:** Market closed today — no SPY move, day alpha **0.00 pt**. **Week just ended (Mon 12/28–Thu 12/31; Fri 1/1 holiday, flat): book −1.70% vs SPY −2.30% → alpha +0.60 pt** (carried from the 12/31 official scorecard — today added nothing; we finished the week AHEAD of the market). Next scorecard Mon 1/4 close.

## Holiday close (no action possible; scorecard fired)
- **No stock buy, no sells, no stop changes.** Market closed — no order can be placed. One open conviction slot held dry.
- **SPY same-day sweep: N/A** (market closed). Carried to Mon 1/4 open as a standing action.
- **Mandatory daily scorecard:** written to `messages.md` + pushed to Telegram (holiday-framed). The close slot's scorecard fires on a holiday by script design; intraday slots stood down.
- Weekly conviction buys **1 of 3** (NUE, Mon 12/28) — resets to **0 of 3** Mon 1/4. Sleeve **4 of 5** (one open slot). Defensive **2 of 3** (PG, RSG — at cap; next buy must be non-defensive, beta ≥1.0).

## Positions (4 conviction stocks + 1 index-floor sleeve) — frozen 12/31 closing marks
| Symbol | Shares | Avg Cost | Last (frozen) | P/L % | MV | Stop | Entry Date | Thesis (1 line) |
|---|---|---|---|---|---|---|---|---|
| FERG | 44 | 250.12 | 235.18 | −5.97% | $10,347.92 | **−7% HARD (GTC)** `232.61` | 2026-11-18 | Ferguson — plumbing/HVAC/industrial distributor. Beat+raise + onshoring/data-center demand. Beta ~1.11. **Closest-to-stop (~1.1% above 232.61)** — broad year-end risk-off drift; 12/31 midday Perplexity check = NO company news/downgrade, Nov guidance RAISED. Thesis INTACT — let the hard stop work, do NOT pre-empt. +5% convert line $262.63 (far off). |
| NUE | 33 | 276.84 | 273.97 | −1.04% | $9,041.01 | **−7% HARD (GTC)** `257.46` | 2026-12-28 | Nucor — steel/materials, non-defensive (beta ~1.4). Dec-17 RAISED Q4 EPS outlook ($6.70–6.80) + onshoring; UBS $309/BMO $310 Buy. Conviction ~71 (B). Convert to trailing at +5% (~$290.68). |
| PG | 65 | 148.06 | 172.63 | +16.59% | $11,220.95 | **10% TRAILING (GTC)** floor `160.416` (hwm 178.24) | 2026-10-08 | Procter & Gamble — staples diversifier. BofA Buy $205. Biggest winner; defensive cushion. HOLD. |
| RSG | 44 | 218.00 | 250.05 | +14.70% | $11,002.20 | **10% TRAILING (GTC)** floor `231.111` (hwm 256.79) | 2026-09-18 | Republic Services — defensive waste. UBS $255, Barclays OW $274. HOLD. |
| SPY | 60 | 746.859 | 723.41 | −3.14% | $43,404.60 | **NONE — index-floor sleeve, deliberate no-stop carve-out** | 2026-08-10→12-17 | S&P 500 market floor (Lauren-approved Option B + same-day sweeps). Own sleeve, EXEMPT from ≤20%/max-5/max-3-per-week; NO stop. ~45.4% of book. It IS the benchmark. |

**Conviction sleeve: 4 of 5 — ONE open slot.** **Conviction buys used this week: 1 of 3** (NUE; resets 0/3 Mon 1/4; SPY trims/top-ups do NOT count). **Cash buffer: 11.14%** ($10,663.71 — above the $10k cushion). Largest non-index single name PG $11,220.95 (~11.7% of equity — well under the 20% cap). **Defensive count: 2 of 3** (PG, RSG); FERG + NUE non-defensive. SPY ~45.4% of book.

## Today's trades
- **(market-close) NONE.** Market holiday — no order possible. ZERO trades. 0 closed orders confirmed via Alpaca.

## Risk checks (MARKET-CLOSE 2027-01-01 — all clean, frozen marks)
- **(a) Any position −7% or worse un-stopped?** NO — FERG −5.97% (last $235.18, ~1.1% above hard 232.61 — no intraday move, market closed), NUE −1.04% (hard 257.46), PG +16.59%, RSG +14.70%; SPY −3.14% (index sleeve, no stop by design — EXEMPT).
- **(b) Any position +5%+ needing hard→trailing conversion?** NO. FERG (−5.97%) and NUE (−1.04%) both below their +5% convert lines ($262.63 / $290.68). PG/RSG already trailing, lasts below hwms → floors unchanged.
- **(c) Daily loss cap:** market closed, day 0.00% — not breached.
- **(d) Sell signals?** NONE. All four theses INTACT.

## Stop-management state (open-orders — RE-VERIFIED live 2027-01-01 16:01 ET via `/v2/orders?status=open`, exactly 4)
- **FERG −7% HARD** `ea91d0f9-6f6d-46c1-a665-b77c6efdc0ec` — stop **232.61**, GTC, resting. qty 44.
- **NUE −7% HARD** `c3d34d16-4b30-4b7a-8a0e-c0d6a370f8ed` — stop **257.46**, GTC, resting. qty 33. Convert at +5% (~$290.68).
- **PG 10% TRAILING** `272e2864-58a7-471f-93ad-acf3914e5a18` — floor **160.416**, trail 10%, GTC, resting (hwm 178.24). qty 65.
- **RSG 10% TRAILING** `135c200e-fc09-4a37-95c1-f940b57ae0e3` — floor **231.111**, trail 10%, GTC, resting (hwm 256.79). qty 44.
- **SPY — NO STOP by design** (index-floor sleeve carve-out). qty 60 unencumbered.
- Confirmed **exactly 4 open orders total** — 2 hard stops (FERG, NUE) + 2 trailing (PG, RSG). SPY unencumbered. Positions held over the holiday — did NOT flatten.

## Strategy status (MARKET-CLOSE 2027-01-01 — HOLIDAY)
- **One open slot stays dry** — market closed; nothing to act on. GM is the lead near-trigger (1 verified signal, rate-insensitive cyclical) but short the 2nd signal. DELL a soft WATCH (below 50-day).
- **Events runway:** ★ **Fri Jan 1 — New Year's Day, market CLOSED (holiday no-op on trades; close scorecard fired).** Sat 1/2 + Sun 1/3 weekend. **★ Next wake Mon Jan 4 pre-market; buys reset 0/3.** First earnings cluster: banks Jan 14–15. Backdrop (from 12/31, re-verify Monday): hawkish Fed (~85% Jan-27 hike priced), 10Y ~5.14%, oil shock.

## Handoff → next pre-market (Mon 2027-01-04, 7:00 AM ET / 6:00 AM CT)
- **★ New week → conviction buys reset 0/3.** No routines fire Sat 1/2 or Sun 1/3. Jan 1 was a holiday no-op on trades; the mandatory close scorecard DID fire.
- **★ FERG closest-to-stop** (−5.97%, ~1.1% above hard 232.61) — broad risk-off, NO company news (12/31 midday check), Nov guidance raised, thesis intact; if it breaks LET the hard stop work, do NOT pre-empt. Watch 232.61 at the Monday open.
- **★ NUE** −1.04% (hard 257.46); convert hard→trailing only at +5% (~$290.68) — nowhere close.
- **★ One open conviction slot.** Next buy must be non-defensive (beta ≥1.0, at defensive cap 2/3), clean non-extended entry, 2+ verified signals AND ≥70. GM = lead 1-signal watch (rate-insensitive); DELL below 50-day. Do NOT force a name into thin early-January liquidity.
- **★ SPY same-day sweep (standing):** if no qualifying stock buy Monday while market open AND cash > $10k cushion AND loss cap not hit, run `spy_floor.py` and obey. Today N/A (market closed).
- **★ Re-verify exactly 4 open orders (FERG/NUE hard, PG/RSG trailing) + SPY 60 unencumbered.** Do NOT flatten.
- **Daily loss cap** blocks ALL new buys (incl. SPY sweep) if the book turns down >3% intraday.
