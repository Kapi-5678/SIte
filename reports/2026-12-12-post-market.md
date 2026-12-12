## 🌙 Post-Market Briefing: Saturday, December 12, 2026 (weekend edition, no US session)

**Data notes (read first)**
- **US markets were closed today (Saturday).** Massive `/v1/marketstatus/now` returned `"market":"closed"` at 16:32 ET. The latest session is **Fri Dec 11**. There is **no new session to recap**, and no setup could trigger, stop out or hit a target today.
- This edition **re-verifies Friday's official data** (close, high/low, RVOL, last after-hours print with timestamp), checks **filings and news from Fri Dec 11 16:00 ET → Sat Dec 12 ~17:00 ET**, and sets the plan for **Mon Dec 14**.
- **Sources:**
  - **Prices:** Massive daily aggregates (adjusted, Sep 2025 → Dec 11), `/v1/open-close/{t}/2026-12-11` (official OHLC and the `afterHours` field), and Dec 11 1-minute bars for the last 16:00–20:00 ET print and its timestamp. Every close matched the open-close endpoint. Twelve Data was not needed.
  - **Filings:** SEC EDGAR submissions API, all 13 names, filings dated Dec 10 onward.
  - **News:** Massive `/v2/reference/news` (180 articles since Dec 11 21:00 UTC) plus web search.
- **Retrieved:** 2026-12-12, 21:32–22:10 UTC (23:32–00:10 Bucharest).
- **Morning brief checked:** `reports/2026-12-12-market-intelligence.md` (branch `claude/pensive-clarke-j8d07y`; not on this branch). Its extra candidates are **KTOS, CRDO and TER**.
- **Labels:** **[F]** fact (sourced, or computed from data) · **[E]** estimate, tentative calendar or single source · **[O]** my opinion. Educational analysis, not personalised advice.
- **Corrections to Friday's post-market note:** that note used Twelve Data with incomplete intraday volume and only 30–45 minutes of after-hours data. Final Massive figures differ slightly. **SPY closed 705.29, not 705.35. SMH closed 427.03, not 427.33.** RVOL is now available for every name (table below).

---

### 🧭 Three takeaways
1. **[F] CRWV has its first session since the Nasdaq-100 deletion on Monday, and Friday's after-hours did not price it in.**
   - Nasdaq announced the annual reconstitution after Friday's close ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/12/3420290/6948/en/nasdaq-announces-annual-reconstitution-of-the-nasdaq-100-index.html)). CRWV is removed effective before the open on **Dec 21**. NBIS and RKLB stay.
   - CRWV's last after-hours print was **41.28 (+1.3%) at 19:59 ET**, which appears to predate the release.
   - **[O] Expect pressure Monday.** Index selling is concentrated into the **Dec 18** close. The **37.40** 52-week low is 8% below Friday's close. No long position.
