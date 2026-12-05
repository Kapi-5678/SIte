## 🌙 Post-Market Briefing: Saturday, December 5, 2026 (weekend edition, no US session)

**Data notes (read first)**
- **US markets were closed today (Saturday).** There is no session to recap. This edition covers:
  - The **official** final data for **Fri Dec 4**, including the full after-hours session to 20:00 ET. Friday night's report used Twelve Data quotes pulled at about 16:45 ET, so it missed the late after-hours selloff described below.
  - Filings and news since Friday's report.
  - The plan for **Mon Dec 7**.
- **Retrieved:** 2026-12-05, 21:35–22:20 UTC (23:35–00:20 Bucharest).
- **Prices:**
  - Massive `/v1/open-close` for 2026-12-04 (official OHLC and volume).
  - Massive 1-minute bars for the last extended-hours print and its timestamp.
  - Massive daily candles from Jun 2025 to Dec 4 for the indicators.
  - All 19 symbols returned complete data. Twelve Data was not needed.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14), computed in-house. **RVOL** = Friday volume divided by the prior 20-day average volume.
- **Filings:** SEC EDGAR submissions API for all 16 names (plus NVDA), covering filings dated Dec 3 onward. **News:** Massive `/v2/reference/news` from Dec 4 21:00 UTC onward (market-wide and per ticker), plus web sources.
- **Morning brief checked:** `reports/2026-12-05-market-intelligence.md` (weekend edition, branch `claude/pensive-clarke-6vz8ys`; it is not on this branch). Its 3 extra candidates are **AAOI, PL and KRMN**. Friday's fills from the Dec 4 brief (**KTOS, COHR, CRDO**) are tracked as well.
- **Prior report:** `reports/2026-12-04-post-market.md` (branch `claude/confident-hypatia-j1h4bs`).
- **Labels:** **[F]** = fact (sourced or computed from data) · **[E]** = estimate, calendar rule or unconfirmed report · **[O]** = my opinion. Educational analysis only; not personalised advice.

---

### 🧭 Three takeaways
1. **[F] After Friday night's report, Nvidia filed an NT 10-Q at 16:45 ET disclosing material weaknesses in internal controls. Semis kept selling after hours.**
   - NVIDIA said it cannot file its Q3 10-Q on time.
   - It identified **material weaknesses in internal control over financial reporting** ("tone at the top", undisclosed relationships, escalation of hotline reports).
   - The FY2026 ICFR conclusion and **PwC's ICFR opinion "should no longer be relied upon."**
   - It is **re-evaluating shipments of controlled products in Taiwan** for export-rule compliance.
   - It intends to file within the extension period, which ends about **Wed Dec 9 [E: 5-day Rule 12b-25 window]**, the same day as the FOMC decision. ([NT 10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm))
   - **Price reaction [F]:** NVDA 138.51 → 133.62 by 19:59 ET (−3.5%). Most of the drop came between 17:30 and 18:15 ET.
2. **[F] By the 20:00 ET close, the key indices were below the supports Friday night's plan relied on.**
   - **SMH 432.15** (−2.0% vs. close) is below the **437** support that was Monday's go/no-go line.
   - QQQ 647.61 (−1.0%) and SPY 723.30 (−0.7%).
   - **CRWV 46.46** is below its 46.9 stop.
   - **COHR 236.03** is below 238, the "cut early" line, though its 228 stop is still intact.
   - **MU 710.10** is back at the top of its 705–709 support.
   - **[F] Mitigating factor:** Friday's regular-session volume was below average for every name (**RVOL 0.48–0.98**). The selloff was broad but not a capitulation-volume breakdown.
3. **[O] Monday is a gap-down risk, so no new entries before about 10:30 ET.**
   - Treat Friday's after-hours prints as the reference and let the open settle.
   - Several Dec 5 brief zones are now at or near the after-hours prints: **MRVL 142–148** (AH 147.14), **MU 690–710** (AH 710.10), **NBIS 95–98** (AH 98.73) and **OUST 29.5–30.5** (AH 30.99). **Fills need the confirmations the brief specified. Do not buy the open.**
   - Next week is FOMC (Dec 9; a **25bp hike is about 96% priced [E]**), the NVDA 10-Q deadline (Dec 9) and CPI (Dec 10). Keep sizes at a quarter to half.

---

### 1. Session recap: Fri Dec 4 official close and final extended-hours prints [F]

