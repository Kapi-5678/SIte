## 🌙 Post-Market Briefing: Tuesday, December 22, 2026

**Data notes (read first)**
- **Session prices are from Twelve Data (fallback).** Massive refused same-day data on the current plan (`NOT_AUTHORIZED` for `/v1/open-close` and minute bars). Closes are preliminary.
- **Indicators:** Massive daily bars (Sep 2025 → Dec 21) plus today's Twelve Data close. SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9), ATR(14).
- **⚠️ Same-day volume is unreliable in both directions.** RVOL = Twelve Data volume ÷ 20-day Massive average. It is n/a where the feed is clearly partial (QQQ, SMH, RKLB, VELO, AEHR). Treat the rest as rough.
- **After-hours (AH) prices are early:** last refresh 16:41 ET. AH trading runs to 20:00 ET, so later moves are not covered. The feed cannot show AH volume.
- **SEC filings:** I read the EDGAR filing index for all 13 names. SEC.gov refused the documents, so contents are cited only where another source carried them.
- **Morning brief checked:** `reports/2026-12-22-market-intelligence.md` (branch `claude/pensive-clarke-u4fz12`). **Extra candidates: CRDO, PL, AEHR.** Monday's extras KTOS and LUNR are no longer tracked here.
- **Labels:** **[F]** fact (sourced or computed) · **[E]** estimate or unconfirmed · **[O]** opinion. Educational analysis, not personalized advice.

> **⚠️ Correction to Monday's report.** Final Massive volume puts BKSY's Monday RVOL at **1.09, not 2.0**. Its breakout needed more than 1.5×, so the **BKSY "triggered" call was wrong**. RDW was 1.32 (not 1.71). ASTS's surge is confirmed at 3.48×.

---

