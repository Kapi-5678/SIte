## 🌙 Post-Market Briefing: Thursday, December 17, 2026

**Data notes (read first)**
- **Session data source: Twelve Data**, under the fallback rule. Massive again returned `NOT_AUTHORIZED: "Attempted to request today's data before end of day"` for `/v1/open-close`, and today's bar was missing from its aggregates.
  - `/quote` gave the close, high, low, volume and last extended-hours print.
  - `/time_series` 30-min regular-hours bars gave VWAP and the intraday sequence. Twelve Data refuses pre/post bars on this plan, so the after-hours (AH) figure is the single last print from `/quote`.
- **Indicator history:** Massive daily aggregates (Sep 2025 → Dec 16), with today's Twelve Data close appended. Indicators are SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14). RVOL is today's volume divided by the 20-day Massive average.
- **News sources:**
  - Massive `/v2/reference/news` (since Dec 16 21:00 UTC)
  - SEC EDGAR submissions API (13 issuers, filings since Dec 16)
  - Web search
- **Retrieved:** 2026-12-17, 21:33–21:50 UTC (23:33–23:50 Bucharest).
- **⚠️ Volume caveat:**
  - Twelve Data volume is **clearly partial** for RKLB (0.72M against a ~15M average), VELO, QQQ and SMH. It is **inconsistent** for SPY (458M against a 61M Massive average, which is implausible). RVOL for these is **n/a**.
  - **Closes are preliminary** (last regular-hours print). Example: MU is 862.47 here, while press reports give 862.80 and 859.81. Tomorrow's morning brief should re-check them against Massive EOD bars.
- **Morning brief checked:** `reports/2026-12-17-market-intelligence.md` (branch `claude/pensive-clarke-it6jvt`). **Extra candidates: ALAB, CRDO, KTOS.**
- **Labels:** **[F]** fact (sourced, or computed from the data) · **[E]** estimate / unconfirmed / single source · **[O]** opinion. This is educational analysis, not personalised advice.

---

### 🧭 Three takeaways
1. **[F] A broad gap-and-go rally met the morning brief's "risk back on" conditions on a closing basis.**
   - **SPY rose +3.30% to 719.09 and closed at the high of the day** (99% of range). That is above its 20-DMA (717.51) and the morning's 718 line.
   - **SMH rose +8.32% to 468.26**, well above the 436 line. QQQ rose +4.48%.
   - Press-reported index closes [E: single source, Yahoo live page]: S&P 500 **7,196.60 (+3.19%)**, Nasdaq **24,420.18 (+4.14%)**, Dow 48,973.79 (+2.21%) ([Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-17-dow-sp-500-nasdaq-lutnick-hearing-micron-earnings-on-deck-091548221.html)).
   - Drivers [E]:
     - Nvidia rose ~12% on reports of a revenue-sharing model with cloud providers and a ~$17B chip purchase by Anthropic.
     - The market read Commerce Secretary Lutnick's Senate hearing as easing pressure on chip exports.
     - Initial jobless claims came in at 181K (vs 195K expected).
   - **[O]** SPY is still below its 50-DMA (742.9) and 200-DMA (735.6). This is a bear-market rally until those levels are reclaimed.
