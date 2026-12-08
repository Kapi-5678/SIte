## 🌙 Post-Market Briefing: Tuesday, December 8, 2026

**Data notes (read first)**
- **Today's prices:** api.twelvedata.com `/quote?prepost=true` plus 1-hour bars, pulled 16:32–16:40 ET (21:32–21:40 UTC, 23:32–23:40 Bucharest). Massive `/v1/open-close`, today's minute bars and the snapshot endpoint all returned `NOT_AUTHORIZED` for today, so Twelve Data is the fallback for today's bar. Massive daily aggregates (adjusted) cover Jun 2025 → Dec 7.
- **After-hours:** the run was about 35 minutes into the 16:00–20:00 ET session. "—" means Twelve Data had no extended-hours trade yet. Later AH moves are **not** captured.
- **RVOL [E]:** today's volume is the sum of Twelve Data 1-hour bars, divided by the Massive 20-day average. For **SPY, QQQ and NVDA** the Twelve Data volume is clearly anomalous (2–7× normal with no matching move), so those show n/a. VELO's quote-level volume was stale (45k), so its RVOL comes from the hourly bars.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14) are computed in-house from those candles.
- **Filings:** SEC EDGAR submissions API for all 13 names plus AVAV and NVDA, covering filings dated Dec 7 onward, checked 21:40 UTC (16:40 ET).
- **News:** Massive `/v2/reference/news` since Dec 7 21:00 UTC (316 items), plus targeted web searches.
- **Morning brief graded:** `reports/2026-12-08-market-intelligence.md` (branch `claude/pensive-clarke-3urmrw`). Its 3 extra candidates are **CRDO, KTOS and LUNR**.
- **Labels:** **[F]** fact (market data, filing or reputable outlet) · **[E]** estimate, single-source or unverified · **[O]** my opinion. Information only, not personalised investment advice.

---

### 🧭 Three takeaways

