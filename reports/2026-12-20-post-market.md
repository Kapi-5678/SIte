## 🌙 Post-Market Briefing: Sunday, December 20, 2026 (weekend edition #2)

**Data notes (read first)**
- **US markets were closed today (Sunday).** No session took place, so this edition:
  - re-verifies **Friday Dec 18** final data;
  - checks weekend news;
  - sets the plan for **Monday Dec 21**.
- **Prices and indicators:** Massive daily aggregates. **The latest bar for every ticker is still 2026-12-18.** I recomputed every figure below and they match the Dec 19 post-market report exactly.
- **After-hours (AH) prints:** Massive 1-minute bars, carried over from `2026-12-19-post-market.md`. There is no new AH or overnight session data.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9), ATR(14) and RVOL (vs the prior 20-day average), computed from Massive daily bars since Sep 2025.
- **News:** Massive `/v2/reference/news` since 2026-12-19 00:00 UTC for all 13 names, plus web checks. EDGAR does not accept filings on weekends.
- **Retrieved:** 2026-12-20, 21:32–21:50 UTC.
- **Morning brief checked:** `reports/2026-12-20-market-intelligence.md` (branch `claude/pensive-clarke-xal4ce`). **The current extra candidates are KTOS, ALAB and PL.**
- **Market calendar:** Massive `/v1/marketstatus/upcoming` confirms **Thu Dec 24 is an early close (NYSE/Nasdaq close 18:00 UTC = 13:00 ET)** and **Fri Dec 25 is closed**.
- **Labels:** **[F]** fact · **[E]** estimate / unconfirmed · **[O]** opinion. This is educational analysis, not personalized advice.

---

### 🧭 Three takeaways
1. **[F] Nothing changed since Friday.** There was no session, and nothing material came out over the weekend.
   - All weekend items are commentary pieces, mostly Motley Fool on MU, RKLB, ASTS, MRVL and PL. There were no 8-Ks, Form 4s, S-3s or earnings.
   - Every Dec 20 morning setup is **not triggered (market closed)**. None is invalidated.
2. **[O] Monday Dec 21 plan, priority list:**
   - **MU** is the lead long. Hold 792–805; the buy zone is 775–800. A daily close below 764 invalidates the setup.
   - **KTOS:** dip to 31.5–32.5, or a close above 35.2 on more than 1.5× volume.
   - **RKLB:** pullback to 55.5–57.5, or a close above 62.
   - Don't chase CRWV or NBIS. CRWV's Nasdaq-100 deletion takes effect before Monday's open.
3. **[F/E] It's a holiday week, with macro risk concentrated on Wednesday Dec 23** [E]:
   - Nov PCE, Q3 GDP (third estimate), durable goods and new home sales.
   - Consumer confidence comes Tue Dec 22 [E]. Thu Dec 24 is an early close at 13:00 ET [F], with jobless claims at 08:30 ET [E].
   - Liquidity will be thin, so use limit orders at support.

---

### 1. Session recap: no session Dec 19–20. Final figures for Fri Dec 18 [F]

| Ticker | Close | % chg | High | Low | RVOL (20d) | Last AH print (Fri) | AH time (ET) |
|---|---|---|---|---|---|---|---|
| SPY | 727.39 | +1.15% | 728.45 | 714.69 | 1.72 | 728.41 | 19:59 |
| QQQ | 677.90 | +1.57% | 678.00 | 663.33 | 1.15 | 679.26 | 19:59 |
| SMH | 470.61 | +0.50% | 471.09 | 453.92 | 0.87 | 470.96 | 19:57 |
| RKLB | 59.93 | +5.60% | 60.18 | 55.19 | 1.53 | 60.00 | 19:59 |
| BKSY | 18.51 | +15.26% | 18.55 | 15.59 | 1.75 | 18.20 | 19:42 |
| RDW | 6.66 | +9.00% | 6.66 | 5.93 | 1.70 | 6.62 | 19:57 |
| ASTS | 28.12 | +8.32% | 28.14 | 25.20 | 1.19 | 28.10 | 19:58 |
| MRVL | 175.20 | −0.84% | 176.91 | 169.47 | 1.23 | 175.55 | 19:59 |
| MU | 806.37 | −6.22% | 812.74 | 764.38 | 1.71 | 804.30 | 19:59 |
| VELO | 2.72 | +0.37% | 2.94 | 2.52 | 2.17 | 2.73 | 19:56 |
| NBIS | 106.17 | +3.74% | 106.78 | 100.16 | 0.68 | 106.88 | 19:59 |
| CRWV | 55.51 | +7.56% | 55.84 | 50.40 | 1.62 | 56.45 | 19:59 |
| OUST | 30.15 | +3.97% | 30.21 | 27.70 | 1.26 | 30.33 | 19:55 |
| KTOS | 33.49 | +2.76% | 33.54 | 32.11 | 1.78 | 33.62 | 19:59 |
| ALAB | 240.62 | +1.18% | 244.00 | 227.69 | 1.05 | n/a (not pulled) | — |
| PL | 13.23 | +7.65% | 13.23 | 12.13 | 1.71 | n/a (not pulled) | — |