| Ticker | Close | % chg | High | Low | Volume | RVOL | Last ext-hrs print | Time (ET) | vs close | Wk % |
|---|---|---|---|---|---|---|---|---|---|---|
| SPY | 728.08 | -1.50% | 736.20 | 725.66 | 54.1M | 0.86 | 723.30 | 19:59 | -0.66% | -0.0 |
| QQQ | 654.41 | -2.64% | 663.93 | 652.06 | 53.4M | 0.88 | 647.61 | 19:59 | -1.04% | +0.5 |
| SMH | 440.79 | -6.05% | 448.00 | 437.07 | 10.9M | 0.82 | 432.15 | 19:59 | -1.96% | +0.2 |
| RKLB | 55.93 | -6.98% | 60.09 | 55.83 | 11.8M | 0.64 | 54.85 | 19:59 | -1.93% | +9.9 |
| BKSY | 16.08 | -7.69% | 17.17 | 15.96 | 0.9M | 0.72 | 15.98 | 19:56 | -0.62% | -7.6 |
| RDW | 6.86 | -6.54% | 7.27 | 6.80 | 10.1M | 0.79 | 6.74 | 19:58 | -1.75% | +6.7 |
| ASTS | 27.94 | -8.06% | 29.99 | 27.17 | 13.9M | 0.66 | 27.32 | 19:59 | -2.22% | +4.1 |
| MRVL | 151.91 | -5.91% | 155.09 | 147.83 | 29.1M | 0.88 | 147.14 | 19:59 | -3.14% | +8.1 |
| MU | 727.08 | -4.47% | 743.43 | 705.61 | 36.4M | 0.94 | 710.10 | 19:59 | -2.34% | +12.4 |
| VELO | 3.26 | -8.94% | 3.57 | 3.26 | 1.2M | 0.66 | 3.27 | 19:59 | +0.31% | -3.6 |
| NBIS | 101.65 | -11.49% | 107.30 | 99.50 | 28.5M | 0.81 | 98.73 | 19:59 | -2.87% | +13.6 |
| CRWV | 47.94 | -12.23% | 50.83 | 46.98 | 53.8M | 0.74 | 46.46 | 19:59 | -3.09% | +8.6 |
| OUST | 31.49 | -7.68% | 33.25 | 31.11 | 1.7M | 0.62 | 30.99 | 19:54 | -1.59% | +11.5 |
| AAOI | 39.25 | -10.24% | 40.69 | 37.46 | 11.0M | 0.76 | 38.19 | 19:59 | -2.69% | -4.0 |
| PL | 11.31 | -7.22% | 12.05 | 11.24 | 6.7M | 0.98 | 11.30 | 19:57 | -0.09% | +1.0 |
| KRMN | 31.39 | -6.35% | 33.85 | 31.10 | 2.1M | 0.61 | 31.20 | 18:24 | -0.61% | +1.6 |
| KTOS | 30.89 | -3.92% | 32.36 | 30.60 | 2.3M | 0.48 | 30.64 | 19:50 | -0.81% | +1.6 |
| COHR | 244.30 | -9.53% | 254.40 | 238.70 | 9.7M | 0.92 | 236.03 | 19:59 | -3.39% | +9.2 |
| CRDO | 102.25 | -9.95% | 105.90 | 100.53 | 8.8M | 0.94 | 100.50 | 19:59 | -1.71% | -11.5 |

**Table notes:**
- **Last ext-hrs print** is the last 1-minute bar of the extended session; Massive's `afterHours` field matches it in every case.
- **Wk %** is Friday's close vs. the Nov 27 close.
- **Corrections to Friday night's table** (that table used Twelve Data at about 16:45 ET):
  - The official **MU low is 705.61** (vs. 705.78). The 705 trigger still held, by $0.61.
  - **MRVL's low is 147.83**, **COHR's close is 244.30**, and **SMH's close is 440.79**.
  - **RVOL is now available.** It was below 1.0× everywhere. The lightest were KTOS (0.48×), KRMN (0.61×), OUST (0.62×) and RKLB (0.64×). The heaviest were PL (0.98×), MU (0.94×), CRDO (0.94×) and COHR (0.92×).
  - **After-hours was much weaker than Friday night's 16:30–16:45 snapshot.** For example, MU was 726.05 then and 710.10 at the 20:00 ET close, and NBIS 101.12 vs. 98.73.

**After-hours path [F, Massive 1-min]:**

