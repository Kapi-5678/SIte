## 🌙 Post-Market Briefing: Wednesday, December 2, 2026

> **Sources and timing.**
> - **Today's prices:** **api.twelvedata.com** `/quote?prepost=true`, pulled at about 16:35–16:40 ET. Massive again returned `NOT_AUTHORIZED` ("today's data before end of day") for `/v1/open-close` and today's minute bars, so Twelve Data is the fallback for today's bar, as the routine allows.
> - **Price history:** Massive daily aggregates, Sep 2025 → Dec 1 (consolidated), plus today's Twelve Data bar. SMA 20/50/100/200, Wilder RSI(14), MACD(12,26,9) and ATR(14) are computed from those raw candles.
> - **Filings:** SEC EDGAR submissions API, checked at about 16:40 ET. This covers acceptances through about 16:30 ET (the latest was the MRVL 425 at 16:30 ET). Later filings are not covered.
> - **News:** Massive `/v2/reference/news` plus web sources, linked inline.
> - **Labels:** **[F]** fact from market data, a filing or a reputable outlet · **[E]** estimate or unverified · **[O]** my opinion or analysis. Not investment advice.
> - **Morning brief graded:** `2026-12-02-market-intelligence.md`. The 3 extra candidates are **CRDO, KTOS and LUNR**.

---

### TL;DR

1. **[F] The 3-day AI rebound stalled, and semis lost their 20-day SMA.**
   - SMH fell **−2.6% to 455.04**, below its 20-day SMA (461.62). QQQ fell −0.6%, and SPY was flat at 738.85, still above its 20-day and 200-day SMAs.
   - The trigger was a reported **DOJ subpoena to Nvidia over chip smuggling to China** (Reuters, citing Bloomberg). Treasury yields rose before the Dec 9 FOMC.
   - **MU spiked to 759.72 in the first 30 minutes, then faded to close at 719.51 (−1.6%), near the low of the day.** [O] That is a failed-breakout candle, so wait for the 20-day SMA (~707) rather than chasing.
2. **[F] MRVL absorbed its earnings gap.**
   - It opened at 144.61 (low 144.00) and closed **153.92 (+0.2%)** on about **2.8× volume [E]**.
   - CRDO did the same: it fell to 105.13 and recovered to 113.13 (−3.3%).
   - [O] Buyers stepped in on both "beat but sold" prints. That is the most constructive signal of the day. The morning's MRVL zone at 131–137 was never reached.
3. **[F] Not one setup from this morning triggered, and nothing was invalidated.**
   - **BKSY fell −3.7% on Investor Day and closed at its low (17.95)**, about 2% above its 17.00–17.60 entry zone. It is the closest name to an entry tomorrow.
   - **RKLB:** The CFO sold 140,157 shares on Dec 1 under a 10b5-1 plan (Form 4).
   - **NBIS:** Jane Street filed a 13G for a 5.8% stake.

---

### 1. Session recap: Wed Dec 2 [F]

**How to read the table:**
- **RVol** is today's volume ÷ the 20-day average from Massive's consolidated data. "n/a" means Twelve Data's volume figure was clearly not consolidated (well under 5% of normal).
- **MU's volume (122M, 3.2×) is flagged [E].** Its 30-minute bars contain several isolated 19–27M-share prints that look like data artifacts. Excluding them, RVol is about 0.7×.
- **After-hours** is the last extended-hours print, converted to ET. A timestamp of 15:59 means no after-hours trade was reported.