1. **[F] A quiet pre-Fed relief bounce, but chips did not join in.** SPY rose 0.45% to 724.37 and QQQ 0.85% to 649.66, while SMH slipped 0.11% to 422.86 and NVDA fell 0.88% to 129.72. Every index and every watchlist name except RKLB is still below its 20-day SMA. Reported index closes: S&P 500 +0.48% to 7,257.08, Nasdaq +0.84% to 24,026.10 ([Yahoo live](https://finance.yahoo.com/markets/live/stock-market-today-tuesday-dec-8-dow-sp-500-nasdaq-091431911.html), [Kiplinger](https://kiplinger.com/investing/stocks/stocks-rise-as-fed-prepares-for-rate-hike-stock-market-today)) [E: early reports].
2. **[F] No morning setup triggered, and none was invalidated.** RKLB (+4.7%) was the standout. It reclaimed its 20-day SMA (55.42) and closed at 57.05, but it never reached its 50–52 entry zone. OUST's low was 28.93, **3 cents above** its 27.8–28.9 zone. CRDO traded inside its 88–95 zone but **closed below the Nov 25 low (93.28)** with a fresh bearish MACD cross. That is not a trigger; it is a weakening. **VELO closed at a new 52-week low of 2.65.**
3. **[F] AeroVironment beat and raised after the close, and the stock is +10.4% AH (115.51 at 16:34 ET).** Q2 FY27 revenue was $549.5M (+16% y/y) and non-GAAP EPS was $0.89, versus a ~$510–514M / ~$0.40–0.42 consensus cited this morning [E]. Bookings were $1.2B (2.2× book-to-bill), funded backlog hit a record $2.0B (+80%), and FY27 guidance was raised to revenue of $2.175–2.275B and non-GAAP EPS of $3.50–3.82 ([8-K Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1368622/000110465926135575/avav-ex99d1.htm)). **[O]** This is a positive read-through for KTOS and RDW (defense drones) into tomorrow's open. The FOMC (Wed, 2:00 PM ET = 21:00 Bucharest) is still the dominant risk.

---

### 1. Session recap: Tue Dec 8 [F]

| Ticker | Close | % chg | High | Low | RVOL [E] | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|
| SPY | 724.37 | +0.45% | 725.82 | 719.36 | n/a | 723.32 | 16:26 |
| QQQ | 649.66 | +0.85% | 652.18 | 643.97 | n/a | 649.08 | 16:27 |
| SMH | 422.86 | −0.11% | 430.85 | 418.72 | 1.01× | 422.51 | 16:03 |
| RKLB | 57.05 | +4.70% | 57.45 | 53.65 | 0.61× | — | — |
| BKSY | 16.07 | +6.92% | 16.13 | 15.09 | 1.31× | — | — |
| RDW | 6.70 | +1.06% | 6.73 | 6.50 | 0.63× | — | — |
| ASTS | 27.18 | +1.08% | 27.24 | 25.81 | 0.40× | 27.18 | 16:00 |
| MRVL | 146.60 | −0.07% | 149.03 | 144.26 | 0.42× | 146.51 | 16:26 |
| MU | 665.02 | −1.93% | 688.56 | 658.35 | 0.63× | 666.05 | 16:22 |
| VELO | 2.65 | −6.36% | 2.88 | 2.65 | 0.61× | — | — |
| NBIS | 92.53 | −1.26% | 94.06 | 89.44 | 0.72× | 92.23 | 16:14 |
| CRWV | 44.86 | −0.82% | 46.41 | 44.48 | 0.51× | 44.92 | 16:30 |
| OUST | 28.95 | −2.33% | 30.24 | 28.93 | 0.39× | — | — |
| CRDO | 90.94 | −4.26% | 94.75 | 88.83 | 0.89× | — | — |
| KTOS | 30.46 | +2.70% | 30.71 | 29.43 | 0.51× | — | — |
| LUNR | 10.00 | +1.32% | 10.08 | 9.56 | 0.54× | — | — |
| *NVDA (ref)* | 129.72 | −0.88% | 132.93 | 128.75 | n/a | 130.27 | 16:31 |
| *AVAV (ref)* | 104.67 | +5.10% | 105.65 | 98.52 | 1.13× | 115.51 | 16:34 |

- **[F] Breadth:** space and defense names led (BKSY +6.9%, RKLB +4.7%, KTOS +2.7%). Semis and neoclouds lagged (CRDO −4.3%, MU −1.9%, NBIS −1.3%).
- **[F] Volume:** light almost everywhere (0.4–0.7×), which is typical on the eve of an FOMC. The exceptions were **BKSY at 1.31×** (a bounce off its 52-week-low area) and AVAV at 1.13× ahead of its print.
- **[O]** BKSY's above-average volume on an up day is its first constructive volume signal since the Dec 2 Investor Day, but one day is not a base.

---

### 2. Morning setups: graded [F prices / O judgement]

| Ticker | Morning plan | Today's range | Zone reached? | Confirmation? | Stop / target hit? | Status |
|---|---|---|---|---|---|---|
| RKLB | Zone 50.0–52.0; stop 47.40; breakout >61.5 | 53.65–57.45 | No (low 1.65 above zone) | — | No | **Not triggered** |
| ASTS | Zone 23.5–24.5 | 25.81–27.24 | No | — | No | **Not triggered** |
| BKSY | AVOID; reassess on a close >16.50 | 15.09–16.13 | — | No (close 16.07) | 52-week low 14.62 held | **Not triggered** (still avoid) |
| RDW | Zone 5.80–6.10 | 6.50–6.73 | No | — | No | **Not triggered** |
| MRVL | Zone 136–141; confirm close >149 | 144.26–149.03 | No (low 3.26 above) | No (touched 149.03 intraday, closed 146.60) | No | **Not triggered** |
| MU | No pre-earnings trade; optional zone 640–655, stop 595 | 658.35–688.56 | No (low 3.35 above) | — | No | **Not triggered** |
| VELO | AVOID; nothing before a reclaim of 3.80 | 2.65–2.88 | — | — | — | **Avoid confirmed**: new 52-week-low close |
| NBIS | Zone 78–84; stop 72.50 | 89.44–94.06 | No | — | No | **Not triggered** |
| CRWV | AVOID (dilution) | 44.48–46.41 | — | — | — | **No trade** |
| OUST | Zone 27.8–28.9; confirm 4H close >30.9 | 28.93–30.24 | **Missed by $0.03** | No | No | **Not triggered** |
| CRDO | Zone 88–95; confirm double bottom then close >98; invalidation <84.5 | 88.83–94.75 | **Yes** | **No**: closed below the 93.28 Nov 25 low; bearish MACD cross | No (84.5 intact) | **Not triggered, weakening** |
| KTOS | Zone 27.0–28.5; invalidation <26.6 | 29.43–30.46 | No | — | No | **Not triggered** |
| LUNR | Zone 8.60–9.20; invalidation <8.0 | 9.56–10.08 | No | — | No | **Not triggered** |

**Summary:** 0 triggered, 0 invalidated. One zone was entered without confirmation (CRDO), and one zone was missed by 3 cents (OUST).

---

### 3. Earnings, filings and news (Dec 7 late → Dec 8 AH)

**Watchlist and candidates**
- **RKLB:** No material news. The only coverage was an opinion piece ([Motley Fool](https://www.fool.com/investing/2026/12/08/why-fools-keep-buying-overvalued-rocket-lab/)). No SEC filings.
- **BKSY:** No material news. No filings.
- **RDW:** No material news since the H.C. Wainwright initiation (Buy, $12 PT) covered this morning. No filings.
- **ASTS:** No material news (opinion only, [Motley Fool](https://www.fool.com/coverage/better-buy/2026/12/08/ast-spacemobile-vs-firefly-aerospace-which-space-infrastructure-stock-is-a-better-buy-for-2027/)). [F] A **Form 4/A** filed Dec 7 at 23:30 ET amends an Aug 17, 2026 award of 200,000 shares to EVP & Chief of Staff Christopher Turco. It is administrative and was not a market purchase ([Form 4/A](https://www.sec.gov/Archives/edgar/data/1780312/000149315226055712/xslF345X06/ownership.xml)).
- **MRVL:** No material news. A Zacks "AI stocks to buy after earnings" list included MRVL ([Zacks](https://www.zacks.com/commentary/3041326/2-ai-stocks-to-buy-after-earnings-mrvl-ntap)). No filings.
- **MU:** No material news beyond yesterday's Bernstein downgrade. No filings. Earnings Dec 17.
- **VELO:** No material news. No filings.
- **NBIS:** No material news. No filings.
- **CRWV:** No new filings today. The Dec 7 S-3ASR and 424B2s for the $3.0B unit offering are covered in yesterday's report. **Settlement is Wed Dec 9** ([424B2](https://www.sec.gov/Archives/edgar/data/1769628/000162828026077540/coreweave-prelimprosupp.htm)). Coverage says Cathie Wood bought CRWV recently ([Motley Fool](https://www.fool.com/investing/2026/12/08/cathie-wood-goes-bargain-hunting-3-stocks-she-just-bought/)) [E: size not verified].
- **OUST:** No material news. No filings.
- **CRDO:** No material news. No filings. **[O]** Today's −4.3% was sector-driven.
- **KTOS:** [F] A **Form 144** filed Dec 7 (21:28 ET): officer Thomas Mills proposed to sell **9,011 shares (~$278k)**, from vested PSUs and ESPP shares ([Form 144](https://www.sec.gov/Archives/edgar/data/1069258/000195004726011970/xsl144X01/primary_doc.xml)). **[O]** This is small and routine. The relevant news is the AVAV read-through (below).
- **LUNR:** [F] A **Form 144** filed Dec 7: director William Liquori Jr. proposed to sell **13,883 shares (~$141k)** from an RSU vesting ([Form 144](https://www.sec.gov/Archives/edgar/data/1844452/000195917326008624/xsl144X01/primary_doc.xml)). **[O]** Small and routine.
- **No 8-K, S-3/ATM or new Form 4 was filed today (Dec 8) by any of the 13 names** (EDGAR checked at 16:40 ET).

**Sector and macro**
- **[F] AeroVironment (AVAV) Q2 FY27, 8-K filed 16:03 ET** (items 2.02, 7.01, 9.01):
  - Revenue was $549.5M (+16%) and non-GAAP EPS was $0.89 (GAAP $0.25). Adjusted EBITDA was $80.4M.
  - Bookings were $1.2B (book-to-bill 2.2) and funded backlog was $2.0B.
  - **FY27 guidance raised across all metrics:** revenue $2.175–2.275B, adjusted EBITDA $315–335M, non-GAAP EPS $3.50–3.82.
  - The stock is **+10.4% AH at 115.51** ([8-K](https://www.sec.gov/Archives/edgar/data/1368622/000110465926135575/avav-20261208x8k.htm), [Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1368622/000110465926135575/avav-ex99d1.htm)).
- **[F] FOMC:** the two-day meeting started today. The decision is Wed 2:00 PM ET, with the SEP/dot plot and a 2:30 PM press conference. Futures price a **25 bp hike to 4.00–4.25% at ~95%** ([Kiplinger](https://kiplinger.com/investing/stocks/stocks-rise-as-fed-prepares-for-rate-hike-stock-market-today), [TipRanks](https://tipranks.com/news/stock-market-today-dec-8-markets-focus-on-feds-interest-rate-decision), [Fed calendar](https://www.federalreserve.gov/newsevents/2026-december.htm)).
- **[F] NVDA 10-Q deadline is Dec 9** after Friday's NT 10-Q ([Motley Fool](https://www.fool.com/investing/2026/12/08/nvidia-is-supposed-to-submit-its-10-q-filing-by-dec-9-here-s-what-would-happen-if-it-misses-the-deadline/)). A class-action notice was also issued today ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/08/3417673/9788/en/shareholder-alert-bronstein-gewirtz-grossman-llc-announces-class-action-against-nvidia-cor)).
- **[F] Government funding:** the continuing resolution expires **Fri Dec 11**. A late-November tracker saw another short-term CR as most likely ([Bloomberg Government](https://news.bgov.com/bloomberg-government-news/congress-returns-for-two-week-funding-sprint-shutdown-tracker), [IBTimes](https://www.ibtimes.co.uk/congress-shutdown-deadline-iran-war-funding-dispute-1836057)). I found no newer resolution [E].

---

### 4. Technical update (daily, Dec 8 close) [F computed]

▲ = close above the moving average · ▼ = close below it.

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 (prev) | MACD hist (prev) | ATR14 |
|---|---|---|---|---|---|---|---|---|
| SPY | 724.37 | 731.96 ▼ | 752.06 ▼ | 757.04 ▼ | 735.02 ▼ | 43.7 (42.0) | +1.11 (+1.36) | 12.43 |
| QQQ | 649.66 | 657.69 ▼ | 694.55 ▼ | 704.02 ▼ | 685.65 ▼ | 44.5 (42.5) | +2.41 (+2.80) | 17.58 |
| SMH | 422.86 | 454.28 ▼ | 517.56 ▼ | 542.16 ▼ | 527.06 ▼ | 39.7 (39.8) | +1.77 (+2.79) | 25.75 |
| RKLB | 57.05 | 55.42 ▲ | 58.10 ▼ | 63.84 ▼ | 76.75 ▼ | 51.9 (48.6) | +0.80 (+0.79) | 4.56 |
| BKSY | 16.07 | 19.13 ▼ | 19.28 ▼ | 21.75 ▼ | 26.71 ▼ | 40.9 (36.2) | −0.33 (−0.37) | 1.57 |
| RDW | 6.70 | 6.91 ▼ | 8.13 ▼ | 9.55 ▼ | 10.66 ▼ | 44.3 (43.5) | +0.12 (+0.13) | 0.59 |
| ASTS | 27.18 | 28.54 ▼ | 38.78 ▼ | 50.82 ▼ | 68.24 ▼ | 40.2 (39.4) | +0.83 (+0.91) | 3.09 |
| MRVL | 146.60 | 147.59 ▼ | 198.24 ▼ | 210.04 ▼ | 192.24 ▼ | 42.9 (43.0) | +4.37 (+4.80) | 13.85 |
| MU | 665.02 | 704.67 ▼ | 839.43 ▼ | 892.57 ▼ | 787.96 ▼ | 42.9 (43.9) | +10.03 (+13.04) | 61.50 |
| VELO | 2.65 | 3.63 ▼ | 6.00 ▼ | 8.91 ▼ | 12.18 ▼ | 30.0 (31.3) | +0.10 (+0.13) | 0.49 |
| NBIS | 92.53 | 104.76 ▼ | 153.00 ▼ | 184.83 ▼ | 179.80 ▼ | 39.4 (39.8) | +3.07 (+3.46) | 13.80 |
| CRWV | 44.86 | 48.63 ▼ | 59.81 ▼ | 72.91 ▼ | 85.45 ▼ | 42.6 (43.0) | +0.84 (+1.12) | 5.71 |
| OUST | 28.95 | 30.82 ▼ | 33.11 ▼ | 35.88 ▼ | 33.68 ▼ | 45.5 (46.8) | +0.27 (+0.44) | 2.92 |
| CRDO | 90.94 | 116.56 ▼ | 151.88 ▼ | 180.82 ▼ | 180.18 ▼ | 34.1 (35.4) | −0.30 (+0.35) | 12.99 |
| KTOS | 30.46 | 31.20 ▼ | 36.69 ▼ | 44.13 ▼ | 54.94 ▼ | 41.1 (37.8) | +0.45 (+0.44) | 1.90 |
| LUNR | 10.00 | 10.73 ▼ | 11.43 ▼ | 13.34 ▼ | 18.72 ▼ | 44.9 (44.0) | +0.06 (+0.10) | 1.01 |
| NVDA | 129.72 | 151.84 ▼ | 190.84 ▼ | 203.67 ▼ | 201.17 ▼ | 31.4 (31.8) | −0.17 (+0.30) | 11.08 |

**What changed today**
- **RKLB [F]:** the only name to close above its 20-day SMA (55.42). RSI is back above 50 (51.9) and the MACD histogram is still positive. Volume was light (0.61×). **[O]** A close above the 50-day (58.10) would put the Dec 3 high (61.44) in play. 53.65 is now the near-term pivot low.
- **BKSY [F]:** +6.9% on 1.31× volume. Today's low of 15.09 sits above the 14.62 52-week low, so it held. Resistance is 16.50, then the 19.1–19.3 cluster (20-day and 50-day SMAs).
- **VELO [F] breakdown:** it closed at the session low of 2.65, a new 52-week low below the 2.75 level, on ~0.6× volume. There is no support underneath from this year's history.
- **CRDO [F] breakdown signal:** it closed below the Nov 25 low (93.28) and the MACD crossed bearish (histogram −0.30 from +0.35). The next level is the 52-week low of 86.48.
- **NVDA [F]:** a bearish MACD cross and RSI of 31.4. Its Dec 7 low of 124.50 is the 52-week low. **[O]** It is the swing factor for SMH tomorrow (the 10-Q deadline).
- **MRVL [F]:** rejected exactly at the 149 confirmation level (high 149.03) and closed just under its 20-day SMA. The range is unchanged at 139–166.
- **Fading momentum [F]:** MU, NBIS, CRWV, OUST and SMH all have positive but **shrinking** MACD histograms. The Nov 25 → Dec 3 bounce momentum is fading.
- **No breakout on volume today.** The only high-volume breakdown was VELO's, and its volume was below average.

---

### 5. Plan for Wednesday, Dec 9

**Stance [O]: WAIT through 14:00–15:00 ET (21:00–22:00 Bucharest).** Do not open new positions before the FOMC statement and the first 30 minutes of the press conference. Then act only at the zones below with confirmation. Signals are unchanged from this morning unless noted.

| Ticker | Signal | Entry zone | Confirmation | Stop | T1 / T2 | Change vs. AM |
|---|---|---|---|---|---|---|
| MRVL | 🟡 POTENTIAL BUY | 136–141 | Daily hold >138 + 4H higher low + close >149 | 129.00 | 165.80 / 174.50 | — |
| OUST | 🟡 POTENTIAL BUY | 27.8–28.9 (now 0.2% away) | Daily close holds the shelf + 4H close >30.9 | 26.40 | 34.70 / 40.40 | — |
| RKLB | 🟡 POTENTIAL BUY | 50.0–52.0 (pullback) **or** breakout: daily close >61.5 on ≥1.5× RVOL, buy the retest | Pullback: 4H reversal above 49.25 | 47.40 (pullback) / 57.0 (breakout) [O] | 61.40 / 68.30 | **Upgraded tone [O]:** strongest chart, 20-day SMA reclaimed |
| KTOS | 🟡 POTENTIAL BUY | 27.0–28.5 | Higher low above 26.6 | 25.90 | 33.0 / 36.9 | **[O]** AVAV beat-and-raise may gap it up. Do not chase above the 31.2 20-day SMA; wait for a pullback. |
| LUNR | 🟡 POTENTIAL BUY | 8.60–9.20 | Higher low | 7.85 | 11.65 / 14.60 | — |
| CRDO | 🟡→⚪ **downgraded to HOLD/MONITOR** | 86.5–90 | Double bottom at the 86.48 52-week low, then a close >98 | 84.50 | 117 / 127.5 | **Downgraded [O]:** the Nov 25 low broke on a closing basis |
| ASTS | ⚪ HOLD / MONITOR | 23.5–24.5 | Higher low above 22.5 + reversal candle | 21.80 | 31.40 / 38.20 | — |
| RDW | ⚪ HOLD / MONITOR | 5.80–6.10 | Higher low + 4H reversal | 5.30 | 7.55 / 8.70 | **[O]** AVAV read-through is a modest positive |
| NBIS | ⚪ HOLD / MONITOR | 78–84 | Higher low above 75.6 | 72.50 | 107 / 117 | — |
| MU | ⚪ HOLD / MONITOR (earnings Dec 17) | No pre-earnings trade | — | — | — | — |
| BKSY | 🔴 AVOID | Reassess on a daily close >16.50 on ≥1.2× RVOL | — | <14.60 | 19.15 | **[O]** First volume-backed bounce; one step closer |
| CRWV | 🔴 AVOID | — | Offering settles Dec 9 | — | — | — |
| VELO | 🔴 AVOID | No entry until a multi-week base and a reclaim of 3.80 | — | — | — | New 52-week low |

**Key events, Wed Dec 9** (times ET / Bucharest)
- **[F] FOMC decision, 14:00 / 21:00**, with the SEP and dot plot. Powell's press conference is at **14:30 / 21:30**. A 25 bp hike to 4.00–4.25% is ~95% priced. **[O]** The dots for 2027 and any "last hike" language matter more than the hike itself.
- **[F] CoreWeave's $3.0B unit offering settles** (50M units at $60 with $95 warrants).
- **[F] NVDA's extended 10-Q deadline.** A filing would remove an overhang for SMH. A miss would add listing-compliance risk.
- **[E] Broadcom (AVGO) earnings after the close** (~16:15 ET release, 17:00 ET call), with FQ4 revenue consensus around $34.5B. Verify the date ([FXEmpire](https://fxempire.com/forecasts/article/the-week-ahead-fed-decision-cpi-and-broadcom-test-stock-market-rebound-1650084), [StockHub](https://stockhub.kr/en/insights/macro-weekly-20261207)). It is a direct read-through for MRVL and CRDO.
- **[E] Data:** wholesale trade and existing home sales ([Finviz](https://finviz.com/news/429896/the-week-ahead-fed-meeting-broadcom-earnings)).
- **Next:** November CPI on Thu Dec 10 at 08:30 / 15:30. The CR expires Fri Dec 11, which matters for KTOS, RDW, BKSY and AVAV. OUST's Northland conference is Dec 16. MU reports Dec 17.

**Key index levels [F/O]**
- **SPY:** 735 (200-day SMA) is resistance; 716–719 is support.
- **QQQ:** 657.7 (20-day SMA) is resistance; 633–644 is support.
- **SMH:** 418.7 (today's low) is the near-term line, then 393.9 (the Nov 25 low).
