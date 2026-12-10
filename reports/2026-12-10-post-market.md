## 🌙 Post-Market Briefing: Thursday, December 10, 2026

**Data notes (read first)**
- **Today's prices:** Twelve Data `/quote?prepost=true` and 1-minute regular-session bars (09:30–16:00 ET), pulled 16:32–16:41 ET (21:32–21:42 UTC, 23:32–23:42 Bucharest). Massive `/v1/open-close`, today's minute bars and the snapshot all returned `NOT_AUTHORIZED` for the current day, so Twelve Data is the fallback for today's bar. History comes from Massive daily aggregates (adjusted), Sep 2025 → Dec 9.
- **After-hours (AH):** captured only about 30–40 minutes into the 16:00–20:00 ET session. A timestamp of 15:59/16:00 means no AH trade had printed by pull time. Later AH moves are **not** captured.
- **RVOL [E]:** the sum of today's Twelve Data 1-minute volumes divided by the Massive 20-day average. The feed's volumes are clearly incomplete today for QQQ, SMH, RKLB and VELO (0.02–0.04×), so those show **n/a**. VWAP is computed from the same minute bars and is an estimate.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14), computed in-house with today's close appended.
- **Filings:** SEC EDGAR submissions API for all 13 names, filings dated Dec 9 onward, checked at about 16:45 ET.
- **News:** Massive `/v2/reference/news` since Dec 9 21:00 UTC (only opinion pieces came back for most names), plus targeted web searches and primary sources (SEC filings, CNBC).
- **Morning brief graded:** `reports/2026-12-10-market-intelligence.md` (branch `claude/pensive-clarke-urp4as`). Its 3 extra candidates are **AVAV, KTOS and PL**.
- **Labels:** **[F]** fact (market data, filing, primary or reputable source) · **[E]** estimate, single-source or unverified · **[O]** my opinion. Information only, not personalised investment advice.

---

### 🧭 Three takeaways

