## 🌙 Post-Market Briefing: Friday, December 11, 2026

**Data notes (read first)**
- **Today's prices:** Twelve Data `/quote?prepost=true` (open, high, low, close, previous close, extended-hours price) and 1-minute regular-session bars (09:30–16:00 ET), pulled about 16:32–16:45 ET (21:32–21:45 UTC, 23:32–23:45 Bucharest).
  - Massive `/v1/open-close` and today's minute aggregates returned `NOT_AUTHORIZED` for the current day, so Twelve Data is the fallback for today's bar.
  - History comes from Massive daily aggregates (adjusted), Sep 2025 → Dec 10.
- **After-hours (AH):** captured only about 30–45 minutes into the 16:00–20:00 ET session. A 15:59/16:00 timestamp means no AH trade had printed when I pulled the data, or the feed had not updated. Later AH moves are **not** captured.
- **RVOL:** Twelve Data's intraday volumes are clearly incomplete today: 1–6% of normal for almost every ticker, and the daily-bar endpoint shows the same gap. **RVOL is n/a for everything except CRWV**, whose daily volume (46.2M) looks complete (0.74× the 20-day average). VWAP comes from the same minute bars and is an estimate.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14). I computed them myself with today's close appended.
- **Filings:** SEC EDGAR submissions API for all 13 names, filings dated Dec 10 onward, checked at about 16:45 ET.
- **News:** Massive `/v2/reference/news` since Dec 10 21:00 UTC (mostly Motley Fool opinion pieces), plus targeted web searches.
- **Morning brief graded:** `reports/2026-12-11-market-intelligence.md` (branch `claude/pensive-clarke-jwhd0b`). Its 3 extra candidates are **KTOS, CRDO and PL**.
- **Labels:** **[F]** fact (market data, filing, primary or reputable source) · **[E]** estimate, single-source or unverified · **[O]** my opinion. Information only, not personalised investment advice.

---

### 🧭 Three takeaways

1. **[F] Semis bounced and AI-cloud stocks broke down.**
   - SMH +3.35% to 427.33 (closed near the high), QQQ +1.20%, SPY only +0.26%: it faded from 711.38 to close below VWAP and still under its 200DMA.
   - **MU +6.6% to 756.70** on its automotive LPDDR6 launch, and the $35B buyback window opened Dec 9.
   - Meanwhile **CRWV −7.3% closed at the day's low (40.74)** below its 40.88 support. **NBIS −6.6% (84.28)** lost its 89.4 support.
   - [O] The market is separating chip suppliers from the neoclouds that need financing.
2. **[F/O] Morning setups: 2 triggered, 0 stops, 0 targets.**
   - **RKLB triggered.** It dipped to 54.03 inside the 53–55 zone, printed a 1h hammer, refilled ≤55 in the afternoon and closed 55.84.
   - **RDW's optional range-bottom bid filled** (low 6.51).
   - **PL's reversal setup validated but did not fill.** 9.71 held, the low was 10.46, and it closed **11.86, at the high, after being −17% AH last night**. Price was inside the 10.0–10.5 zone for only 2 minutes, before the reversal.
   - **OUST** pierced its zone (low 26.07) and reversed, but the 4h confirmation came at about 27.8, above the zone. Not filled as written.