2. **[F] Micron beat, but the stock fell after hours.**
   - **Q1 FY27:** revenue **$63.61B** (guidance $60–63B), non-GAAP EPS **$39.93** (consensus ~$38.4), gross margin 87.0%.
   - **Q2 guidance:** **$68.0B ± $1.5B**, non-GAAP EPS $43.50 ± $1.00, gross margin ~87%.
   - The buyback authorization was increased by **$36B** ([Micron 8-K, Item 2.02](https://www.sec.gov/Archives/edgar/data/723125/000072312526000042/mu-20261217.htm), [StockTitan release](https://www.stocktitan.net/news/MU/micron-technology-inc-reports-record-results-for-the-first-quarter-qjlfmydl3gzl.html)).
   - The stock closed at **862.47 (+7.57%)**, then fell to **819.96 in AH (16:33 ET, −4.9%)**.
   - Cited reasons [E]: the run-up into the print, a guide that only modestly beat, and higher FY27 capex (mostly cleanroom construction) ([Investing.com](https://za.investing.com/news/stock-market-news/micron-shares-slip-5-despite-record-quarter-strong-outlook-4634615), [AskTraders](https://www.asktraders.com/analysis/micron-revenue-jumps-to-63-6bn-shares-dip-after-hours/)).
   - The AH drop is spilling over: MRVL −2.0%, CRDO −2.5%, SMH −1.3% in AH.
3. **[F] No morning setup triggered cleanly, because most names gapped over their buy zones.**
   - MRVL closed above $166 (the breakout alternative) on 1.33× RVOL, below the 1.5× the plan required.
   - NBIS and ASTS met their price triggers on below-average volume, so neither counts as a clean trigger.
   - **No stops were hit and nothing was invalidated.**
   - **[F] Rocket Lab closed the Iridium acquisition today** ([8-K](https://www.sec.gov/Archives/edgar/data/1819994/000175392626002444/g086077_8k.htm), [press release ex. 99.1](https://www.sec.gov/Archives/edgar/data/0001819994/000175392626002444/g086077_ex99-1.htm)). RKLB rose +5.5% and closed back above its 50-DMA.
   - **[F] The Marvell–Lumentum all-stock merger is now confirmed by SEC filing.** The morning brief had it as unverified. The S-4/A filed today shows an exchange ratio of 4.5 MRVL shares per LITE share and a Marvell shareholder vote on Feb 9, 2027 ([S-4/A](https://www.sec.gov/Archives/edgar/data/1835632/000110465926138474/tm2630233-6_s4a.htm)).

---

### 1. Session recap: Thu Dec 17 [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL (20d) | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|---|
| SPY | 719.09 | **+3.30%** | 719.23 | 704.86 | 99% | n/a | 718.06 (−0.1%) | 16:27 |
| QQQ | 667.54 | **+4.48%** | 667.68 | 650.25 | 99% | n/a | 664.02 (−0.5%) | 16:32 |
| SMH | 468.26 | **+8.32%** | 468.87 | 448.17 | 97% | n/a | 462.34 (−1.3%) | 16:21 |
| RKLB | 56.75 | +5.50% | 57.26 | 55.01 | 77% | n/a | 56.14 (−1.1%) | 16:23 |
| BKSY | 16.08 | +6.14% | 16.14 | 15.36 | 92% | 1.45 | 16.04 (−0.2%) | 16:29 |
| RDW | 6.11 | +9.30% | 6.14 | 5.83 | 90% | 1.77 | — | — |
| ASTS | 25.95 | **+12.73%** | 26.35 | 24.25 | 81% | 0.88 | 25.65 (−1.2%) | 16:14 |
| MRVL | 176.76 | **+11.07%** | 176.92 | 164.66 | 99% | 1.33 | 173.28 (−2.0%) | 16:11 |
| MU | 862.47 | +7.57% | 866.00 | 811.67 | 94% | 1.31 | **819.96 (−4.9%)** | 16:33 |
| VELO | 2.71 | +11.07% | 2.89 | 2.62 | 33% | n/a | — | — |
| NBIS | 102.30 | +9.53% | 105.28 | 99.46 | 49% | 0.86 | 100.56 (−1.7%) | 16:28 |
| CRWV | 51.61 | +9.44% | 52.52 | 49.95 | 65% | 1.01 | 50.87 (−1.4%) | 16:33 |
| OUST | 29.05 | +10.16% | 29.23 | 27.50 | 90% | 1.24 | 28.50 (−1.9%) | 16:11 |
| ALAB (extra) | 237.99 | **+14.74%** | 238.96 | 218.48 | 95% | 0.90 | 234.48 (−1.5%) | 16:11 |
| CRDO (extra) | 107.26 | **+15.79%** | 107.77 | 97.15 | 95% | 1.20 | 104.58 (−2.5%) | 16:23 |
| KTOS (extra) | 32.60 | +3.39% | 32.81 | 31.51 | 84% | 0.61 | — | — |

*% chg is vs the Dec 16 close (Massive EOD).*
- Every name gapped up and most never filled the gap: the low was within ~1% of the open for RKLB, MRVL, MU, ALAB and CRDO.
- [E] Macro, from a single source: initial claims were 181K (vs 195K expected) and continuing claims were 1.65M. The ECB raised its deposit rate 25 bp to 2.75%. All 11 S&P sectors finished higher.

---

### 2. Morning setups vs. today's tape [F]

| Ticker | Morning setup | What happened | Status |
|---|---|---|---|
| RKLB | Zone 50.50–52.50 after the deal closed; confirm by holding 50.5 on the 4H or reclaiming 55 on volume; stop 47.50 | Opened 55.01 (the day's low), high 57.26, closed 56.75. The deal closed. The 55 reclaim happened, but volume can't be verified (partial feed) and the zone was never offered | **Not triggered** (zone not reached) |
| BKSY | Avoid; reassess on a weekly close >17.65 | High 16.14 | **Not triggered** |
| RDW | Avoid; reassess >6.90 | High 6.14 | **Not triggered** |
| ASTS | Hypothetical: close >25.0 on volume; stop 21.5 (flagged as unfavourable R/R) | Closed **25.95**, but RVOL was **0.88** | **Not triggered.** The price condition was met but the volume condition failed |
| MRVL | Preferred: pullback 147–152. Alternative: close >166 on 1.5× RVOL | Low 164.66, no pullback. Closed **176.76** (above 166) on **1.33×** RVOL | **Not triggered.** The breakout was short on volume; the pullback zone was never reached |
| MU | No pre-print position. Beat and gap >827 → wait for a 811–827 retest. Sell-off → watch 738–742 | Beat. Regular-session close 862.47 (above 827), but **AH 819.96 is back inside 811–827**. There was no post-print gap-up | **Not triggered.** Event done; the setup resets tomorrow (see §5) |
| VELO | Avoid | +11% on thin volume | n/a |
| NBIS | Close >101.5 on ≥1.3× RVOL; stop 89 | Closed **102.30** on **0.86×** RVOL. AH 100.56 is back under 101.5 | **Not triggered.** Price only, no volume |
| CRWV | Post-deletion entry 41.0–43.5, **only after Dec 18** | Low 49.95, closed 51.61 | **Not triggered** (by design; deletion trade is tomorrow) |
| OUST | Limit zone 22.5–23.6 | Low 27.50 | **Not triggered** |
| ALAB | Retest 192–200; stop 182 | Low 218.48, closed 237.99 | **Not triggered** (ran away from the zone) |
| CRDO | Zone 85–90 + 4H higher low >87 + close >94; stop 80.50 | Low 97.15. The close >94 condition was met, but price never entered the zone | **Not triggered** |
| KTOS | Zone 30.0–31.0 holding the 20-DMA; stop 28.80 | Low 31.51, closed 32.60 (above the 20-DMA at 30.81) | **Not triggered** (zone missed by 0.51) |

**Invalidated: none. Stops hit: none.**
- Positions opened from **yesterday's** post-market triggers are all comfortably above their stops: KTOS (stop 28.90, close 32.60), plus AVAV and PL from yesterday's candidate list, which are no longer tracked here.

---

### 3. Earnings, filings and material news (since Dec 16 close)

| Ticker | Item | Type | Source |
|---|---|---|---|
| **MU** | **Q1 FY27 results** (16:01 ET). Revenue $63.61B (prior quarter $54.23B, year earlier $13.64B). GAAP EPS $41.19, non-GAAP $39.93. Non-GAAP GM 87.0%. Adjusted FCF $36.52B. Cash and investments $119.15B. **Q2 guidance $68.0B ± $1.5B**, non-GAAP EPS $43.50 ± $1.00. **+$36B buyback authorization**. FY27 capex raised vs prior plan (mainly cleanroom construction) [E: per call coverage]. Separately, a ~$25B New York packaging facility was announced earlier today [E] | [F] 8-K 2.02 | [8-K](https://www.sec.gov/Archives/edgar/data/723125/000072312526000042/mu-20261217.htm) · [release](https://www.stocktitan.net/news/MU/micron-technology-inc-reports-record-results-for-the-first-quarter-qjlfmydl3gzl.html) · [Investing.com](https://za.investing.com/news/stock-market-news/micron-shares-slip-5-despite-record-quarter-strong-outlook-4634615) |
| **RKLB** | **Iridium acquisition completed.** Each IRDM share received $27.00 cash + 0.4000 RKLB shares. The cash was funded from cash on hand (the Sept ATM). **$1.775B of Iridium term loans remains outstanding.** An S-8 was also filed at 16:16 ET (equity-plan registration; routine post-merger) | [F] 8-K (1.01, 2.01, 2.03, 7.01) + S-8 | [8-K](https://www.sec.gov/Archives/edgar/data/1819994/000175392626002444/g086077_8k.htm) · [ex. 99.1](https://www.sec.gov/Archives/edgar/data/0001819994/000175392626002444/g086077_ex99-1.htm) · [S-8](https://www.sec.gov/Archives/edgar/data/1819994/000175392626002447/g086080_s8.htm) |
| **MRVL** | **S-4/A for the Lumentum merger.** All-stock, **4.5 MRVL per LITE share**, ~408M new MRVL shares (est. $49.9B at the Nov 20 price). **Marvell shareholder meeting on Feb 9, 2027** | [F] S-4/A | [S-4/A](https://www.sec.gov/Archives/edgar/data/1835632/000110465926138474/tm2630233-6_s4a.htm) |
| MRVL | Form 4s: the CEO sold 7,500 shares at $152.10 on Dec 15 under a 10b5-1 plan. The CFO and the Data Center Group President had RSU tax withholding. Routine | [F] Form 4 | [CEO Form 4](https://www.sec.gov/Archives/edgar/data/1835632/000162828026080036/xslF345X06/wk-form4_1797540390.xml) |
| OUST | Six Form 4s (CEO, CFO, CTO, COO, GC, CRO) filed Dec 16 after the close: **RSU tax-withholding sales at $26.75** on Dec 14. Routine, not discretionary | [F] Form 4 | [e.g. CEO](https://www.sec.gov/Archives/edgar/data/1816581/000119312526499710/xslF345X06/ownership.xml) |
| CRDO | Form 144 (proposed insider sale) filed Dec 16 | [F] 144 | [144](https://www.sec.gov/Archives/edgar/data/1807794/000195004726012338/xsl144X01/primary_doc.xml) |
| CRWV | No new filings. **Nasdaq-100 deletion trade at the Fri Dec 18 close; effective Mon Dec 21** (known) | [F] | [Nasdaq via Finviz](https://finviz.com/news/432908/nasdaq-announces-annual-reconstitution-of-the-nasdaq-100-index) |
| KTOS | No new filings. Today's Zacks piece covers the **~$70M air-defense production award announced Dec 10**, which is not new | [F] | [ASDNews](https://asdnews.com/news/defense/2026/12/10/kratos-receives-approximate-70m-air-defense-system-single-award-production-contract) |
| BKSY, RDW, ASTS, VELO, NBIS, ALAB | **No material news.** The moves were sector beta and the rally | — | Massive news feed / EDGAR checked |

*Sector context [E]: Nvidia's rally (cloud revenue-share talks, a reported $17B Anthropic order) and the Lutnick hearing on chip exports drove the AI complex ([Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-17-dow-sp-500-nasdaq-lutnick-hearing-micron-earnings-on-deck-091548221.html)).*

---

### 4. Technical update (daily close vs. SMAs) [F computed]

| Ticker | Close | 20 | 50 | 100 | 200 | RSI | MACD hist (trend) | ATR % | Read |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 719.09 | 717.51 ✅ | 742.93 ❌ | 754.44 ❌ | 735.65 ❌ | 48.0 | −0.83 (rising) | 1.6 | Reclaimed the 20-DMA; 735–743 is the test |
| QQQ | 667.54 | 646.70 ✅ | 679.53 ❌ | 700.49 ❌ | 686.80 ❌ | 53.3 | +2.21 (**turned positive**) | 2.3 | Below its 20-day high of 676.5 |
| SMH | 468.26 | 436.31 ✅ | 490.47 ❌ | 532.68 ❌ | 527.76 ❌ | 53.4 | +4.93 (rising) | 4.5 | 20-day high 479.96 is next |
| RKLB | 56.75 | 54.18 ✅ | 55.93 ✅ | 63.10 ❌ | 76.25 ❌ | 51.3 | +0.25 (MACD crossed above signal) | 6.8 | **Reclaimed the 50-DMA**; range 42–61.4 |
| BKSY | 16.08 | 16.72 ❌ | 18.48 ❌ | 21.31 ❌ | 26.54 ❌ | 43.4 | −0.06 (improving) | 7.8 | Bounce off a 52-week low, still under the 20-DMA |
| RDW | 6.11 | 6.46 ❌ | 7.53 ❌ | 9.37 ❌ | 10.56 ❌ | 41.8 | −0.02 | 7.6 | Held the 5.39 low; RVOL 1.77 on the bounce |
| ASTS | 25.95 | 26.14 ❌ | 33.88 ❌ | 48.40 ❌ | 66.01 ❌ | 42.9 | +0.33 (rising) | 8.6 | Hammer from Dec 16 confirmed; closed just under the 20-DMA |
| MRVL | 176.76 | 147.42 ✅ | 181.64 ❌ | 207.03 ❌ | 194.86 ❌ | 58.7 | +5.04 (widening) | 6.1 | **Broke 166 resistance**; 50-DMA 181.6 is next |
| MU | 862.47 | 709.82 ✅ | 796.49 ✅ | 881.83 ❌ | 800.39 ✅ | 60.4 | +22.8 (widening) | 6.7 | Closed above the 50/200-DMA. **AH 820 erases half the day** |
| VELO | 2.71 | 3.10 ❌ | 4.96 ❌ | 8.39 ❌ | 11.89 ❌ | 36.2 | +0.09 | 12.2 | Dead-cat bounce on thin volume |
| NBIS | 102.30 | 94.11 ✅ | 132.45 ❌ | 177.39 ❌ | 179.60 ❌ | 47.8 | +2.99 (rising) | 9.5 | Faded from 105.28; closed mid-range |
| CRWV | 51.61 | 45.85 ✅ | 53.66 ❌ | 70.75 ❌ | 83.97 ❌ | 53.6 | +0.86 (rising) | 8.9 | Index-deletion selling tomorrow |
| OUST | 29.05 | 28.54 ✅ | 31.02 ❌ | 35.24 ❌ | 33.93 ❌ | 48.7 | −0.12 (improving) | 8.1 | Reclaimed the 20-DMA; 31.0 is next |
| ALAB | 237.99 | 200.94 ✅ | 236.31 ✅ | 275.49 ❌ | 264.83 ❌ | 57.4 | +5.43 (widening) | 7.9 | **Reclaimed the 50-DMA**, at the 20-day high of 240 |
| CRDO | 107.26 | 102.92 ✅ | 135.24 ❌ | 172.05 ❌ | 179.44 ❌ | 48.2 | +1.66 (rising) | 8.4 | Reclaimed the 20-DMA off its 52-week low |
| KTOS | 32.60 | 30.81 ✅ | 35.25 ❌ | 43.03 ❌ | 52.95 ❌ | 49.4 | +0.55 (flat) | 4.5 | Base 26.6–34.2 intact |

**Breakouts and breakdowns**
- **MRVL:** closed above 165.76 resistance on 1.33× RVOL. Volume was above average but below the 1.5× standard [O: a valid but not strong breakout].
- **SPY:** reclaimed its 20-DMA. **ALAB** and **RKLB** reclaimed their 50-DMAs.
- **RDW (1.77×)** and **BKSY (1.45×)** bounced on above-average volume but are still below their 20-DMAs.
- **No breakdowns today.**

**Levels that changed**
- MRVL: old resistance at 161–166 is now support.
- MU: 811–827 has flipped from resistance to the key AH support area.
- RKLB: support is now 54–56 (20/50-DMA).
- CRDO: support is now 100–103.
- ALAB: support is now 218–225 (today's gap).
- SPY: support is now 704.9 (today's low), then 687.8.

---

### 5. Plan for tomorrow (Fri Dec 18)

**Key events**
- **Quad-witching options and futures expiration** [O: inferred from the calendar; Dec 18 is the third Friday].
- **CRWV Nasdaq-100 deletion trade** and the annual reconstitution flows at the close [F].
- **BOJ decision and press conference with Governor Ueda** [E].
- **MU's AH reaction** will set the tone for semis at the open.
- No US Tier-1 data and no Fed speakers confirmed for Friday [E: I couldn't find any scheduled].
- No watchlist earnings.

**Overall stance [O]:** **Don't chase the gap.**
- Thursday's +8% SMH day plus MU's −5% AH points to a gap-down or fade open in semis.
- Quad witching adds noise. Buy only at the retest levels below, after the first 30–60 minutes.

| Ticker | Signal [O] | Entry zone / trigger | Stop | T1 / T2 | R/R (T1/T2) |
|---|---|---|---|---|---|
| **MRVL** | **POTENTIAL BUY (retest)** | 165–169: old resistance and today's open. Confirm with a 30-min higher low and a VWAP reclaim | 158.00 | 181.6 (50-DMA) / 194.9 (200-DMA) | 1.6 / 3.1 (from 167) |
| **MU** | **HOLD / MONITOR** | Long only if **811–827 holds** after the open and price reclaims VWAP. **Below 796–800 (50/200-DMA)**, stand aside; the next support is 738–742 | 795 | 866 / 881.8 (100-DMA) | 1.6 / 2.2 (from 822) |
| **RKLB** | **POTENTIAL BUY (pullback)** | 54.0–55.5 (20/50-DMA) holding on a closing basis. The deal is closed; watch for arbitrage and new-share selling | 51.40 | 61.4 / 68.0 | 2.0 / 4.0 (from 54.75) |
| **ALAB** | **WAIT FOR RETEST** | 218–225 (gap fill and today's open) | 207.00 | 264.8 (200-DMA) / 275.5 (100-DMA) | 2.8 / 3.6 (from 222) |
| **CRDO** | **POTENTIAL BUY (retest)** | 100–103 (20-DMA) with a 30-min higher low | 94.50 | 131.1 (20-day high) / 135.2 (50-DMA) | 4.2 / 4.8 (from 101.5) |
| **KTOS** | **POTENTIAL BUY** | 31.0–31.8 (today's low / 20-DMA area) | 29.90 | 34.2 / 38.0 | 1.9 / 4.4 (from 31.4) |
| **CRWV** | **POTENTIAL BUY, only after the Dec 18 close** | Revised zone: **45.5–47.5** (20-DMA / Dec 16 breakout). The original 41–43.5 zone is now far below. Act Monday at the earliest | 43.40 | 56.9 (20-day high) / 61.0 | 3.4 / 4.7 (from 46.5) |
| **NBIS** | HOLD / MONITOR | Re-arm the trigger: a close >105.3 (today's high) on ≥1.3× RVOL | 94.00 | 117 / 132.5 (50-DMA) | 1.0 / 2.3 (from 105.5); marginal |
| **OUST** | HOLD / MONITOR | Optional: 27.5–28.5 holding (today's low / 20-DMA) | 26.20 | 31.0 / 34.7 | 1.7 / 3.7 (from 28) |
| **ASTS** | HOLD / MONITOR (high risk) | Needs a close >26.2 (20-DMA) on ≥1.2× RVOL. The Dec 30 BlueBird launch is a binary event | 23.00 | 28.7 / 31.4 | 0.8 / 1.6 (from 26.2); unfavourable |
| **BKSY** | AVOID | Reassess on a weekly close >17.65 | — | — | — |
| **RDW** | AVOID | Reassess above 6.90 | — | — | — |
| **VELO** | AVOID | No base | — | — | — |

**Market levels**
- **SPY:** holding 717.5 (20-DMA) keeps the rally alive. Losing 704.9 (today's low) fades it.
- **SMH:** must hold 436 (20-DMA). The upside test is 480–490.

*Market data: Twelve Data (`/quote`, 30-min bars) and Massive daily aggregates, retrieved 2026-12-17 21:33–21:50 UTC. Filings: SEC EDGAR. News: Massive/Benzinga-feed headlines and web search, linked inline. Prices are preliminary; nothing here is investment advice.*