| Symbol | 16:00 | 17:00 | 18:00 | 19:00 | 19:59 |
|---|---|---|---|---|---|
| SPY | 727.66 | 727.95 | 726.94 | 724.25 | 723.30 |
| QQQ | 653.76 | 654.34 | 651.65 | 649.00 | 647.61 |
| MU | 727.00 | 726.39 | 715.58 | 713.00 | 710.10 |
| NVDA | 138.51 | 137.01 | 134.29 | 134.07 | 133.62 |

- AH volume was meaningful: about 4.2M shares each for SPY and QQQ, and 1.06M for MU.
- **[E] Contributing factor:** Motley Fool's market snapshot showed **Bitcoin at $43,579 (−9.2%)**, and a headline said it "crashes below $50,000 for the first time since 2024." That added to the risk-off evening. I could not verify this from a primary source.

---

### 2. Setup check

**a) Dec 5 (weekend) brief setups: none triggered, because there was no session [F].** Where Friday's after-hours prints sit relative to each zone:

| Ticker | Brief zone / confirmation | Stop | Last AH print | Status |
|---|---|---|---|---|
| **OUST** | 29.50–30.50; 4H hold of AVWAP + reclaim of 32 | 27.80 | 30.99 | ⏳ Not triggered. **0.5 above zone** |
| **MRVL** | 142–148; 4H hold of 142, then reclaim of 155 | 136 | **147.14** | ⏳ Not triggered. **AH is inside the zone**; the confirmation is still needed |
| **MU** | 690–710; hold on a 4H close | 655 | **710.10** | ⏳ Not triggered. **AH is at the top of the zone** |
| **RKLB** | 52.5–54.0; 4H close back above 55.5 | 49.80 | 54.85 | ⏳ Not triggered. 0.85 above zone |
| KRMN | 29.50–31.00; 4H hold | 27.00 | 31.20 | ⏳ Not triggered. 0.20 above zone |
| NBIS | Hold of 95–98, then 4H reclaim of 103 | 88 | 98.73 | ⏳ Not triggered. At the top of the hold zone |
| ASTS | 25.5–26.5, speculative, after a reversal | 22.30 | 27.32 | ⏳ Not triggered |
| RDW | 6.40–6.70 | 5.90 | 6.74 | ⏳ Not triggered. Just above zone |
| AAOI | Retest of 32.6–34 that holds, or a close above 44 | 30.50 | 38.19 | ⏳ Not triggered |
| PL | 10.50–11.20, only after Dec 10 earnings | 9.60 | 11.30 | ⏳ Not triggered (needs the earnings reaction first) |
| BKSY / CRWV / VELO | No trade (Avoid) | — | 15.98 / 46.46 / 3.27 | — |

**b) Friday's fills (from the Dec 4 brief), using official data [F]:**

| Ticker | Fill | Stop | Close | Last AH print | Status |
|---|---|---|---|---|---|
| **MU** | about 727 (715–735 zone) | 668 | 727.08 | 710.10 | ✅ Open. About −2.3% on the AH mark; 6% above the stop |
| **KTOS** | 30–31 | 28.4 | 30.89 | 30.64 | ✅ Open. Holding best of the group |
| **COHR** | 246–255 zone (low 238.70) | 228 | 244.30 | **236.03** | ⚠️ **At risk.** AH broke below Friday's 238.70 low. The "cut early on a close below 238" rule is likely to be tested Monday |
| CRWV (invalidated Friday) | — | 46.9 | 47.94 | **46.46** | ❌ AH is below the 46.9 thesis line. **[O] Treat a regular-session trade below 46.9 as a breakdown** |

---

### 3. News, earnings and filings (Dec 4 16:45 ET → Dec 5 22:00 UTC)

**Earnings:** none on the watchlist or among the candidates.