| Ticker | Close | % chg | RVol | High | Low | After-hours (ET) |
|---|---|---|---|---|---|---|
| RKLB | 58.54 | +0.60% | n/a | 59.62 | 56.93 | 58.05 (−0.8%) @ 16:02 |
| **BKSY** | **17.95** | **−3.70%** | 0.92 | 19.15 | 17.95 | none (17.95 @ 15:59) |
| RDW | 7.09 | +0.42% | 1.36 | 7.17 | 6.86 | none (7.09 @ 15:59) |
| ASTS | 30.12 | +1.93% | 0.51 | 30.49 | 28.49 | 29.94 (−0.6%) @ 16:24 |
| **MRVL** | **153.92** | **+0.16%** | **2.81 [E]** | 155.19 | **144.00** | 153.39 (−0.3%) @ 16:11 |
| **MU** | **719.51** | **−1.65%** | 3.20 (unreliable, see above) | **759.72** | 712.92 | 718.23 (−0.2%) @ 16:36 |
| VELO | 3.73 | −1.84% | n/a | 3.77 | 3.58 | none (3.73 @ 15:59) |
| NBIS | 102.30 | −1.29% | 0.57 | 105.30 | 98.43 | 101.81 (−0.5%) @ 16:24 |
| CRWV | 52.09 | +2.08% | 0.58 | 53.90 | 49.01 | 51.81 (−0.5%) @ 16:35 |
| OUST | 33.275 | +0.71% | 0.62 | 34.31 | 31.96 | none (33.275 @ 15:59) |
| **CRDO** | **113.13** | **−3.32%** | **2.04** | 115.13 | **105.13** | 111.96 (−1.0%) @ 16:27 |
| KTOS | 31.32 | +0.74% | 0.43 | 31.59 | 30.60 | none (31.32 @ 15:59) |
| LUNR | 11.25 | −1.49% | n/a | 11.62 | 11.02 | none (11.25 @ 15:59) |
| **SPY** | 738.85 | −0.03% | 1.80 [E] | 741.32 | 736.75 | 738.11 (−0.1%) @ 16:31 |
| **QQQ** | 666.18 | −0.57% | n/a | 669.53 | 662.04 | 665.29 (−0.1%) @ 16:37 |
| **SMH** | **455.04** | **−2.59%** | n/a | 462.27 | 449.47 | none reported |

