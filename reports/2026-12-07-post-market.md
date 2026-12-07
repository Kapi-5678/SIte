## 🌙 Post-Market Briefing: Monday, December 7, 2026

**Data notes (read first)**
- **Today's prices:** api.twelvedata.com `/quote?prepost=true`, pulled about 16:30–16:40 ET (21:30–21:40 UTC, 23:30–23:40 Bucharest). As on previous weekdays, Massive `/v1/open-close` and today's minute bars returned `NOT_AUTHORIZED` ("today's data before end of day"), so Twelve Data is the fallback for today's bar.
  - **After-hours:** this report ran only ~35 minutes into the 16:00–20:00 ET session. Where Twelve Data returned no extended-hours trade, the table shows "—" (no AH print yet). Late AH moves are **not** captured. The next report will use Massive's official data for Dec 7.
  - **High/low [E]:** Twelve Data's intraday high/low may come from a single venue, not the consolidated tape. Treat zone touches within a few cents as approximate.
- **Relative volume: not available today [limitation].** Twelve Data's volume field is not consolidated (e.g. SPY 1.1M vs a ~60M norm). The one exception is **CRWV (37.9M ≈ 0.53× its 20-day average) [E]**.
- **History:** Massive daily aggregates (adjusted) Jun 2025 → Dec 4, plus today's Twelve Data bar. SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14) are computed in-house. 1H bars (for setup confirmation) are from Twelve Data.
- **Filings:** SEC EDGAR submissions API for all 13 watchlist names plus NVDA and AVGO, filings dated Dec 5 onward, checked at 21:39 UTC (16:39 ET). Later filings are not covered.
- **News:** Massive `/v2/reference/news` since Dec 4 21:00 UTC (594 items, complete for the window), plus the filings above. Web search had no coverage of today's session yet.
- **Morning brief graded:** `reports/2026-12-07-market-intelligence.md` (branch `claude/pensive-clarke-mpujaj`; not on this branch). Its 3 extra candidates are **CRDO, KTOS and PL**.
- **Labels:** **[F]** fact (market data, filing or reputable outlet) · **[E]** estimate, single-source or unverified · **[O]** my opinion or analysis. Information only, not personalised investment advice.

---

### 🧭 Three takeaways

1. **[F] The selloff continued, and every name we track closed below all four of its moving averages (20/50/100/200-day).** That includes SPY, QQQ and SMH.
   - **SPY −0.96% to 721.10**, below its 200-DMA (734.81) for a second day. **QQQ −1.57% to 644.13. SMH −3.95% to 423.36**, now 7.5% below its 20-DMA.
   - **Driver [F, Motley Fool via Massive news]:** Nvidia fell about 6% (to 130.77) as it missed its 10-Q deadline after Friday's NT 10-Q, which disclosed material weaknesses in internal controls. Coverage also cited an SEC inquiry and tighter AI-chip export controls to Southeast Asia, and Citi, UBS and Baird cut price targets. Tesla fell about 10% after merger talks with SpaceX broke down. ([Fool market wrap](https://www.fool.com/coverage/stock-market-today/2026/12/07/stock-market-today-dec-7-nasdaq-slides-as-nvidia-s-troubles-deepen-and-tesla-plunges-10-on-spacex-merger-fallout/), [Why Nvidia dropped](https://www.fool.com/investing/2026/12/07/why-nvidia-stock-dropped-on-monday/))
   - The morning brief's risk-off lines held: SPY stayed above 716 and QQQ above 633.