---

### 2. Morning setups (Dec 20 brief) vs. the tape

**Every setup in the Dec 20 morning brief is "Not triggered (market closed)".** None was invalidated: no price data exists after Friday's AH session, and all AH prints stayed inside Friday's ranges.

| Ticker | Brief setup | Status |
|---|---|---|
| MU | Entry 775–800, stop 735, T1 877 | Not triggered (closed). Friday's close of 806.37 is just above the zone |
| KTOS | 31.5–32.5 dip, or a close above 35.2 | Not triggered |
| RKLB | 55.5–57.5, or a close above 62 | Not triggered |
| ASTS | 25.5–26.5 | Not triggered |
| BKSY | 16.5–17.2, or a close above 19.2 | Not triggered |
| MRVL | 160–165, or a close above 180 | Not triggered |
| NBIS | 98–101 | Not triggered |
| CRWV | 50–52 | Not triggered |
| ALAB | 222–232 | Not triggered |
| PL | 12.2–12.8 | Not triggered |
| OUST | 26–27, or a close above 31.5 | Not triggered |
| RDW | A close above 7.6, or 5.6–5.9 | Not triggered |
| VELO | No trade | — |

**Stops hit: none. Targets hit: none.**

---

### 3. Earnings, filings and material news (Sat Dec 19 → Sun Dec 20)