### 🧭 Three takeaways
1. **[F] Chips led a broad reversal: SMH −4.7%, and all 13 stocks fell.** Congress sent an AI-chip export-control package to the president, and China threatened retaliation ([CNBC](https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html), [The Hill](https://thehill.com/homenews/house/6295726-house-passes-chip-bills-export-controls-china/)). S&P Global also cut Nvidia's credit rating to AA− ([CNBC](https://www.cnbc.com/2026/12/21/stock-market-today-live-updates.html)).
   - I found no report of a signature or veto. This is an open headline risk for MU, MRVL and CRDO.
2. **[F] Prices reached nine of the morning's buy zones, but only OUST gave its stated confirmation.** It held its Dec 17 gap and closed at 29.64. No stop and no target was hit.
   - **MU** gapped below its zone, recovered into it and closed at 773.92. It did **not** hold its 50-DMA (783), so it is not confirmed.
   - **RKLB** (56.25) and **ASTS** (30.13) are in their zones but closed near their lows, also unconfirmed.
3. **[O] Wait for the 08:30 ET data before adding.** November PCE, Q3 GDP and durable goods all land at once. QQQ lost its 50-DMA today, and SPY is still below its 200-DMA.

---

### 1. Session recap [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL (prelim.) | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|---|
| SPY | 728.68 | −0.38% | 729.06 | 724.55 | 92% | 1.97 (suspect) | 728.78 (0.0%) | 16:34 |
| QQQ | 669.21 | −1.30% | 670.24 | 663.36 | 85% | n/a | 670.11 (+0.1%) | 16:40 |
| SMH | 443.97 | **−4.71%** | 445.25 | 437.60 | 83% | n/a | no AH print | — |
| RKLB | 56.25 | **−7.97%** | 60.53 | 56.07 | 4% | n/a | 56.48 (+0.4%) | 16:32 |
| BKSY | 18.84 | −4.85% | 20.25 | 18.79 | 3% | 0.68 | no AH print | — |
| RDW | 6.38 | −6.45% | 6.74 | 6.22 | 31% | 1.49 | no AH print | — |
| ASTS | 30.13 | **−8.22%** | 32.95 | 29.76 | 12% | 0.96 | no AH print | — |
| MRVL | 161.49 | **−7.67%** | 164.65 | 157.47 | 56% | 1.23 | no AH print | — |
| MU | 773.92 | −3.26% | 777.40 | 747.85 | 88% | 1.17 | 775.01 (+0.1%) | 16:35 |
| VELO | 2.63 | −1.87% | 2.73 | 2.40 | 70% | n/a | no AH print | — |
| NBIS | 93.07 | −6.34% | 96.74 | 91.68 | 27% | 0.51 | 93.96 (+1.0%) | 16:29 |
| CRWV | 52.29 | −4.68% | 53.69 | 51.05 | 47% | 0.52 | 52.42 (+0.2%) | 16:39 |
| OUST | 29.64 | −3.61% | 30.05 | 28.46 | 74% | 0.96 | no AH print | — |
| CRDO (extra) | 93.36 | **−7.41%** | 94.79 | 91.61 | 55% | 0.57 | 93.74 (+0.4%) | 16:28 |
| PL (extra) | 13.05 | **−7.71%** | 13.93 | 12.98 | 7% | 0.70 | no AH print | — |
| AEHR (extra) | 52.06 | **−9.96%** | 53.77 | 51.43 | 27% | n/a | no AH print | — |

**Market context**
- **Indexes [F]:** S&P 500 7,318.07 (−0.42%), Nasdaq 24,745.98 (−1.08%), Dow 49,781.23 (−0.04%). The four-day winning streak ended ([CNBC](https://www.cnbc.com/2026/12/21/stock-market-today-live-updates.html)).
- **Consumer confidence [F]:** 92.2 in December, down from 102.4. Expectations were about 101.5–103.3, depending on the source ([Conference Board](https://www.prnewswire.com/news-releases/us-consumer-confidence-retreated-in-december-302973651.html)).
- **Rates [F]:** the 10-year yield stayed just above 5%. A quarter-point Fed hike in January is widely expected (CNBC).
- **[O]** The indexes, MU and OUST closed well off their lows. Space names did not: RKLB, BKSY, PL and ASTS all finished in the bottom 12% of their ranges.

**The export package in brief**
- It passed the House 331–0 and the Senate by unanimous consent. It is not a blanket ban on chip sales to China ([SCMP](https://www.scmp.com/news/china/diplomacy/article/3378908/us-congress-passes-sweeping-chip-export-controls-targeting-china-pending-trumps-signature)).
- It would deny licenses for top-tier AI chips to China, cap shipments of a broader tier, and push allies to match US equipment controls. The White House has not said whether the president will sign **[E, single source]** ([TechTimes](https://www.techtimes.com/articles/332842/20261222/chip-export-bill-passed-331-0-can-die-unsigned-if-donald-trump-gets-it-after-tuesday.htm)).
- **[E]** If the bill was formally presented today, the decision deadline is about Jan 2 (same source).

---

### 2. This morning's setups vs. the tape [F]

"Triggered" means price traded in the zone and any confirmation the brief stated was met. Where the brief stated none, a zone fill counts, and I mark it **zone only**.

| Ticker | Morning setup | What happened | Status |
|---|---|---|---|
| **OUST** | 28.80–29.50, Dec 17 gap holds + 4H bullish candle; stop 26.90; T1 34.50 / T2 38 | Low 28.46. Gap (26.98–27.50) held. First 4H candle rose from 29.02 to 29.69 with a long lower wick. Closed 29.64 | **TRIGGERED** |
| **MRVL** | 160–165; stop 151; T1 177 / T2 195 | Opened 164.50, low 157.47, closed 161.49 | **TRIGGERED, zone only** |
| **CRDO** | 92–97; stop 83; T1 128 / T2 150 | Opened 94.21, low 91.61, closed 93.36 | **TRIGGERED, zone only** |
| **CRWV** | 50–52.50; stop 46.50; T1 58 / T2 64 | Low 51.05, closed 52.29, just above the 50-DMA (52.03) | **TRIGGERED, zone only** |
| **PL** | 12.80–13.30; stop 11.90; T1 16.20 / T2 18.80 | Low 12.98, closed 13.05 at the lows | **TRIGGERED, zone only** |
| **AEHR** | 52–55; stop 47.50; T1 66 / T2 76 | Opened 53.49, low 51.43, closed 52.06, below the 50-DMA (54.44) | **TRIGGERED, zone only** (weak) |
| **MU** | 765–790, 4H reversal that holds the 50-DMA + 1H RSI turning up from <40; stop 730; T1 877 / T2 950 | Opened 758, low 747.85, closed 773.92. High of 777.40 never reached the 50-DMA. 1H RSI bottomed near 40 | **Not triggered.** Zone reached, confirmation failed |
| **RKLB** | 55.50–57.50, 4H reversal above the 50-DMA + 1H RSI <45 turning up; stop 52.50; T1 65 / T2 72 | Low 56.07, closed 56.25. Both 4H candles were red. 50-DMA (55.43) intact | **Not triggered.** In zone, waiting for a reversal |
| **ASTS** | 29.50–31.00, gap holds >28.1 + 1H higher low + VWAP reclaim; stop 27.30; T1 35.50 / T2 40 | Low 29.76, closed 30.13, below VWAP (~30.65), with a new low at 15:15 ET | **Not triggered.** In zone, unconfirmed |
| **BKSY** | 18.20–18.60; stop 16.80; T1 21.30 / T2 24.50 | Low 18.79 | **Not triggered.** Missed by 0.19 |
| **RDW** | Close >7.56 on >1.5× | High 6.74 | **Not triggered** |
| **NBIS** | No trade; reassess if 93–95 holds *and* price closes >107 | Closed 93.07 after trading at 91.68 | **No setup.** Support is failing |
| **VELO** | No trade | Low 2.40, just above the 2.35 52-week low | **No setup** |

**Stops hit: none. Targets hit: none. Price invalidations: none.** Monday evening's MU stop (735) and CRWV stop (47) also held.

---

### 3. Earnings, filings and news

**Earnings:** none from the watchlist today.

| Ticker | Item |
|---|---|
| **MRVL** | **[F]** Filed the final merger prospectus (424B3) for the Lumentum deal after the close. **Both shareholder votes are set for Feb 9, 2027.** The ratio is fixed at 4.5 MRVL shares per LITE share, and Lumentum holders would own about 33% of the combined company ([424B3](https://investor.marvell.com/sec-filings/all-sec-filings/content/0001104659-26-140110/tm2630233-11_424b3.htm); I read only the first part of the 378 pages). This is merger paper, not a new cash offering. **[F]** Monday's Form 4: the CFO sold 1,525 shares at $173.66 on Dec 18, which is small ([Form 4](https://investor.marvell.com/sec-filings/all-sec-filings/content/0001628280-26-080638/wk-form4_1797884748.html)). |
| **MU** | **[F]** Fell on the export bill. Micron doesn't make AI chips, but fewer AI servers in China could mean less memory demand ([Motley Fool](https://www.fool.com/investing/2026/12/22/why-micron-stock-dropped-on-tuesday/)). No new filings. |
| **CRWV** | **[F]** A Form 144 (notice of a proposed insider sale) was filed after the close, contents not read ([link](https://www.sec.gov/Archives/edgar/data/1769628/000195004726012601/xsl144X01/primary_doc.xml)). |
| **CRWV, NBIS** | **[E]** One analysis says the Nvidia rating cut tightens financing risk for AI-cloud companies that borrow against GPUs ([Investing.com](https://investing.com/news/stock-market-news/nvidias-credit-downgrade-tightens-financing-risks-for-neoclouds-analysis-93CH-5100923)). No NBIS filings. |
| **RKLB** | No company-specific news. Coverage ties the drop to the chip selloff spreading to speculative names ([24/7 Wall St](https://247wallst.com/investing/2026/12/22/rocket-lab-is-down-8-today-and-19-this-year-as-space-stocks-slide-what-will-it-take-to-get-rklb-stock-back-to-70/)). |
| **ASTS** | No new company news. The drop is described as profit-taking after Monday's carrier deal ([24/7 Wall St](https://247wallst.com/investing/2026/12/22/ast-spacemobile-is-down-7-today-and-58-this-year-despite-a-big-three-wireless-carrier-win-can-asts-hit-53-by-2028/)). **[E] The Dec 30 BlueBird 14–16 launch looks doubtful:** AST has not confirmed it, one tracker cites early 2027 ([OrbitAlpha](https://www.orbitalpha.cloud/launches/ast-spacemobile-bluebirds-14-16-launch)), and another lists Mar 31, 2027 ([Space Launch Schedule](https://www.spacelaunchschedule.com/launch/falcon-9-block-5-bluebird-14-16-block-2-9-11/)). |
| **CRDO** | No company-specific cause found. It fell with the chip sector ([Seeking Alpha](https://seekingalpha.com/news/4685781-credo-technology-group-retreats-7-alongside-chip-sector-weakness)). |
| **PL** | No material news today. Last week's Navy contract is only seven figures ([24/7 Wall St](https://247wallst.com/investing/2026/12/21/planet-labs-fell-from-28-to-13-in-6-months-why-a-navy-win-makes-it-a-buy-now)). Two Form 4s were filed Monday, contents not read. |
| **AEHR** | No material news today. **[F] Update to the morning brief:** on Nov 2, FY27 revenue guidance was raised to **$150M** from $130–150M ([8-K exhibit](https://www.sec.gov/Archives/edgar/data/0001040470/000165495426009385/aehr_ex991.htm)). **[E]** Next earnings are unconfirmed. Estimates run from Jan 6 to early February. |
| **BKSY, RDW, VELO, OUST** | No material news. No new filings today. |

The EDGAR index showed no new 8-K, S-3 or ATM filing dated today for any of the 13 names, as of about 16:39 ET.

---

### 4. Technical update [F computed; "Read" is O]

✅ = close above the average, ❌ = below.

| Ticker | Close | 20 | 50 | 100 | 200 | RSI | MACD hist (prev) | ATR % | Read |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 728.68 | 720.49 ✅ | 740.07 ❌ | 754.13 ❌ | 736.43 ❌ | 51.8 | +3.05 (2.38) | 1.7 | Second close capped below the 200-DMA |
| QQQ | 669.21 | 652.73 ✅ | 675.13 ❌ | 700.41 ❌ | 687.84 ❌ | 53.0 | +5.40 (5.43) | 2.5 | **Lost the 50-DMA** after one day above |
| SMH | 443.97 | 439.95 ✅ | 482.05 ❌ | 530.65 ❌ | 528.81 ❌ | 47.6 | +6.72 (7.86) | 5.3 | Sitting on the 20-DMA |
| RKLB | 56.25 | 55.75 ✅ | 55.43 ✅ | 62.99 ❌ | 76.08 ❌ | 49.5 | +0.40 (0.63) | 8.0 | On top of the 20/50-DMA cluster |
| BKSY | 18.84 | 16.94 ✅ | 18.39 ✅ | 21.22 ❌ | 26.46 ❌ | 54.4 | +0.43 (0.37) | 8.3 | Fell back below 19.15 |
| RDW | 6.38 | 6.53 ❌ | 7.36 ❌ | 9.32 ❌ | 10.53 ❌ | 45.5 | +0.07 (0.07) | 8.9 | **Lost the 20-DMA** |
| ASTS | 30.13 | 26.97 ✅ | 32.52 ❌ | 47.61 ❌ | 65.10 ❌ | 52.5 | +1.15 (1.06) | 10.2 | Failed at the 50-DMA; back below 31.4 |
| MRVL | 161.49 | 152.72 ✅ | 175.55 ❌ | 206.80 ❌ | 196.13 ❌ | 50.1 | +4.64 (5.68) | 7.7 | Gap down from the 50-DMA; Dec 17 gap filled |
| MU | 773.92 | 729.07 ✅ | 782.96 ❌ | 881.23 ❌ | 806.49 ❌ | 51.4 | +15.13 (19.10) | 7.9 | **Lost the 50-DMA**, but buyers showed at 748 |
| VELO | 2.63 | 3.02 ❌ | 4.60 ❌ | 8.19 ❌ | 11.75 ❌ | 35.4 | +0.11 (0.10) | 16.2 | Downtrend |
| NBIS | 93.07 | 95.24 ❌ | 125.40 ❌ | 175.11 ❌ | 179.70 ❌ | 43.6 | +3.24 (3.75) | 11.8 | **Lost the 20-DMA**; Dec 17 gap filled |
| CRWV | 52.29 | 47.35 ✅ | 52.03 ✅ | 70.32 ❌ | 83.67 ❌ | 53.2 | +1.64 (1.70) | 9.8 | 50-DMA held by 0.26 |
| OUST | 29.64 | 29.07 ✅ | 30.50 ❌ | 35.09 ❌ | 34.08 ❌ | 49.8 | +0.31 (0.28) | 8.6 | Lost the 50-DMA; 20-DMA held |
| CRDO | 93.36 | 100.74 ❌ | 128.58 ❌ | 169.16 ❌ | 179.22 ❌ | 41.5 | +2.40 (2.69) | 11.4 | Moving away from the 20-DMA; Dec 17 gap filled |
| PL | 13.05 | 11.88 ✅ | 12.74 ✅ | 16.09 ❌ | 24.48 ❌ | 54.4 | +0.32 (0.35) | 7.6 | Pullback toward the 50-DMA |
| AEHR | 52.06 | 48.59 ✅ | 54.44 ❌ | 76.21 ❌ | 77.92 ❌ | 50.4 | +1.74 (2.00) | 10.6 | **Lost the 50-DMA** |

**Breakouts on volume:** none. **Breakdowns:** several moving averages were lost, but no major swing low broke. Volume can't be confirmed until final data arrives.

**Levels that changed**
- **MU:** 783 turns into resistance, then 806 (200-DMA). New support is 747.85.
- **MRVL:** resistance drops to 164.6–170.3, today's gap. Support is 157.5, then 151.7.
- **ASTS:** resistance is 31.8–33. Gap support is 28.1.
- **RKLB:** 55.2–55.8 is the line to hold.
- **NBIS:** 95 turns into resistance. Support is 91.7, then about 85.
- **CRDO:** resistance is 96.9–100.7. Support is 91.6, then 83.5.
- **OUST:** 28.46 is a new higher low. 30.5–31.6 is the lid.

---

### 5. Plan for Wednesday, December 23 [O]

R/R is measured from the middle of the zone. For all names, **let the 08:30 ET data and the first 30–60 minutes pass before acting.**

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | R/R | Note |
|---|---|---|---|---|---|---|
| **OUST** | **HOLD if filled / POTENTIAL BUY** | 28.8–29.6 while 28.46 holds | 26.9 | 34.5 / 38 | 2.3 / 3.8 | Best-behaved chart today. Needs a close >30.5 |
| **MU** | **POTENTIAL BUY, needs confirmation** | 755–775 with a higher low above 748, **or** a close >783 | 730 | 877 / 950 | 3.2 / 5.3 | R/R is for the dip. 783–806 is the first hurdle. Bill headlines can gap it |
| **RKLB** | **POTENTIAL BUY, needs confirmation** | 55.4–57.0 after a 4H reversal candle | 52.5 | 63 / 70 | 1.8 / 3.7 | A close below 55.2 weakens the setup |
| **MRVL** | **HOLD if filled** | 157.5–162 | 151 | 175 / 195 | 1.7 / 4.0 | T1 cut from 177 to just under the 50-DMA. Directly exposed to chip headlines |
| **CRDO** | **HOLD if filled; don't add** | 92–95 | 83 | 128 / 150 | 3.3 / 5.4 | The R/R flatters it: 100.7 and 107.8 come first. Wide stop, small size |
| **CRWV** | **HOLD if filled** (high risk) | 50–52 | 46.5 | 58 / 64 | 1.6 / 2.9 | Financing worries plus an insider sale notice |
| **PL** | **HOLD if filled / BUY ON REVERSAL** | 12.7–13.1 | 11.9 | 16.1 / 18.8 | 3.2 / 5.9 | Closed at its low, so wait for buyers. 14.2 is the first hurdle |
| **ASTS** | **WAIT** | 28.5–30.2, then a reclaim of ~30.7 | 26.9 | 35 / 40 | 2.3 / 4.3 | Don't count on a Dec 30 launch |
| **BKSY** | **WAIT FOR RETEST** | 18.2–18.6 | 16.8 | 21.3 / 24.5 | 1.8 / 3.8 | The 50-DMA is at 18.39 |
| **AEHR** | **WAIT / HOLD if filled** | 50–52.5 | 47.5 | 58 / 66 | 1.8 / 3.9 | Must retake 54.4. Earnings could come as early as Jan 6 (est.) |
| **RDW** | MONITOR | 5.90–6.15, or close >7.56 on >1.5× | 5.35 | 7.35 / 8.40 | 2.0 / 3.5 | R/R is for the dip |
| **NBIS** | **AVOID for now** | None. Reassess on a close >107 | — | — | — | Downgrades plus lost support |
| **VELO** | AVOID | — | — | — | — | Below 2.35 there is no chart support |

**Best two ideas:** OUST, already confirmed, and MU, if it retakes 783 or holds 748 after the data.

**Correlation warning:** MU, MRVL, CRDO, CRWV and AEHR are largely one AI-hardware trade. Filling all of today's zones would stack the same risk, so cap the combined size.

**Key events Wednesday (ET)**
- **08:30:** November PCE, final Q3 GDP, November durable goods ([Macro Bullseye calendar](https://macrobullseye.com/calendar/2026/12/23/)).
  - **[E]** Consensus: core PCE +0.2% m/m and about 3.2–3.3% y/y, GDP 4.3%, durable goods about −0.5% ([Trading Economics](https://tradingeconomics.com/calendar), [heygotrade](https://www.heygotrade.com/en/news/weekly-economic-outlook-2026-12-21/)). Sources differ slightly.
- **10:00:** November new home sales. **13:00:** 5-year TIPS auction.
- **Earnings:** none from the watchlist.
- **Fed speakers:** none on the Fed Board's December calendar when checked Monday ([Federal Reserve](https://www.federalreserve.gov/newsevents/2026-december.htm)). It does not cover regional Fed presidents.
- **Any time:** a signature or veto on the chip bill, or a Chinese retaliation announcement.
- **Later this week:** jobless claims at 08:30 Thursday, with stocks closing at 13:00. Markets are closed Friday.

**Market posture [O]: defensive, half-size or less.**
- **Better:** QQQ back above 675 and SPY above 736–740.
- **Worse:** SPY below 714.7 (Friday's low) or SMH below 437.6 (today's low). Either would suggest the rebound is failing.

---
*Sources: Twelve Data; Massive (daily aggregates, news); SEC EDGAR filing index; and the outlets linked above. Recheck prices against live quotes before trading. Not investment advice.*
