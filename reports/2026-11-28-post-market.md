## 🌙 Post-Market Briefing: Saturday, November 28, 2026 (weekend edition, no US session)

**Data notes (read first)**
- **US markets were closed today (Saturday).** There is no session to recap. This note covers three things:
  - The **official** final data for the Fri Nov 27 half day (regular session closed 13:00 ET; extended hours ran to 17:00 ET). Friday night's report had to use Twelve Data, because Massive blocks same-day data.
  - Filings and news since Friday's report.
  - The plan for **Mon Nov 30**.
- **Retrieved:** 2026-11-28, 21:35–22:05 UTC (23:35–00:05 Bucharest).
- **Prices:**
  - Massive `/v1/open-close` for 2026-11-27 (official OHLC and the `afterHours` field).
  - Massive daily candles from Sep 2025 to Nov 27 for the indicators.
  - Massive 1-minute bars for the last extended-hours print and its timestamp.
  - All 16 tickers returned complete data. Twelve Data was not needed.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14), computed in-house from the Massive dailies. **RVOL** = Friday volume divided by the 20-day average volume.
- **Filings:** SEC EDGAR submissions API for all 13 tickers, covering filings dated Nov 25 onward. **News:** Massive `/v2/reference/news` from Nov 27 17:00 UTC onward, plus a web search.
- **Morning brief checked:** `reports/2026-11-28-market-intelligence.md` (branch `claude/pensive-clarke-9ds5w6`; it is not on this branch). Its candidates are **KRMN, CRDO and KTOS**.
- **Prior report:** `reports/2026-11-27-post-market.md` (branch `claude/confident-hypatia-7l4o3t`).
- **Labels:** **[F]** = fact (sourced or computed from data) · **[E]** = estimate, calendar rule or unconfirmed report · **[O]** = my opinion. Educational analysis only; not personalised advice.

---

### 🧭 Three takeaways
1. **[F] Official data corrects two of Friday night's readings.**
   - **QQQ closed at 650.99. That is still below the 651 confirmation line, now missed by $0.01.**
   - **Friday's real relative volume was only 0.40–0.73× across every ticker.** The ~1.0× feed figures in Friday night's report were overstated.
   - So Friday's rally was **low-volume**. None of the price breakouts (RKLB, OUST, CRDO, MU) count as "on volume".
2. **[F] After hours was flat to slightly lower, and there was no weekend news.**
   - SPY ended at +0.4% ($731.30 @ 16:59 ET), QQQ was flat, and SMH was −0.6%.
   - The only new filings are two **RKLB Form 4s**: 10b5-1 sales by the COO and the General Counsel on Nov 25, about $1.94M in total. That supply was already in the tape.
3. **[O] Next week is binary for the AI-semis group.**
   - **Tue Dec 1:** ISM, JOLTS, then **MRVL and CRDO earnings after the close**.
   - **Wed Dec 2:** BKSY Investor Day.
   - **Thu Dec 3:** Jensen Huang's Senate testimony.
   - **Fri Dec 4:** payrolls, the last major data point before what is reported as a **priced-in 25bp Fed hike on Dec 9**.
   - My stance: keep sizes at a quarter to half until QQQ closes above 651 *and* MRVL's print is digested.

---

### 1. Session recap: Fri Nov 27 official close and final extended-hours prints