| Ticker | Item | Type | Source |
|---|---|---|---|
| MU | Commentary only ("Should you buy below $1,000", "memory cycle", Q1 takeaways) | — | [Fool 1](https://www.fool.com/investing/2026/12/20/micron-investors-don-t-need-to-fear-the-memory-cycle-here-s-why/?source=iedfolrf0000001), [Fool 2](https://www.fool.com/investing/2026/12/20/should-you-buy-micron-technology-stock-while-below-usd1-000/?source=iedfolrf0000001) |
| RKLB, ASTS, RDW, PL | Commentary only ("best space stock of 2027", "space stocks down >50%") | — | [Fool](https://www.fool.com/investing/2026/12/20/prediction-this-will-be-the-best-performing-space-stock-of-2027/?source=iedfolrf0000001), [Fool](https://www.fool.com/investing/2026/12/20/2-space-stocks-that-have-lost-more-than-half-their-value-since-may-i-think-both-are-worth-owning-through-2030/?source=iedfolrf0000001) |
| MRVL | A law-firm "investigation" press release on the LITE merger. This is routine plaintiff-firm solicitation, not a filed lawsuit [O] | PR | [GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/20/3424801/0/en/act-now-the-m-a-class-action-firm-continues-to-investigate-the-merger-shls-rsss-bill-and-lite-is-it-a-fair-deal-for-you.html) |
| ASTS | Dec 30 Falcon 9 launch of BlueBirds 14–16 is **still only reported, not company-confirmed** [E] | — | [Advanced Television](https://www.advanced-television.com/2026/12/01/dec-30th-for-ast-spacemobile-launch/) |
| PL | **Correction to the morning brief:** it said the Q3 FY27 results couldn't be verified. Planet reported on **Dec 10**: revenue **$107.1M (+32% YoY)**, backlog ~$778M (excluding a **€450.8M European defense expansion signed after the quarter**), Q4 guide $113–118M, FY27 $430–435M, FY27 adj. EBITDA guide raised to $23–28M. The stock fell ~13% premarket that day on the guide [F, secondary sources] | Earnings (prior) | [HeyGoTrade](https://www.heygotrade.com/en/news/planet-labs-q3-fiscal-2027-earnings/), [Panabee](https://www.panabee.com/news/planet-labs-earnings-q3-2027), [StockStory](https://stockstory.org/us/stocks/nyse/pl/news/earnings-call/planet-labs-q3-cy2026-deep-dive-large-european-defense-contract-boosts-backlog-guidance-disappoints) |
| BKSY, VELO, NBIS, CRWV, OUST, KTOS, ALAB | **No material news** | — | Massive news returned 0 items (ALAB: only peer MaxLinear coverage) |

*No earnings, 8-Ks, Form 4s or S-3/ATM filings over the weekend.*

---

### 4. Technical update (Fri Dec 18 final, recomputed) [F computed]

| Ticker | Close | 20 | 50 | 100 | 200 | RSI | MACD hist | ATR % | Read [O] |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 727.39 | 718.09 ✅ | 742.00 ❌ | 754.42 ❌ | 735.88 ❌ | 51.5 | +0.96 ↑ (new cross) | 1.9 | 735.9 (200-DMA) is the test |
| QQQ | 677.90 | 648.34 ✅ | 678.13 ❌ | 700.65 ❌ | 687.14 ❌ | 56.2 | +4.26 ↑ | 2.6 | Sitting on the 50-DMA |
| SMH | 470.61 | 437.47 ✅ | 487.74 ❌ | 532.34 ❌ | 528.14 ❌ | 53.8 | +7.04 ↑ | 5.1 | 0.87× volume |
| RKLB | 59.93 | 54.63 ✅ | 55.76 ✅ | 63.11 ❌ | 76.20 ❌ | 55.9 | +0.45 ↑ | 7.3 | Under 61.4–62 resistance |
| BKSY | 18.51 | 16.71 ✅ | 18.43 ✅ | 21.29 ❌ | 26.51 ❌ | 54.1 | +0.15 ↑ (new cross) | 8.5 | 50-DMA reclaim on 1.75× |
| RDW | 6.66 | 6.47 ✅ | 7.47 ❌ | 9.35 ❌ | 10.55 ❌ | 48.3 | +0.03 ↑ | 8.5 | Mid-range 5.39–7.56 |
| ASTS | 28.12 | 26.27 ✅ | 33.31 ❌ | 48.15 ❌ | 65.68 ❌ | 48.8 | +0.59 ↑ | 9.7 | 31.4 next |
| MRVL | 175.20 | 149.25 ✅ | 179.65 ❌ | 207.15 ❌ | 195.36 ❌ | 57.8 | +5.58 ↑ | 7.2 | Capped at 176.9 / 50-DMA |
| MU | 806.37 | 715.48 ✅ | 791.85 ✅ | 882.47 ❌ | 802.42 ✅ | 54.7 | +21.3 (fading) | 8.1 | Hammer at the 50/200 cluster, 1.71× |
| VELO | 2.72 | 3.07 ❌ | 4.83 ❌ | 8.34 ❌ | 11.85 ❌ | 36.4 | +0.10 | 15.6 | Below all MAs |
| NBIS | 106.17 | 94.57 ✅ | 130.18 ❌ | 176.97 ❌ | 179.66 ❌ | 49.7 | +3.77 ↑ | 10.8 | Light volume (0.68×) |
| CRWV | 55.51 | 46.38 ✅ | 53.14 ✅ | 70.70 ❌ | 83.88 ❌ | 57.5 | +1.43 ↑ | 9.4 | Near 56.9 resistance |
| OUST | 30.15 | 28.64 ✅ | 30.83 ❌ | 35.23 ❌ | 33.98 ❌ | 51.2 | +0.10 ↑ (new cross) | 8.8 | At the 50-DMA |
| KTOS | 33.49 | 31.00 ✅ | 35.09 ❌ | 42.93 ❌ | 52.69 ❌ | 52.9 | +0.58 ↑ | 5.2 | Pressing 34.15 on 1.78× |
| ALAB | 240.62 | 202.38 ✅ | 234.18 ✅ | 275.39 ❌ | 265.43 ❌ | 58.0 | +7.27 ↑ | 8.8 | Closed above its 20-day high (240.05) on only 1.05× |
| PL | 13.23 | 11.60 ✅ | 12.86 ✅ | 16.23 ❌ | 24.60 ❌ | 58.1 | +0.26 ↑ | 7.3 | Closed above its 20-day high (13.11) on 1.71× |

**Breakouts/breakdowns:** no new ones (no session).
- Of Friday's moves, **PL** is the only volume-backed 20-day-high close (1.71×). **ALAB**'s marginal 20-day-high close came on average volume, which is weak confirmation [O].
- **Levels changed:** none.

---

### 5. Plan for Monday Dec 21 [O unless marked]

**Key events this week**
- **Mon Dec 21:** Nasdaq-100 reconstitution in effect (CRWV out, NBIS stays) [F, per the morning brief's sources]. Chicago Fed National Activity Index [E].
- **Tue Dec 22:** Conference Board consumer confidence [E].
- **Wed Dec 23:** **Nov PCE, Q3 GDP (third estimate), durable goods, new home sales** [E] ([Trading Economics](https://tradingeconomics.com/articles/12182026183700.htm), [Newsquawk](https://www.newsquawk.com/headlines/week-in-focus--21st-24th-december-2026-highlights-include-us-pce-chinese-lpr-tokyo-cpi-minutes-from-rba-and-boc)).
- **Thu Dec 24:** jobless claims 08:30 ET [E] ([Investrade](https://investrade.com/weekly-event-calendar-12-21-2026-12-25-2026/)). **Equities close at 13:00 ET** [F].
- **Fri Dec 25:** closed [F].
- **Fed speakers:** none confirmed for the holiday week [E]. The Fed hiked to 4.00–4.25% on Dec 9 [F, per the morning brief].
- **Earnings:** none on the watchlist or extras this week [E].
- **ASTS:** BlueBird 14–16 launch reported for ~Dec 30 [E]. Company target of initial US coverage by year-end [F, company guidance].

| Ticker | Signal | Entry zone / trigger | Stop | Targets | Note |
|---|---|---|---|---|---|
| **MU** | **POTENTIAL BUY** | 775–800, or a hold of 792–805 with a 1H higher low | 764 close (tight) / 735 | 877 / 950–990 | Lead setup; PCE Wednesday is the risk |
| **KTOS** | **POTENTIAL BUY** | 31.5–32.5, or a close above 35.2 on >1.5× volume | 29.9 | 38 / 42.9 | Lowest ATR on the list |
| **RKLB** | WAIT FOR RETEST | 55.5–57.5, or a close above 62 on >1.5× volume, then a retest | 51.5 | 68 / 78 | At resistance |
| **ASTS** | POTENTIAL BUY on a pullback | 25.5–26.5 | 23.3 | 31.3 / 36 | Binary launch risk; small size |
| BKSY | WAIT FOR RETEST | 16.5–17.2, or a close above 19.2 | 15.2 | 21.3 / 24.5 | Friday AH faded to 18.20 |
| MRVL | WAIT FOR RETEST | 160–165, or a close above 180, then a retest | 146 | 195 / 207 | Double top at 176.9 |
| ALAB | WAIT FOR RETEST | 222–232 | 205 | 275 / 300 | Light-volume high |
| PL | WAIT FOR RETEST | 12.2–12.8 | 11.1 | 14.9 / 16.2 | Weak Q4 guide, but a €450.8M deal lifts backlog |
| CRWV | WAIT | 50–52 | 46.5 | 62 / 70.7 | Post-index-deletion flows Mon/Tue |
| NBIS | WAIT | 98–101 | 89 | 117 / 130 | Distrust the 0.68× volume bounce |
| OUST | HOLD / MONITOR | 26–27, or a close above 31.5 | 24.4 | 30.8 / 34.7 | CES early Jan [E] |
| RDW | HOLD / MONITOR | A close above 7.6, or 5.6–5.9 with a reversal | 6.8 / 5.2 | 9.3 / 7.5 | ATM overhang |
| VELO | AVOID | — | — | — | Below 2.35 means further breakdown |

**Market posture [O]:** wait and buy pullbacks selectively, at half size.
- SPY must close above **735.9** (200-DMA) and QQQ above **678.1** (50-DMA) to confirm the turn.
- Into Wednesday's PCE print in a thin holiday tape, avoid Monday-open chasing. Most names ran +5–15% on Dec 17–18, and hourly RSIs were 65–80 at Friday's close.

---
*Sources: Massive (prices, indicators, news, market calendar); SEC EDGAR (no weekend filings); web sources linked inline. AH prints are from Massive 1-minute bars pulled 2026-12-19 for the Dec 18 session.*
