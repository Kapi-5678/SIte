## 🌙 Post-Market Briefing: Sunday, December 6, 2026 (weekend edition, no US session)

**Data notes (read first)**
- **US markets were closed today (Sunday).** Massive `/v1/marketstatus/now` returned `"market":"closed"` at 16:32 ET. The latest daily candle for every symbol is **Fri Dec 4**. There is **no new session to recap** and no setup could trigger.
- This edition **re-verifies Friday's official data**, checks **weekend filings and news** (Dec 5 21:00 UTC → Dec 6 21:45 UTC), adds the **three candidates from this morning's brief (FLY, AVAV, APLD)**, and sets the plan for **Mon Dec 7**.
- **Sources:**
  - **Prices:** Massive daily aggregates (Jun 2025 → Dec 4), `/v1/open-close/{t}/2026-12-04` (official OHLC plus the `afterHours` field), and 1-minute bars for timestamps.
  - **Filings:** SEC EDGAR submissions API, covering all 13 names plus NVDA.
  - **News:** Massive `/v2/reference/news` and web search.
  - Twelve Data was not needed.
- **Retrieved:** 2026-12-06, 21:32–22:05 UTC (23:32–00:05 Bucharest).
- **Morning brief checked:** `reports/2026-12-06-market-intelligence.md` (branch `claude/pensive-clarke-qz3cvi`; it is not on this branch).
  - Its extra candidates are **FLY, AVAV and APLD**.
  - Yesterday's post-market note (`reports/2026-12-05-post-market.md`, branch `claude/confident-hypatia-*`) tracked a different candidate set and Friday's fills. Those are referenced only where relevant.
- **Labels:** **[F]** = fact (sourced, or computed from data) · **[E]** = estimate, calendar rule or unconfirmed report · **[O]** = my opinion. This is educational analysis, not personalised advice.

---

### 🧭 Three takeaways
1. **[F] Quiet weekend: no 8-K, Form 4, S-3/424B or earnings from any of the 13 names since Friday's close. Weekend news flow was commentary only.**
   - So Monday's open will be driven by **Friday's after-hours damage** and the **macro and NVDA overhang**, not by company news.
   - **Friday's after-hours prints were below the close:** SPY 723.30 (−0.7%), QQQ 647.61 (−1.0%), SMH 432.15 (−2.0%), MU 710.10 (−2.3%), MRVL 147.14 (−3.1%) and NBIS 98.73 (−2.9%). Most of the drop came after NVIDIA's 16:45 ET NT 10-Q filing.