| Ticker | Close | % chg* | High | Low | RVOL | Last ext-hrs print | Time (ET) | vs close | Wk %** |
|---|---|---|---|---|---|---|---|---|---|
| **SPY** | 728.32 | +1.62% | 729.15 | 719.61 | 0.62 | **731.30** | 16:59 | +0.41% | +5.6 |
| **QQQ** | **650.99** | +2.69% | 651.34 | 636.72 | 0.56 | 650.62 | 16:59 | −0.06% | +7.0 |
| **SMH** | 440.06 | +4.17% | 440.27 | 421.85 | 0.56 | 437.30 | 16:59 | −0.63% | +10.0 |
| RKLB | 50.88 | +8.21% | 50.95 | 47.47 | 0.54 | 50.69 | 16:59 | −0.37% | +12.0 |
| BKSY | 17.40 | +8.95% | 17.62 | 16.28 | 0.70 | 17.45 | 15:34 | +0.29% | +6.3 |
| RDW | 6.43 | +9.17% | 6.45 | 5.96 | 0.61 | 6.42 | 16:59 | −0.16% | +13.8 |
| ASTS | 26.85 | +3.19% | 26.89 | 24.65 | 0.62 | 26.62 | 16:58 | −0.86% | +15.4 |
| MRVL | 140.54 | +7.34% | 141.82 | 132.32 | 0.52 | 139.92 | 16:59 | −0.44% | +14.9 |
| MU | 646.95 | +7.60% | 654.44 | 607.27 | 0.73 | 645.66 | 16:59 | −0.20% | +8.8 |
| VELO | 3.38 | +6.79% | 3.44 | 3.24 | 0.41 | 3.31 | 16:36 | −2.07% | +13.6 |
| NBIS | 89.46 | +5.26% | 90.01 | 83.88 | 0.60 | 89.06 | 16:59 | −0.45% | +10.0 |
| CRWV | 44.15 | +3.71% | 44.52 | 40.88 | 0.57 | 43.75 | 16:59 | −0.91% | +11.7 |
| OUST | 28.23 | +9.55% | 28.27 | 26.30 | 0.53 | 28.20 | 16:58 | −0.11% | +18.6 |
| KRMN | 30.91 | +5.60% | 31.35 | 29.67 | 0.70 | **31.10** | 16:58 | +0.61% | +5.7 |
| CRDO | 115.57 | +8.22% | 116.40 | 104.73 | 0.56 | 115.22 | 16:59 | −0.30% | +15.7 |
| KTOS | 30.39 | +4.97% | 30.61 | 29.56 | 0.40 | 30.34 | 16:15 | −0.18% | +13.0 |

**Table notes:**
- \* % change is measured against the Wed Nov 25 close. \*\* Week = Fri Nov 27 close vs. the Fri Nov 20 close.
- All values are [F] from Massive.
- **BKSY, VELO, KRMN and KTOS** traded fewer than 20k shares after hours, so treat their extended-hours prints as noise. [O]
- **[F] Corrections to Friday night's report** (it used the Twelve Data feed):
  - RKLB close 50.88 (not 50.95)
  - MRVL 140.54 (not 141.01)
  - CRDO 115.57 (not 116.30)
  - MU 646.95 (not 645.76)
  - SPY 728.32 and QQQ 650.99
- **[O] The watchlist's best weekly gains were OUST (+18.6%), CRDO (+15.7%), ASTS (+15.4%) and MRVL (+14.9%).** All of them came on sub-average volume.

### 2. Setup check

**a) This morning's brief (Sat Nov 28).** Its levels are for Monday. **With no session today, every setup is ⚪ Not triggered.** Nothing could be invalidated either.

**b) Re-grading Friday's setups against official data:**

| Ticker | Friday's setup | Official data | Verdict |
|---|---|---|---|
| QQQ filter | Close above 651 | 650.99 | ⚪ **Not triggered** (missed by $0.01) |
| RKLB | Zone $45–47.5, or close above $48.8 on ≥1.2× volume | Low 47.47 (zone touched by $0.03); close 50.88 on **0.54×** | 🟢 **Zone fill triggered.** The volume breakout was **not** confirmed. |
| ASTS | Zone $23.8–25.0 | Low 24.65 | 🟢 **Triggered** (pullback entry) |
| MU | Daily close above $630 | 646.95 | 🟢 **Triggered** (confirmation) |
| CRDO | Zone $100–107; close above $107 | Low 104.73; close 115.57 | 🟢 **Triggered** |
| KTOS | Close above $29.75 | 30.39 | 🟢 **Triggered** (confirmation; zone not filled) |
| KRMN | Close above $30.85 | **30.91**; after hours 31.10 | 🟢 **Triggered.** Official close confirms it, but by only $0.06. |
| MRVL | Zone $126–132 | Low 132.32 | 🟡 **Confirmation triggered; zone not filled** |
| NBIS / OUST / BKSY / RDW / CRWV | Close above 90.5 / 28.75 / 17.90 / 6.65 / 48.3 | 89.46 / 28.23 / 17.40 / 6.43 / 44.15 | ⚪ **Not triggered** |