2. **[F] MU's setup was invalidated. Bernstein downgraded it to market-perform, and the stock fell 6.8% to 677.74**, closing below the 690 "hold" level and below its 20-DMA.
   - Bernstein (Mark Li) cut the price target by more than 40% to $760. The call is that memory prices peak in 2027 and normalise in 2028. ([Fool](https://www.fool.com/investing/2026/12/07/why-micron-stock-just-dropped/))
   - The 645 stop was not hit (low 653.98).
   - **KTOS filled in its 29.50–30.50 zone (close 29.67).** RKLB, MRVL and OUST reached their zones but did **not** meet their confirmations.
3. **[F] CoreWeave raised about $3.0B today through a shelf registration and prospectus.** It sold **50M shares (7M common + 43M pre-funded warrants), each paired with a 5-year warrant exercisable at $95**, at **$60.00 per unit**, versus a $47.94 Friday close.
   - Net proceeds are about $2.96B, for general corporate purposes. J.P. Morgan is lead manager, settlement is **Wed Dec 9**, and there is a 60-day company lock-up. ([424B2](https://www.sec.gov/Archives/edgar/data/1769628/000162828026077548/coreweave-finalprosupp.htm), [S-3ASR](https://www.sec.gov/Archives/edgar/data/1769628/000162828026077535/coreweave-sx3asr.htm))
   - The stock fell **5.65% to 45.23**.
   - **[O]** This eases near-term funding stress, but it adds about 9% to the share count now (plus 50M warrants). The signal stays AVOID until the Dec 11 Nasdaq-100 list.

---

### 1. Session recap: Mon Dec 7 [F]

Prices are from Twelve Data. "AH" is the last extended-hours trade returned at about 16:35 ET; "—" means no AH trade had been returned yet.

| Ticker | Close | % chg | High | Low | RVOL | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|
| SPY | 721.10 | −0.96% | 725.62 | 718.94 | n/a | 720.73 | 16:22 |
| QQQ | 644.13 | −1.57% | 648.62 | 641.28 | n/a | 644.18 | 16:28 |
| SMH | 423.36 | −3.95% | 426.00 | 415.98 | n/a | 423.93 | 16:07 |
| RKLB | 54.50 | −2.56% | 56.74 | 52.95 | n/a | — | — |
| BKSY | 15.03 | −6.53% | 15.91 | 14.77 | n/a | — | — |
| RDW | 6.62 | −3.43% | 6.89 | 6.48 | n/a | 6.63 | 16:00 |
| ASTS | 26.88 | −3.79% | 28.66 | 26.60 | n/a | 26.85 | 16:11 |
| MRVL | 146.71 | −3.42% | 148.66 | 139.00 | n/a | — | — |
| MU | 677.74 | −6.79% | 681.91 | 653.98 | n/a | 675.25 | 16:37 |
| VELO | 2.83 | −13.19% | 3.21 | 2.75 | n/a | — | — |
| NBIS | 93.71 | −7.81% | 98.89 | 92.80 | n/a | 93.42 | 16:32 |
| CRWV | 45.23 | −5.65% | 47.04 | 44.80 | 0.53 [E] | 45.10 | 16:32 |
| OUST | 29.64 | −5.87% | 30.21 | 28.99 | n/a | — | — |
| CRDO | 94.91 | −7.18% | 97.61 | 93.77 | n/a | 94.93 | 16:25 |
| KTOS | 29.67 | −3.95% | 30.56 | 29.27 | n/a | — | — |
| PL | 10.73 | −5.13% | 11.29 | 10.63 | n/a | — | — |
| *NVDA (ref)* | 130.77 | −5.79% | 132.46 | 126.55 | n/a | 130.10 | 16:34 |
| *AVGO (ref)* | 310.31 | −2.17% | 311.44 | 300.80 | n/a | — | — |

- **[F] Breadth:** all 16 names closed red, from −2.6% (RKLB) to −13.2% (VELO). **RKLB had the smallest loss** on the watchlist for the second session running, and AVGO (−2.2%) held up best among the semis.
- **[F] Intraday pattern:** most names bottomed in the first hour and closed off their lows. MRVL: low 139.00 → close 146.71. MU: 653.98 → 677.74. RKLB: 52.95 → 54.50.

---

### 2. Grading this morning's setups

| Ticker | Brief's setup | What happened [F] | Verdict |
|---|---|---|---|
| **RKLB** | Zone 52.00–54.50; confirm with a 1H higher low **and** 1H RSI > 50, or a daily close > 58.80 on RVOL > 1.2 | Low 52.95 (in zone). The 1H chart made a higher low (53.54 vs 52.95), but **1H RSI peaked at 34.8**. Close 54.50, at the top of the zone. | **Not triggered.** The zone was reached but the confirmation failed. Stop 48.80 is intact. |
| **BKSY** | Watch 14.60–15.20; needs a daily reversal candle | Low 14.77, close 15.03. The candle is a **down-bodied bar** (O 15.60 → C 15.03), not a hammer or engulfing. 14.62 held. | **Not triggered** |
| **RDW** | Daily close > 7.56 on RVOL > 1.5 | Close 6.62 | **Not triggered** |
| **ASTS** | Daily close > 31.40 on RVOL > 1.5 | Close 26.88 | **Not triggered** |
| **MRVL** | Zone 140–148; hold 140 on a closing basis **and** reclaim the 1H VWAP and 152.3 | Undercut to **139.00** intraday, then closed at 146.71 (above 140). The high was 148.66, so 152.3 was never reclaimed, and 1H RSI was ≤ 40. | **Not triggered.** The close above 140 keeps the setup alive. |
| **MU** | Zone 690–710; **hold above 690 on the daily close** and reclaim 725 on the 1H | Opened 681.91, below the zone, after the Bernstein downgrade. Close 677.74. | **Invalidated.** Stop 645 was not hit (low 653.98). |
| **VELO** | Avoid | −13.2% to 2.83; touched its **2.75** support | n/a (avoid was correct) |
| **NBIS** | Avoid until Dec 11 | −7.8% to 93.71, into the post-Dec 11 "potential zone" (89–95) | n/a (avoid was correct) |
| **CRWV** | Avoid | −5.65%; $3B equity-plus-warrant raise | n/a (avoid was correct) |
| **OUST** | Zone 29.50–31.00; needs a 1H higher low | Low **28.99**, below the zone. The 1H chart made lower lows into 29.36 at 14:30; close 29.64. | **Not triggered.** Stop 27.30 is intact. |
| **CRDO** | Watch 93–98; needs a daily reversal candle | Low 93.77, close 94.91. The candle is bearish (O 97.25). 86.48 held. | **Not triggered** |
| **KTOS** | Zone 29.50–30.50 (no extra confirmation required) | Traded in the zone most of the day. Low 29.27, close **29.67**. | **Triggered (filled).** Mark-to-close ≈ −1% from the 30.00 midpoint. Stop 27.60 is intact. |
| **PL** | Wait for Dec 10 earnings | −5.1% to 10.73, slightly below the 11.00 top of its post-earnings zone | n/a (waiting) |
| Market | Reduce if SPY closes < 716 or QQQ < 633 | SPY 721.10, QQQ 644.13 | **Not hit** (SPY is 0.7% away) |

**Scorecard [F]:** 1 triggered (KTOS), 1 invalidated (MU), the rest not triggered. All three AVOID calls were correct (VELO −13%, NBIS −8%, CRWV −6%).

---

### 3. Earnings, filings and news today

**Filings, SEC EDGAR [F]**
- **CRWV:**
  - **S-3ASR** (automatic shelf), filed 07:39 ET.
  - **424B2** preliminary (08:08 ET) and final (08:33 ET) prospectus.
  - Terms: about $3.0B gross at $60.00 per unit; 5-year **$95 warrants**; settles Dec 9; 60-day lock-up. Class A shares go from 464.1M to 471.1M, or 564.1M if all warrants are exercised. ([final prospectus](https://www.sec.gov/Archives/edgar/data/1769628/000162828026077548/coreweave-finalprosupp.htm))
  - **[O]** Buyers paid a ~25% premium to Friday's close for shares plus a long-dated call option. The market priced the dilution, not the premium (−5.65%).
- **KTOS:** **Form 144** (16:28 ET). Thomas Mills proposes to sell **9,011 shares (~$278k)** through Morgan Stanley, dated Dec 7. That is under 0.01% of shares outstanding, so it is small. [O] Not material. ([Form 144](https://www.sec.gov/Archives/edgar/data/1069258/000195004726011970/xsl144X01/primary_doc.xml))
- **All other watchlist names** (RKLB, BKSY, RDW, ASTS, MRVL, MU, VELO, NBIS, OUST, CRDO, PL): **no new filings since Dec 5**, as of 16:39 ET.
- **NVDA (reference):** no 10-Q yet. The Rule 12b-25 extension runs to about **Wed Dec 9 [E]**.

**News**
- **MU [F]:** Bernstein downgraded the stock to market-perform with a price target of $760 (cut by more than 40%), expecting memory pricing to peak in 2027. ([Fool](https://www.fool.com/investing/2026/12/07/why-micron-stock-just-dropped/))
- **NVDA / sector [F]:**
  - Nvidia missed its 10-Q deadline. Coverage also cited an SEC inquiry and congressional testimony by CEO Jensen Huang.
  - The US tightened AI-chip export controls to Southeast Asia. Citi cut its target to $190 and warned 2028 sales could be 6–7% lower.
  - ([Fool](https://www.fool.com/investing/2026/12/07/why-nvidia-stock-dropped-on-monday/))
- **Macro [E]:**
  - A 25 bp hike to **4.00–4.25%** is "widely expected" Wednesday.
  - The November CPI (Thursday) consensus is about −0.1% m/m, with headline y/y near or above 4%.
  - Tesla–SpaceX merger talks ended.
  - ([Zacks](https://www.zacks.com/stock/news/3041165/tesla-spacex-merger-collapse-adds-uncertainty-to-wall-street))
- **PL [E]:** The FQ3 consensus is a $0.02 loss on revenue of **$103.7M (+27.6% y/y)**. The report is on Dec 10 after the close. ([Zacks](https://www.zacks.com/stock/news/3041068/planet-labs-ahead-of-q3-earnings-how-to-approach-the-stock-now))
- **MRVL [E]:** A ResearchAndMarkets report says Marvell's warrant to Google vests against up to $120B of custom revenue. This is background, not new. ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/07/3416618/28124/en/custom-ai-accelerator-market-forecast-to-grow-from-15-7-billion-2025-to-233-billion-by-2030-as-marvell-and-qualcomm-grant-hyperscalers-stock-warrants-for-second-source-seats.html))
- **No material news:** RKLB, BKSY, RDW, ASTS, VELO, NBIS, OUST, CRDO, KTOS (besides the Form 144). No watchlist company reported earnings today or after hours.

---

### 4. Technical update (daily close vs SMAs) [F, computed]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (Δ) | 20d RS vs QQQ | Change since this morning |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 721.10 | 733.37 | 752.89 | 757.23 | 734.81 | 41.9 | +1.36 (↓) | — | 2nd close below the 200-DMA |
| QQQ | 644.13 | 659.17 | 696.29 | 704.47 | 685.40 | 42.5 | +2.80 (↓) | — | **Lost the 20-DMA** (659.8 in the brief) |
| SMH | 423.36 | 457.50 | 521.10 | 543.50 | 527.01 | 39.8 | +2.80 (↓) | −6.9 | Next support is the 20-day low, 393.88 |
| RKLB | 54.50 | 55.52 | 58.41 | 63.95 | 76.82 | 48.6 | +0.79 (↓) | **+4.5** | **Lost the 20-DMA**; strongest RS on the list |
| BKSY | 15.03 | 19.53 | 19.42 | 21.81 | 26.73 | 36.2 | −0.37 (↓) | −27.7 | 0.41 above the 14.62 breakdown line |
| RDW | 6.62 | 6.98 | 8.22 | 9.57 | 10.67 | 43.4 | +0.13 (↓) | −6.3 | Lost the 20-DMA |
| ASTS | 26.88 | 29.02 | 39.46 | 51.13 | 68.52 | 39.4 | +0.91 (↓) | −15.0 | Mid-range (22.5–31.4) |
| MRVL | 146.71 | 147.99 | 200.34 | 210.46 | 191.90 | 43.0 | +4.80 (↓) | **+5.7** | Hammer-type candle at 139 [O]; just below the 20-DMA |
| MU | 677.74 | 708.06 | 847.20 | 894.41 | 786.74 | 43.9 | +13.02 (↓) | 0.0 | **Lost the 20-DMA and 690**; 670 is support |
| VELO | 2.83 | 3.81 | 6.17 | 8.99 | 12.21 | 31.3 | +0.13 (↓) | −47.5 | At its 2.75 support (low 2.75) |
| NBIS | 93.71 | 107.20 | 155.78 | 185.68 | 179.84 | 39.8 | +3.46 (↓) | −25.8 | Inside the 89–95 support |
| CRWV | 45.23 | 48.84 | 60.62 | 73.19 | 85.68 | 43.0 | +1.12 (↓) | −0.7 | Approaching 43–44 support |
| OUST | 29.64 | 31.30 | 33.35 | 35.96 | 33.63 | 46.8 | +0.44 (↓) | −13.0 | **Lost the 20-DMA**; 28.8 support next |
| CRDO | 94.91 | 118.66 | 153.91 | 181.93 | 180.35 | 35.4 | +0.34 (↓) | −19.4 | Near the 93.3 support (low 93.77) |
| KTOS | 29.67 | 31.56 | 36.97 | 44.28 | 55.26 | 37.8 | +0.44 (↓) | −13.6 | In its base; 26.6 floor |
| PL | 10.73 | 12.19 | 13.78 | 17.09 | 25.19 | 37.4 | +0.07 (↓) | −12.7 | Inside the 10.6–11.0 support |

- **[F] Momentum:** every MACD histogram except BKSY's is still positive but **falling**. The late-November bounce is losing momentum across the board, and BKSY's histogram is already negative.
- **[F] Volume:** there was **no breakout on volume** today. Volume confirmation of breakdowns isn't possible either, because consolidated volume was unavailable (see Data notes).
- **[F] Levels that changed:**
  - QQQ, RKLB, RDW, MU and OUST all closed below their 20-DMAs.
  - VELO tested 2.75, BKSY tested 14.77 against its 14.62 line, and CRDO tested 93.77 against 93.3.
  - MRVL undercut 140 intraday but closed above it.

---

### 5. Plan for Tuesday, Dec 8 [O unless marked]

**Stance: WAIT, with no new entries before Wednesday's FOMC (14:00 ET) and Thursday's CPI.**
- The tape is in a downtrend: SPY is below its 200-DMA, QQQ has lost its 20-DMA, and SMH is −4%.
- Manage the existing KTOS fill. Any new position should be **quarter-size** and only at the levels below.
- Cut gross exposure if **SPY closes < 716** or **QQQ closes < 633**.

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | Notes |
|---|---|---|---|---|---|
| **MRVL** | 🟡 POTENTIAL BUY | 140–147. Trigger: hold 139 and get a **daily close > 152.3** | 129.0 | 165.8 / 202 | Best relative strength among the semis. A Broadcom (Dec 9) read-through is due. |
| **RKLB** | 🟡 POTENTIAL BUY | 52.0–54.5. Trigger: 1H RSI > 50 with a higher low, or a **daily close back above 55.5 (the 20-DMA)** | 48.8 | 61.4 / 68.3 | Smallest decline for 2 days running. |
| **KTOS** | 🟢 FILLED; HOLD | Filled at 29.5–30.5. Add only on a daily close > 33 | 27.6 | 33.0 / 37.3 | The Form 144 is immaterial. |
| **OUST** | ⚪ HOLD / MONITOR (downgraded) | Re-entry: hold 28.8 and reclaim 31.3 (the 20-DMA) | 27.3 | 34.7 / 40.4 | It broke below its zone today. |
| **MU** | ⚪ HOLD / MONITOR (downgraded) | New zone 650–670, with a **close back above 690** to confirm | 630 | 708 / 775 | Downgrade overhang; earnings Dec 17. Use half size at most into the print. |
| **CRDO** | ⚪ HOLD / MONITOR | Zone 93–98; needs a daily reversal candle | 85.5 | 120 / 127.5 | A close < 86.48 invalidates it. |
| **BKSY** | ⚪ HOLD / MONITOR | Zone 14.6–15.2; needs a reversal candle | 13.8 | 18.0 / 19.8 | A close < 14.62 is a breakdown: stand aside. |
| **RDW** | ⚪ HOLD / MONITOR | Daily close > 7.56 on RVOL > 1.5 | 6.70 | 8.30 / 9.45 | Support 6.37. |
| **ASTS** | ⚪ HOLD / MONITOR | Daily close > 31.40 on RVOL > 1.5 | 27.0 | 36.7 / 40.2 | A close < 25 opens 22.5. |
| **PL** | ⚪ HOLD / MONITOR | Wait for Dec 10 earnings; then 10.6–11.0 must hold | 9.6 | 12.7 / 13.9 | Consensus revenue is $103.7M [E]. |
| **NBIS** | 🔴 AVOID | None before Dec 11. Afterwards: 89–95 | 82 | 109 | Nasdaq-100 deletion risk [E]. |
| **CRWV** | 🔴 AVOID | None. Watch 43–44, then 37.4 | — | — | Offering settles Dec 9. |
| **VELO** | 🔴 AVOID | None | — | — | A close < 2.75 means new lows. |

**Key events**
- **Tue Dec 8:**
  - The FOMC meeting begins. The Fed is in its blackout period, so **no Fed speakers**.
  - No watchlist earnings.
  - [E] NFIB small-business optimism is usually released on the second Tuesday of the month; the date is unconfirmed.
- **Wed Dec 9:**
  - **FOMC decision at 14:00 ET** (25 bp hike to 4.00–4.25% expected [E]), followed by the press conference.
  - **Broadcom earnings after the close.**
  - **NVDA 10-Q deadline [E].**
  - CRWV offering settles.
- **Thu Dec 10:** **November CPI** (08:30 ET); **Planet Labs earnings** after the close (call at 17:00 ET).
- **Fri Dec 11:** **Nasdaq-100 reconstitution list** (affects NBIS and CRWV).
- Later: Dec 15 Anthropic share unlock (~300M shares [E]); Dec 16 OUST at the Northland conference; **Dec 17 MU earnings**.

---
*Information only, not individualised investment advice. Prices are delayed or extended-hours partial as of about 16:35 ET on Dec 7, 2026. Re-check all levels against live quotes before acting.*