1. **[F] A risk-off day: SPY −2.94% to 703.42 closed well below its 200DMA (735.3); QQQ −3.29%; SMH −5.12%.** November CPI came in **in line**: headline −0.1% m/m and 3.7% y/y, core +0.2% m/m and 2.9% y/y ([CNBC](https://www.cnbc.com/2026/12/10/cpi-inflation-report-november-2026.html)). So inflation was not the shock. The pressure came from AI financing: **Nscale paused its Monarch campus in West Virginia over financing delays**, with an Nvidia loan guarantee still unresolved ([Investing.com/Reuters](https://www.investing.com/news/stock-market-news/nscale-to-temporarily-pause-work-at-west-virginia-ai-campus-over-financing-delays-5077953), [TechCrunch](https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/)). [E] NVDA was reported down about 4%. Every index sold off steadily from the 10:00 ET high and closed near the low of the day.
2. **[F] Morning setups:** **OUST filled its zone** (low 27.58 vs 27.50–28.30) but closed on the low at 27.71, so it is a weak trigger. **MU** touched its 700–715 zone (low 706.50), but only after reversing from **776.73 to 708.95**. That is a bearish intraday reversal [O], and the confirmation (a 4h higher low) never came. **MRVL** fell through its 146–150 zone and closed below the 20DMA. **PL's bullish post-earnings case is invalidated: −17.4% AH at 10.24.**
3. **[O] Tomorrow is about the Nasdaq-100 list (Fri after the close) for CRWV and NBIS.** **RKLB** showed relative strength: −2.5% on a −3.3% Nasdaq, holding above its 20DMA, and it is still the best-structured setup. Stance moves to **DEFENSIVE / WAIT**. No new adds on Friday's open; only entries at defined support with half size.

---

### 1. Session recap: Thu Dec 10 [F]

| Ticker | Close | % chg | High | Low | RVOL [E] | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|
| SPY | 703.42 | −2.94% | 725.59 | 702.75 | 2.30× | 702.44 | 16:40 |
| QQQ | 632.21 | −3.29% | 657.40 | 631.66 | n/a | 631.12 | 16:34 |
| SMH | 413.47 | −5.12% | 439.11 | 413.18 | n/a | — | — |
| RKLB | 56.62 | −2.48% | 59.80 | 56.03 | n/a | — | — |
| BKSY | 16.54 | −1.61% | 17.55 | 16.51 | 1.23× | — | — |
| RDW | 6.77 | −1.74% | 7.16 | 6.65 | 0.95× | 6.77 | 16:00 |
| ASTS | 24.91 | −7.47% | 27.46 | 24.41 | 0.65× | 24.83 | 16:00 |
| MRVL | 145.23 | −5.62% | 157.36 | 145.02 | 0.59× | 145.00 | 16:01 |
| MU | 708.95 | −4.08% | 776.73 | 706.50 | 1.36× | 707.00 | 16:39 |
| VELO | 2.90 | −6.45% | 3.08 | 2.85 | n/a | — | — |
| NBIS | 90.23 | −9.87% | 100.21 | 89.39 | 1.16× | 89.30 | 16:38 |
| CRWV | 43.92 | −6.43% | 47.28 | 43.78 | 0.58× | 43.70 | 16:34 |
| OUST | 27.71 | −6.73% | 30.54 | 27.58 | 0.68× | — | — |
| AVAV | 139.70 | −0.25% | 147.60 | 137.07 | 1.50× | 139.96 | 16:00 |
| KTOS | 32.94 | +0.55% | 33.30 | 32.30 | 0.95× | — | — |
| **PL** | 12.41 | +4.95% | 13.03 | 11.83 | **3.85×** | **10.24 (−17.4%)** | 16:41 |

- **[F] Breadth:** only KTOS finished green, and AVAV was flat. Every AI-infrastructure name fell 4–10%: NBIS −9.9%, CRWV −6.4%, MRVL −5.6%, MU −4.1%. Space names fell less, apart from ASTS.
- **[F] Closing weakness:** SPY, QQQ, SMH, MRVL, MU, NBIS, CRWV and OUST all **closed within 0.5% of their lows**, so sellers were in control into the bell. This is the mirror image of yesterday.
- **[F] MU:** it opened at 726.71, ran to 776.73 by about 10:00 ET (+5.1% intraday), then gave back 67.8 points. That is a ~9% high-to-close reversal, on 1.36× volume [E].
- **[E] Reports differ on index moves:** one Yahoo piece cites S&P −0.6%, which looks like an intraday snapshot. The candle data and [Unusual Whales](https://unusualwhales.com/news/cpi-report-live-updates-november-2026) agree on SPY −2.94% at the close.

---

### 2. Morning setups: graded [F prices / O judgement]

| Ticker | Morning plan | Today's range | Zone reached? | Confirmation? | Stop / target hit? | Status |
|---|---|---|---|---|---|---|
| RKLB | Zone 54.50–56.00 holding the 20DMA; alt close >61.50 on RVOL >1.2; stop 51.90 | 56.03–59.80 | **No** (low 0.03 above the zone) | Breakout: no | No | **Not triggered** |
| BKSY | Trigger close >19.20 on RVOL >1.5; alt retest 15.00–15.50, stop 14.30 | 16.51–17.55 | No | No (close 16.54) | — | **Not triggered** |
| RDW | Trigger close >7.60 on volume; stop 6.40 | 6.65–7.16 | — | No | 6.40 intact | **Not triggered** |
| ASTS | No trade; reconsider on a close >31.40 | 24.41–27.46 | — | No | — | **Not triggered** (−7.5%, another lower high at 27.46) |
| MRVL | Zone 146–150 on a hold of the 20DMA / Dec 8 low; stop 138 | 145.02–157.36 | **Yes** (from ~13:00 ET) | **Failed**: closed 145.23, below the 20DMA (146.39) and the zone | Stop 138 intact | **Not triggered** (zone hit, hold failed) |
| **MU** | Zone 700–715 with a 4h higher low above the 20DMA; stop 650 | 706.50–776.73 | **Yes** (final minutes) | **No**: closed on the low after a 776.7 rejection | Stop 650 intact | **Not triggered** (zone hit, no confirmation) |
| VELO | No trade; reconsider on a close >3.90 | 2.85–3.08 | — | — | — | **No trade** |
| NBIS | Conditional: entry 90–93 only **after** the Dec 11 index news; stop 84 | 89.39–100.21 | Price yes (closed 90.23) | Condition pending (list is out Fri) | 84 intact | **Not triggered** (waiting on the event) |
| CRWV | No trade until the index outcome and a reclaim of ≥48.5 | 43.78–47.28 | — | — | — | **No trade** (broke 44.5 support) |
| **OUST** | Zone 27.50–28.30 on a retest; stop 25.90 | 27.58–30.54 | **Yes** (from ~13:30 ET) | Zone rule only (no extra confirmation required) | Stop 25.90 intact | **✅ TRIGGERED** (weak close at the low) |
| AVAV | Zone 125–132 retest; stop 117 | 137.07–147.60 | No (low 5.07 above) | — | — | **Not triggered** |
| KTOS | Zone 31.00–31.80; alt close >33.10 on RVOL >1.3 | 32.30–33.30 | No | Breakout: no (close 32.94, RVOL 0.95) | — | **Not triggered** |
| **PL** | No position into the print; post-earnings bull case = a gap holding >12.70 | 11.83–13.03; AH 10.24 | — | — | — | **❌ INVALIDATED** (bull case). Bear case "reassess if 10.50–10.80 holds" is already broken in AH |

**Summary:** 1 triggered (OUST), 1 invalidated (PL bull case), 0 stops, 0 targets. MU and MRVL **reached** their zones, but price action failed their confirmation rules. That is exactly what the rules were for: neither would have been entered.
- **[O]** OUST from the 27.90 midpoint is −0.7% at the close. Risk to the 25.90 stop is about 7.2%.

---

### 3. Earnings, filings and news (Dec 9 late → Dec 10 AH)

**Macro**
- **[F] November CPI** was in line: headline −0.1% m/m, 3.7% y/y; core +0.2% m/m, 2.9% y/y ([CNBC](https://www.cnbc.com/2026/12/10/cpi-inflation-report-november-2026.html), [CoinDesk](https://www.coindesk.com/markets/2026/12/10/u-s-cpi-fell-in-november-but-core-inflation-pressures-remained-well-above-fed-s-2-target)). [E] Bullard called a January hike a "close call" ([Yahoo](https://finance.yahoo.com/economy/policy/articles/us-cpi-falls-november-gas-144324576.html)), and January hike odds are reported near 69%.
- **[F] AI financing scare:** Nscale is pausing work at its Monarch AI campus in West Virginia until financing closes, which it expects in Q1 2027. The bridge-loan guarantee it sought from Nvidia is unresolved ([Investing.com/Reuters](https://www.investing.com/news/stock-market-news/nscale-to-temporarily-pause-work-at-west-virginia-ai-campus-over-financing-delays-5077953), [TechCrunch](https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/)). Reuters dates the announcement Dec 9 and others Dec 10 [E].
- **[O]** This adds to Bloomberg Intelligence's neocloud forecast cut and Nvidia's "selective" comment from earlier this week. The market is pricing a funding squeeze on neoclouds (NBIS, CRWV) and, second-order, on their suppliers (MU, MRVL).

**Watchlist**
- **RKLB:** No material news. Opinion pieces only ([Motley Fool](https://www.fool.com/investing/2026/12/10/rocket-lab-is-big-enough-for-the-s-and-p-500-here-s-the-1-rule-keeping-its-stock-out/)). No SEC filings.
- **BKSY:** No material news. No filings.
- **RDW:** No material news. No filings.
- **ASTS:** No material news. Opinion pieces only. No filings.
- **MRVL:** [F] An 8-K (Item 8.01) declares a **$0.06 quarterly dividend**, payable Jan 28, 2027 to holders of record Jan 8 ([SEC](https://www.sec.gov/Archives/edgar/data/1835632/000162828026078397/mrvl-20261210.htm)). Routine, not material to the thesis.
- **MU:** No material news. No filings. Earnings remain **Thu Dec 17 after the close**.
- **VELO:** No material news. No filings.
- **NBIS:** No company news. It is hit by the Nscale and neocloud financing headlines ([Motley Fool](https://www.fool.com/investing/2026/12/10/elon-musk-just-warned-that-ai-data-center-money-is-running-out-are-nebius-and-coreweave-stocks-in-trouble/)). No filings.
- **CRWV:** [F] An 8-K filed Dec 9 (Items 8.01/9.01, dated Dec 7) relates to the previously reported **$3B stock-plus-warrants offering** ([SEC index](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1769628&type=8-K)). There is nothing new beyond that.
- **OUST:** No material news. No filings.
- **AVAV:** [F] The **10-Q** for the quarter ended Oct 31 was filed Dec 9 ([SEC](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1368622&type=10-Q)). No new news beyond Tuesday's beat-and-raise.
- **KTOS:** No material news. No filings. [E] The cause of Wednesday's gap is still unverified.
- **PL: earnings after the close.** [F] Filings: 8-K Items 2.02/7.01 and the 10-Q ([Ex. 99.1](https://www.sec.gov/Archives/edgar/data/0001836833/000119312526493171/pl-ex99_1.htm)).
  - **Q3 FY27:** revenue **$107.1M, +32% y/y**. GAAP net loss $16.8M (vs $59.2M a year ago). Adjusted EBITDA $9.3M.
  - **Backlog** about **$778.1M**; RPO $715.4M. Cash and short-term investments **$784.6M**.
  - **Q4 guide:** revenue $113–118M, adjusted EBITDA $1–6M.
  - **FY27 guide:** revenue **$430–435M**, adjusted EBITDA $23–28M.
  - **Post-quarter win:** a **€450.8M multi-year contract expansion** with a European defense and intelligence customer, signed in November and not in backlog. The CEO called it the largest deal in company history.
  - [E] Compared with the morning brief's secondary figures (FQ2 revenue $116.1M; FY guide $430–441M; backlog ~$815M), this means **sequential revenue fell about 8%**, the **top of the FY guide was trimmed by $6M**, and **backlog fell again**.
  - [O] Those three, not the headline, explain the −17% AH. The €450M deal cushions FY28 but not the near-term print.

---

### 4. Technical update (daily, today's close appended) [F indicators / O read]

| Ticker | Close | 20DMA | 50DMA | 100DMA | 200DMA | RSI14 | MACD hist (chg) | ATR % | Read [O] |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 703.42 | 727.88 ↓ | 750.09 ↓ | 756.42 ↓ | 735.26 ↓ | 35.7 | **−0.43 (flipped negative)** | 2.1 | Lost the 20DMA on 2.3× volume; 200DMA break confirmed. Next support 686.75 (20-day low) |
| QQQ | 632.21 | 653.73 ↓ | 690.72 ↓ | 702.82 ↓ | 685.95 ↓ | 40.0 | +1.04 (falling) | 3.2 | Rejected at the 20DMA (high 657.4); 606 low is the line |
| SMH | 413.47 | 447.21 ↓ | 510.23 ↓ | 539.22 ↓ | 527.08 ↓ | 39.0 | +0.94 (falling) | 6.8 | Failed bounce; 393.9 low is next |
| RKLB | 56.62 | 54.72 ↑ | 57.61 ↓ | 63.64 ↓ | 76.62 ↓ | 51.1 | +0.74 (MACD crossed above signal) | 7.7 | Slipped back under the 50DMA but held the 20DMA; higher-low structure intact |
| BKSY | 16.54 | 18.40 ↓ | 19.08 ↓ | 21.63 ↓ | 26.68 ↓ | 43.2 | −0.17 | 8.9 | Rejected at 17.55; range 14.6–19.1 |
| RDW | 6.77 | 6.76 ≈ | 7.98 ↓ | 9.51 ↓ | 10.64 ↓ | 45.3 | +0.12 | 8.1 | On the 20DMA; range 6.46–7.56 intact |
| ASTS | 24.91 | 27.61 ↓ | 37.45 ↓ | 50.13 ↓ | 67.66 ↓ | 36.2 | +0.58 (falling) | 11.0 | 4th lower high (27.46); 22.50 low in play |
| MRVL | 145.23 | 146.39 ↓ | 193.68 ↓ | 209.00 ↓ | 192.94 ↓ | 43.0 | +3.91 (falling) | 8.8 | Bearish engulfing-type day (157.4 → 145.0); closed below the 20DMA |
| MU | 708.95 | 700.26 ↑ | 825.79 ↓ | 888.69 ↓ | 790.97 ↓ | 47.4 | +12.29 (flat) | 9.7 | Long upper wick (rejected at 776.7, under the 790 200DMA); 20DMA at 700 is the line |
| VELO | 2.90 | 3.38 ↓ | 5.69 ↓ | 8.76 ↓ | 12.11 ↓ | 35.2 | +0.11 | 13.2 | Bounce faded; 2.65 low next |
| NBIS | 90.23 | 99.84 ↓ | 147.34 ↓ | 182.74 ↓ | 179.71 ↓ | 39.7 | +2.81 (falling) | 13.3 | Rejected exactly at the 20DMA (high 100.21); sitting on 89.4 support |
| CRWV | 43.92 | 47.70 ↓ | 58.17 ↓ | 72.29 ↓ | 84.91 ↓ | 42.2 | +0.56 (falling) | 12.1 | **Breakdown below 44.5 support**; 40.6 / 37.4 next |
| OUST | 27.71 | 29.87 ↓ | 32.65 ↓ | 35.70 ↓ | 33.78 ↓ | 43.5 | +0.04 (nearly flat) | 10.6 | Failed at 30.5 (20DMA area); testing the 27.5–28.3 higher-low zone |
| AVAV | 139.70 | 105.35 ↑ | 117.83 ↑ | 138.24 ≈ | 160.93 ↓ | 67.3 | +5.37 (rising) | 6.6 | Inside-day digestion above the 100DMA after the gap; new high at 147.6. Healthy |
| KTOS | 32.94 | 30.81 ↑ | 36.29 ↓ | 43.84 ↓ | 54.38 ↓ | 50.0 | +0.69 (rising) | 5.2 | Holding the gap; pressing the 33.0–33.3 resistance |
| PL | 12.41 (AH 10.24) | 11.80 | 13.49 | 16.76 | 25.00 | 50.9 | +0.17 | 7.1 | AH would put it below the 20DMA and near the 9.71 low. **Breakdown if confirmed Friday** |

**Levels that changed today [F]**
- **SPY:** the 20DMA (727.9) is now resistance.
- **MU:** 776.73 is a new resistance (rejection high).
- **MRVL:** 157.36 is a new lower high, and 146.4 (20DMA) flipped to resistance.
- **CRWV:** 44.5 support broke and is now resistance.
- **NBIS:** 100.2 (20DMA rejection) is now resistance.
- **AVAV:** 147.60 is the new post-earnings high.
- **PL:** the 10.50–10.80 support from the morning brief is broken in AH.

**Breakouts / breakdowns on volume:** SPY's 200DMA breakdown on 2.3× volume is the only one with confirmed heavy volume [E]. The CRWV support break came on below-average volume (0.58×).

---

### 5. Plan for Friday, Dec 11 [O unless marked]

**Regime: DEFENSIVE / WAIT.**
- SPY closed below the 200DMA on 2.3× volume and its daily MACD histogram flipped negative.
- Semis gave back the whole post-Fed bounce. This happened on an **in-line** CPI, which means the selling pressure is AI-financing-driven and may not fade quickly.
- Rules: half-size at most, only inside defined zones and only with a confirmation candle. No adds on gap-ups. Expect volatility around the Nasdaq-100 list after Friday's close.

| Ticker | Signal | Entry zone | Confirmation | Stop | T1 / T2 | Notes |
|---|---|---|---|---|---|---|
| **RKLB** | **POTENTIAL BUY** (best setup) | 54.50–56.00 (20DMA 54.7) | 1h higher low + reclaim of VWAP inside the zone | 51.90 | 63.60 / 68.30 | Relative strength today. From 55.25: R:R ~2.5 / 3.9. Half size in this tape |
| BKSY | HOLD / MONITOR | Retest 15.00–15.50, or breakout close >19.10 on RVOL >1.5 | Reversal candle / volume | 14.30 (retest) · 16.90 (breakout) | 21.60 / 24.90 | Unchanged |
| RDW | HOLD / MONITOR | No trade in the 6.46–7.56 range | Close >7.60 on volume | 6.40 | 8.00 / 9.50 | Unchanged |
| ASTS | AVOID | — | Close >31.40 | — | — | Lower highs into the reported Dec 30 launch [E] |
| **MRVL** | **WAIT** (downgraded from Potential Buy) | 139–141 (range floor) | 1h reversal + hold of 139 | 134 | 150 / 157.4 | Or a daily reclaim of 148.6. From 140: +7.1% / +12.4% vs −4.3%, R:R 1.7 / 2.9 |
| **MU** | **WAIT** (no new position before Dec 17) | 690–705 only if 700 (20DMA) holds | 4h higher low | 650 | 776 / 790 | Today's 776.7 rejection is a warning. Earnings gap risk Dec 17 |
| VELO | AVOID | — | Close >3.90 | — | — | — |
| NBIS | HOLD / MONITOR → event-driven | 88–92 **after** the Nasdaq-100 list | Hold of 89.4 after the news | 84 | 100 / 117 | A deletion would bring forced selling into Dec 18–21. Below 89.4 → 75.6 |
| CRWV | AVOID | — | Reclaim of 48.5 after index news | — | — | Broke 44.5; next 40.6 / 37.4 |
| **OUST** | **HOLD** (triggered) | No adds | — | **25.90** | 30.50 / 33.00 | Held from the ~27.90 fill. A close below 27.5 would weaken the higher-low thesis |
| AVAV | WAIT FOR RETEST | 125–132 | Hold of 132 / 100DMA (138) | 117 | 161 / 168 | The strongest chart on the list. A shallow dip toward 137–138 may be all that comes |
| KTOS | POTENTIAL BUY (speculative) | 31.00–31.80, or close >33.30 on RVOL >1.3 | 1h higher low | 29.20 | 36.30 / 37.50 | Defense names are decoupled from the AI selloff |
| **PL** | **AVOID** (downgraded) | — | Reassess only if 9.70–10.00 holds on Friday with a reversal | — | — | Bull case invalidated. Let the post-earnings gap settle |

**Key events**
- **Fri Dec 11:**
  - [F] **Nasdaq-100 annual reconstitution announcement after the close**, effective before the open on Dec 21 ([Nasdaq IR](https://ir.nasdaq.com/news-releases/news-release-details/anthropic-pbc-join-nasdaq-100-indexr-inclusion-coincide-annual)). [E] J.P. Morgan expects CRWV to be deleted; NBIS removal risk was flagged. RKLB status is unconfirmed.
  - PL's first session after earnings.
  - [E] University of Michigan preliminary December sentiment is typically released on the second Friday (10:00 ET), but I could not verify it for this date.
  - **No confirmed Fed speakers or watchlist earnings.**
- **Next week:**
  - [E] November PPI is listed for Mon Dec 14 on [finviz](https://finviz.com/calendar/economic?dateFrom=2026-12-14) (unconfirmed).
  - [E] OUST presents at the Northland conference on Dec 16.
  - [F] **MU earnings Thu Dec 17 after the close.**
  - Dec 18 is quad witching and the index rebalance trade.

---
*Facts are sourced and labelled. Entry zones, stops, targets and signals are [O] opinion derived from delayed candle data. Not personalised investment advice. Twelve Data volumes were incomplete for several tickers today; RVOL and VWAP are estimates.*