3. **[E] Nasdaq-100 annual changes are due tonight after the close and were not yet published when I checked (about 16:45 ET).**
   - Previews expect **CRWV to be deleted and NBIS to stay narrowly** ([KuCoin](https://www.kucoin.com/blog/nebius-may-retain-nasdaq-100-spot-as-coreweave-faces-potential-removal), [TechFlow](https://www.techflowpost.com/en-US/newsletter/148281/nasdaq-100-year-end-adjustment-anthropic-added-coreweave-removed-nebius-stays)). The changes take effect before the open on Dec 21.
   - **Check the official list before Monday's open.** Next week: PPI (Tue), retail sales (Wed), **MU earnings Thu Dec 17 after the close**, quad witching Fri.

---

### 1. Session recap: Fri Dec 11 [F]

| Ticker | Close | % chg | High | Low | Close in day's range | RVOL | VWAP [E] | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 705.35 | +0.26% | 711.38 | 701.80 | 37% | n/a | 707.19 | 707.00 | 16:16 |
| QQQ | 640.19 | +1.20% | 645.22 | 631.68 | 63% | n/a | 639.34 | 641.58 | 16:15 |
| SMH | 427.33 | **+3.35%** | 429.98 | 413.12 | 84% | n/a | 425.01 | — | — |
| RKLB | 55.84 | −1.47% | 57.10 | 54.04 | 59% | n/a | 55.54 | 55.83 | 16:01 |
| BKSY | 16.51 | −0.21% | 16.58 | 15.00 | **95%** | n/a | 15.79 | — | — |
| RDW | 6.69 | −1.18% | 6.87 | 6.51 | 50% | n/a | 6.68 | 6.71 | 16:19 |
| ASTS | 23.92 | −4.05% | 24.81 | 23.59 | 27% | n/a | 24.05 | 24.02 | 16:01 |
| MRVL | 149.06 | +2.68% | 150.95 | 142.41 | 78% | n/a | 147.22 | 149.05 | 16:34 |
| **MU** | **756.70** | **+6.61%** | 764.24 | 719.59 | 83% | n/a | 748.34 | 760.20 | 16:36 |
| VELO | 2.89 | 0.00% | 2.97 | 2.73 | 67% | n/a | 2.88 | — | — |
| **NBIS** | 84.28 | **−6.59%** | 91.04 | 82.78 | 18% | n/a | 84.96 | 85.19 | 16:29 |
| **CRWV** | 40.74 | **−7.26%** | 44.64 | 40.62 | **3%** | 0.74× | 41.62 | 41.05 | 16:38 |
| OUST | 27.81 | +0.47% | 28.13 | 26.07 | 85% | n/a | 27.60 | — | — |
| KTOS | 32.40 | −1.62% | 33.36 | 32.26 | 12% | n/a | 32.74 | — | — |
| CRDO | 88.27 | +1.72% | 91.09 | **85.09** | 53% | n/a | 88.70 | — | — |
| **PL** | 11.86 | −4.09% | 11.89 | 10.46 | **98%** | n/a | 11.34 | 11.81 | 16:00 |

- **[F] Two-way tape.** Semis and memory led: SMH +3.4%, MU +6.6%, MRVL +2.7%. Neoclouds were sold: CRWV −7.3%, NBIS −6.6%. Space names were mixed to soft, and ASTS fell another 4%.
- **[F] The broad market faded.** SPY's high came at 11:33 ET and it closed in the bottom 40% of its range, below VWAP. QQQ held most of its gain.
- **[F] Intraday shape.** Almost every name made its low in the first 30 minutes (≈09:59–10:00 ET) and then recovered. The exceptions were **CRWV and KTOS, which made their lows in the last hour** (15:54 and 15:21 ET). That is weakness into the close.
- **[F] PL's open-to-close reversal:** −15.7% at the 10.46 low versus last night's close of 12.41, then +13.3% off the low to finish at 11.86, at the high of the day. It closed above its 20DMA.

---

### 2. Morning setups: graded [F prices / O judgement]

| Ticker | Morning plan | Today's range | Zone reached? | Confirmation? | Stop / target hit? | Status |
|---|---|---|---|---|---|---|
| **RKLB** | Pullback to 53–55 if 52.9 holds + 1h bullish reversal or reclaim of VWAP; stop 50.50 | 54.04–57.10 | **Yes** (09:44–10:00, and again 14:30–15:30, low 54.92) | **Yes**: 09:30 1h bar is a hammer (low 54.04, close 55.62); price refilled ≤55 after it | Stop 50.50 intact | **✅ TRIGGERED** (fill assumed at ≈55.00) |
| BKSY | Close >18.50 on volume ≥1.5× | 15.00–16.58 | — | No | — | **Not triggered**. [F] It tested the 14.6–15.0 base and closed at the high |
| **RDW** | Optional small range-bottom bid 6.45–6.65; stop 6.15 | 6.51–6.87 | **Yes** (134 minutes in the zone) | Not required | Stop 6.15 intact | **✅ TRIGGERED** (small size; fill ≈6.60) |
| ASTS | No trade; reconsider on a reclaim of 27.50 | 23.59–24.81 | — | — | — | **No trade**. A 4th straight lower close, but 22.50 held |
| MRVL | 133–140 on a 4h bullish reversal; stop 127 | 142.41–150.95 | No (low 2.41 above) | — | — | **Not triggered**. It reclaimed its 20DMA instead |
| MU | No position before Dec 17; post-earnings breakout above 777 | 719.59–764.24 | — | — | 653 invalidation intact | **No trade (by design)** |
| VELO | Avoid | 2.73–2.97 | — | — | — | **No trade** |
| NBIS | No trade until the index decision | 82.78–91.04 | — | — | — | **No trade**. [F] It broke the 89.4 support |
| CRWV | No trade; reconsider only on a reclaim of 48 | 40.62–44.64 | — | — | — | **No trade**. [F] It broke the 40.88 support and closed at the low |
| OUST | 26.3–26.8 only on a 4h reversal; stop 24.8 | 26.07–28.13 | **Yes** (09:45–10:07) | 4h reversal **yes** (09:30 4h bar: low 26.07, close 27.98), but it confirmed only after price left the zone | Stop 24.8 intact; no close below 26.3 | **Not triggered (not fillable as written)** |
| KTOS | Retest 31.0–32.0; stop 29.20; no chase above 33.5 | 32.26–33.36 | No (low 0.26 above) | — | — | **Not triggered**. [F] It closed near the low (12% of the range) on an up day for QQQ |
| CRDO | Close >96.3 with volume, or a ≥5-session base | 85.09–91.09 | — | No | Weekly <80 invalidation not hit | **Not triggered**. [F] It made a new 52-week low at 85.09, then closed +1.7% |
| **PL** | Only if 9.71 holds + reversal candle: buy 10.0–10.5; stop 9.30 | 10.46–11.89 | **Barely** (2 minutes, 10:00–10:01) | Reversal **yes**, but it formed after price left the zone | — | **Not triggered (setup validated, entry missed)**. Not invalidated: 9.71 held |

**Summary:**
- 2 triggered (RKLB, RDW small). 0 stops, 0 targets, 0 invalidated.
- OUST and PL did what the plan expected (support held, then a reversal), but they confirmed above the entry zone, so a limit buy in the zone with confirmation required would not have filled.
- **[O] Open marks at the close:** RKLB +1.5% from ≈55.00, with 9.1% risk to 50.50. RDW +1.4% from ≈6.60, with 6.8% risk to 6.15.
- **[O] Carried from Thursday's post-market plan:** OUST was held from ≈27.90 with a stop at 25.90. Today's 26.07 low came within $0.17 of that stop, and it closed at 27.81.

---

### 3. Earnings, filings and news (Dec 10 after the close → Dec 11 AH)

**Macro and sector**
- **[E] Nasdaq-100 annual reconstitution:** due after today's close and effective before the open on Dec 21. **It was not yet published when I checked (about 16:45 ET).**
  - Previews based on market caps at the Nov 30 close expect **CRWV deleted, NBIS retained (narrowly), and Anthropic added** under the fast-entry rule ([KuCoin](https://www.kucoin.com/blog/nebius-may-retain-nasdaq-100-spot-as-coreweave-faces-potential-removal), [TechFlow](https://www.techflowpost.com/en-US/newsletter/148281/nasdaq-100-year-end-adjustment-anthropic-added-coreweave-removed-nebius-stays), [Seoul Economic Daily](https://en.sedaily.com/market/2026/12/10/nasdaq-100-reshuffle-list-due-dec-12-as-anthropic-joins)).
- **[F] Semis tailwind:** on Dec 9 after the close, Broadcom reported fiscal Q4 revenue of $35.4B (+97%) and AI semiconductor revenue of $22.3B (+245%). It guided fiscal Q1 to about $38.7B, with AI semis at $26.0B ([Broadcom via Finviz](https://finviz.com/news/431954/broadcom-inc-announces-fourth-quarter-and-fiscal-year-2026-financial-results-and-quarterly-dividend)).
  - [O] Together with MU, this supports the "suppliers OK" side of today's split.
- **[E] Neocloud pressure continued.** Reports cite higher borrowing costs after the Dec 9 Fed hike, Nvidia's warnings about neocloud financing, Bloomberg Intelligence's cut to its neocloud capex forecast, and the Nscale campus pause ([Benzinga](https://www.benzinga.com/trading-ideas/movers/26/12/64082288/why-is-coreweave-stock-falling-friday-2), [Investing.com](https://www.investing.com/news/stock-market-news/why-is-coreweave-stock-sliding-today-93CH-5082294)).
  - The Dec 4 WSJ report on OpenAI's revenue plateau still hangs over the group ([Fortune](https://fortune.com/2026/12/04/openai-revenue-stagnates-report-gpt-6-2-model/)).

**Watchlist**
- **RKLB:** No material news. No filings.
- **BKSY:** [F] Three **Form 144s** (filed Dec 10 after the close) from officers B. O'Toole (25,208 shares, ≈$417k), C. Lin (11,807, ≈$195k) and H. Dubois (13,775, ≈$228k). All three sales come from **RSU vesting**, with sale dates Dec 10–11 ([EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1753539&type=144)).
  - [O] These look like routine sales to cover taxes and are small. They do not change the thesis.
- **RDW:** No material news. No filings.
- **ASTS:** No material news. No filings. The BlueBird 14–16 launch is still reported for about Dec 30 [E].
- **MRVL:** No material news. Opinion pieces only. (The Dec 10 dividend 8-K was covered yesterday.)
- **MU:** [F] Micron is the **first to ship automotive-grade LPDDR6** (qualified samples) ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/11/3419715/14450/en/micron-first-to-ship-automotive-grade-lpddr6-accelerating-ai-at-the-intelligent-edge.html), [Motley Fool](https://www.fool.com/investing/2026/12/11/why-micron-stock-popped-again-today/)).
  - [F] The **$35.16B buyback authorization** became usable on Dec 9 after the CHIPS Act restriction lapsed. The actual pace of repurchases is **[E] unverified** ([Coinpaper](https://coinpaper.com/40141/micron-stock-jumps-11-as-35-billion-share-buyback-authorization-takes-effect)).
  - [E] A "stock split on Dec 17" prediction is opinion only. No filings. Earnings are still **Thu Dec 17 after the close** [F].
- **VELO:** No material news. No filings.
- **NBIS:** No company news. Sector and index-related selling. No filings.
- **CRWV:** [F] **Form 144** filed today by officer **Nitin Agrawal**: 64,857 shares, ≈$2.74M, restricted stock, sale date Dec 11 ([EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1769628&type=144)). [O] It is not large, but the optics are poor right after a $3B dilutive raise. No other news.
- **OUST:** No material news. No filings.
- **KTOS:** No material news. No filings.
- **CRDO:** No material news. No filings.
- **PL:** [F] First session after earnings. The 8-K (Items 2.02/7.01) and 10-Q were filed Dec 10 ([10-Q](https://www.sec.gov/Archives/edgar/data/1836833/000119312526493236/pl-20261031.htm)); the numbers are covered in yesterday's report.
  - [E] Coverage points to the year-to-date **cash burn of $45.4M**, against +$58.6M of free cash flow a year ago, as the main concern ([Motley Fool](https://www.fool.com/investing/2026/12/11/why-planet-labs-stock-just-crashed/)). No analyst rating changes were found.

---

### 4. Technical update (daily, today's close appended) [F indicators / O read]

| Ticker | Close | 20DMA | 50DMA | 100DMA | 200DMA | RSI14 | MACD hist (prior) | ATR % | Read [O] |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 705.35 | 725.30 ↓ | 748.92 ↓ | 756.00 ↓ | 735.34 ↑ | 36.8 | −1.09 (−0.42) | 1.8 | Weak bounce rejected at 711; bearish MACD momentum building. 686.75 support / 725–735 resistance |
| QQQ | 640.19 | 651.35 ↓ | 688.69 ↓ | 702.18 ↓ | 686.11 ↑ | 42.9 | +0.74 (+1.06) | 2.8 | Inside Thursday's range; still below all MAs |
| SMH | 427.33 | 443.49 ↓ | 506.42 ↓ | 537.63 ↓ | 527.15 ↑ | 42.6 | **+1.27 (+0.94), rising** | 5.7 | Recovered 61% of Thursday's drop; 443 (20DMA) is the test |
| RKLB | 55.84 | 54.31 ↓ | 57.32 ↓ | 63.50 ↓ | 76.54 ↓ | 49.9 | +0.59 (+0.74) | 7.7 | Held the 20DMA again; higher-low structure (52.91) intact. 57.3 / 61.4 overhead |
| BKSY | 16.51 | 18.07 ↓ | 18.99 ↓ | 21.57 ↓ | 26.66 ↓ | 43.1 | −0.11 (−0.17) | 9.1 | **Hammer at the 15.00 base** (close at 95% of the range). Constructive but below all MAs |
| RDW | 6.69 | 6.70 ≈ | 7.90 ↓ | 9.48 ↓ | 10.63 ↓ | 44.4 | +0.11 (+0.12) | 8.3 | Still pinned to the 20DMA inside 6.45–7.56 |
| ASTS | 23.92 | 27.08 ↓ | 36.79 ↓ | 49.75 ↓ | 67.35 ↓ | 34.5 | +0.40 (+0.58) | 12.2 | −14% in 5 days; 22.50 is the last swing low |
| MRVL | 149.06 | 145.62 ↓ | 191.29 ↓ | 208.38 ↓ | 193.29 ↑ | 45.1 | +3.70 (+3.90) | 8.7 | **Reclaimed the 20DMA**; 157.4 lower high is resistance |
| MU | 756.70 | 698.21 ↓ | 818.99 ↓ | 886.67 ↓ | 792.68 ↑ | 51.6 | **+14.80 (+12.34), rising** | 8.3 | Undid most of Thursday's reversal; 764–777 then the 793 200DMA overhead |
| VELO | 2.89 | 3.30 ↓ | 5.54 ↓ | 8.68 ↓ | 12.07 ↓ | 35.1 | +0.11 | 15.6 | Drifting toward the 2.65 low |
| NBIS | 84.28 | 97.62 ↓ | 144.38 ↓ | 181.40 ↓ | 179.61 ↓ | 37.8 | +2.12 (+2.81) | 15.3 | **Breakdown below 89.4**; 75.6 next |
| CRWV | 40.74 | 46.91 ↓ | 57.21 ↓ | 71.87 ↓ | 84.63 ↓ | 39.2 | +0.21 (+0.56) | 13.0 | **Breakdown below 40.88** at the low of the day on 0.74× volume; 37.40 (52-week low) next |
| OUST | 27.81 | 29.43 ↓ | 32.39 ↓ | 35.59 ↓ | 33.82 ↑ | 43.7 | −0.05 (+0.04) | 10.0 | Long lower wick (26.07) and close in the upper range; 29.4 overhead |
| KTOS | 32.40 | 30.69 ↓ | 36.09 ↓ | 43.69 ↓ | 54.08 ↓ | 48.2 | +0.69 (+0.69) | 5.6 | Gave back relative strength; still above the 20DMA, retest zone close |
| CRDO | 88.27 | 109.47 ↓ | 145.31 ↓ | 176.87 ↓ | 179.74 ↓ | 34.6 | −0.70 (−0.73) | 13.3 | New 52-week low then a bounce; no base yet |
| PL | 11.86 | 11.69 ↓ | 13.40 ↓ | 16.65 ↓ | 24.93 ↓ | 47.1 | +0.18 (+0.17) | 8.3 | **Key reversal day:** higher low (10.46 vs 9.71), closed at the high and above the 20DMA |

**Levels that changed today [F]**
- **CRWV:** 40.88 support broke and is now resistance; the next level is 37.40.
- **NBIS:** 89.4 support broke; there is a new intraday low at 82.78.
- **MRVL:** the 20DMA (145.6) was reclaimed and is now support.
- **MU:** 719.6 is the new higher low; resistance is 764.2 (today's high) / 776.7.
- **SPY:** 711.4 is a new near-term ceiling under the 20DMA.
- **BKSY:** the 15.00 base held on a retest.
- **PL:** 10.46 is a new higher low and 11.69 (20DMA) was reclaimed.
- **CRDO:** the 52-week low is now 85.09.
- **OUST:** 26.07 is the new swing low.
- **ASTS:** 23.59 is the new swing low (22.50 still intact).

**Breakouts / breakdowns on volume:** volume is unverifiable for most names today. CRWV's breakdown came on **below-average volume (0.74×)**. [O] That weakens the signal slightly, but closing at the low of the day into the index announcement is still bearish.

---

### 5. Plan for the next session: Monday, Dec 14 [O unless marked]

**Regime: DEFENSIVE / SELECTIVE.**
- SPY is below its 200DMA with a weakening MACD. Semis bounced but are still −15% over 20 days.
- Keep half size and use limit orders inside the zones with confirmation. Do not chase Monday gaps from the index news.
- The week is front-loaded with macro data (PPI Tue, retail sales Wed) and MU on Thursday.

| Ticker | Signal | Entry zone | Confirmation | Stop | T1 / T2 | Notes |
|---|---|---|---|---|---|---|
| **RKLB** | **HOLD (triggered)** · POTENTIAL BUY for anyone not yet in | 53.5–55.0 | 1h higher low / VWAP reclaim | **50.50** | 61.40 / 66.70 | From 55: R:R ≈1.4 to T1 / 2.6 to T2 (risk 4.50). Cancelled on a close below 52.9 |
| BKSY | HOLD / MONITOR (improving) | Aggressive: 15.6–16.2 on a hold of 15.0 · Standard: close >18.10 (20DMA) on volume | Higher low above 15.0 | 14.50 (aggressive) · 16.40 (breakout) | 18.1 / 19.0 | Hammer at the base. Thin liquidity, so small size |
| **RDW** | **HOLD (small, triggered)** | No adds | Breakout add on a close >7.56 with volume | **6.15** | 7.55 / 7.98 | Range trade; ATM dilution risk |
| ASTS | AVOID | — | Reclaim of 27.50 with volume | — | — | A close below 22.50 opens a further leg lower. Launch Dec 30 [E] |
| **MRVL** | **WAIT → POTENTIAL BUY on a retest** | 145–147 (20DMA) | 1h higher low holding 145 | 139.5 | 157.4 / 165.8 | From 146: risk 6.5 vs +11.4 / +19.8, R:R 1.8 / 3.0. The 133–140 deep zone stays valid if the market weakens |
| **MU** | **WAIT** (no position into Dec 17) | — | Post-earnings: gap and hold above 777, then a retest of 760–777 | 735 | 825 / 880 | Momentum improved (MACD rising), but an earnings move of ±12–15% [E] makes a pre-print position a gamble |
| VELO | AVOID | — | — | — | — | Restatement overhang |
| **NBIS** | **AVOID** (event-driven) | If **retained**: a close back above 90 | Daily close >90 + 1h higher low | 82.5 | 97.6 / 100.2 | If **removed**: forced selling into Dec 18–21, target 75.6. Do not catch it |
| **CRWV** | **AVOID** | — | Reclaim of 44.6 after the index news | — | — | Expected deletion [E] plus dilution plus officer sale. 37.40 is in play |
| OUST | HOLD (Thursday's position, stop 25.90) · new entries: WAIT | 26.3–26.8 limit only | 4h reversal **while in the zone** | 24.8 (new) / 25.9 (existing) | 30.5 / 34.0 | Northland conference Dec 16 [F]. A close below 26.0 → 22–23 zone |
| **KTOS** | **POTENTIAL BUY** (unchanged) | 31.0–32.0 | 1h higher low inside the zone | 29.20 | 36.30 / 40.00 | Lost relative strength today; the zone is $0.26 below Friday's low. From 31.5: R:R 2.1 / 3.7 |
| CRDO | WAIT | — | Close >96.3 with volume, or a 5-session base above 85 | 85 | 109.5 / 120 | A new low, then a bounce. Strong fundamentals, but the chart has no base yet |
| **PL** | **UPGRADE: WAIT → POTENTIAL BUY (speculative)** | 11.0–11.4 (around VWAP/20DMA) | Hold of 11.0 + 1h higher low | 10.40 (below Friday's low) | 13.03 / 14.40 | From 11.2: risk 0.80 vs +1.83 / +3.20, **R:R 2.3 / 4.0**. Cancelled on a close below 10.46. The cash-burn concern limits size |

**Key events**
- **Fri Dec 11 (tonight):** [F] Nasdaq-100 annual changes after the close (not yet out at about 16:45 ET); effective before the open on Dec 21.
- **Mon Dec 14:** first session to react to the index list. No confirmed watchlist earnings. No macro releases or Fed speakers verified.
- **Tue Dec 15:** [E] **November PPI at 8:30 ET** (multiple calendars, e.g. [FinancialJuice](https://features.financialjuice.com/2026/12/11/week-ahead-economic-indicators-14th-18th-december-us/), [eOption](https://www.eoption.com/weekly-event-calendar-12-14-2026-12-18-2026/)). This corrects Thursday's "Mon Dec 14" listing.
- **Wed Dec 16:** [E] November retail sales (8:30 ET) and flash PMIs. [F] OUST at the Northland Growth Conference.
- **Thu Dec 17:** [F] **MU fiscal Q1 earnings after the close** (guide $61.5B ±1.5B, gross margin ≈86.25%).
- **Fri Dec 18:** quad witching and the index rebalance trade into the close.
- **Later:** Dec 21, Nasdaq-100 changes take effect. ≈Dec 30, ASTS BlueBirds 14–16 launch [E]. Jan 27, 2027, next FOMC [F].
- **Unverified:** [E] the morning brief flagged a government funding stopgap expiring around Dec 11. I did not verify that tonight.

---
*Facts are sourced and labelled. Entry zones, stops, targets and signals are [O] opinion derived from delayed candle data. Not personalised investment advice. Twelve Data intraday volumes were incomplete today, so RVOL is n/a for most names and VWAP is an estimate. AH prices reflect only the first ~30–45 minutes of the extended session.*
