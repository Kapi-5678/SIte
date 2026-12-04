## 🌙 Post-Market Briefing: Friday, December 4, 2026

> **Sources and timing.**
> - **Today's prices:** **api.twelvedata.com** `/quote?prepost=true`, pulled about 16:35–16:45 ET (21:35–21:45 UTC). Massive's `/v1/open-close` again returned `NOT_AUTHORIZED` ("today's data before end of day"), so Twelve Data is the fallback for today's bar, as the routine allows.
> - **Price history:** Massive daily aggregates (adjusted, consolidated), Sep 2025 → Dec 3, plus today's Twelve Data bar. SMA 20/50/100/200, Wilder RSI(14), MACD(12,26,9) and ATR(14) are computed in-house from those candles.
> - **Relative volume:** **not available today [limitation].** Twelve Data's intraday volume fields are clearly not consolidated (for example MU 0.69M vs. a 20-day average of 38.7M). The one exception is CRWV (36.5M, about 0.50× its average), which looks consolidated but is still flagged **[E]**.
> - **Filings:** SEC EDGAR submissions API for all 13 names, checked about 16:45 ET. Later filings are not covered.
> - **News:** Massive `/v2/reference/news` (since Dec 3 16:00 ET) plus web sources, linked inline.
> - **Labels:** **[F]** fact from market data, a filing or a reputable outlet · **[E]** estimate, single-source or unverified · **[O]** my opinion or analysis. Not investment advice.
> - **Morning brief graded:** `2026-12-04-market-intelligence.md`. The 3 extra candidates are **CRDO, KTOS and COHR**.

---

### TL;DR

1. **[F] It was a risk-off day for AI hardware. SMH fell −6.1% to 440.72, giving back its whole week, and QQQ fell −2.6%.** Every watchlist name closed red (−4% to −12%).
   - **Drivers [E, secondary sources]:** November payrolls came in at **−6k against roughly +90k expected**, with unemployment at 4.0%. A WSJ report said **OpenAI is behind its Q4 revenue targets**. Nvidia fell about 7–8% on its delayed 10-Q and the Huang probe.
   - The neoclouds took the hardest hits: **CRWV −12.3%** and **NBIS −11.4%**.
2. **[F] Three buy zones filled: MU, KTOS and COHR.**
   - **MU** closed inside its 715–735 zone (727.43) and held its 705 trigger (low 705.78). That is a valid trigger, but only by 78 cents.
   - **COHR** fell through its zone to 238.76 and closed at 244.36, right on its 50-day SMA. It is underwater but its stop (228) is intact.
   - **Five setups were invalidated:** MRVL lost 153, OUST lost its 50/200-day cluster, CRDO undercut the Dec 2 low, and NBIS and CRWV both failed their breakout retests.
   - **CRWV missed its 46.90 stop by 8 cents** (low 46.98).
3. **[O] Next week is about the Fed, not stock picking.**
   - The **Dec 8–9 FOMC** (decision Wed Dec 9, 14:00 ET) was priced for a 25 bp hike before today's jobs miss. I could not find post-report FedWatch odds, so check them Monday.
   - Monday's signals: **no new entries until SMH stabilises.** Manage the MU, KTOS and COHR fills with stops as set, at reduced size.

---

### 1. Session recap: Fri Dec 4 [F]

**How to read the table:**
- **RVol** is n/a (see the sources note). For CRWV, about 0.50× is shown and flagged [E].
- **After-hours** is the last extended-hours print, in ET. "none" means the last trade was at 15:59.