2. **[F/E] This week has three binary events in 48 hours:**
   - **FOMC on Wed Dec 9** (a 25bp hike is about 96% priced [E]), with **Broadcom (AVGO) earnings after the close the same day** ([Broadcom IR](https://investors.broadcom.com/news-releases/news-release-details/broadcom-inc-announce-fourth-quarter-and-fiscal-year-2026)). AVGO is the main read-through for MRVL, MU, NBIS, CRWV and APLD.
   - **The NVDA 10-Q extension ends around Dec 9 [E].**
   - **November CPI comes out Thu Dec 10.**
   - Separately, **AVAV reports Tue Dec 8 after the close** ([Finviz/BusinessWire](https://finviz.com/news/427013/aerovironment-inc-to-announce-second-quarter-of-fiscal-year-2027-earnings-and-host-conference-call)).
3. **[O] Monday plan: no buys in the first hour. Watch SMH 437 as the go/no-go line.**
   - Three zones from the morning brief are close to Friday's after-hours prints: **MRVL 142–146** (AH 147.14), **MU 690–710** (AH 710.10) and **NBIS 95–99** (AH 98.73). **Each still needs its confirmation. Do not buy the open.**
   - **RKLB (AH 54.85) and FLY (AH 21.07) are still above their pullback zones.**

---

### 1. Session recap: no session today. Reference data is the Fri Dec 4 official close plus extended hours [F]

| Ticker | Close | % chg | High | Low | RVOL | Last ext-hrs print | Time (ET) | vs close |
|---|---|---|---|---|---|---|---|---|
| SPY | 728.08 | −1.50% | 736.20 | 725.66 | 0.86 | 723.30 | 19:59 | −0.66% |
| QQQ | 654.41 | −2.64% | 663.93 | 652.06 | 0.88 | 647.61 | 19:59 | −1.04% |
| SMH | 440.79 | −6.05% | 448.00 | 437.07 | 0.82 | 432.15 | 19:59 | −1.96% |
| RKLB | 55.93 | −6.98% | 60.09 | 55.83 | 0.64 | 54.85 | 19:59 | −1.93% |
| BKSY | 16.08 | −7.69% | 17.17 | 15.96 | 0.72 | 15.98 | 19:56 | −0.62% |
| RDW | 6.86 | −6.54% | 7.27 | 6.80 | 0.79 | 6.74 | 19:58 | −1.75% |
| ASTS | 27.94 | −8.06% | 29.99 | 27.17 | 0.66 | 27.32 | 19:59 | −2.22% |
| MRVL | 151.91 | −5.91% | 155.09 | 147.83 | 0.88 | 147.14 | 19:59 | −3.14% |
| MU | 727.08 | −4.47% | 743.43 | 705.61 | 0.94 | 710.10 | 19:59 | −2.34% |
| VELO | 3.26 | −8.94% | 3.57 | 3.26 | 0.66 | 3.27 | 19:59 | +0.31% |
| NBIS | 101.65 | −11.49% | 107.30 | 99.50 | 0.81 | 98.73 | 19:59 | −2.87% |
| CRWV | 47.94 | −12.23% | 50.83 | 46.98 | 0.74 | 46.46 | 19:59 | −3.09% |
| OUST | 31.49 | −7.68% | 33.25 | 31.11 | 0.62 | 30.99 | 19:54 | −1.59% |
| FLY | 21.45 | −6.04% | 22.58 | 21.17 | 0.60 | 21.07 | AH field* | −1.77% |
| AVAV | 104.06 | −4.23% | 111.18 | 103.44 | 0.61 | 102.12 | 19:56 | −1.86% |
| APLD | 14.49 | −10.39% | 15.47 | 14.34 | 0.89 | 14.20 | AH field* | −2.00% |

**Table notes:**
- All closes, highs, lows and RVOL were re-pulled today from Massive daily candles. They match last night's table exactly.
- Ext-hours prints for the first 13 rows come from Massive 1-minute bars (cross-checked in the Dec 5 note).
- \*For FLY and APLD, the price is Massive's `afterHours` field. I did not pull the 1-minute timestamp, to stay within the rate limit.
- **RVOL** = Friday's volume ÷ the prior 20-day average.

---

### 2. Setup check: this morning's brief (`2026-12-06-market-intelligence.md`) [F]

**No session, so nothing could trigger.** Where Friday's last after-hours print sits relative to each zone:

| Ticker | Brief zone / confirmation | Stop | Last ext-hrs | Status |
|---|---|---|---|---|
| RKLB | 51.0–53.0; daily close above 51 plus a 4H higher low | 47.40 | 54.85 | ⏳ Not triggered. 1.85 above the zone |
| BKSY | No trade. Reassess on a reclaimed sweep of 14.62, or a close above 17.50 | — | 15.98 | — **Below the 16.0 support in AH.** A regular-session close below 16.0 would confirm the breakdown toward 14.6 |
| RDW | 6.00–6.30; 4H higher low above 5.40 | 5.35 | 6.74 | ⏳ Not triggered |
| ASTS | 25.5–26.6; holds 26.5 plus a 4H reversal | 22.30 | 27.32 | ⏳ Not triggered. 0.7 above the zone |
| **MRVL** | 142–146; 4H higher low above 141.8 plus a positive AVGO reaction | 132.50 | **147.14** | ⏳ Not triggered. **1.1 above the zone.** The AVGO condition can't be met before Dec 9 evening |
| **MU** | 690–710; holds 686 on a daily close, and 1H turns up | 645 | **710.10** | ⏳ Not triggered. **At the top of the zone** |
| VELO | Avoid | — | 3.27 | — |
| **NBIS** | 95–99; holds 95 plus a 4H reversal before Dec 11 | 83.50 | **98.73** | ⏳ Not triggered. **Inside the zone in AH**, but the confirmation is still needed |
| CRWV | 43–45; higher low above 40.6, after FOMC | 39.20 | 46.46 | ⏳ Not triggered |
| OUST | 29.0–30.0; 4H higher low | 26.20 | 30.99 | ⏳ Not triggered. 1.0 above the zone |
| FLY | 19.8–20.4 | 18.30 | 21.07 | ⏳ Not triggered. 0.67 above the zone |
| AVAV | 100–102, only if it holds after the Dec 8 report | 92.50 | 102.12 | ⏳ Not triggered. Waiting for earnings |
| APLD | 13.0–13.5; 4H higher low | 11.90 | 14.20 | ⏳ Not triggered |

**Fills from earlier briefs** (MU about 727, KTOS, COHR; see the Dec 5 note) are unchanged with no session. **COHR** is still flagged **at risk**: its AH print of 236.03 is below 238.

---

### 3. Earnings, filings and material news (Fri Dec 4 after-hours → Sun Dec 6) [F]

**Earnings:** none.

**SEC EDGAR** (all 13 names plus NVDA, filings dated Dec 4 onward):
- **No new filings since Friday evening** from any watchlist or candidate name. That means no 8-K, no Form 4 and no S-3/424B/ATM filings.
- Already reported Friday:
  - **RKLB Form 4:** the CAO sold 655 shares at $57.11 on Dec 2. Not material ([filing](https://www.sec.gov/Archives/edgar/data/1819994/000200101126000163/)).
  - **NVDA NT 10-Q** at 16:45 ET Dec 4: material weaknesses in internal controls; prior internal-controls conclusions "should no longer be relied upon"; Taiwan export-compliance review ([filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm)).

**Per ticker:**

| Ticker | News |
|---|---|
| RKLB, ASTS | No material news. Commentary only ([Motley Fool](https://www.fool.com/investing/)) |
| BKSY, RDW, VELO, OUST | No material news |
| MRVL | No material news. Opinion pieces only ([price prediction](https://www.fool.com/investing/2026/12/06/prediction-this-will-be-marvells-stock-price-by-the-end-of-2027/), ["stocks to sell"](https://www.fool.com/investing/2026/12/06/3-popular-ai-stocks-to-sell-before-they-fall-up-to-94-in-2027-according-to-wall-street/)) |
| MU | No material news. Commentary repeats the known points: 26 strategic customer agreements, some running to 2031, and tighter supply expected in 2027–28 ([Motley Fool](https://www.fool.com/investing/2026/12/06/micron-technology-has-incredible-news-for-investors-is-this-a-signal-to-buy-the-stock-hand-over-fist/)) |
| NBIS, CRWV | No company news. Mentioned in a piece on NVDA's equity portfolio ([Motley Fool](https://www.fool.com/investing/2026/12/06/nvidia-massive-investment-portfolio-is-really-a-bet-on-4-companies/)) |
| FLY | No company news. Sector item: Northrop is seeking SpaceX help for its new rocket ([Motley Fool](https://www.fool.com/investing/2026/12/06/northrop-grumman-s-new-space-rocket-still-not-ready-for-primetime-so-it-s-asking-spacex-for-help/)) |
| AVAV | No news. **Earnings Tue Dec 8 after the close, call at 16:30 ET (CONFIRMED)** ([Finviz](https://finviz.com/news/427013/aerovironment-inc-to-announce-second-quarter-of-fiscal-year-2027-earnings-and-host-conference-call)) |
| APLD | No material news |

**NVDA context [E, secondary]:**
- Weekend coverage says the 10-Q delay is tied to an **independent board investigation into the CEO's relationship with a former executive of Megaspeed, a customer suspected of chip smuggling to China** ([Motley Fool](https://www.fool.com/investing/2026/12/06/nvidia-s-q-10-report-is-late-here-s-what-you-need-to-know/)). **This is not confirmed by NVIDIA.**
- For comparison, NVDA's 2006 late filing (stock-option review) lasted about 11 weeks and ended with a restatement ([Motley Fool](https://www.fool.com/investing/2026/12/06/nvidia-is-expected-to-miss-its-10-q-deadline-here-s-what-happened-the-last-time-in-2006/)).
- **[O]** The headline risk for AI semis and AI cloud stays elevated until NVDA files.

---

### 4. Technical update: unchanged from Friday's close [F computed; interpretation O]

There was no new daily bar, so all levels from last night's note still hold. Here are the indicators for the full watchlist plus today's candidates:

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (prev) | 20d range |
|---|---|---|---|---|---|---|---|---|
| SPY | 728.08 | 734.08 ❌ | 753.89 ❌ | 757.52 ❌ | 734.65 ❌ | 44.7 | +2.10 (+2.52) | 686.75–763.04 |
| QQQ | 654.41 | 659.77 ❌ | 698.30 ❌ | 705.09 ❌ | 685.23 ❌ | 45.2 | +3.94 (+4.58) | 606.23–695.57 |
| SMH | 440.79 | 459.54 ❌ | 524.77 ❌ | 544.95 ❌ | 526.97 ❌ | 42.7 | +4.48 (+5.38) | 393.88–516.65 |
| RKLB | 55.93 | 55.44 ✅ | 58.80 ❌ | 64.07 ❌ | 76.90 ❌ | 50.4 | +0.99 (+1.10) | 42.12–68.26 |
| BKSY | 16.08 | 19.84 ❌ | 19.58 ❌ | 21.87 ❌ | 26.75 ❌ | 39.1 | −0.28 (−0.23) | 14.62–24.92 |
| RDW | 6.86 | 7.01 ❌ | 8.32 ❌ | 9.58 ❌ | 10.68 ❌ | 45.5 | +0.15 (+0.16) | 5.39–8.71 |
| ASTS | 27.94 | 29.29 ❌ | 40.16 ❌ | 51.41 ❌ | 68.79 ❌ | 41.1 | +1.05 (+1.13) | 22.50–38.20 |
| MRVL | 151.91 | 147.71 ✅ | 202.65 ❌ | 210.87 ❌ | 191.56 ❌ | 44.9 | +5.32 (+5.43) | 117.80–174.53 |
| MU | 727.08 | 708.67 ✅ | 855.29 ❌ | 896.16 ❌ | 785.49 ❌ | 47.9 | +16.16 (+15.56) | 548.13–827.58 |
| VELO | 3.26 | 3.94 ❌ | 6.34 ❌ | 9.07 ❌ | 12.24 ❌ | 34.5 | +0.16 (+0.18) | 2.75–6.35 |
| NBIS | 101.65 | 108.99 ❌ | 158.66 ❌ | 186.46 ❌ | 179.86 ❌ | 42.3 | +3.96 (+3.91) | 75.60–160.21 |
| CRWV | 47.94 | 48.90 ❌ | 61.46 ❌ | 73.47 ❌ | 85.90 ❌ | 45.4 | +1.49 (+1.75) | 37.40–62.02 |
| OUST | 31.49 | 31.56 ❌ | 33.63 ❌ | 36.01 ❌ | 33.57 ❌ | 50.1 | +0.61 (+0.66) | 22.25–40.38 |
| FLY | 21.45 | 21.56 ❌ | 20.33 ✅ | 21.31 ✅ | 26.65 ❌ | 52.6 | +0.18 (+0.20) | 16.31–27.00 |
| AVAV | 104.06 | 105.53 ❌ | 119.84 ❌ | 139.23 ❌ | 163.73 ❌ | 45.9 | +1.82 (+1.67) | 84.27–128.51 |
| APLD | 14.49 | 14.77 ❌ | 18.56 ❌ | 23.09 ❌ | 28.87 ❌ | 45.2 | +0.47 (+0.52) | 10.78–18.60 |

The tick or cross after each moving average shows whether the close is above (✅) or below (❌) it. RSI is the 14-day Wilder RSI. The MACD histogram uses 12/26/9.

**Breakouts and breakdowns on volume [F]:** none. Every name traded below its 20-day average volume Friday.

**[O] Read:**
- MACD histograms are positive but shrinking almost everywhere, so momentum is fading, not reversing.
- Rising-histogram exceptions: **MU, NBIS** (marginal) and **AVAV**.
- Negative histogram: **BKSY**.
- **FLY is the only name above its 50- and 100-day averages, with a positive MACD line.** It is still the relative-strength leader.

**Levels that matter Monday:** these come from Friday's after-hours action and are unchanged since last night.
- **SMH:** 437 to reclaim (AH was 432); supports at about 416 [E], then 394–400.
- **QQQ:** 652, then about 640.
- **MU:** 705–710.
- **MRVL:** 142.
- **NBIS:** 95.
- **CRWV:** 46.9.
- **BKSY:** 16.0.
- **COHR:** 238 / 228.

---

### 5. Plan for Mon Dec 7 [O]

**Stance: defensive, with gap-down risk from Friday's after-hours.**
- No entries before about 10:30 ET.
- New longs only if **SMH reclaims 437** in the regular session and holds it into the afternoon.
- Size at a quarter to half of normal.
- Most semis and AI-cloud entries are better done **after FOMC and AVGO (Wed evening)** than before.

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 |
|---|---|---|---|---|
| RKLB | **POTENTIAL BUY on pullback** | 51.0–53.0 plus a 4H higher low. Alternative: close above 61.5 on RVOL above 1.5 | 47.40 | 61.4 / 68.3 |
| FLY | **POTENTIAL BUY on pullback** | 19.8–20.4 | 18.30 | 23.5 / 27.0 |
| MU | **POTENTIAL BUY (confirmation)** | 690–710; must hold 686 on a daily close. Earnings Dec 17 | 645 | 775 / 827.6 |
| MRVL | **WAIT FOR CONFIRMATION** | 142–146 plus a 4H higher low. Prefer after AVGO (Dec 9) | 132.50 | 165.8 / 174.5 |
| OUST | POTENTIAL BUY | 29.0–30.0 plus a 4H higher low | 26.20 | 34.7 / 40.4 |
| NBIS | HOLD / MONITOR | 95–99, holds 95 with a 4H reversal. Nasdaq-100 list Dec 11 [speculative] | 83.50 | 116.9 / 158 |
| ASTS | HOLD / MONITOR | 25.5–26.6 after a reversal | 22.30 | 31.4 / 38.2 |
| RDW | HOLD / MONITOR | 6.00–6.30. Spacepower conference Dec 8–10 | 5.35 | 7.55 / 8.70 |
| CRWV | HOLD / MONITOR, lean avoid | 43–45, only after FOMC. A break below 46.9 confirms weakness | 39.20 | 54.6 / 62.0 |
| AVAV | HOLD until earnings (Tue AMC) | 100–102 only if it holds after the report | 92.50 | 111.2 / 128.5 |
| APLD | HOLD / MONITOR | 13.0–13.5 plus a 4H higher low | 11.90 | 16.8 / 18.6 |
| BKSY | **AVOID** | A close below 16.0 confirms a move toward 14.6 | — | — |
| VELO | **AVOID** | — | — | — |

**Index levels:**
- SPY: support 723, then about 717 [E]; resistance 734–735 (200-day).
- QQQ: support 647.6, then about 640 [E]; resistance 660.
- SMH: support 432, then about 416 and 394; resistance 437, then 459.5.

**Key events:**

| Date | Event | Status |
|---|---|---|
| Mon Dec 7 | Consumer credit (15:00 ET). No watchlist earnings | Calendar [E] |
| Dec 5–10 | **Fed blackout**, so no Fed speakers until after the decision | Standard practice |
| Tue Dec 8 | FOMC day 1. **AVAV FQ2 earnings after the close** (16:30 ET call). Redwire at Spacepower (Dec 8–10) | AVAV [F]; RDW [F] |
| **Wed Dec 9** | **FOMC decision 14:00 ET** and press conference (about 96% priced for 25bp [E]). **AVGO Q4 after the close** | AVGO [F, Broadcom IR] |
| ~Wed Dec 9 | End of the NVDA 10-Q extension | 12b-25 rule [E] |
| **Thu Dec 10** | **November CPI** (08:30 ET) | [E] |
| Fri Dec 11 | Nasdaq-100 reconstitution announced (NBIS candidate) | [E] |
| Dec 16 | OUST at the Northland conference | [E] |
| **Thu Dec 17** | **MU FQ1 earnings** | [F] |

---
*Report generated Dec 6, 2026, at about 22:05 UTC. Prices are from Massive (official Dec 4 data). Indicators are computed in-house. Items marked [E] are single-source, rule-based or unverified. Not personalised investment advice.*