**Tape read:**
- **[F]** The Dow rose about 0.6% to about 51,257. The S&P 500 was flat at about 7,401, and the Nasdaq fell about 0.5% to about 24,689 ([Proactive Investors](https://www.proactiveinvestors.com/companies/news/1102788/markets-live-dow-up-nasdaq-down-as-ai-stocks-slide-1102788.html), [TradingNews](https://www.tradingnews.com/news/stock-market-today-sp-500-spx-stalls-at-7390-nasdaq-ixic-slips-dow-dji-rips-as-nvda-sinks-7600-usd-target)). Healthcare, utilities and financials led; Nvidia fell about 3–4%. **[E]** These index levels come from secondary sources.
- **[F]** Federal prosecutors **subpoenaed Nvidia** for help tracing advanced chips that may have reached China (Reuters, citing Bloomberg). Memory stocks fell in sympathy: SanDisk about −5% and Seagate about −3% early ([24/7 Wall St](https://247wallst.com/investing/2026/12/02/sandisk-falls-5-micron-dips-2-as-dojs-nvidia-subpoena-in-china-smuggling-probes-hits-ai-chip-stocks-seagate-slides-3/), [Yahoo](https://finance.yahoo.com/technology/ai/articles/sandisk-falls-5-micron-dips-141156401.html)).
- **[E]** **ADP November private payrolls came in at +76k** against a consensus of about 75–80k; October was revised to 67k. Yields rose on talk of a larger Fed hike next week ([IBTimes](https://www.ibtimes.com/stocks-mixed-nvidia-fed-rate-hike-expectations-3810449), [HL](https://www.hl.co.uk/shares/stock-market-news/market-reports/us-close-stocks-finish-firmer-despite-biggest-adp-payrolls-decline-since-2023)). Sources disagree on the details, so verify against ADP's release.
- **[O]** This was a rotation day, not a risk-off day: SPY was flat while SMH fell 2.6%. The space names held their gains (RKLB, ASTS, RDW green; KTOS green). The AI-semis complex gave back part of the 3-day squeeze.

---

### 2. This morning's setups: graded

| Ticker | Morning plan | What happened today [F] | Status |
|---|---|---|---|
| **RKLB** | Zone **52.50–54.50**. Stop 49.00. T1 64.50 | Low **56.93**, high 59.62 (tagged the 50-day SMA at 59.35). Closed 58.54 | ❌ Not triggered |
| **BKSY** | Pullback **17.00–17.60** with a 4H higher low above 16.80. Alternative: close above 20.10 on RVol above 1.3 | High 19.15, **low 17.95 = close**. Investor Day sell-the-event | ❌ Not triggered. The zone is **~2% below the close** |
| **RDW** | Breakout: daily close above **7.25** on RVol above 1.3 | RVol 1.36, but **close 7.09** (high 7.17) | ❌ Not triggered (volume condition met, price was not) |
| **ASTS** | Zone **26.00–27.00**. Stop 24.40 | Low 28.49. Closed 30.12, above the 20-day SMA | ❌ Not triggered |
| **MRVL** | Conditional **131–137**, only on a hammer or engulfing candle with RVol above 1.2. Stop 117 | Gapped to 144.61, **low 144.00**, closed 153.92 (a hammer-type reversal on about 2.8× volume [E]) | ❌ Not triggered. The zone was never reached, but the reversal pattern appeared **higher** |
| **MU** | Pullback **680–705** with a 4H higher low. Stop 620. T1 780 | Low **712.92**. Spiked to 759.72, then closed 719.51 | ❌ Not triggered. Closed 7.9 above the top of the zone |
| **VELO** | No trade. Revisit on a close above 4.25 | Closed 3.73 | — No setup |
| **NBIS** | Conditional **88–92**. Stop 79 | Low 98.43 | ❌ Not triggered |
| **CRWV** | No trade before the Dec 11/21 index decision | High 53.90, closed 52.09 | — No setup |
| **OUST** | Zone **29.00–30.50**. Stop 26.80 | Low 31.96. High 34.31 (above the 50-day SMA intraday), closed 33.275 | ❌ Not triggered |
| **CRDO** | Zone **94–100**, holding 93 with a 4H reversal. Stop 86 | Low **105.13**. Closed 113.13 | ❌ Not triggered. The 93 support was never tested |
| **KTOS** | **28.50–30.00**, or a close above 32.70 | Low 30.60, close 31.32 | ❌ Not triggered |
| **LUNR** | **10.00–10.60**. Stop 9.30 | Low 11.02 | ❌ Not triggered |

**Invalidations:** **None.** No stop was touched, and no invalidation close occurred.
- **[O]** BKSY is the only name that moved toward its zone. MU and MRVL both tested lower intraday but stayed above their zones.

---

### 3. Earnings, filings and material news (today, including after-hours)

**Earnings:** None from the watchlist today. **[F]** CRDO filed its **10-Q** for the quarter ended Oct 31 ([EDGAR](https://www.sec.gov/Archives/edgar/data/1807794/000162828026076748/crdo-20261031.htm)). That completes the Dec 1 earnings package; nothing new beyond the 8-K. MRVL and CRDO call takeaways: [Zacks MRVL](https://www.zacks.com/stock/news/3038632/mrvl-q3-earnings-call-lifts-outlook-as-ai-network-demand-rises), [Zacks CRDO](https://www.zacks.com/stock/news/3038633/credo-q2-earnings-call-points-to-faster-growth-as-optics-ramp).

**SEC EDGAR [F]:**
- **RKLB: Form 4, filed Dec 2.** CFO **Adam Spice** exercised **140,157 options at $1.09** on Dec 1 and sold all **140,157 shares at a weighted average of about $55.39–58.22** (about $8M). The sales were **under a 10b5-1 plan**. He still holds 846,628 shares directly plus 550,000 through a trust ([Form 4](https://www.sec.gov/Archives/edgar/data/1819994/000200101126000160/xslF345X06/edgardoc.xml), [Form 144](https://www.sec.gov/Archives/edgar/data/1819994/000195004726011742/xsl144X01/primary_doc.xml)).
  - **[O]** This was a pre-planned exercise-and-sell of very low-strike options. He retains about 1.4M shares. Mild optics, low signal.
- **NBIS: Schedule 13G, filed Dec 2.** **Jane Street Group** reports **14.95M Class A shares (5.8%)**, with shared voting and dispositive power, as of the Nov 25 event date ([13G](https://www.sec.gov/Archives/edgar/data/1513845/000159588826000174/xslSCHEDULE_13G_X02/primary_doc.xml)).
  - **[O]** This is a market-maker or arbitrage holding, likely hedged (options and converts), not a fundamental stake. Neutral.
- **CRWV: Form 144**, filed Dec 1 after the last report's cutoff. Officer **Nitin Agrawal** plans to sell **5,221 shares (~$250K)** ([Form 144](https://www.sec.gov/Archives/edgar/data/1769628/000195004726011717/xsl144X01/primary_doc.xml)). **[O]** Immaterial.
- **MRVL: 425, filed Dec 2.** This is the earnings-call transcript, filed as Lumentum-deal communication ([425](https://www.sec.gov/Archives/edgar/data/1835632/000110465926133817/tm2630233d7_425.htm)). No new information.
- **No 8-K, Form 4, S-3/ATM or 424B filed today** by BKSY, RDW, ASTS, MU, VELO, OUST, KTOS or LUNR (as of ~16:40 ET).

**News by ticker:**
- **BKSY [F]:** Held its **2026 Investor Day** in NYC at 8:30 AM ET ([Business Wire via FinancialContent](https://www.financialcontent.com/article/bizwire-2026-12-2-blacksky-hosts-2026-investor-day)). The release itself contains **no numeric long-term targets**; management said it would present a "long-term financial framework" in the webcast slides on [ir.blacksky.com](https://ir.blacksky.com).
  - **[E]** I could not verify what targets were shown.
  - **[O]** The −3.7% close at the session low reads as sell-the-event, but volume was not heavy (0.92×).
- **MU [F]:** Fell with memory peers on the Nvidia/DOJ headline ([24/7 Wall St](https://247wallst.com/investing/2026/12/02/sandisk-falls-5-micron-dips-2-as-dojs-nvidia-subpoena-in-china-smuggling-probes-hits-ai-chip-stocks-seagate-slides-3/)). There was no company release. Commentary only: [Motley Fool, "memory shortage into 2028" (CEO remarks)](https://www.fool.com/investing/2026/12/02/micron-ceo-memory-supply-shortage-to-last-into-2028/). The FQ1 report is on **Dec 17**.
- **MRVL [F]:** Post-earnings commentary only ([Zacks](https://www.zacks.com/stock/news/3038686/mrvl-q3-earnings-beat-on-data-center-strength-outlook-raised), [Motley Fool](https://www.fool.com/investing/2026/12/02/marvell-s-stock-price-falls-but-its-competitive-edge-may-be-growing/)). No new company news.
- **RDW [F]:** Commentary only. The [Motley Fool](https://www.fool.com/investing/2026/12/02/redwire-just-won-a-nasa-contract-to-power-a-moon-base-the-stock-trades-near-usd7/) article refers to the **~$40M NASA Moon Base power contract announced Nov 10** ([Finviz](https://finviz.com/news/419879/redwire-selected-for-40-million-contract-to-demonstrate-power-generation-for-nasa-moon-base-program-leveraging-its-innovative-roll-out-solar-array-technology)), which is not new.
- **CRWV [F]:** Zacks commentary on its Qureight (healthcare AI) deal ([Zacks](https://www.zacks.com/stock/news/3038381/can-qureight-deal-boost-crwv-s-position-in-the-ai-healthcare-market)). Nothing new from the company.
- **RKLB:** Commentary only, apart from the Form 4 above.
- **ASTS, VELO, NBIS (apart from the 13G), OUST, KTOS, LUNR:** **No material news.**

---

### 4. Technical update (daily close vs. moving averages) [F: computed from candles]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (prev → now) | ATR % | Change today |
|---|---|---|---|---|---|---|---|---|---|
| RKLB | 58.54 | 54.56 ✅ | 59.35 ❌ | 64.46 ❌ | 77.07 ❌ | 54.2 | +0.40 → +0.78 | 8.1% | **Rejected at the 50-day SMA** (high 59.62); higher close |
| BKSY | 17.95 | 19.96 ❌ | 19.82 ❌ | 22.04 ❌ | 26.80 ❌ | 45.1 | −0.31 → −0.25 | 10.4% | **Rejected below the 19.8–20.0 cluster.** Closed at the low |
| RDW | 7.09 | 6.99 ✅ | 8.49 ❌ | 9.63 ❌ | 10.69 ❌ | 47.4 | +0.07 → +0.12 | 8.7% | Holding just above the 20-day SMA on 1.36× volume |
| ASTS | 30.12 | 29.67 ✅ | 41.41 ❌ | 52.18 ❌ | 69.35 ❌ | 44.8 | +0.77 → +0.98 | 10.0% | **First close above the 20-day SMA**, but on 0.51× volume |
| MRVL | 153.92 | 146.71 ✅ | 206.78 ❌ | 212.03 ❌ | 190.79 ❌ | 45.3 | +3.61 → +4.46 | 9.0% | **Post-earnings hammer**, defended 144. Above the 20-day SMA |
| MU | 719.51 | 706.84 ✅ | 868.58 ❌ | 900.16 ❌ | 782.24 ❌ | 47.1 | +7.11 → +10.68 | 9.2% | **Failed spike** (759.7) and closed near the low. Still above the 20-day SMA |
| VELO | 3.73 | 4.13 ❌ | 6.64 ❌ | 9.24 ❌ | 12.31 ❌ | 38.4 | +0.14 → +0.17 | 12.0% | Below everything |
| NBIS | 102.30 | 111.26 ❌ | 163.73 ❌ | 188.23 ❌ | 179.83 ❌ | 41.3 | +1.52 → +2.46 | 14.7% | Inside range; the 20-day SMA is 9% above |
| CRWV | 52.09 | 48.37 ✅ | 62.95 ❌ | 74.01 ❌ | 86.35 ❌ | 49.7 | +1.06 → +1.40 | 12.3% | Poked above 52.90 intraday (53.90) but **did not close above** it |
| OUST | 33.275 | 31.48 ✅ | 33.93 ❌ | 36.16 ❌ | 33.43 ❌ | 54.0 | +0.15 → +0.44 | 9.8% | Rejected at the 50-day SMA (high 34.31). Sits just under the 200-day |
| CRDO | 113.13 | 121.59 ❌ | 159.71 ❌ | 185.54 ❌ | 180.71 ❌ | 41.7 | +1.58 → +1.65 | 12.2% | **Gap-down recovery** (low 105.13) on 2.0× volume |
| KTOS | 31.32 | 32.14 ❌ | 37.89 ❌ | 44.83 ❌ | 56.29 ❌ | 41.6 | +0.21 → +0.35 | 6.0% | Quiet; still under the 20-day SMA |
| LUNR | 11.25 | 10.70 ✅ | 11.84 ❌ | 13.49 ❌ | 18.87 ❌ | 51.9 | +0.12 → +0.17 | 11.2% | Holding above the 20-day SMA |
| **SPY** | 738.85 | 735.71 ✅ | 755.25 ❌ | 757.92 ❌ | 734.17 ✅ | 49.5 | +1.12 → +1.97 | 2.1% | Holding above the 20-day and 200-day SMAs |
| **QQQ** | 666.18 | 660.39 ✅ | 701.41 ❌ | 706.20 ❌ | 684.64 ❌ | 48.5 | +2.65 → +3.63 | 3.2% | Above the 20-day SMA; the 200-day (684.6) is untested |
| **SMH** | 455.04 | 461.62 ❌ | 530.60 ❌ | 547.76 ❌ | 526.53 ❌ | 44.9 | +2.86 → +3.82 | 6.5% | **Lost the 20-day SMA** one day after reclaiming it |

**Breakouts and breakdowns:**
- **[F] Breakouts:** None confirmed. CRWV (53.90 vs 52.90) and OUST (34.31 vs the 34.20 trigger) both broke out intraday and **failed into the close**.
- **[F] Breakdowns:** **SMH closed back under its 20-day SMA.** No watchlist name lost its 20-day SMA today.
- **[F] Volume:** The only above-average volume came from the earnings names (MRVL about 2.8× [E], CRDO 2.0×), plus RDW at 1.36×.
- **[O]** The MACD histograms are still rising for every name except BKSY. Momentum is still recovering under the surface, but three failed intraday breakouts (MU, CRWV, OUST) say overhead supply is real at the 50-day and 200-day SMAs.

**Levels that changed:**
- **MRVL:** Support **144.0** (the earnings-gap low) and 146.7 (the 20-day SMA). Resistance 155.2–155.6, then 177.3 (the 20-day high).
- **MU:** Resistance **759.7** (the failed spike). Support 712.9, then 706.8 (the 20-day SMA).
- **CRDO:** Support **105.1** (the gap low). Resistance 115.1, then 121.6 (the 20-day SMA).
- **BKSY:** Support 17.95 = today's low, then 17.0–17.6. Resistance 19.8–20.0.
- **RKLB:** Resistance is confirmed at **59.4–59.6** (the 50-day SMA). Support 56.9, then 54.6.
- **CRWV:** Resistance **53.9**. Support 49.0, then 48.4.
- **OUST:** Resistance **34.3**. Support 32.0, then 31.5.
- **SMH:** Former support at 461.6 (the 20-day SMA) is now resistance. Support 449.5.

---

### 5. Plan for tomorrow (Thu Dec 3) [O unless marked]

**Context:**
- Semis just lost their 20-day SMA on a policy headline (Nvidia/DOJ), with the FOMC on Dec 9 and payrolls Friday. Expect choppy two-way trade.
- The space names are behaving better than the AI names.
- Use limit orders at support only and smaller sizes: ATRs run 6–15%.

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | R/R (T1/T2) |
|---|---|---|---|---|---|
| **BKSY** | 🟡 POTENTIAL BUY (closest) | **17.00–17.60**. Needs a 4H higher low above 16.80, or a reclaim of 18.30 after a flush | 15.90 | 19.90 / 21.90 | ~1.9 / 3.3 |
| **MRVL** | 🟡 POTENTIAL BUY | **146.7–150.0** (20-day SMA retest). Must hold the 144.0 gap low | 139.5 | 165.0 / 177.3 | ~1.8 / 3.2 |
| **CRDO** | 🟡 POTENTIAL BUY | **105–108** (retest of the gap low). Old zone 94–100 is the deeper fallback | 99.0 | 121.6 / 135.0 | ~2.2 / 3.9 |
| **RKLB** | 🟡 POTENTIAL BUY | **54.50–56.00** (20-day SMA plus today's low). Alternative: daily close above 59.70 on volume | 51.40 | 64.46 / 68.25 | ~2.4 / 3.4 |
| **MU** | 🟠 WAIT | **690–707** (20-day SMA). Don't buy the 759 rejection. Earnings Dec 17 | 662 | 760 / 782 | ~1.7 / 2.3 |
| **OUST** | 🟠 WAIT | **31.0–31.8** (20-day SMA retest). Alternative: close above 34.35 | 29.40 | 36.20 / 40.40 | ~2.6 / 5.0 |
| **ASTS** | 🟠 WAIT | **26.00–27.00** (unchanged). Alternative: close above 31.00 on RVol above 1.5 | 24.40 | 34.00 / 39.30 | ~3.6 / 6.1 |
| **RDW** | 🟠 BREAKOUT-ONLY | Close above **7.25** on RVol above 1.3 (unchanged) | 6.40 | 8.49 / 9.63 | ~1.4 / 2.8 |
| **KTOS** | 🟠 WAIT | **28.50–30.00**, or a close above **32.20** (the 20-day SMA is now 32.14) | 26.30 | 35.00 / 38.20 | ~2.4 / 3.4 |
| **LUNR** | 🟠 WAIT | **10.00–10.70** (20-day SMA) | 9.30 | 12.20 / 14.60 | ~1.6 / 3.6 |
| **NBIS** | 🔴 AVOID until Dec 11 | Conditional **88–92** only | 79 | 113 / 129 | — |
| **CRWV** | 🔴 AVOID | Wait for the Nasdaq-100 decision on Dec 11 (effective Dec 21) | — | — | — |
| **VELO** | 🔴 AVOID | Revisit only after a close above **4.25** | — | — | — |

R/R is measured from the middle of the zone. Targets are the 20/50/100-day SMAs and swing highs computed above.

**Index risk lines:**
- **SPY** below **734** (the 200-day SMA) and **QQQ** below **660** (the 20-day SMA) would turn the tape risk-off again.
- **SMH** needs to reclaim **461.6** to resume the bounce.

**Key events for Thu Dec 3** **[E]** (standard schedule; I could not find a dated 2026 calendar, so verify):
- **08:30 ET:** Weekly initial jobless claims.
- **10:00 ET:** **ISM Services PMI (November)**, normally on the third business day.
- **Fed:** The **pre-FOMC blackout is in effect** (FOMC Dec 8–9), so no scheduled Fed speakers are expected.
- **Earnings:** **None from the watchlist.** The next watchlist print is MU on Dec 17.
- **Later this week and beyond:**
  - **Fri Dec 4:** November payrolls (consensus about +86k [E] from the morning brief).
  - **Dec 9:** FOMC decision; a hike is reportedly priced in.
  - **Dec 9:** MU's CHIPS-Act buyback restriction expires.
  - **Dec 11:** Nasdaq-100 reconstitution announcement, which matters for NBIS and CRWV.