**No stops were hit, and no setups were invalidated.** [F]

### 3. Earnings, filings and material news (since Fri 13:00 ET, including after hours and the weekend)

**SEC EDGAR [F]:** Only RKLB filed anything new. No other watchlist name filed an 8-K, S-3, 424B or Form 4 dated Nov 26 or later.

| Ticker | Item |
|---|---|
| **RKLB** | **Two Form 4s, accepted Fri Nov 27 at 19:02–19:03 ET.** Both are sales on **Nov 25** under **Rule 10b5-1 plans adopted Sep 19, 2025**. [F] |
| | • **Frank Klein (COO):** 36,860 shares at weighted averages of $42.67–47.57, about **$1.66M** (my calculation). He holds 844,487 shares afterwards. [EDGAR](https://www.sec.gov/Archives/edgar/data/1819994/000200101126000159/) |
| | • **Arjun Kampani (SVP & General Counsel):** 6,254 shares at $42.67–47.77, about **$0.28M**. He holds 237,130 shares afterwards. [EDGAR](https://www.sec.gov/Archives/edgar/data/1819994/000200101126000158/) |
| | **[O]** These are pre-scheduled sales into the Nov 25 low, and they follow the Nov 23 batch. They add to the insider-supply overhang but don't change the thesis. |
| RDW | [Reported] Friday's +9% move had no company news. Motley Fool links it to positioning ahead of LANDEURO (Dec 3–4). [Fool](https://www.fool.com/investing/2026/11/27/why-did-redwire-stock-pop-on-friday/) |
| MU | Commentary only: a sector bounce, with SanDisk +16%. [Fool](https://www.fool.com/coverage/stock-market-today/2026/11/27/stock-market-today-nov-27-sandisk-surges-16-as-memory-stocks-rebound-from-ai-driven-selloff/) |
| Sector (MU, MRVL, CRWV, NBIS, CRDO) | **[Reported] Nvidia governance.** Huang left as CEO and then returned. The board was reported to be investigating, and Huang testifies before the Senate Banking Committee **Thu Dec 3 at 10:00 ET**. This is headline risk for AI-infrastructure sentiment. [Fool](https://www.fool.com/investing/2026/11/27/nvidias-key-man-problem/), [Newsquawk](https://www.newsquawk.com/headlines/week-in-focus-nov-30th-dec-4th-2026-highlights-include-us-nfp-ism-pmis-nvda-hearings-and-the-spanish-election) |
| BKSY, ASTS, MRVL, VELO, NBIS, CRWV, OUST, KRMN, CRDO, KTOS | **No material news.** Only opinion and comparison pieces (for example, [CRWV](https://www.fool.com/investing/2026/11/28/coreweave-is-down-40-this-year-is-this-a-once-in-a-lifetime-buying-opportunity/), [RKLB vs. FLY](https://www.fool.com/coverage/better-buy/2026/11/28/firefly-aerospace-vs-rocket-lab-which-space-infrastructure-stock-is-a-better-buy-for-2027/)). |

**No earnings releases** came from any watchlist name.

### 4. Technical update (official Fri close; Massive dailies) [F]

| Ticker | Close | 20d | 50d | 100d | 200d | RSI | MACD hist. (prev → now) | ATR % |
|---|---|---|---|---|---|---|---|---|
| SPY | 728.32 | 738.3 | 757.2 | 758.4 | **733.3** | 45.0 | −2.92 → −1.54 | 2.3 |
| QQQ | 650.99 | 663.5 | 705.7 | 707.9 | 683.7 | 44.0 | −2.50 → −0.92 | 3.6 |
| SMH | 440.06 | 470.5 | 538.7 | 552.1 | 525.8 | 41.1 | −3.27 → −1.67 | 7.2 |
| RKLB | 50.88 | 54.07 | 60.06 | 65.16 | 77.23 | 45.2 | −0.95 → −0.64 | 10.7 |
| BKSY | 17.40 | 19.81 | 20.08 | 22.25 | 26.84 | 42.7 | −0.65 → −0.58 | 11.5 |
| RDW | 6.43 | 7.17 | 8.76 | 9.73 | 10.70 | 41.0 | −0.10 → −0.05 | 10.6 |
| ASTS | 26.85 | 30.98 | 43.33 | 53.44 | 70.15 | 38.0 | −0.08 → **+0.17** | 13.0 |
| MRVL | 140.54 | 151.07 | 213.01 | 214.47 | 189.70 | 39.5 | +0.23 → **+1.24** | 10.8 |
| MU | 646.95 | 728.44 | 888.86 | 907.82 | 777.66 | 40.3 | −7.77 → −4.91 | 10.8 |
| VELO | 3.38 | 4.48 | 7.09 | 9.53 | 12.41 | 33.7 | −0.02 → +0.03 | 17.1 |
| NBIS | 89.46 | 118.56 | 171.55 | 191.68 | 179.75 | 35.2 | −1.76 → −1.01 | 18.9 |
| CRWV | 44.15 | 48.76 | 65.00 | 75.12 | 87.00 | 40.8 | +0.13 → +0.26 | 15.6 |
| OUST | 28.23 | 31.04 | 34.28 | 36.51 | 33.23 | 44.9 | −0.78 → −0.55 | 12.0 |
| KRMN | 30.91 | 36.75 | 35.21 | 41.75 | 57.46 | 41.0 | −1.39 → −1.17 | 9.8 |
| CRDO | 115.57 | 126.16 | 163.82 | 189.64 | 180.80 | 42.1 | −0.48 → **+0.26** | 12.9 |
| KTOS | 30.39 | 33.60 | 38.89 | 45.33 | 57.17 | 38.1 | −0.42 → −0.18 | 6.9 |

**What the table shows:**
- **[F] Every ticker closed below its 20-, 50-, 100- and 200-day SMAs.** SPY is 0.7% below its 200-day.
- **[F] MACD histograms that are positive:** MRVL, ASTS, CRDO, CRWV and VELO. Every other histogram is improving, but still negative.
- **[O] No breakout on volume.** Friday's RVOL never exceeded 0.73×.

**Levels changed or reconfirmed [O]:**
- **QQQ 651.3** is the line in the sand (Friday's high).
- **New support:**
  - RKLB 47.5–48.8
  - MU 630 (the reclaimed pivot) / 607 (Friday's low)
  - MRVL 132.3 (gap)
  - CRDO 104.7–107
  - ASTS 24.65
- **Resistance:** OUST 28.3–28.75, NBIS 90.0–90.5, BKSY 17.6–17.9.

### 5. Plan for Mon Nov 30 [O unless labeled]

**Market filter:**
- **QQQ daily close above 651** gives broad confirmation and allows half size.
- **QQQ below 636.7** (Friday's low) is a warning.
- **QQQ below 606** means stand aside.
- SPY needs to reclaim its **733 200-day**.
- Friday's thin volume means Monday's volume matters more than its price.

| Ticker | Signal | Entry zone | Stop | T1 / T2 | Note |
|---|---|---|---|---|---|
| **MU** | **POTENTIAL BUY (triggered)** | $630–640 retest holding 630 (deeper zone $600–620) | $604 (deeper-zone stop $540) | $707 / $728 (20d) | Don't chase above $655. Earnings Dec 17 [F per co. IR]. |
| **RKLB** | **POTENTIAL BUY (zone filled)** | $48.8–50.0 retest | $46.80 | $54.1 (20d) / $60 (50d) | Holders from the $45–47.5 fill: stop at $46.80. A close above $55 on ≥1.5× volume adds size. |
| **ASTS** | **HOLD (triggered)** | Add on a close above $27.40 | $24.40 | $28.5 / $31.0 | Launch-date headlines are the swing factor. |
| **KRMN** | **POTENTIAL BUY (triggered)** | $30.0–31.0 | $29.20 | $33.25 / $35.2 (50d) | Needs Monday to hold above $30.85. Dec 11 CR deadline [E]. |
| **KTOS** | **POTENTIAL BUY (triggered)** | $29.6–30.4 | $28.40 | $31.6 / $33.6 | T2 is the real objective. |
| **CRDO** | **HOLD, half size; no adds** | — | $103.90 | $122.5 / $131 | **Earnings Tue Dec 1 after the close** (call 2pm PT) [F per co. IR]. Consider trimming at $120–122.5. |
| **MRVL** | **POTENTIAL BUY, event-binary** | $134–138.5, quarter size at most, or wait for the print | $129.90 | $150 / $155 | **Earnings Tue Dec 1 after the close** (call 1:30pm PT) [F]. Skipping the print is valid. |
| **BKSY** | **HOLD / MONITOR** | Close above $17.90, or $16.0–16.8 pullback | $15.90 | $20.1 / $22.5 | **Investor Day Wed Dec 2, 8:00 ET** [F] |
| **OUST** | **HOLD / MONITOR** | Close above $28.75, or $25.5–26.5 pullback | $26.20 / $22.00 | $31.0 / $34.3 | |
| **NBIS** | **HOLD / MONITOR** | Close above $90.5 (one-third size) | $83.50 | $97.8 / $110 | Nvidia and Microsoft headline risk |
| **RDW** | **AVOID** | Revisit on a close above $6.65 with volume | — | — | |
| **CRWV** | **AVOID** | Revisit on a close above $48.3 | — | — | Leverage |
| **VELO** | **AVOID** | — | — | — | |

**Key events:**

| When | Event | Status |
|---|---|---|
| Nov 28 – Dec 10 | Fed blackout (FOMC Dec 8–9): no Fed speakers | [E] calendar rule |
| Mon Nov 30 | Chicago PMI, Dallas Fed survey; Nvidia GTC DC (Nov 30 – Dec 3); Rubrik earnings; month-end flows | [E] / [Reported] |
| **Tue Dec 1** | **ISM Manufacturing** (consensus 55.2 vs. 55.5 prior), **JOLTS** 10:00 ET; **MRVL and CRDO** after the close; Okta | [Reported] [Newsquawk](https://www.newsquawk.com/headlines/week-in-focus-nov-30th-dec-4th-2026-highlights-include-us-nfp-ism-pmis-nvda-hearings-and-the-spanish-election), [Seeking Alpha](https://seekingalpha.com/article/4972629-salesforce-marvell-to-headline-earnings-next-week) |
| Wed Dec 2 | ADP; **BKSY Investor Day**; Salesforce and Snowflake earnings | [Reported] / [F] |
| Thu Dec 3 | ISM Services; **Huang's Senate testimony 10:00 ET**; LANDEURO (RDW, Dec 3–4) | [Reported] |
| **Fri Dec 4** | **November payrolls** (consensus 90K vs. 165K prior; unemployment rate 4.1%) | [Reported] |
| Wed Dec 9 | FOMC: a 25bp **hike** is reported as fully priced | [Reported] |

**No watchlist earnings on Monday.**

---

*Data limitations: extended-hours prints on thin names are noise. Consensus figures come from secondary sources. Verify prices with your broker before acting.*