| Ticker | Close | % chg | RVol | High | Low | After-hours (ET) |
|---|---|---|---|---|---|---|
| RKLB | 55.93 | −6.98% | n/a | 60.04 | 55.83 | 56.10 (+0.3%) @ 16:22 |
| BKSY | 16.10 | −7.58% | n/a | 17.06 | **15.96** | none (16.10 @ 15:59) |
| RDW | 6.85 | −6.68% | n/a | 7.23 | 6.805 | 6.83 (−0.3%) @ 16:13 |
| ASTS | 27.95 | −8.03% | n/a | 29.92 | 27.17 | 27.69 (−0.9%) @ 16:34 |
| **MRVL** | **151.85** | **−5.95%** | n/a | 155.06 | **147.91** | 151.10 (−0.5%) @ 16:33 |
| **MU** | **727.43** | **−4.42%** | n/a | 743.30 | **705.78** | 726.05 (−0.2%) @ 16:28 |
| VELO | 3.27 | −8.66% | n/a | 3.56 | 3.26 | none (3.27 @ 15:59) |
| **NBIS** | **101.76** | **−11.40%** | n/a | 107.32 | 99.52 | 101.12 (−0.6%) @ 16:34 |
| **CRWV** | **47.90** | **−12.30%** | ~0.50 [E] | 50.83 | **46.98** | 47.90 (0.0%) @ 16:32 |
| OUST | 31.52 | −7.59% | n/a | 33.16 | 31.11 | 31.36 (−0.5%) @ 16:30 |
| CRDO | 102.25 | −9.95% | n/a | 105.69 | 100.58 | 102.89 (+0.6%) @ 16:22 |
| KTOS | 30.89 | −3.92% | n/a | 32.355 | 30.64 | none (30.89 @ 15:59) |
| **COHR** | **244.36** | **−9.51%** | n/a | 254.36 | **238.76** | 242.80 (−0.6%) @ 16:18 |
| SPY | 728.16 | −1.49% | n/a | 736.15 | 725.69 | 727.93 (−0.03%) @ 16:35 |
| QQQ | 654.57 | −2.62% | n/a | 663.82 | 652.09 | 653.89 (−0.1%) @ 16:14 |
| **SMH** | **440.72** | **−6.06%** | n/a | 447.82 | 437.00 | 440.76 (0.0%) @ 16:15 |

*Notes:*
- *Previous closes per Twelve Data, e.g. MU 761.10 and SPY 739.18, differ by a few cents from the 16:00 prints in Thursday's report.*
- *5-day change: SMH +0.1%, QQQ +0.5%, SPY 0.0%. The week's whole rally was erased in one session.*

