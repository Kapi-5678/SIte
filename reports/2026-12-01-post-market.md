## 🌙 Post-Market Briefing: Tuesday, December 1, 2026

> **Sources and timing.**
> - **Today's prices:** **api.twelvedata.com** `/quote` with `prepost=true`, pulled at about 16:33–16:36 ET. Massive returned `NOT_AUTHORIZED` ("today's data before end of day") on `/v1/open-close` and on minute bars, and its daily aggregates stop at Mon Nov 30. Twelve Data was therefore the fallback for today, as the routine allows.
> - **Price history:** Massive daily aggregates (Sep 2025 → Nov 30) plus today's Twelve Data bar. SMA 20/50/100/200, Wilder RSI(14), MACD(12,26,9) and ATR(14) are all computed from those raw candles.
> - **Filings:** SEC EDGAR submissions API, checked at about 16:35 ET. Filings accepted after 17:30 ET will carry tomorrow's date and are not covered here.
> - **News:** Massive `/v2/reference/news` plus web sources, linked inline.
> - **Labels:** **[F]** fact from data, a filing or a reputable outlet · **[E]** estimate or unconfirmed · **[O]** my opinion or analysis. Not investment advice.

---

### TL;DR

1. **[F] Marvell beat and guided well above consensus, but the stock is trading lower after hours.** Q4 revenue guidance is $3.9B ±5% vs ~$3.73B expected, and non-GAAP EPS guidance is $1.47 vs ~$1.36. Even so, MRVL was **149.13 (−3.0%) at 16:32 ET** after a +6.1% regular session into the print. CRDO also reported and was **−6.3% after hours**. **[O]** This looks like "sell the news" after the 3-day rally, so AI-semis (MU, COHR, SMH) may open soft.
2. **[F] The indices reclaimed key moving averages.** SPY closed **739.16, above both its 20-day (736.49) and 200-day (733.89) SMAs**. QQQ and SMH closed above their 20-day SMAs. It was the third straight up day.
3. **[F] Not one entry zone from this morning was reached.** Every name gapped and ran higher: OUST +12.0%, COHR +9.6%, NBIS +8.6%, RKLB +7.2%, MU +6.0%. **No stops were hit and nothing was invalidated.** **[O]** For tomorrow, the zones move up to the reclaimed 20-day SMAs.

---

### 1. Session recap: Tue Dec 1 [F]