2. **[F] Quiet weekend: no 8-K, S-3/424B or earnings from any watchlist name.**
   - The only new filings are three **BKSY Form 4s** (CEO, CFO, GC), all **non-discretionary sell-to-cover sales for RSU tax withholding** at a 15.45 average on Dec 10 ([EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1753539&type=4)). [O] Not a negative signal.
   - **Macro risk eased:** the Senate passed a stopgap **82–14 on Friday night**, funding the government through **Mar 19** ([NPR](https://www.npr.org/2026/12/11/nx-s1-6071977/government-funding-shutdown-deadline-senate-vote)). The annual defense bill (NDAA) was dropped from the package.
3. **[O] This week, MU (Thu Dec 17, after the close) decides the semis trade. Until then: no chasing, buy limits only inside zones.**
   - Friday's after-hours was mildly positive across the board: SPY +0.40%, SMH +0.45%, MU 765.10 (+1.1%).
   - **No watchlist name is inside an entry zone.** The closest are **KTOS** (32.41, zone 30.5–31.5), **MRVL** (148.86, zone 145–147 / 139–145) and **RKLB** (55.84, zone 52.5–55).
   - Data before MU: PPI (Tue), retail sales and flash PMIs (Wed), plus Fed Vice Chair Bowman on Tue and Wed.

---

### 1. Session recap: no session today. Reference is the Fri Dec 11 official close plus after-hours [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL | Last AH print | Time (ET) | vs close |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 705.29 | +0.25% | 711.43 | 701.79 | 37% | 1.04 | 708.11 | 19:59 | +0.40% |
| QQQ | 640.57 | +1.26% | 645.28 | 631.68 | 66% | 1.00 | 642.46 | 19:59 | +0.30% |
| SMH | 427.03 | +3.27% | 430.00 | 413.06 | 82% | 1.05 | 428.97 | 19:59 | +0.45% |
| RKLB | 55.84 | −1.46% | 57.30 | 54.04 | 55% | 0.79 | 56.22 | 19:59 | +0.68% |
| BKSY | 16.50 | −0.24% | 16.59 | 14.93 | 95% | **1.90** | 16.99 | 19:50 | +2.97% |
| RDW | 6.69 | −1.18% | 6.87 | 6.51 | 50% | 1.09 | 6.71 | 19:59 | +0.29% |
| ASTS | 23.91 | −4.09% | 24.81 | 23.58 | 27% | 0.66 | 24.02 | 19:58 | +0.46% |
| MRVL | 148.86 | +2.54% | 150.98 | 142.34 | 75% | 0.65 | 149.80 | 19:59 | +0.63% |
| MU | 756.75 | +6.62% | 764.42 | 719.56 | 83% | 1.17 | 765.10 | 19:59 | +1.10% |
| VELO | 2.88 | −0.35% | 2.97 | 2.74 | 62% | 0.90 | 2.98 | 19:34 | +3.47% |
| NBIS | 84.29 | −6.58% | 91.50 | 82.78 | 17% | 0.76 | 85.14 | 19:59 | +1.01% |
| CRWV | 40.75 | −7.24% | 44.64 | 40.62 | 3% | 0.87 | 41.28 | 19:59 | +1.30% |
| OUST | 27.84 | +0.58% | 28.15 | 26.00 | 86% | 0.94 | 28.10 | 19:59 | +0.93% |
| KTOS | 32.41 | −1.58% | 33.37 | 32.25 | 14% | 0.83 | 32.67 | 19:59 | +0.80% |
| CRDO | 88.39 | +1.86% | 91.17 | 85.03 | 55% | 0.76 | 89.00 | 19:58 | +0.69% |
| TER | 225.77 | +6.78% | 226.48 | 209.00 | 96% | **1.30** | 226.00 | 18:30 | +0.10% |

**Table notes:**
- RVOL = Friday's volume ÷ the prior 20-session average (Massive daily bars).
- The AH price is the last 1-minute bar close between 16:00 and 20:00 ET. It matches Massive's `afterHours` field for every symbol.
- **Week (Dec 4 → Dec 11) [F]:** SPY −3.1%, QQQ −2.1%, SMH −3.1%.
  - Watchlist winners: KTOS +4.9%, MU +4.1%, BKSY +2.6%.
  - Watchlist losers: NBIS −17.1%, CRWV −15.0%, ASTS −14.4%, CRDO −13.6%, VELO −11.7%, OUST −11.6%.

---

### 2. Morning setups (from `2026-12-12-market-intelligence.md`) [F]

**No US session today, so every setup is NOT TRIGGERED by definition.** None was invalidated: no price traded below an invalidation level, because no price traded at all. All setups carry over to Monday, reconciled with Friday's post-market plan in §5.

| Ticker | Morning setup | Status |
|---|---|---|
| RKLB | Buy 52.50–54.00 with 4H confirmation; stop 49.50 | Not triggered (no session). *Friday's 53–55 entry from the Dec 11 brief remains open per that note* |
| BKSY | 15.50–16.00; confirmation close >17.55; stop 14.40 | Not triggered. Friday AH at 16.99 is above the zone |
| RDW | No trade; 6.00 retest idea | Not triggered |
| ASTS | Avoid | n/a |
| MRVL | 139–145 with 4H higher low; stop 132 | Not triggered |
| MU | No position before Dec 17 | No trade (by design) |
| VELO / NBIS / CRWV | Avoid | n/a |
| OUST | 22.50–24.00 retest; stop 21.40 | Not triggered |
| KTOS | 30.50–31.50; stop 28.90 | Not triggered |
| CRDO | Close >96.30 | Not triggered |
| TER | 209–216 retest; stop 199 | Not triggered |

---

### 3. Earnings, filings and material news (Fri 16:00 ET → Sat ~17:00 ET) [F]

**Filings (EDGAR, all 13 names checked):** no 8-K, 10-Q, S-3, 424B or 13D/G was filed after Friday's close. Only BKSY filed (Form 4s).

| Ticker | News |
|---|---|
| RKLB | No material news. Weekend coverage was opinion only ([Motley Fool on the launch deficit](https://www.fool.com/investing/2026/12/12/the-space-launch-deficit-is-getting-bad-and-satellite-customers-are-getting-desperate/)). Still in the Nasdaq-100 after Dec 21. |
| BKSY | **Three Form 4s filed Fri ~18:50 ET:** CEO B. O'Toole sold 25,994 shares, CFO H. Dubois 14,204 and GC C. Lin 12,174. All were sold Dec 10 at a 15.45 weighted average (range 14.95–15.92). The footnotes say these are **sales to cover tax withholding on RSU vesting**. They follow the Form 144s covered Friday ([EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1753539&type=4)). [O] Mechanical, not discretionary. |
| RDW | No material news. |
| ASTS | No material news. |
| MRVL | No material news. (The Dec 10 8-K was the dividend, covered earlier.) |
| MU | No new company news. Opinion pieces on the **$35B buyback** and the Dec 17 report ([Motley Fool](https://www.fool.com/investing/2026/12/12/micron-just-unleashed-up-to-usd35-billion-in-share-buybacks-is-the-stock-a-buy-before-its-dec-17-report/)). Earnings **Thu Dec 17 after the close** ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/11/19/3407102/14450/en/micron-technology-to-report-fiscal-first-quarter-results-on-december-17-2026.html)). |
| VELO | No material news. |
| NBIS | **Retained in the Nasdaq-100** ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/12/3420290/6948/en/nasdaq-announces-annual-reconstitution-of-the-nasdaq-100-index.html)). No other news. [O] This removes a forced-selling risk, but the neocloud financing overhang (Nscale pause, Nvidia 10-Q language) is still there. |
| CRWV | **Removed from the Nasdaq-100**, effective before the open Dec 21 (same release). Weekend coverage: an ARK buying recap ([Motley Fool](https://www.fool.com/investing/2026/12/12/cathie-wood-goes-bargain-hunting-3-ai-stocks-she-s-buying-before-the-new-year/)), opinion only. |
| OUST | No material news. |
| KTOS | No material news. **[F] The NDAA was stripped from the Senate funding package** ([GovExec](https://www.govexec.com/management/2026/12/stopgap-funding-bill-avert-government-shutdown-clears-early-senate-vote/417736/)). [O] Defense-policy timing slips, but appropriations continue under the CR through Mar 19. That is neutral to slightly negative for new-start programs (KTOS, RDW, RKLB defense). |
| CRDO | No material news. |
| TER | No material news. The dividend is payable Dec 16. |

**Macro (weekend):**
- **[F]** The government shutdown was averted. The Senate passed the CR 82–14 late Friday, funding the government through Mar 19, 2027, and sent it to the President ([NPR](https://www.npr.org/2026/12/11/nx-s1-6071977/government-funding-shutdown-deadline-senate-vote), [Yahoo](https://finance.yahoo.com/economy/policy/articles/senate-passes-3-month-funding-015539017.html)).
- **[O]** This removes a tail risk that Friday's after-hours prices probably partly reflected.

---

### 4. Technical update (daily, Fri Dec 11 close) [F indicators / O read]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (prior) | ATR % | Read [O] |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 705.29 | 725.29 | 748.92 | 756.00 | 735.34 | 36.8 | **−1.10 (−0.42)** | 1.9 | Below all four MAs. Bearish momentum is widening. Support 686.75, resistance 711.4, then 725 |
| QQQ | 640.57 | 651.37 | 688.70 | 702.18 | 686.11 | 43.0 | +0.77 (+1.06) | 2.8 | Below all MAs. Positive histogram is fading. 606 support |
| SMH | 427.03 | 443.48 | 506.41 | 537.63 | 527.15 | 42.5 | **+1.25 (+0.94) ↑** | 6.1 | Best momentum of the indexes. 443 (20DMA) is the test, support 413 / 394 |
| RKLB | 55.84 | 54.31 | 57.32 | 63.50 | 76.54 | 49.9 | +0.59 (+0.74) | 7.5 | Above the 20DMA, higher low at 52.91. 57.3, then 61.4 overhead |
| BKSY | 16.50 | 18.07 | 18.99 | 21.57 | 26.66 | 43.0 | −0.11 (−0.17) | 8.4 | **Hammer on 1.9× volume** at the 14.6–15.0 base (third test). Constructive |
| RDW | 6.69 | 6.70 | 7.90 | 9.48 | 10.63 | 44.4 | +0.11 (+0.12) | 7.6 | Pinned to the 20DMA. Range 6.46–7.56 |
| ASTS | 23.91 | 27.08 | 36.79 | 49.75 | 67.35 | 34.5 | +0.40 (+0.58) | 10.9 | Lower highs, 22.50 is the last support |
| MRVL | 148.86 | 145.61 | 191.29 | 208.38 | 193.29 | 45.0 | +3.69 (+3.90) | 8.2 | Holding above the 20DMA, below the 50/200. 157.4 lower high |
| MU | 756.75 | 698.21 | 818.99 | 886.67 | 792.68 | 51.6 | **+14.80 (+12.34) ↑** | 8.7 | Strongest structure. 764–796 resistance (20-day high 796.18), then 793 (200DMA) |
| VELO | 2.88 | 3.30 | 5.54 | 8.68 | 12.07 | 35.0 | +0.11 (+0.11) | 12.5 | Downtrend, 2.65 low |
| NBIS | 84.29 | 97.62 | 144.38 | 181.40 | 179.61 | 37.8 | +2.12 (+2.81) | 13.6 | Broke below 89.4. 75.6 / 73.5 next |
| CRWV | 40.75 | 46.91 | 57.21 | 71.87 | 84.63 | 39.2 | +0.21 (+0.56) | 12.8 | **Closed at the low (3% of range)** below 40.88. 37.40 next |
| OUST | 27.84 | 29.43 | 32.39 | 35.59 | 33.82 | 43.8 | **−0.05 (+0.04), flipped negative** | 10.0 | Long lower wick to 26.00. 29.4–30.5 overhead |
| KTOS | 32.41 | 30.69 | 36.09 | 43.69 | 54.08 | 48.2 | +0.70 (+0.69) | 4.9 | Above the 20DMA. Higher lows at 26.6 / 29.25. Weak close (14% of range) |
| CRDO | 88.39 | 109.48 | 145.32 | 176.87 | 179.74 | 34.7 | −0.69 (−0.73) | 12.7 | New 52-week low (85.03), no base |
| TER | 225.77 | 229.54 | 286.09 | 329.76 | 343.12 | 44.3 | +2.80 (+2.65) ↑ | 8.4 | **+6.8% outside reversal on 1.3× volume**, closing at 96% of the range. 229.5 (20DMA), then 231 / 243 |

*Method: SMA on closes, RSI(14) Wilder, MACD(12,26,9), ATR(14). Computed from Massive adjusted daily bars. All values match the morning brief.*

**Levels that changed:** no new prints since Friday. Friday's level changes stand:
- **CRWV:** 40.88 is now resistance.
- **NBIS:** 89.4 is now resistance.
- **MRVL:** the 20DMA (145.6) is support.
- **MU:** higher low at 719.6.
- **BKSY:** the base held at 14.93.
- **TER:** higher low at 209.0.
- **OUST:** swing low at 26.00.
- **CRDO:** 52-week low at 85.03.

**Volume signals Friday:**
- Bullish: **BKSY reversal (1.9×)** and **TER reversal (1.3×)**.
- **The CRWV and NBIS breakdowns came on below-average volume** (0.87× and 0.76×). [O] Monday's volume will show whether the index news turns that into capitulation.

---

### 5. Plan for Monday, Dec 14 [O unless marked]

**Regime: DEFENSIVE / SELECTIVE.**
- SPY is below its 200DMA with widening negative MACD. SMH has better momentum but is still below its 20DMA.
- Use half size and buy limits inside zones, with confirmation only. **No new semis positions before MU on Dec 17** except the MRVL retest.
- **Go/no-go lines:** SPY **711.4** (Friday's high) and **SMH 443** (20DMA). Reclaiming both on volume would upgrade the regime.

| Ticker | Signal | Entry zone | Confirmation | Stop | T1 / T2 | Notes |
|---|---|---|---|---|---|---|
| **RKLB** | **POTENTIAL BUY** / HOLD if entered Friday | 52.50–55.00 | 1H higher low, or a 4H reversal above 52.9 | 49.50 (new) · 50.50 (Friday entries) | 61.40 / 68.00 | Cancelled on a close below 52.9. Breakout alternative: close >61.5 on ≥1.5× RVOL |
| BKSY | **POTENTIAL BUY (speculative)** | 15.50–16.20 | Hold of 15.0 + 1H higher low; or close >17.55 | 14.40 | 18.00 / 19.15 | AH 16.99 is above the zone. Do not chase. Insider Form 4s are tax sales |
| RDW | HOLD / MONITOR | No adds (6.00 retest only) | Close >7.56 on volume to add | 6.15 (existing) | 7.55 / 7.90 | Range trade |
| ASTS | AVOID | — | Reclaim 27.1 on volume, or sweep-and-reclaim of 22.50 | — | — | A close below 22.50 opens a further leg down |
| **MRVL** | **POTENTIAL BUY on a retest** | 145–147 (20DMA); deep zone 139–142 | 1H/4H higher low holding 145 (or 139) | 139.5 (shallow) · 132 (deep) | 157.4 / 165.8 | From 146: R:R ≈1.8 / 3.0. Lumentum deal overhang limits size |
| **MU** | **WAIT** (no position into Dec 17) | Post-earnings only | Gap and hold above 777–796, then a retest; or a constructive pullback to 700–725 | 735 (breakout) · 645 (pullback) | 825 / 880–890 | Historical average one-day earnings move is about 9.4% [E, Benzinga 10-quarter average]. A pre-print position is a coin flip |
| VELO | AVOID | — | — | — | — | Downtrend, dilution risk |
| NBIS | AVOID → WATCH | Reassess on a close >90–92 | Daily close >92 + 1H higher low | 82.5 | 97.6 / 100.2 | Index retention removes forced selling. 75.6 is the key support |
| **CRWV** | **AVOID** | — | Not before the Dec 18 deletion flow clears; then a reclaim of 44.6 | — | — | **Deletion confirmed [F].** 37.40 is the likely magnet this week |
| OUST | HOLD (Thursday's position, stop 25.90) · new entries WAIT | 26.3–26.8 limit only; deeper 22.5–24.0 | 4H reversal **while in the zone** | 24.8 · 21.4 (deep) | 29.4–30.5 / 34.0 | Daily MACD just turned negative. Northland conference Dec 16 [F per Friday's note] |
| **KTOS** | **POTENTIAL BUY** | 30.50–31.50 | 1H higher low inside the zone | 28.90 | 36.00 / 41.70 | From 31.0: R:R 2.4 / 5.1. Invalidated on a close below 29.25. NDAA delay is a mild headwind |
| CRDO | WAIT | — | Close >96.3 on volume, or a 5-session base above 85 | 84 | 110 / 127.5 | Invalidated on a weekly close below 85 |
| **TER** | **HOLD / MONITOR → POTENTIAL BUY in zone** | 209–216; or close >232 on volume, then a retest | Hold of 209 + 1H higher low | 199 | 243 / 260 | Friday's high-volume outside reversal is the best new chart signal. It also benefits from MU read-through |

**Key events this week:**
- **Mon Dec 14:**
  - Index news: first session after the Nasdaq-100 list (CRWV out, NBIS and RKLB stay) [F].
  - [E] White House committee-of-inquiry meeting on Fed Governor Lisa Cook ([Finviz/Schaeffer's](https://finviz.com/news/432447/the-week-ahead-inflation-data-final-triple-witching-of-2026)).
  - No major data. Fed calendar shows only routine releases ([Fed](https://www.federalreserve.gov/newsevents/2026-december.htm)).
  - No watchlist earnings.
- **Tue Dec 15:**
  - [E] **November PPI** and Empire State survey (8:30 ET).
  - [F] Vice Chair Bowman testifies to Senate Banking at 10:00 ET.
- **Wed Dec 16:**
  - [E] **Retail sales**, industrial production, **flash PMIs**, NAHB.
  - [F] Bowman speech, "Monetary Policy and Supervision" (9:00 ET).
  - OUST at the Northland conference. TER dividend payable.
- **Thu Dec 17:**
  - **[F] MU fiscal Q1 FY27 earnings after the close** (call 2:30 pm MT).
  - [E] Housing starts, Philly Fed, jobless claims.
  - Other earnings this week, days unconfirmed: Nike, Jabil, Lennar, General Mills ([Finviz](https://finviz.com/news/432447/the-week-ahead-inflation-data-final-triple-witching-of-2026)).
- **Fri Dec 18:**
  - **Quad witching and the Nasdaq-100 rebalance at the close** (CRWV selling).
  - [E] UMich final sentiment, leading indicators.
- **Later:**
  - Dec 21: index changes effective.
  - Mid to late Dec: Electron launch of BlackSky Gen-3 6 [E].
  - ~Jan 26–27: next FOMC [E].

---
*Facts are sourced and labelled. Entry zones, stops, targets and signals are [O] opinion derived from Friday's delayed candle data. Not personalised investment advice. No intraday monitoring runs between briefings.*
