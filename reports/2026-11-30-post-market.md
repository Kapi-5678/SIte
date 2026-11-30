## 🌙 Post-Market Briefing: Monday, November 30, 2026

> **Sources and timing.**
> - **Today's prices:** **api.twelvedata.com** `/quote` with `prepost=true`, pulled about 16:35–16:40 ET. Massive returned `NOT_AUTHORIZED` ("today's data before end of day") on `/v1/open-close` and on minute bars, and its daily aggregates stop at Friday, Nov 27. So Twelve Data was the fallback for today, as the routine allows.
> - **Price history:** Massive daily aggregates up to Nov 27, plus today's Twelve Data bar. All indicators (SMA, RSI(14), MACD(12,26,9), ATR(14)) are computed from those raw candles.
> - **Filings:** SEC EDGAR submissions API.
> - **News:** Massive `/v2/reference/news` plus web sources, linked inline.
> - **Labels:** **[F]** fact from data, a filing or a reputable outlet · **[E]** estimate or unconfirmed · **[O]** my opinion or analysis. Not investment advice.

---

### 1. Session recap: Mon Nov 30 [F]

**How to read the table:**
- **RVol** = today's volume ÷ the 20-session average volume from Massive. That average includes Friday's half day, so RVol is slightly overstated.
- **n/a** means Twelve Data's basic plan returned a volume that is clearly not consolidated (for example RKLB 0.63M against a ~19M average), so no RVol is computed.
- **After-hours** is the last extended print Twelve Data reported, with its timestamp in ET. A timestamp of 15:59 means no after-hours trade was reported.

| Ticker | Close | % chg | RVol | High | Low | After-hours |
|---|---|---|---|---|---|---|
| RKLB | 54.22 | +6.56% | n/a | 55.06 | 51.15 | 54.29 @ 16:29 |
| BKSY | 18.27 | +5.00% | 0.92 | 18.755 | 17.30 | none (18.27 @ 15:59) |
| RDW | 6.725 | +4.59% | 0.79 | 6.91 | 6.37 | 6.77 @ 16:18 |
| ASTS | 28.60 | +6.52% | 0.98 | 29.98 | 26.55 | 28.66 @ 16:29 |
| MRVL | 144.90 | +3.10% | 0.74 | 148.22 | 141.78 | 145.29 @ 16:28 |
| **MU** | **690.58** | **+6.74%** | **1.58** | 703.50 | 669.84 | 688.31 @ 16:33 |
| VELO | 3.625 | +7.25% | n/a | 3.805 | 3.38 | none (3.625 @ 15:59) |
| NBIS | 95.23 | +6.45% | 1.45 | 99.34 | 89.08 | 95.22 @ 16:10 |
| CRWV | 48.03 | +8.78% | 0.77 | 48.97 | 43.16 | 47.58 @ 16:30 |
| OUST | 29.52 | +4.57% | 0.63 | 30.51 | 28.80 | none (29.52 @ 15:59) |
| KTOS | 30.685 | +0.97% | 0.59 | 31.09 | 30.055 | none |
| KRMN | 32.47 | +5.05% | n/a | 32.565 | 30.58 | none |
| **COHR** | **242.61** | **+8.41%** | **1.15** | 247.36 | 230.42 | 243.18 @ 16:10 |
| CRDO (ref.) | 120.27 | +4.07% | 0.93 | 123.76 | 118.00 | 120.40 @ 16:07 |
| **SPY** | 732.08 | +0.52% | 1.50 | 735.74 | 728.83 | 733.10 @ 16:29 |
| **QQQ** | 658.03 | +1.08% | n/a | 661.77 | 653.45 | 657.97 @ 16:34 |
| **SMH** | 448.43 | +1.90% | n/a | 454.59 | 444.11 | none |

KTOS, KRMN and COHR are the 3 extra candidates from this morning's brief, `2026-11-30-market-intelligence.md`, the latest file in `reports/`.