**Tape read:**
- **[E] Index moves** (preliminary, from [TLDR Daily News](https://tldrdailynews.com/news/top-news/markets/nasdaq-falls-22percent-as-weak-jobs-report-and-openai-revenue-miss-trigger-ai-sell-off-u5x27ymwxy)):
  - Nasdaq −2.2%, S&P 500 −1.4%, Dow −0.4%.
  - The SOX fell about **−6.4%** ([WorldAttention](https://worldattention.com/stories/december-2026-us-semiconductor-market-decline-20ca4cd21f)).
  - The 10-year Treasury yield was about **5.03%**, down from about 5.08% pre-market (single source).
- **[E] Jobs:** November nonfarm payrolls were **−6k vs. roughly +90k expected**. Unemployment was **4.0%** (4.1% expected), average hourly earnings rose +0.2% m/m and +3.0% y/y, and participation was 61.8% ([MarketReader](https://newsletter.marketreader.com/treasuries-rally-as-payrolls-miss-semis-and-south-korea-etfs-slide-marketreader-minute/)). **Verify on bls.gov.**
  - Treasuries rallied on the miss.
- **[E] AI and semis drivers:**
  - A WSJ report said **OpenAI is behind its Q4 revenue targets**, with annualised revenue cited at about $50B, roughly 20% below expectations.
  - **Nvidia fell about 7–8%**, citing the delayed 10-Q and scrutiny of the Huang/chip-diversion probe ([Digital Today](https://www.digitaltoday.co.kr/en/view/127763/nvidia-delays-quarterly-report-filing-sparking-wall-street-focus-on-risk-disclosures)).
  - SK Hynix is reported to have dropped a planned $45B New York NAND fab ([MarketReader](https://newsletter.marketreader.com/treasuries-rally-as-payrolls-miss-semis-and-south-korea-etfs-slide-marketreader-minute/)).
  - Motley Fool summary: [Why Nvidia, Oracle, Micron, Intel, AMD and Broadcom all got clobbered today](https://www.fool.com/investing/2026/12/04/why-nvidia-oracle-micron-intel-amd-and-broadcom-all-getting-clobbered-today-and-what-it-means-for-investors/).
- **[O] What the tape says:**
  - **Rates fell, yet growth still sold off.** That says the market is now worried about AI *demand* (the OpenAI revenue miss), not just the discount rate.
  - The names whose story depends most on OpenAI-linked capex fell the most: the neoclouds (CRWV, NBIS), optics (COHR, CRDO) and MRVL.
  - Defense (KTOS, −3.9%) and memory (MU, −4.4%) held up relatively best.

---

### 2. This morning's setups: graded

| Ticker | Morning plan | What happened [F] | Status |
|---|---|---|---|
| **RKLB** | Zone 54.5–56.5 **only after** a bullish 4h reversal holds the 20-day SMA (~55). Alt: close above 62 on volume. Stop 50.5 | Low 55.83 (inside the zone); close 55.93, at the low of the day, above the 20-day (55.44). No reversal candle | ⚠️ **Zone reached, confirmation not triggered.** No entry |
| **BKSY** | Zone 15.2–16.0 on a higher-low reversal. Stop 14.4 | Low **15.96** (top of the zone, by 4¢); close 16.10, weak | ❌ **Not triggered.** Zone barely tagged, no reversal |
| **RDW** | Zone 6.4–6.7. Stop 5.8 | Low 6.805 | ❌ **Not triggered** |
| **ASTS** | Zone 26.5–28.0 on a retest that holds. Stop 24.8 | Low 27.17; **close 27.95, inside the zone**; after-hours 27.69 | ⚠️ **Zone reached, hold not yet confirmed.** Pending Monday |
| **MRVL** | Zone 153–157, confirmed by a 1h higher low **above 153**. Stop 145 | Low **147.91**; close 151.85, below the zone | ❌ **Invalidated.** The 153 floor broke. Stop 145 not hit |
| **MU** | Zone 715–735 with a **hold above 705**. Stop 668 | Low **705.78** (held by $0.78); **close 727.43, inside the zone** | ✅ **Triggered** (marginal). Reference entry about 727; stop 668 |
| **VELO** | No trade (Avoid) | Close 3.27 (−8.7%), a new post-crash low area | — No setup |
| **NBIS** | Zone 106–110 (breakout retest). Stop 97 | Traded down through the zone to **99.52**; closed 101.76, below the breakout | ❌ **Invalidated.** The breakout retest failed. Stop 97 not hit |
| **CRWV** | Zone 50.5–52.5 (retest of the broken high). Stop 46.9 | Opened 50.59 (in the zone), then fell to **46.98**; closed 47.90 | ❌ **Invalidated.** A zone fill would be about −7 to −9%. **The stop was missed by $0.08** |
| **OUST** | Zone 32.8–33.8 with a 4h hold of the 50/200-day cluster. Stop 29.6 | Gapped below the zone (open 32.24); low 31.11; close 31.52 | ❌ **Invalidated.** The MA cluster was lost. Stop not hit |
| **CRDO** | Zone 105–110 with a **hold of the Dec 2 low (105.1)**. Stop 99 | Opened 105.04; low **100.58**; close 102.25 | ❌ **Invalidated.** The Dec 2 low broke. Stop 99 not hit |
| **KTOS** | Zone 30.0–31.0 on a pullback. Alt: close above 33.7. Stop 28.4 | Low 30.64; **close 30.89, inside the zone** | ✅ **Triggered** (zone fill). Stop 28.4 |
| **COHR** | Zone 246–255 (50-day SMA retest). Stop 228 | Opened 245.92, high 254.36, low **238.76**; close 244.36 | ✅ **Triggered**, but overshot. A fill is about −1 to −4%; close is on the 50-day (245.2). Stop intact |

**Alert levels:**
- **Breakouts:** none fired (RKLB above 62, MU above 811, MRVL above 175, OUST above 36.1, KTOS above 33.7).
- **Breakdowns:** none fired on a closing basis. The closest calls were **CRWV (46.98 vs. 46.9)** and MRVL (147.91, inside the 145–153 gap).

---

### 3. News, earnings and filings (Dec 3 16:00 ET → Dec 4 16:45 ET)

**Earnings today or after the close:** none on the watchlist or among the candidates.

**SEC EDGAR [F]:**
- **No 8-K, S-3, 424B or Form 4 was filed on Dec 4** by any of the 13 names as of about 16:45 ET.
- Late on Dec 3 (after Thursday's report):
  - **CRWV Form 4** (accepted 19:06 ET Dec 3). CFO **Nitin Agrawal sold 5,221 shares on Dec 1** at $49.18–52.39 (four lots, code S). This is small in size. ([filing](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000483/))
  - Earlier on Dec 3: a MRVL Form 425 (Lumentum merger communication) and two NBIS Form 4s. Both were already in the public domain before Thursday's close.

**Per ticker:**

| Ticker | News |
|---|---|
| RKLB | No material news. Motley Fool commentary only ([1](https://www.fool.com/investing/2026/12/04/rocket-lab-stock-is-down-66-is-it-cheap-enough-to-buy-yet/), [2](https://www.fool.com/investing/2026/12/04/prediction-here-s-where-i-think-rocket-lab-stock-will-trade-when-2030-ends/)). The CFO 144 report from the morning remains unconfirmed on EDGAR. |
| BKSY | No material news. Three straight down days since the Dec 2 Investor Day. |
| RDW | No material news. |
| ASTS | No material news. |
| MRVL | No material news. Commentary: [Motley Fool](https://www.fool.com/investing/2026/12/04/is-marvell-stock-a-buy-right-now/). Sector-driven decline. |
| MU | No company news. It fell with the sector ([Motley Fool](https://www.fool.com/investing/2026/12/04/why-nvidia-oracle-micron-intel-amd-and-broadcom-all-getting-clobbered-today-and-what-it-means-for-investors/)). **[E]** The reported SK Hynix NAND fab cancellation would be supply-positive for Micron. **Earnings Dec 17 (confirmed).** |
| VELO | No material news. |
| NBIS | No material news. Sector-driven: neocloud exposure to the OpenAI revenue report **[O]**. |
| CRWV | CFO Form 4 (above). No other material news. Sector-driven, with OpenAI counterparty concerns **[O]**. |
| OUST | No material news. |
| CRDO | No material news ([Zacks commentary](https://www.zacks.com/stock/news/3039902/can-omniconnect-become-credo-s-third-billion-dollar-franchise)). |
| KTOS | No material news. |
| COHR | No material news ([Zacks commentary](https://www.zacks.com/stock/news/3040306/coherent-cohr-up-59-1-since-last-earnings-report-can-it-continue)). |

---

### 4. Technical update (daily close vs. SMAs) [F computed; interpretation O]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (Δ) | Change in structure |
|---|---|---|---|---|---|---|---|---|
| RKLB | 55.93 | 55.44 ✅ | 58.80 ❌ | 64.07 ❌ | 76.90 ❌ | 50.4 | +0.99 (falling) | **Lost the 50-day.** Holding the 20-day and the 54–55 gap |
| BKSY | 16.10 | 19.84 ❌ | 19.58 ❌ | 21.87 ❌ | 26.75 ❌ | 39.2 | −0.28 (falling) | At 16.1 support. Next is 14.62 (52-week low) |
| RDW | 6.85 | 7.01 ❌ | 8.32 ❌ | 9.58 ❌ | 10.67 ❌ | 45.4 | +0.15 (flat) | **Lost the 20-day.** Rejected at 7.56 |
| ASTS | 27.95 | 29.29 ❌ | 40.16 ❌ | 51.41 ❌ | 68.79 ❌ | 41.2 | +1.05 (falling) | **Lost the 20-day.** In the 26.5–28 support zone |
| MRVL | 151.85 | 147.71 ✅ | 202.65 ❌ | 210.87 ❌ | 191.56 ❌ | 44.9 | +5.31 (flat) | **Lost the 153–155 base.** The 20-day still holds |
| MU | 727.43 | 708.69 ✅ | 855.30 ❌ | 896.17 ❌ | 785.49 ❌ | 47.9 | +16.18 (rising) | Successful test of the 705–709 area (20-day). **The best relative structure** |
| VELO | 3.27 | 3.94 ❌ | 6.34 ❌ | 9.07 ❌ | 12.24 ❌ | 34.6 | +0.16 | Downtrend. Support 2.75–3.0 |
| NBIS | 101.76 | 109.00 ❌ | 158.66 ❌ | 186.46 ❌ | 179.86 ❌ | 42.4 | +3.97 (flat) | **Failed breakout.** Back below 110 and the 20-day |
| CRWV | 47.90 | 48.90 ❌ | 61.46 ❌ | 73.47 ❌ | 85.90 ❌ | 45.4 | +1.49 (falling) | **Failed breakout.** Below the 20-day and testing 46.9–47.9 |
| OUST | 31.52 | 31.56 ≈ | 33.63 ❌ | 36.01 ❌ | 33.57 ❌ | 50.2 | +0.61 (falling) | **Lost both the 50- and 200-day.** Now on the 20-day |
| CRDO | 102.25 | 119.94 ❌ | 156.23 ❌ | 183.07 ❌ | 180.49 ❌ | 37.8 | +1.14 (falling) | **Undercut the post-earnings low (105.1).** Range floor 93 |
| KTOS | 30.89 | 31.83 ❌ | 37.29 ❌ | 44.46 ❌ | 55.59 ❌ | 41.1 | +0.52 (flat) | Back below the 20-day. Still inside the 26.6–33 base |
| COHR | 244.36 | 223.11 ✅ | 245.17 ≈ | 270.78 ❌ | 296.96 ❌ | 53.2 | +7.91 (falling) | Rejected at the 100-day (271). **Testing the 50-day** |
| SPY | 728.16 | 734.09 ❌ | 753.90 ❌ | 757.52 ❌ | 734.65 ❌ | 44.8 | +2.10 (falling) | **Lost the 20- and 200-day** |
| QQQ | 654.57 | 659.78 ❌ | 698.30 ❌ | 705.09 ❌ | 685.23 ❌ | 45.3 | +3.95 (falling) | Lost the 20-day |
| SMH | 440.72 | 459.53 ❌ | 524.77 ❌ | 544.95 ❌ | 526.97 ❌ | 42.7 | +4.48 (falling) | **Lost the 20-day.** The relief rally failed |

**Breakdowns and breakouts on volume:** I can't confirm volume today (see the sources note). By price, the clear breakdowns were **SPY below its 200-day**, SMH below its 20-day, and the failed breakouts in **NBIS and CRWV**. There were no upside breakouts. **[O]** The daily MACD histograms are still positive but rolled over almost everywhere. That is a classic failed bear-market rally signature unless Monday or Tuesday reclaim the 20-day SMAs.

**Levels that changed:**
- **MRVL:** 153–155 changes from support to resistance.
- **OUST:** 33.6 (the 50/200-day cluster) is now resistance.
- **NBIS:** 107–110 is now resistance.
- **CRWV:** 50.5–52 is now resistance.
- **CRDO:** 105 is now resistance.
- **SPY:** the 734–735 area (20- and 200-day SMAs) is now resistance.

---

### 5. Plan for the next session (Mon Dec 7) [O]

**Stance: defensive.**
- No new entries Monday morning. Let the first hour show whether Friday's flush gets follow-through.
- New longs only if **SMH holds about 437 (Friday's low)** and reclaims **459.5 (its 20-day SMA)**.
- Size at no more than half of normal into the FOMC.

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | Note |
|---|---|---|---|---|---|
| **MU** | **HOLD (triggered) / POTENTIAL BUY** | Filled about 715–735. Add only on a close above 743 (Friday's high) | **668** | 784 (200-day) / 827 | Best relative strength. Dec 17 earnings make it binary, so keep size small |
| **KTOS** | **HOLD (triggered)** | Filled 30–31. Alt add: close above 33.7 | **28.4** | 37.3 / 41 | Defense hedge vs. the AI-capex tape |
| **COHR** | **HOLD (triggered), at risk** | Filled 246–255 (overshoot to 238.8) | **228** | 271 / 297 | A close below 238 would mean the 50-day failed. Consider cutting early |
| ASTS | WAIT FOR CONFIRMATION | Buy 26.5–28.0 only on a green close that holds 26.5 | 24.8 | 30.4 / 32.6 | Launch about Dec 30 [E] is binary |
| RKLB | WAIT FOR RETEST | 54.0–55.5 with a bullish daily reversal | 50.5 | 58.8 / 64.0 | Below 54 opens 50–51 |
| MRVL | WAIT FOR RETEST (downgraded) | 145–149 holding the 20-day (147.7), or a reclaim of 155 | 141 | 165.8 / 174.5 | Lumentum S-4 timing still unconfirmed |
| OUST | WAIT (downgraded) | 30.0–31.0 holding the 20-day, or a reclaim of 33.7 | 29.6 → 28.8 | 36.0 / 40.4 | The 50/200-day cluster is now resistance |
| CRDO | HOLD / MONITOR (downgraded) | 93–97 range floor on a reversal, or a reclaim of 105 | 89 | 120 / 128 | Lost the post-earnings low |
| NBIS | HOLD / MONITOR (downgraded) | 95–98 on a hold, or a reclaim of 110 | 91 | 110 / 129.5 | Failed breakout |
| CRWV | HOLD / MONITOR, lean avoid | None. A close below 46.9 damages the thesis | 46.9 | — | OpenAI and debt exposure. CFO sold |
| BKSY | HOLD / MONITOR | 15.2–16.0 only on a higher-low reversal | 14.4 | 19.2 / 21.4 | Weak after Investor Day |
| RDW | HOLD / MONITOR, lean avoid | 6.4–6.7 | 5.8 | 7.6 / 8.4 | ATM dilution risk |
| VELO | AVOID | — | — | — | Trend broken, short report, dilution |

**Indices:**
- SPY needs to reclaim 734–735, with 725.7 as the support to watch.
- QQQ: reclaim 660, support 652.
- SMH: reclaim 459.5, support 437. Below that, 394–415 (the November lows area) is open **[O]**.

**Key events:**

| Date | Event | Status |
|---|---|---|
| Mon Dec 7 | No watchlist earnings. Watch for any NVDA 10-Q filing or news from the Huang probe | NVDA filing status **[E]** |
| **Dec 8–9** | **FOMC.** Decision **Wed Dec 9, 14:00 ET**, with Powell's press conference after. A 25 bp hike to 4.00–4.25% was the base case before today | Meeting confirmed. **Post-NFP odds unverified; check CME FedWatch** |
| Dec 5–8 | Fed blackout period. No Fed speakers expected | Standard practice |
| ~Dec 10 | Planet Labs (PL) earnings, a read-through for BKSY | Reported, unconfirmed |
| Mid-Dec | November CPI | Date unconfirmed |
| Dec 16 | OUST at the Northland conference | Single listing |
| **Dec 17** | **MU FQ1 FY27 earnings, after the close** | **Confirmed** |
| Dec 18 | Quarterly options expiration | Calendar |

---

*Report generated Dec 4, 2026, about 21:55 UTC (23:55 Bucharest). Prices: Twelve Data quotes, delayed, about 16:35–16:45 ET; history from Massive. Items marked [E] are single-source or unverified. Nothing here is personalised investment advice.*