**SEC EDGAR [F]:**
- **NVDA NT 10-Q** (accepted 16:45 ET Dec 4). Not a watchlist name, but it is the main driver for MRVL, MU, NBIS, CRWV, AAOI, COHR, CRDO and SMH. Details are in takeaway 1. ([filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm))
- **COHR Form 4** (accepted 17:41 ET Dec 4). CEO **James Anderson gifted 10,000 shares** on Dec 4 (code G, no sale). He holds 177,297 shares afterwards. **Not material.** ([filing](https://www.sec.gov/Archives/edgar/data/820318/000089914026001432/))
- **RKLB Form 4** (accepted 16:57 ET Dec 4). The CAO sold 655 shares at $57.11 on Dec 2. This was already covered in the morning brief. **Not material.** ([filing](https://www.sec.gov/Archives/edgar/data/1819994/000200101126000163/))
- **No 8-K, S-3, 424B or other filings** from any of the 16 names since Friday's report.

**Per ticker:**

| Ticker | News |
|---|---|
| RKLB, BKSY, RDW, ASTS | No material news. Weekend Motley Fool commentary only (e.g. [space predictions](https://www.fool.com/investing/2026/12/05/my-5-boldest-predictions-for-space-stocks-in-2027/)) |
| MRVL | No material news. Commentary only ([Motley Fool](https://www.fool.com/investing/2026/12/05/marvell-stock-has-shed-more-than-usd140-billion-since-june-what-went-wrong/)) |
| MU | No material news. Commentary only |
| VELO, NBIS, OUST, AAOI, PL, KRMN, KTOS, CRDO | No material news |
| CRWV | No company news |
| COHR | CEO gift Form 4 (above). No material news |

**Macro [E, secondary]:**
- A Dec 5 [Motley Fool piece](https://www.fool.com/investing/2026/12/05/federal-reserve-a-december-rate-hike-looks-almost-certain-heres-how-im-investing-through-it/) cites **CME FedWatch: about 100% chance of a hike next week, with 95.6% for 25bp (to 4.00–4.25%) and 4.4% for 50bp.** Friday's payroll miss did not change pricing.
- Same source: November payrolls −6k, prior two months revised down, unemployment 4.0%.
- Its snapshot showed the **S&P 500 at 7,297.07 (−1.5%)** and the **Nasdaq at 24,186.78 (−2.4%)** on Friday.

---

### 4. Technical update: Fri Dec 4 official close [F computed; interpretation O]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD / signal | Hist (prev) | ATR% | 20d range | 52w low / high |
|---|---|---|---|---|---|---|---|---|---|---|---|
| SPY | 728.08 | 734.08 ❌ | 753.89 ❌ | 757.52 ❌ | 734.65 ❌ | 44.7 | -6.48 / -8.57 | +2.10 (+2.52) | 1.8% | 686.75–763.04 | 629.28 / 781.62 |
| QQQ | 654.41 | 659.77 ❌ | 698.30 ❌ | 705.09 ❌ | 685.23 ❌ | 45.2 | -10.07 / -14.01 | +3.94 (+4.58) | 2.9% | 606.23–695.57 | 555.60 / 762.86 |
| SMH | 440.79 | 459.54 ❌ | 524.77 ❌ | 544.95 ❌ | 526.97 ❌ | 42.7 | -19.87 / -24.36 | +4.48 (+5.38) | 6.1% | 393.88–516.65 | 338.06 / 671.83 |
| RKLB | 55.93 | 55.44 ✅ | 58.80 ❌ | 64.07 ❌ | 76.90 ❌ | 50.4 | -0.53 / -1.52 | +0.99 (+1.10) | 8.4% | 42.12–68.26 | 42.12 / 151.00 |
| BKSY | 16.08 | 19.84 ❌ | 19.58 ❌ | 21.87 ❌ | 26.75 ❌ | 39.1 | -0.85 / -0.57 | -0.28 (-0.23) | 10.1% | 14.62–24.92 | 14.62 / 52.88 |
| RDW | 6.86 | 7.01 ❌ | 8.32 ❌ | 9.58 ❌ | 10.68 ❌ | 45.5 | -0.42 / -0.57 | +0.15 (+0.16) | 9.1% | 5.39–8.71 | 5.39 / 26.64 |
| ASTS | 27.94 | 29.29 ❌ | 40.16 ❌ | 51.41 ❌ | 68.79 ❌ | 41.1 | -3.21 / -4.26 | +1.05 (+1.13) | 11.8% | 22.50–38.20 | 22.50 / 133.86 |
| MRVL | 151.91 | 147.71 ✅ | 202.65 ❌ | 210.87 ❌ | 191.56 ❌ | 44.9 | -12.78 / -18.10 | +5.32 (+5.43) | 9.7% | 117.80–174.53 | 70.69 / 329.88 |
| MU | 727.08 | 708.67 ✅ | 855.29 ❌ | 896.16 ❌ | 785.49 ❌ | 47.9 | -36.81 / -52.97 | +16.16 (+15.56) | 8.7% | 548.13–827.58 | 221.69 / 1255.00 |
| VELO | 3.26 | 3.94 ❌ | 6.34 ❌ | 9.07 ❌ | 12.24 ❌ | 34.5 | -0.84 / -1.00 | +0.16 (+0.18) | 15.5% | 2.75–6.35 | 2.75 / 31.75 |
| NBIS | 101.65 | 108.99 ❌ | 158.66 ❌ | 186.46 ❌ | 179.86 ❌ | 42.3 | -15.83 / -19.79 | +3.96 (+3.91) | 14.7% | 75.60–160.21 | 73.52 / 299.86 |
| CRWV | 47.94 | 48.90 ❌ | 61.46 ❌ | 73.47 ❌ | 85.90 ❌ | 45.4 | -2.86 / -4.35 | +1.49 (+1.75) | 13.0% | 37.40–62.02 | 37.40 / 138.25 |
| OUST | 31.49 | 31.56 ❌ | 33.63 ❌ | 36.01 ❌ | 33.57 ❌ | 50.1 | -0.48 / -1.09 | +0.61 (+0.66) | 9.8% | 22.25–40.38 | 16.40 / 63.79 |
| AAOI | 39.25 | 43.98 ❌ | 70.29 ❌ | 90.98 ❌ | 114.71 ❌ | 36.5 | -7.88 / -9.69 | +1.81 (+1.98) | 15.3% | 32.60–57.94 | 24.83 / 233.67 |
| PL | 11.31 | 12.28 ❌ | 13.91 ❌ | 17.20 ❌ | 25.25 ❌ | 40.6 | -0.69 / -0.82 | +0.12 (+0.15) | 8.1% | 9.71–14.89 | 9.71 / 51.76 |
| KRMN | 31.39 | 35.55 ❌ | 34.98 ❌ | 40.96 ❌ | 56.27 ❌ | 43.4 | -1.61 / -1.42 | -0.20 (-0.25) | 9.2% | 27.33–47.54 | 27.33 / 118.38 |
| KTOS | 30.89 | 31.83 ❌ | 37.29 ❌ | 44.46 ❌ | 55.59 ❌ | 41.1 | -2.09 / -2.61 | +0.52 (+0.50) | 6.4% | 26.60–38.13 | 26.60 / 134.00 |
| COHR | 244.30 | 223.11 ✅ | 245.16 ❌ | 270.78 ❌ | 296.96 ❌ | 53.2 | 4.74 / -3.17 | +7.90 (+9.45) | 10.2% | 174.96–276.75 | 160.23 / 440.00 |
| CRDO | 102.25 | 119.94 ❌ | 156.23 ❌ | 183.07 ❌ | 180.49 ❌ | 37.8 | -12.29 / -13.43 | +1.14 (+1.75) | 13.6% | 93.28–148.19 | 86.48 / 308.67 |

**Breakdowns and breakouts on volume [F]:**
- **None on volume.** Every name traded below its 20-day average volume Friday.
- By price, these held from Friday night's update:
  - **SPY below its 200-day** (728.08 vs. 734.65).
  - **SMH below its 20-day** (440.79 vs. 459.54).
  - Failed breakouts in **NBIS** and **CRWV**.
- **COHR** closed just *below* its 50-day (244.30 vs. 245.16), not on it.
- **[O]** Daily MACD histograms are positive but shrinking in almost every name. MU (rising) and KTOS (flat) are the exceptions. KRMN and BKSY have negative histograms. Momentum is fading, not reversing yet.

**Levels that changed since Friday night [O]:**
- **SMH:** the 437 support is lost in after-hours (432.15). The next supports are **about 416 [E]** and **the 394–400 November lows**, with the 20-day SMA (459.5) as resistance.
- **QQQ:** AH 647.61 is below Friday's 652 support. The next level is about 640 (mid-November pivot [E]).
- **MU:** **705–709** (Friday's low and the 20-day SMA) is now the line. AH at 710 sits on it, and a regular-session break would open **690** (bottom of the brief's zone).
- **MRVL:** the 20-day (147.7) is lost in AH. The **142** zone floor is the line.
- **COHR:** 238.7 (Friday's low) is lost in AH. **228** is the stop.
- **CRWV:** 46.9 is lost in AH. The next support is around 44 [E], then the 37.4 low.

---

### 5. Plan for Mon Dec 7 [O]

**Stance: defensive, with gap-down risk.**
- No entries before about 10:30 ET.
- New longs only if **SMH reclaims 437** in the regular session and holds it into the afternoon.
- If SMH opens near 432 and keeps falling, **stand aside until after FOMC (Wed)**.
- Size at a quarter to half of normal.

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | Note |
|---|---|---|---|---|---|
| **MU** | **HOLD (filled) / POTENTIAL BUY on confirmation** | Add only on a 4H close holding **705–710**; the deeper zone is 690–700 | 668 (fill) / 655 (new) | 775 / 827 | Best structure; Dec 17 earnings |
| **KTOS** | **HOLD (filled)** | Alt add: close above 33.7 | 28.4 | 37.3 / 41 | Defense hedge; lowest RVOL |
| **COHR** | **HOLD, at risk → REDUCE** if Monday closes below 238 | — | 228 | 271 / 297 | AH 236 is below Friday's low |
| **OUST** | **POTENTIAL BUY (top setup)** | 29.5–30.5; 4H hold + reclaim of 32 | 27.80 | 34.7 / 40.4 | AH 30.99 is near the zone |
| **MRVL** | **WAIT FOR CONFIRMATION** | 142–148; 4H hold of 142, then reclaim of 155 | 136 | 165.75 / 184 | Most NVDA-sensitive; AH is in the zone |
| **RKLB** | **POTENTIAL BUY on pullback** | 52.5–54.0; 4H close above 55.5 | 49.80 | 61.4 / 68.25 | Least affected by the NVDA filing |
| KRMN | WAIT FOR CONFIRMATION | 29.5–31.0; 4H hold | 27.00 | 34.8 / 40.6 | — |
| NBIS | HOLD / MONITOR | Hold 95–98, then 4H reclaim of 103 | 88 | 117 / 138 | AH 98.73 is at the top of the zone |
| ASTS | HOLD / MONITOR | 25.5–26.5 only after a reversal | 22.30 | 31.35 / 38.2 | — |
| RDW | HOLD / MONITOR | 6.40–6.70 | 5.90 | 7.56 / 8.30 | — |
| AAOI | HOLD / MONITOR | Retest of 32.6–34 that holds | 30.50 | 44 / 50 | Raymond James conference Dec 9 |
| PL | HOLD / MONITOR | 10.5–11.2 only after the Dec 10 earnings reaction | 9.60 | 12.68 / 13.82 | BKSY read-through |
| CRDO | HOLD / MONITOR | 93–97 range floor on a reversal | 89 | 120 / 128 | — |
| BKSY | AVOID | Reassess above 17.40 on volume | — | — | — |
| CRWV | **AVOID** | A regular-session break below 46.9 confirms the breakdown | — | — | — |
| VELO | AVOID | — | — | — | — |

**Indices:**
- SPY: support 723 (AH), then 717 [E]; resistance 734–735.
- QQQ: support 647.6 (AH), then about 640 [E]; resistance 660.
- SMH: support 432, then 416 and 394–400; resistance 437, then 459.5.

**Key events:**

| Date | Event | Status |
|---|---|---|
| Mon Dec 7 | Consumer credit (15:00 ET). No watchlist earnings | Calendar [E] |
| Dec 5–9 | **Fed blackout.** No Fed speakers | Standard practice |
| Tue Dec 8 | FOMC day 1. AeroVironment (AVAV) earnings (KTOS/KRMN read-through) | AVAV date per the morning brief [E] |
| **Wed Dec 9** | **FOMC decision 14:00 ET** and Powell's press conference. About 96% priced for 25bp [E] | Meeting confirmed |
| **~Wed Dec 9** | **End of the NVDA 10-Q extension.** A filing would resolve the overhang. Another delay would mean more downside for AI semis [O] | 12b-25 rule [E] |
| Wed Dec 9 | AAOI at the Raymond James conference | Morning brief [E] |
| **Thu Dec 10** | **November CPI** (08:30 ET). **PL Q3 FY27 earnings** after the close | CPI date [E]; PL [F per company release] |
| Dec 14 | Oracle earnings (AI capex read-through) | Motley Fool headline [E] |
| Dec 16 | OUST at the Northland conference | Single listing [E] |
| **Dec 17** | **MU FQ1 FY27 earnings**, after the close | Confirmed |
| Dec 18 | Quarterly options expiration | Calendar |

---

*Report generated Dec 5, 2026, about 22:20 UTC (00:20 Bucharest, Dec 6). Prices are from Massive (official Dec 4 open-close and 1-minute bars); indicators are computed in-house. Items marked [E] are single-source, rule-based or unverified. Nothing here is personalised investment advice.*