**How to read the table:**
- **RVol** (today's volume ÷ 20-day average) is **n/a** for most names. Twelve Data's basic plan returns volumes that are clearly not consolidated (for example SPY at 1.17M against a ~64M average). CRWV is the only name whose volume looks consolidated: 37.4M against a 73.0M Massive average, so **~0.51× [E]**.
- **After-hours** is the last extended-hours print Twelve Data reported, with its timestamp in ET. A timestamp of 15:59 means no after-hours trade was reported.

| Ticker | Close | % chg | RVol | High | Low | After-hours |
|---|---|---|---|---|---|---|
| RKLB | 58.17 | +7.19% | n/a | 58.88 | 54.815 | 58.00 @ 16:25 |
| BKSY | 18.64 | +2.14% | n/a | 19.04 | 18.34 | none (18.64 @ 15:59) |
| RDW | 7.055 | +4.83% | n/a | 7.15 | 6.81 | 7.06 @ ~16:00 |
| ASTS | 29.54 | +3.32% | n/a | 30.56 | 28.49 | none (29.54 @ 15:59) |
| **MRVL** | **153.75** | **+6.09%** | n/a | 155.57 | 146.82 | **149.13 (−3.00%) @ 16:32** |
| MU | 731.96 | +6.01% | n/a | 738.24 | 686.67 | 727.90 (−0.55%) @ 16:31 |
| VELO | 3.80 | +4.97% | n/a | 3.915 | 3.64 | none (3.80 @ 15:59) |
| NBIS | 103.575 | +8.65% | n/a | 107.84 | 97.74 | 103.38 @ 16:24 |
| CRWV | 51.04 | +6.42% | ~0.51 [E] | 52.59 | 48.21 | 50.98 @ 16:30 |
| **OUST** | **33.09** | **+12.02%** | n/a | 33.16 | 29.66 | none (33.09 @ 15:59) |
| **COHR** | **265.90** | **+9.59%** | n/a | 271.09 | 245.96 | 264.49 (−0.53%) @ 16:22 |
| KTOS | 31.11 | +1.34% | n/a | 31.60 | 30.72 | none (31.11 @ 15:59) |
| LUNR | 11.42 | +4.20% | n/a | 11.65 | 10.94 | 11.41 @ ~16:02 |
| CRDO (ref.) | 117.02 | −2.83% | n/a | — | — | **109.61 (−6.33%) @ 16:36** |
| **SPY** | 739.16 | +0.85% | n/a | 740.24 | 733.47 | 739.25 @ 16:33 |
| **QQQ** | 670.16 | +1.82% | n/a | 671.00 | 659.58 | 669.40 @ 16:33 |
| **SMH** | 467.05 | +3.97% | n/a | 469.42 | 454.145 | 465.97 @ 16:27 |

COHR, KTOS and LUNR are the 3 extra candidates from this morning's brief, `2026-12-01-market-intelligence.md`.

**Tape read:**
- **[F]** The S&P 500 rose about 0.8% to about 7,404, the Nasdaq Composite about 1.3% to about 24,800, and the Dow about 0.2%. This was the first session of December, and Nvidia led an AI-trade rebound while Jensen Huang testified in Washington ([Yahoo live](https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-rise-as-ai-trade-rebounds-jensen-huang-testifies-in-dc-194654792.html), [TradingNews](https://www.tradingnews.com/news/stock-market-today-sp-500-spx-retakes-7356-nasdaq-ixic-dow-dji-firm-on-nvda-rally-7500-usd-target-in-sight)). **[E]** I found only one source for the exact index closes.
- **[F]** ISM Manufacturing came in at **55.4** (prior 55.5, consensus ~55.0), and crude oil rose sharply ([Benzinga](https://www.benzinga.com/markets/market-summary/26/12/63757044/crude-oil-rises-sharply-ism-manufacturing-pmi-tops-estimates)). I could not verify a JOLTS number.
- **[O]** This was the third straight up day for every watchlist name. Semis led: SMH +4.0% vs SPY +0.85%. **Volume could not be verified for most names today.** Yesterday's rally ran on below-average volume (0.6–1.0×), so the "short-covering vs. accumulation" question from this morning is still open.

---

### 2. This morning's setups: graded

| Ticker | Morning plan | What happened today [F] | Status |
|---|---|---|---|
| **RKLB** | Zone **50.00–51.50** on a pullback. Stop 46.40. T1 59.80, T2 64.90. "Don't chase above $55." | The low was **54.815**, so no pullback. Closed 58.17, near T1 (the high was 58.88). | ❌ **Not triggered** (ran without an entry) |
| **BKSY** | Plan A: zone 16.90–17.50. Plan B: close above **20.10** on 1.5× volume after Investor Day. | Low 18.34, high 19.04, close 18.64. | ❌ Not triggered. Investor Day is tomorrow. |
| **RDW** | AVOID. Reassess on a close above 7.50. | Closed 7.055, right at the 20-day SMA (7.05). | — No setup |
| **ASTS** | Confirmation only: daily close above **30.40** on volume above 1.5×. | The high was 30.56 but it **closed 29.54**, rejected at the 20-day SMA (30.02). | ❌ **Not triggered** (failed intraday) |
| **MRVL** | No pre-earnings trade. Bullish case: gap holds above **150** → retest of 148–152. Bearish case: close below 117. | Closed 153.75 before the print. **After hours 149.13 @ 16:32**, just under 150. | ⏸ **Pending.** The bullish condition is currently *not* met after hours; tomorrow's open decides. |
| **MU** | Zone **632–650** pullback holding the AVWAP. Stop 595. T1 718, T2 779. | The low was **686.67**, so no pullback. It went through T1 718 (high 738.24, close 731.96). | ❌ **Not triggered** (ran without an entry) |
| **VELO / NBIS / CRWV** | AVOID. NBIS reassess above 115.60. CRWV reassess on a close above 52.90. | NBIS high 107.84. **CRWV high 52.59, close 51.04, just short of the 52.90 trigger.** | — No setup |
| **OUST** | Zone **27.00–28.20**. Stop 25.80. T1 32.30, T2 34.20. | The low was **29.66**. It **closed 33.09, above the T1 level**, without an entry. | ❌ **Not triggered** (ran without an entry) |
| **COHR** | WAIT for a retest of **222–230**. Stop 205. T1 272. | The low was 245.96. **The high of 271.09 nearly tagged T1 (272).** | ❌ **Not triggered** |
| **KTOS** | Zone **28.20–29.00**. Stop 26.40. | Low 30.72. | ❌ Not triggered |
| **LUNR** | Retest of **10.20–10.60**. Stop 9.30. | Low 10.94. | ❌ Not triggered |
| SMH / QQQ | Risk-off warning if price loses 393.88 / 607.74. | Lows were 454.15 and 659.58. | ✅ No warning |

**Invalidations:** **None.** No stop was touched. **[O]** The lesson from today: pullback-only plans miss strong trend-day gaps. That is by design, not a failure. But for names that closed above their 20-day SMA (OUST, COHR, MU, RKLB, LUNR, CRWV), the next pullback level is now the 20-day SMA, not the AVWAP.

---

### 3. Earnings, filings and material news (today, including after-hours)

**MRVL: Q3 FY27 earnings (after the close) [F]**
- **Results:** Revenue **$3.155B** (+52% y/y; consensus ~$3.15B). Non-GAAP EPS **$1.11** (consensus ~$1.10). GAAP EPS $0.75. Data center revenue **$2.65B (+75% y/y)**, 84% of sales. Non-GAAP gross margin **58.4%**, down from 58.9% in Q2 and 59.7% a year ago. Record operating cash flow of $775.5M.
- **Q4 guidance:** Revenue **$3.90B ±5%** (consensus ~$3.73B). Non-GAAP EPS **$1.47 ±$0.09** (consensus ~$1.36). Non-GAAP gross margin 59–60%. The company says data center revenue will **more than double y/y** in Q4.
- **Lumentum:** The **S-4 was filed today**. Marvell says the deal is accretive to EPS in the first full year after close, gives a combined FY31 non-GAAP EPS target **above $35** (vs. above $30 standalone), and is "increasingly optimistic" about closing by the end of calendar 2027.
- **Sources:** [Marvell press release](https://investor.marvell.com/news-events/press-releases/detail/1045/marvell-technology-inc-reports-third-quarter-of-fiscal-year-2027-financial-results-and-provides-update-on-lumentum-transaction), [Exhibit 99.1 on SEC](https://www.sec.gov/Archives/edgar/data/1835632/000110465926133339/tm2630963d1_ex99-1.htm), [Investing.com](https://za.investing.com/news/stock-market-news/marvell-beats-q3-estimates-q4-revenue-outlook-tops-consensus-4604511).
- **[O]** The guide is a clear beat. The after-hours dip (−3%) probably reflects (a) the 3-day, ~+30% run off the Nov 25 low into the print (117.80 → 155.57), (b) gross margin drifting down, and (c) roughly 11% implied-move positioning. The call (1:30 PM PT, still running at time of writing) may change the reaction. The after-hours price is thin and not final.

**SEC EDGAR [F], filings dated Dec 1:**
- **MRVL:** [8-K](https://www.sec.gov/Archives/edgar/data/1835632/000110465926133339/tm2630233d3_8k.htm) (Items 2.02 and 9.01, earnings), [10-Q](https://www.sec.gov/Archives/edgar/data/1835632/000183563226000034/mrvl-20261031.htm), [S-4](https://www.sec.gov/Archives/edgar/data/1835632/000110465926133358/tm2630233-1_s4.htm) and [425](https://www.sec.gov/Archives/edgar/data/1835632/000110465926133342/tm2630233d4_425.htm) (Lumentum deal).
- **MRVL: Form 144.** The Koopmans Family Trust plans to sell **10,000 shares (~$1.50M)** on about Dec 1 through Morgan Stanley ([Form 144](https://www.sec.gov/Archives/edgar/data/1835632/000195004726011665/xsl144X01/primary_doc.xml)). **[E]** This is likely linked to President/COO Chris Koopmans. **[O]** Small relative to the float; low signal.
- **NBIS: Form 144.** The John W. Boynton IV Trust of 2006 plans to sell **8,306 shares (~$792K)** on about Dec 1 ([Form 144](https://www.sec.gov/Archives/edgar/data/1513845/000195004726011688/xsl144X01/primary_doc.xml)). **[E]** John Boynton is the NBIS chairman. **[O]** Small; low signal.
- **No 8-K, Form 4, S-3/ATM or 424B filed today** by RKLB, BKSY, RDW, ASTS, MU, VELO, CRWV, OUST, COHR, KTOS or LUNR (as of ~16:35 ET).
- **No other earnings from the watchlist.** CRDO (reference name, not on the watchlist) reported FQ2 revenue of **$540.2M**, above its $525–535M guidance ([SEC exhibit](https://www.sec.gov/Archives/edgar/data/0001807794/000162828026076473/credoq22027ex-991.htm)). It traded at **109.61, −6.3% after hours**. **[O]** That is a second "beat but sold" print in AI connectivity tonight, a read-through risk for COHR.

**News by ticker:**
- **RKLB [F]:** Up about 8% intraday on reports of **Deutsche Bank summit notes flagging a commercial launch-capacity gap** as SpaceX moves away from Falcon 9 ([Unusual Whales](https://unusualwhales.com/news/rocket-lab-stock-rises-deutsche-bank-spacex-launch-gap-2026-12-01)). There was no company release.
- **MU [F]:** No company news. Per the [Motley Fool](https://www.fool.com/investing/2026/12/01/should-you-buy-micron-stock-before-dec-9/), **CHIPS Act buyback restrictions expire Dec 9**, and the article confirms the **FQ1 call on Dec 17**.
- **BKSY [F]:** Only analyst-target commentary ([Zacks](https://www.zacks.com/stock/news/3038029/wall-street-analysts-see-a-102-41-upside-in-blacksky-technology-bksy-can-the-stock-really-move-this-high)). **Investor Day is tomorrow at 8:00 AM ET.**
- **OUST [F]:** **No material news.** The +12% move came without a company catalyst; it was about +4% pre-market, then followed the broad tech rebound ([Kalkine](https://kalkine.com/news/technology/ouster-nasdaqoust-jumps-as-the-lidar-maker-rides-a-broad-technology-rebound)). **[O]** This is a high-beta move (beta ~3.5). Without volume confirmation, treat it as momentum, not news.
- **NBIS / CRWV [F]:** Commentary only ([Zacks on NBIS ARR](https://www.zacks.com/stock/news/3037805/nebius-7b-plus-arr-ambition-is-capacity-expansion-on-track)). No company news.
- **COHR [F]:** No company news; the move tracked the AI-optics bid into MRVL/CRDO earnings.
- **ASTS, RDW, VELO, KTOS, LUNR:** **No material news.**

---

### 4. Technical update (daily close vs. moving averages) [F: computed from candles]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (prev → now) | ATR % | Change today |
|---|---|---|---|---|---|---|---|---|---|
| RKLB | 58.17 | 54.35 ✅ | 59.62 ❌ | 64.65 ❌ | 77.13 ❌ | 53.8 | −0.17 → **+0.40** | 8.6% | **MACD histogram turned positive.** Testing the 50-day SMA. |
| BKSY | 18.64 | 19.93 ❌ | 19.92 ❌ | 22.12 ❌ | 26.82 ❌ | 47.4 | −0.45 → −0.31 | 9.3% | Still under the 19.9–20.1 cluster. |
| RDW | 7.055 | 7.05 ≈ | 8.59 ❌ | 9.66 ❌ | 10.69 ❌ | 47.0 | +0.01 → +0.07 | 9.5% | At the 20-day SMA. |
| ASTS | 29.54 | 30.02 ❌ | 42.08 ❌ | 52.55 ❌ | 69.62 ❌ | 43.6 | +0.49 → +0.77 | 12.0% | Rejected at the 20-day SMA (high 30.56). |
| MRVL | 153.75 (AH 149.13) | 147.62 ✅ | 208.95 ❌ | 212.66 ❌ | 190.41 ❌ | 45.2 | +2.30 → +3.62 | 9.9% | **Reclaimed the 20-day SMA**; AH 149 still above it. |
| MU | 731.96 | 713.64 ✅ | 876.12 ❌ | 902.33 ❌ | 780.65 ❌ | 48.1 | +0.52 → **+7.13** | 9.0% | **Reclaimed the 20-day SMA.** Next level: the 200-day SMA at 780.6. |
| VELO | 3.80 | 4.23 ❌ | 6.80 ❌ | 9.32 ❌ | 12.34 ❌ | 39.0 | +0.08 → +0.14 | 14.8% | Below everything. |
| NBIS | 103.58 | 113.72 ❌ | 166.40 ❌ | 189.31 ❌ | 179.80 ❌ | 41.7 | +0.10 → +1.52 | 15.0% | Rejected below 108; the 20-day SMA is 10% higher. |
| CRWV | 51.04 | 48.46 ✅ | 63.65 ❌ | 74.32 ❌ | 86.54 ❌ | 48.6 | +0.62 → +1.06 | 12.3% | **Reclaimed the 20-day SMA**; fell short of 52.90. |
| OUST | 33.09 | 31.27 ✅ | 34.07 ❌ | 36.22 ❌ | 33.36 ❌ | 53.6 | −0.27 → **+0.15** | 9.8% | **Reclaimed the 20-day SMA; MACD histogram turned positive.** Closed just under the 200-day (33.36) and 50-day (34.07) SMAs. |
| COHR | 265.90 | 212.98 ✅ | 247.70 ✅ | 272.20 ❌ | 296.47 ❌ | 60.1 | +4.87 → +7.55 | 9.7% | **Breakout above the 20-day high (247.36) and the 50-day SMA.** The 100-day SMA is overhead. |
| KTOS | 31.11 | 32.63 ❌ | 38.20 ❌ | 44.98 ❌ | 56.60 ❌ | 40.8 | +0.03 → +0.21 | 6.7% | Lagging the group. |
| LUNR | 11.42 | 10.66 ✅ | 11.94 ❌ | 13.53 ❌ | 18.90 ❌ | 52.9 | +0.01 → +0.12 | 10.2% | Above the 20-day SMA; 50-day SMA overhead. |
| **SPY** | 739.16 | 736.49 ✅ | 755.94 ❌ | 758.02 ❌ | 733.89 ✅ | 49.6 | −0.22 → **+1.12** | 1.9% | **Reclaimed the 20-day and 200-day SMAs.** |
| **QQQ** | 670.16 | 661.35 ✅ | 703.04 ❌ | 706.65 ❌ | 684.32 ❌ | 49.7 | +0.73 → +2.66 | 3.0% | Reclaimed the 20-day SMA; the 200-day SMA (684) is next. |
| **SMH** | 467.05 | 464.79 ✅ | 533.65 ❌ | 549.07 ❌ | 526.29 ❌ | 47.1 | +0.26 → +2.85 | 6.0% | Reclaimed the 20-day SMA (barely). |

**Breakouts and breakdowns:**
- **[F]** COHR cleared its 20-day high and 50-day SMA. OUST and RKLB turned their MACD histograms positive.
- **[F]** Volume confirmation **cannot be verified today** because the data source lacked consolidated volume, so none of these counts as a volume-confirmed breakout.
- **[F]** No breakdowns.
- **[O]** Every name except KTOS, BKSY, ASTS, NBIS and VELO is now above its 20-day SMA. That is a meaningful improvement in short-term structure. The weekly trends are still down everywhere: every watchlist name is below its 50-day SMA except COHR.

**Levels that changed:**
- **RKLB:** Support is now 54.35–54.8 (the 20-day SMA plus today's low); resistance 59.6 / 61.9 / 64.6.
- **MU:** Support 707–714 (today's open plus the 20-day SMA); resistance 738 / 780.6.
- **OUST:** Support 31.3 / 29.7; resistance 33.4–34.1 (the 200-day and 50-day SMAs).
- **COHR:** Support 247–248 (old 20-day high plus the 50-day SMA); resistance 271–272.
- **CRWV:** Support 48.2–48.5; resistance 52.6–52.9.
- **MRVL:** Support 146.8–147.6 (today's low plus the 20-day SMA), then 137; resistance 155.6.

---

### 5. Plan for tomorrow (Wed Dec 2) [O unless marked]

**Context:** After a 3-day, 15–30% squeeze in high beta, the two AI-semis prints tonight (MRVL −3%, CRDO −6% after hours) are the first test of whether buyers keep paying up. Base case: a softer open for semis and optics, giving better entries than today. Keep sizes small: ATRs are 9–15% and payrolls come Friday.

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | R/R (T1/T2) |
|---|---|---|---|---|---|
| **OUST** | 🟡 POTENTIAL BUY | Pullback to **30.80–31.60** (retest of the 20-day SMA), with a 4h higher low. Alternative: daily close above 34.20 | 29.40 | 36.20 / 40.40 | ~2.8 / 5.1 |
| **MU** | 🟡 POTENTIAL BUY | Pullback to **700–715** (gap and 20-day SMA retest). Earnings Dec 17; consider trimming before the print | 672 | 780 / 876 | ~2.0 / 4.7 |
| **RKLB** | 🟡 POTENTIAL BUY | Pullback to **54.50–55.50** (20-day SMA). Alternative: daily close above 59.70 (50-day SMA) with volume | 51.40 | 61.90 / 64.60 | ~1.9 / 2.7 |
| **KTOS** | 🟡 POTENTIAL BUY | **28.20–29.00** (unchanged). Alternative: close above 32.70 (20-day SMA). The Dec 11 CR deadline is the risk | 26.40 | 32.60 / 38.20 | ~1.8 / 4.4 |
| **COHR** | 🟠 WAIT FOR RETEST | **245–252** (breakout retest of the old 20-day high plus the 50-day SMA). Don't chase into 272 | 229 | 272 / 296 | ~1.2 / 2.4 |
| **LUNR** | 🟠 WAIT FOR RETEST | **10.70–11.00** (20-day SMA retest) | 10.00 | 12.60 / 13.60 | ~2.0 / 3.2 |
| **MRVL** | ⚪ HOLD / MONITOR | **Bullish:** the regular session holds above **147.6** (20-day SMA) and reclaims 155.6 → buy a retest of 150–153. **Bearish:** close below 146.8 → stand aside; supports 137 / 128 | 139 | 175 / 192 | ~1.9 / 3.2 (from 151.5) |
| **BKSY** | ⚪ HOLD / MONITOR (event) | Investor Day 8:00 AM ET. Plan A: 16.90–17.50 on a fade. Plan B: close above 20.10 on volume, then buy a retest of 19.8–20.0 | 15.60 | 20.00 / 22.20 | ~1.75 / 3.1 (A) |
| **ASTS** | ⚪ HOLD / MONITOR | Close above **30.60** (above today's rejection high) with strong volume | 26.40 | 36.00 / 41.20 | ~1.3 / 2.5 |
| **CRWV** | 🔴 AVOID → watch | Reassess on a **close above 52.90** plus any confirmation of the $4.5B loan. Credit risk dominates | — | — | — |
| **NBIS** | 🔴 AVOID | Reassess on a close above 115.60 | — | — | — |
| **RDW** | 🔴 AVOID | Reassess on a close above 7.50 that holds on a retest | — | — | — |
| **VELO** | 🔴 AVOID | Cash burn and dilution risk | — | — | — |

*R/R is measured from the middle of the entry zone. [O] All entries are pullback or confirmation entries; nothing is a buy at today's close.*

**Key events, Wed Dec 2:**
- **8:00 AM ET: BKSY Investor Day (NYC)** [F] ([Morningstar/BusinessWire](https://www.morningstar.com/news/business-wire/20261103685427/blacksky-to-host-investor-day-on-december-2-2026)).
- **8:15 AM ET: ADP November employment.** Forecast ~80K, prior ~86K [E] ([Investing.com](https://investing.com/news/stock-market-news/adp-jobs-report-and-oil-inventories-headline-wednesdays-economic-slate-93CH-5059410), [Scotiabank calendar](https://www.scotiabank.com/ca/en/about/economics/economics-publications/post.other-publications.calendar-of-economic-release-dates.calendar-of-economic-release-dates--december-2026-.html)).
- **10:30 AM ET: EIA crude inventories** (relevant after today's sharp oil move).
- **Fed speakers: none expected [E].** With the FOMC on Dec 8–9, the Fed's blackout period should already be in effect (it typically starts the second Saturday before the meeting).
- **Rest of the week:** ISM Services on Thu Dec 3 at 10:00 AM ET (forecast ~54.5 [E], per [Finwire](https://finwire.io/news/stock-markets-news/key-economic-data-to-watch-the-week-of-nov-30dec-4-2026)). **November payrolls on Fri Dec 4.**
- **Watchlist earnings tomorrow:** none. Watch the follow-through on MRVL and CRDO at the open.

**What would change the view:**
- **[O] Bullish:** MRVL recovers above 155 in the regular session and SMH holds above 464.8 (its 20-day SMA). Then dip entries at the 20-day SMA are valid.
- **[O] Bearish:** SMH closes back below 455 or SPY back below 733.9 (its 200-day SMA). Then the 3-day bounce failed: stand aside and drop the entry zones to this morning's AVWAP levels.

*Informational research, not individualized financial advice. Prices are as of the Dec 1 close and the after-hours prints noted; verify live quotes before acting.*