**Tape read:**
- **[F]** It was the last trading day of November, and the relief rally continued. The Nasdaq Composite rose about 1.45% to roughly 24,479 and the S&P 500 about 0.65% to roughly 7,345. The VIX fell about 9% ([Vista Partners recap](https://vistapglobal.com/stocks-rally-into-month-end-november-30-2026-nasdaq-jumps-1-45-as-ai-trade-rebounds-summit-therapeutics-soars-and-cybersecurity-climbs-on-way-to-jobs-data-ant-eprx-googl-modd-mu-nflx-n/), [Yahoo live](https://finance.yahoo.com/markets/live/stock-market-today-monday-november-30-dow-sp-500-nasdaq-tech-090524515.html)).
- **[F]** For the month, the S&P 500 and Nasdaq had their worst November since 2008 (per Yahoo).
- **[O]** All 13 names closed green. **The high-beta names (RKLB, ASTS, CRWV, NBIS, MU, COHR) beat the indices by a wide margin.** That is risk-on behavior.
- **[O]** But **SPY closed at 732.08, just below its 200-day SMA (733.60)**, after trading as high as 735.74. QQQ and SMH are still below their 20-day SMAs. The index-level reclaim has not happened yet.

---

### 2. This morning's setups: graded

| Ticker | Morning plan | What happened today [F] | Status |
|---|---|---|---|
| **MU** | Zone 600–625 retest, **or** a daily close above **680** with RVol above 1.0. Stop 540, T1 728, T2 790. | The low was 669.84, so the zone was never reached. **Closed 690.58 on RVol 1.58.** | ✅ **TRIGGERED** (breakout leg). T1 not hit; the high was 703.50. |
| **RKLB** | Zone 46.5–48.5, **or** a close above **54.10** with RVol above 1.0. Stop 41.80. | The low was 51.15, so no zone entry. **Closed 54.22, above 54.10.** Today's volume cannot be verified with this data. | ⚠️ **Price trigger met, volume unconfirmed.** Treat as provisional; see the plan below. |
| **COHR** | WAIT for a retest of 208–215. Stop 192. T1 245. | The low was 230.42, so no retest. It traded up to **247.36, through the T1 level, without an entry.** | ❌ **Not triggered** (it ran without us) |
| **BKSY** | Zone 16.0–16.8, **or** a close above 18.80 after Investor Day. | The low was 17.30 and the high 18.755. Closed 18.27. | ❌ Not triggered |
| **ASTS** | Zone 23.5–25.0. Stop 22.0. | The low was 26.55. | ❌ Not triggered |
| **OUST** | Zone 24.5–26.0. Stop 22.0. | The low was 28.80. | ❌ Not triggered |
| **KTOS** | Zone 28.0–29.5. Stop 26.3. | The low was 30.055. | ❌ Not triggered |
| **KRMN** | Zone 28.5–30.0. Stop 26.8. | The low was 30.58. | ❌ Not triggered |
| **MRVL** | Hold/monitor into Dec 1 earnings, no pre-positioning. | Closed 144.90, still under the 20-day SMA (148.50). | ⏸ Not applicable yet (event tomorrow after the close) |
| RDW / VELO / NBIS / CRWV | No trade (AVOID). | NBIS tested the 98 resistance (high 99.34) and was rejected. CRWV stopped just under its 20-day SMA. | — No setup |

**Invalidations:** **None.** Every name closed well above its Nov 25 low, and no stop was touched.

---

### 3. Earnings, filings and material news (today, including after-hours)

**SEC EDGAR [F], filings dated Nov 30:**
- **NBIS: Form 144.** Maria del Dado Alonso Sanchez plans to sell **442 Class A shares (~$39.5K)** on about Dec 1 through Citigroup ([Form 144](https://www.sec.gov/Archives/edgar/data/1513845/000197337926000384/xsl144X01/primary_doc.xml)). [O] Immaterial.
- **COHR: Form 144.** Robert P. Beard plans to sell **2,000 shares (~$486K)** on Nov 30 through Morgan Stanley; it was filed at 16:26 ET ([Form 144](https://www.sec.gov/Archives/edgar/data/820318/000195004726011623/xsl144X01/primary_doc.xml)). [O] Small, low signal.
- **No 8-K, S-3/ATM, 424B or Form 4 filed today** by RKLB, BKSY, RDW, ASTS, MRVL, MU, VELO, CRWV, OUST, KTOS, KRMN or CRDO. The only filings since Friday are the two RKLB 10b5-1 Form 4s dated Nov 27, already covered yesterday.
- **No earnings from any watchlist name today or after the close.**

**News by ticker:**
- **RKLB [F]:** Cantor Fitzgerald reiterated **Overweight with a $111 target**, calling the stock "materially undervalued." The stock rose about 8% intraday, and peers moved with it (LUNR +12%, PL +6%) ([Yahoo/24/7 Wall St.](https://247wallst.com/investing/2026/11/30/rocket-lab-surges-8-as-cantor-calls-it-materially-undervalued-keeps-111-target-intuitive-machines-jumps-12-planet-labs-rallies-6/)). A Deutsche Bank note on a future "SpaceX launch deficit" was also cited as a tailwind ([Yahoo](https://finance.yahoo.com/markets/stocks/articles/rocket-lab-soars-6-deutsche-164157298.html)). The rest is commentary, such as [Zacks on Neutron manufacturing](https://www.zacks.com/stock/news/3037073/will-rklb-s-neutron-manufacturing-improvements-support-its-2027-debut).
- **MU [F]:** The memory rebound continued: the stock was up as much as 8.4% to about $701.5 intraday ([Unusual Whales](https://unusualwhales.com/news/micron-stock-jumps-memory-shares-extend-rebound-2026-11-30)). There was no company release. FQ1 earnings are expected **Dec 17** per the [Motley Fool](https://www.fool.com/investing/2026/11/28/microns-dec-17-report-matters-less-than-its-forecast-for-the-next-quarter/); this morning's brief had Dec 16 (Est.), and the date is **not yet confirmed by Micron [E]**.
- **NBIS / CRWV [F]:** Both rose about 6% or more even though the **Nasdaq-100 annual ranking uses Nov 30 data**, and both are at risk of removal ([Yahoo](https://finance.yahoo.com/markets/stocks/articles/nebius-coreweave-gain-6-despite-160325517.html)). An Investing.com piece links NBIS's move to renewed AI-infrastructure interest ([Investing.com](https://www.investing.com/news/stock-market-news/why-is-nebius-stock-surging-today-93CH-5056310)). I could not find a company press release.
  - **[E]** The removal list is expected around Dec 11 and takes effect around Dec 21. It is not official yet.
  - **[E]** RKLB, added in June, may also be close to the cut line. That is my inference and is unverified.
  - **CRWV:** I found no confirmation today that the $4.5B Meta-backed loan has launched or priced. **[E] It is still pending.**
- **COHR [O]:** Only commentary today ([Zacks on PhotonLink](https://www.zacks.com/stock/news/3037399/will-coherent-s-photonlink-ramp-open-a-new-ai-optics-growth-engine)). The +8.4% move came on above-average volume, apparently ahead of the MRVL and CRDO read-through.
- **Sector [F]:** Former Nvidia CEO Jensen Huang appears for **closed-door transcribed interviews with House committees on Dec 1**, and Nvidia's General Counsel appears on Dec 2 ([Axios](https://axios.com/2026/11/17/nvidia-jensen-huang-congress-testify-dates)). This is headline risk for semis.
- **No material news:** BKSY, RDW, ASTS, MRVL (earnings tomorrow), VELO, OUST, KTOS, KRMN.

---

### 4. Technical update (daily close Nov 30) [F numbers, O read]

**How to read the table:**
- ✅ = close above that SMA, ❌ = close below.
- **Hist** is the MACD histogram. ↑ means it rose versus Friday. "flip+" means it turned positive today.

| Ticker | Close | 20d | 50d | 100d | 200d | RSI | MACD hist | ATR |
|---|---|---|---|---|---|---|---|---|
| RKLB | 54.22 | 54.04 ✅ | 59.85 ❌ | 64.87 ❌ | 77.18 ❌ | 49.3 | −0.17 ↑ | 5.01 |
| BKSY | 18.27 | 19.83 ❌ | 20.01 ❌ | 22.18 ❌ | 26.83 ❌ | 46.0 | −0.44 ↑ | 1.80 |
| RDW | 6.725 | 7.08 ❌ | 8.68 ❌ | 9.69 ❌ | 10.70 ❌ | 43.9 | +0.01 flip+ | 0.69 |
| ASTS | 28.60 | 30.36 ❌ | 42.73 ❌ | 52.99 ❌ | 69.88 ❌ | 41.7 | +0.49 ↑ | 3.66 |
| MRVL | 144.90 | 148.50 ❌ | 211.02 ❌ | 213.48 ❌ | 190.04 ❌ | 41.4 | +2.30 ↑ | 15.63 |
| MU | 690.58 | 718.73 ❌ | 882.36 ❌ | 904.81 ❌ | 779.05 ❌ | 44.4 | +0.52 flip+ | 66.87 |
| VELO | 3.625 | 4.33 ❌ | 6.95 ❌ | 9.42 ❌ | 12.37 ❌ | 36.8 | +0.08 ↑ | 0.58 |
| NBIS | 95.23 | 115.61 ❌ | 168.99 ❌ | 190.47 ❌ | 179.78 ❌ | 37.9 | +0.09 flip+ | 15.79 |
| CRWV | 48.03 | 48.41 ❌ | 64.34 ❌ | 74.70 ❌ | 86.77 ❌ | 45.3 | +0.62 ↑ | 6.39 |
| OUST | 29.52 | 31.03 ❌ | 34.17 ❌ | 36.33 ❌ | 33.29 ❌ | 47.4 | −0.27 ↑ | 3.21 |
| KTOS | 30.685 | 33.08 ❌ | 38.55 ❌ | 45.15 ❌ | 56.89 ❌ | 39.2 | +0.03 flip+ | 2.16 |
| KRMN | 32.47 | 36.38 ❌ | 35.15 ❌ | 41.57 ❌ | 57.23 ❌ | 44.6 | −0.87 ↑ | 3.08 |
| **COHR** | 242.61 | 209.68 ✅ | 248.81 ❌ | 272.79 ❌ | 296.22 ❌ | 55.3 | +4.87 ↑ | 25.50 |
| SPY | 732.08 | 737.10 ❌ | 756.61 ❌ | 758.17 ❌ | 733.60 ❌ | 46.7 | −0.27 ↑ | 14.79 |
| QQQ | 658.03 | 661.89 ❌ | 704.46 ❌ | 707.21 ❌ | 683.98 ❌ | 46.1 | +0.73 flip+ | 20.50 |
| SMH | 448.43 | 466.81 ❌ | 536.21 ❌ | 550.50 ❌ | 525.99 ❌ | 43.0 | +0.21 flip+ | 28.39 |

**Breakouts and level changes [O]:**
- **COHR:** **breakout to a new 20-day high (247.36) on RVol 1.15.** It is the only name above its 20-day SMA with RSI above 55. The next test is the 50-day SMA at **248.8**. The gap support is **223.8–230.4**, from Friday's close to today's low.
- **MU:** **volume breakout above 680**, the old 4H resistance at 677–690, which now becomes support. The daily MACD histogram flipped positive. The next resistance is the 20-day SMA (**718.7**) and then 728. The gap support is 647–670.
- **RKLB:** **first close above the 20-day SMA (54.04) since the decline began.** The Nov 23 high (52.2) is now support. Volume can't be confirmed (see section 1).
- **NBIS:** **rejected at the 98–99 resistance** (high 99.34, close 95.23) despite RVol 1.45. That reads as supply overhead.
- **CRWV:** closed **at** the 20-day SMA (48.41) but not above it. It slipped to 47.58 after hours (−0.9%).
- **SPY:** an intraday reclaim of the 200-day SMA **failed on the close** (732.08 vs 733.60), on high month-end volume (RVol 1.5). The bull/bear line is unchanged at **733.6–738**.
- **Breakdowns: none.** Every name holds above its Nov 25 low.

---

### 5. Plan for Tuesday, Dec 1

**Key events tomorrow [F unless marked]** (sources: [Investing.com week ahead](https://in.investing.com/news/stock-market-news/key-economic-data-to-watch-the-week-of-nov-30dec-4-2026-93CH-5730980), [Newsquawk](https://stocknow.ai/en/breaking-news/misynqknme8qc43ryu7wjqzq/newsquawk-daily-economic-releases-1st-december-2026), [Axios](https://axios.com/2026/11/17/nvidia-jensen-huang-congress-testify-dates)):
- **10:00 ET:** **ISM Manufacturing**, consensus about 55.0–55.2 vs 55.5 prior. **ISM Prices Paid** consensus about 71 vs 75.2. **JOLTS (Oct)** consensus about 7.49M vs 7.52M prior.
  - [E] One calendar lists 9:00 ET; confirm the time.
- **Fed:** in its blackout period through Dec 10. **Vice Chair for Supervision Bowman testifies to a House committee.**
  - [E] A 25 bp hike on Dec 9 is reported as nearly fully priced.
- **Huang:** closed-door House interviews on the Megaspeed and Nvidia probe. Expect headline risk for SMH.
- **After the close: MRVL Q3 FY27** (call 1:30 PM PT; guidance $3.15B ±5% revenue, EPS $1.10 ±0.05). **CRDO** also reports.
  - [E] Past MRVL prints implied moves of roughly 6–14%. I found no implied-move figure for this print.
- **Rest of the week:**
  - BKSY Investor Day, Wed Dec 2, 8:00 ET
  - ADP, Wed
  - ISM Services, Thu
  - **Payrolls, Fri Dec 4**
  - Nasdaq-100 deletion list around Dec 11 [E]
  - FOMC, Dec 8–9

**Signals per ticker [O]:**

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | Notes |
|---|---|---|---|---|---|
| **MU** | **BUY triggered; hold, add only on a pullback** | New entries on a pullback to **665–675** that holds the gap | **640** (below the gap) | **718.7 / 790** | R/R from 670: about 1.6 / 4.0. Don't chase above 700. Morning stop 540 is too wide for a breakout entry; tightened stop 640 applies to positions from the 680 trigger. Earnings ~Dec 17 [E]. Sensitive to MRVL. |
| **RKLB** | **POTENTIAL BUY** (upgraded: reclaimed the 20d) | Retest of **52.0–53.0** that holds above the 20d, **or** a second close above 55.1 | **49.40** | **60 / 65** | R/R from 52.5: about 2.4 / 4.0. Volume unconfirmed. Possible Nasdaq-100 deletion risk [E]. |
| **COHR** | **WAIT FOR RETEST** (zone moved up) | **226–232**, the gap-support retest. The old 208–215 zone is unlikely now. | **214** | **248.8 (50d) / 273** | R/R from 229: about 1.3 / 2.9. A close above 249 on RVol above 1 opens 262–273. **Binary read-through from MRVL/CRDO tomorrow night.** |
| **MRVL** | **HOLD / MONITOR** | After earnings: hold above **148.5–151** through the first hour, then buy pullbacks to **145–150** | **135** | **170 / 190** | A gap below 117.8 means AVOID. Don't pre-position. |
| **BKSY** | **POTENTIAL BUY** (event) | **16.0–16.8**, **or** a close above **18.80** after Investor Day (Dec 2) | 14.40 | 20.0 / 23.8 | Small size; thin liquidity. |
| **OUST** | **POTENTIAL BUY** (pullback or trigger) | **24.5–26.0**, **or** a close above **31.05** (20d) on RVol above 1 | 22.0 (zone) / 28.4 (trigger) | 31.0–33.3 / 34.2 | Momentum is improving (MACD hist rising). |
| **KTOS** | **POTENTIAL BUY** | **28.0–29.5** (unchanged) | 26.30 | 33.1 / 38.6 | Lagged today (+1%). The MACD flip gives a patient entry. |
| **KRMN** | **POTENTIAL BUY** | **29.5–30.5** (zone raised slightly), **or** a close above 33.5 | 26.80 | 35.2 / 41.0 | R/R from 30: about 1.6 / 3.4. |
| **ASTS** | **HOLD / MONITOR** | **23.5–25.0** retest, **or** a close above **30.4** (20d) on volume | 22.00 | 31.0 / 35.7 | Thesis is still impaired by launch timing. |
| **NBIS** | **AVOID / HIGH RISK** | — | — | — | Rejected at 98–99; Nasdaq-100 deletion risk. |
| **CRWV** | **AVOID / HIGH RISK** | — | — | — | 20d at 48.4 capped it; loan not yet priced; deletion risk. |
| **RDW** | **AVOID** | Revisit on a close above 7.20 on volume | — | — | — |
| **VELO** | **AVOID** | — | — | — | Dilution overhang. |

**Market posture [O]:** **Cautiously constructive, but not chasing.** Breadth and high-beta leadership improved, and the MACD histogram flipped positive on QQQ and SMH. But **SPY failed at its 200-day SMA** and both indices sit under their 20-day SMAs. The week carries a data gauntlet (ISM, JOLTS, payrolls) and a priced-in rate hike. **MRVL tomorrow night is the swing factor** for MU, COHR, CRDO, NBIS and CRWV. Keep position sizes modest until SPY closes above about 734–738.

---

*Generated Nov 30, 2026, about 21:40 UTC (23:40 Bucharest). Today's prices come from Twelve Data. History and indicators come from Massive daily aggregates plus today's bar. Filings come from SEC EDGAR. Volumes marked n/a were not consolidated in the data feed. No prices were estimated or invented. Informational only; not investment advice.*
