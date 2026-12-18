## 🌙 Post-Market Briefing: Friday, December 18, 2026

**Data notes (read first)**
- **Session data comes from Twelve Data**, under the fallback rule. Massive again returned `NOT_AUTHORIZED: "Attempted to request today's data before end of day"` for `/v1/open-close`, and refused today's minute bars ("plan doesn't include this data timeframe").
  - `/quote` gave the close, high, low and last after-hours (AH) print. `/time_series` 30-min regular-hours bars gave the intraday path and an approximate VWAP.
- **Indicator history:** Massive daily aggregates (Sep 2025 → Dec 17), with today's Twelve Data close appended. Indicators are SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14).
- **⚠️ Volume:** Twelve Data's same-day volume is **partial** for every name except CRWV. For example, MU shows 1.4M shares against a 41M average, and SPY 2.3M against 62M. Yesterday's Twelve Data volumes matched Massive within ~1–4%, so the shortfall is only in intraday data. **RVOL is n/a today except CRWV.** Volume-confirmed triggers below are marked "volume unverified". Monday's morning brief should re-check them against Massive EOD bars.
- **Closes are preliminary** (last regular-session print).
- **News sources:**
  - Massive `/v2/reference/news` (since Dec 17 21:00 UTC)
  - SEC EDGAR submissions API (all 13 issuers, filings since Dec 17)
  - Web search
- **Retrieved:** 2026-12-18, 21:33–22:10 UTC (23:33–00:10 Bucharest).
- **Morning brief checked:** `reports/2026-12-18-market-intelligence.md` (branch `claude/pensive-clarke-d8sw1i`). **Extra candidates: KTOS, CRDO, KRMN.**
- **Labels:** **[F]** fact (sourced, or computed from the data) · **[E]** estimate / unconfirmed / single source · **[O]** opinion. This is educational analysis, not personalised advice.

---

### 🧭 Three takeaways
1. **[F] Micron fell 6.2% to 806.55 the day after record results, but buyers defended the 50/200-day cluster.**
   - It undercut the morning's 780–805 zone to a low of **764.38** in the first 90 minutes, then made higher lows all afternoon, reclaimed VWAP (~791) and closed in the top 13% of its range. **AH 804 at 16:29 ET.**
   - The close sits right on the 200-DMA (802.4) and above the 50-DMA (791.9).
   - Reasons cited [E]:
     - A guide that beat by less than 1%.
     - New-fab startup costs.
     - NAND export-control and China headwinds.
     - Weak PC and phone demand.
     - Oversupply worries ([Motley Fool](https://www.fool.com/investing/2026/12/18/why-micron-stock-is-down-today/), [Reuters via Freedom 96.9](https://www.freedom969.com/business/stocks-rise-for-third-day-but-micron-stalls-chip-rally)).
   - **New [F]:** an **S-3ASR automatic shelf** (no amount stated) and the 10-Q were filed overnight ([S-3ASR](https://www.sec.gov/Archives/edgar/data/723125/000110465926138624/tm2632039-1_s3asr.htm)).
   - **[O]** The morning setup triggered late, with qualifications (see §2). 792–800 is the line for Monday.
2. **[F] The broad market rose for a third day despite Micron.**
   - **SPY +1.14% to 727.31** and **QQQ +1.56% to 677.83**, both closing at or near the high of the day.
   - **SMH held up at +0.43%** even with MU down 6%.
   - Press-reported closes [E: preliminary, Reuters]: S&P 500 **7,302.03 (+1.48%)**, Nasdaq **24,892.04 (+1.93%)**, Dow 49,581.44 (+1.24%). All 11 sectors rose. The S&P and Dow had their first weekly gain in three weeks. The record ~$8.3T quad-witching expiry passed without disruption.
   - **But** NY Fed President Williams said changing inflation drivers point to the need for **tighter policy**, and markets still price more hikes in 2027 ([Reuters via Freedom 96.9](https://www.freedom969.com/business/stocks-rise-for-third-day-but-micron-stalls-chip-rally)).
   - **[O]** SPY is still below its 200-DMA (735.9) and 50-DMA (742.0). QQQ closed just under its 50-DMA (678.1). The relief rally is now pressing into the real resistance.
3. **[F] Four morning setups triggered and no stops were hit.**
   - **KTOS** (low 32.11, in the 31.5–32.5 zone; closed 33.49) and **CRDO** (low 98.40, in the 96–100 zone; closed 102.42) filled their buy zones and closed well off the lows.
   - **ASTS closed above 27.5** at 28.12 (+8.3%). **KRMN closed above 37.3** at 38.43 (+7.1%). The volume on both is unverified.
   - The space names rallied hard with no company news: **BKSY +15.3% to 18.52**, closing just above its 50-DMA. RKLB +5.7%, RDW +8.7%.
   - CRWV rose +7.6% to 55.51 into its Nasdaq-100 deletion. Index selling at the close did not break it.

---

### 1. Session recap: Fri Dec 18 [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL (20d) | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|---|
| SPY | 727.31 | **+1.14%** | 728.43 | 714.71 | 92% | n/a | 727.13 (−0.0%) | 16:21 |
| QQQ | 677.83 | **+1.56%** | 677.83 | 663.33 | 100% | n/a | 677.58 (−0.0%) | 16:29 |
| SMH | 470.31 | +0.43% | 471.05 | 454.10 | 96% | n/a | 469.70 (−0.1%) | 16:11 |
| RKLB | 59.95 | **+5.65%** | 60.17 | 55.28 | 96% | n/a | 59.70 (−0.4%) | 16:08 |
| BKSY | 18.52 | **+15.32%** | 18.53 | 15.62 | 100% | n/a | no AH print | — |
| RDW | 6.64 | **+8.67%** | 6.65 | 5.94 | 99% | n/a | 6.64 (flat) | 16:01 |
| ASTS | 28.12 | **+8.32%** | 28.14 | 25.22 | 99% | n/a | 28.31 (+0.7%) | 16:01 |
| MRVL | 175.28 | −0.80% | 176.89 | 169.55 | 78% | n/a | 174.69 (−0.3%) | 16:06 |
| MU | 806.55 | **−6.19%** | 812.69 | 764.38 | 87% | n/a | 804.00 (−0.3%) | 16:29 |
| VELO | 2.72 | +0.37% | 2.94 | 2.52 | 48% | n/a | no AH print | — |
| NBIS | 106.17 | +3.74% | 106.76 | 100.76 | 90% | n/a | 106.56 (+0.4%) | 16:10 |
| CRWV | 55.51 | **+7.56%** | 55.84 | 50.44 | 94% | ~0.89 [E] | 55.90 (+0.7%) | 16:35 |
| OUST | 30.14 | +3.93% | 30.20 | 27.72 | 98% | n/a | no AH print | — |
| KTOS (extra) | 33.49 | +2.76% | 33.54 | 32.11 | 97% | n/a | no AH print | — |
| CRDO (extra) | 102.42 | **−4.41%** | 105.49 | 98.40 | 57% | n/a | 102.67 (+0.2%) | 16:14 |
| KRMN (extra) | 38.43 | **+7.14%** | 38.47 | 35.64 | 99% | n/a | no AH print | — |

*% chg is vs the Dec 17 close (Massive EOD).*
- "No AH print" means Twelve Data's extended price equals the 15:59 regular close.
- CRWV volume of 52.65M (Twelve Data, which looks complete for this name) against a 59.3M 20-day average gives an RVOL of ~0.89× [E]. It may not include the full closing cross.
- **Intraday pattern [F]:** nearly every name dipped in the first 30–60 minutes and then trended up into the close. Most closed in the top 5% of their range: RKLB, BKSY, RDW, ASTS, KRMN, OUST, KTOS, QQQ. The weak spots were the AI-chip names tied to MU: MU, CRDO and MRVL.
- [E] Macro: University of Michigan December consumer sentiment improved. The VIX fell for a third day to its lowest intraday level since Nov 23. Nike fell on its miss and Carnival jumped (Reuters).

---

### 2. Morning setups vs. today's tape [F]

| Ticker | Morning setup | What happened | Status |
|---|---|---|---|
| RKLB | Buy 53.5–55.0 on a hold of the 20/50-DMA; alt: close >61.5 on >1.5× vol; stop 49.80 | Low **55.28** (zone missed by 0.28), close 59.95 | **Not triggered** |
| BKSY | Avoid; reconsider only after a daily close >18.5 that *holds* | Closed **18.52** (50-DMA 18.43) | **Not triggered.** The watch condition was met on day 1; "holds" needs Monday's follow-through |
| RDW | Avoid; watch for a reclaim of 6.9–7.5 on volume | High 6.65 | **Not triggered** |
| ASTS | Speculative: daily close >27.5 that holds → T 31.3, stop 23.4 | Closed **28.12**, the high of the day. Volume unverified | **Triggered** on the close. Price only, volume unverified |
| MRVL | Wait: 158–166 + a 4H higher low + VWAP reclaim; stop 147 | Low **169.55** | **Not triggered** (zone not reached) |
| MU | 780–805 **only if the 50/200 cluster holds after the first hour**, then a 1H higher low + VWAP reclaim; stop 735; T1 877 / T2 950; close <780 = no trade | Opened 797.4, **first-hour low 767.64 (failed the hold test)**, session low 764.38 at 10:30–11:00. Then higher lows, VWAP (~791) reclaimed around 12:00–13:00 ET at ~792–800. Closed **806.55**, above 780 | **Triggered late, with qualifications.** The first-hour condition failed; the 1H higher-low and VWAP conditions were met after 11:00. Stop not hit |
| VELO | Avoid | Flat | n/a |
| NBIS | Buy 93–97; stop 84 | Low **100.76** | **Not triggered** |
| CRWV | Buy 45.5–48; avoid chasing into the deletion | Low **50.44** at the open, then up all day | **Not triggered** |
| OUST | Monitor: hold 27.5–28.5; stop 24.8; T 31.0 / 34.7 (R/R flagged unattractive) | Low **27.72**, held, closed 30.14 | **Triggered** (monitor-grade setup) |
| KTOS | Buy 31.5–32.5 or breakout >34.2 on >1.5× vol; stop 29.9; T1 38 / T2 43 | Low **32.11** (first 30 min), closed **33.49** (97% of range) | **Triggered** (zone filled). The breakout above 34.2 hasn't happened yet |
| CRDO | Retest buy 96–100; stop 86; T1 131 / T2 150 | Low **98.40** (10:00 bar), closed 102.42, back above the 20-DMA (102.14) | **Triggered** (zone filled) |
| KRMN | Pullback 34–35, or close >37.3 on volume; stop 32.4; T1 39.7 | Low 35.64 (pullback missed). Closed **38.43**, above 37.3. Volume unverified | **Triggered** (breakout alternative). Price only, volume unverified |

**Stops hit: none. Invalidated: none.**
- **[F]** Positions from earlier triggers are all above their stops: KTOS from Dec 16–17 (stop 28.9–29.9).

---

### 3. Earnings, filings and material news (since Dec 17 close)

| Ticker | Item | Type | Source |
|---|---|---|---|
| **MU** | **S-3ASR automatic shelf** (WKSI) filed 19:20 ET Dec 17. It covers common stock, debt, warrants, purchase contracts and units. **No amount stated.** [O: probably a routine shelf refresh after a record quarter, but it gives Micron the ability to issue quickly.] The **10-Q for FQ1-27** was also filed. Price action: −6.2% on the guide, capex/startup costs and NAND export-control/China headwinds [E] | [F] S-3ASR, 10-Q | [S-3ASR](https://www.sec.gov/Archives/edgar/data/723125/000110465926138624/tm2632039-1_s3asr.htm) · [10-Q](https://www.sec.gov/Archives/edgar/data/723125/000072312526000044/mu-20261203.htm) · [Motley Fool](https://www.fool.com/investing/2026/12/18/why-micron-stock-is-down-today/) |
| ASTS | **8-K Item 5.02:** Chief Accounting Officer Maya Bernal resigned (notice Dec 14, effective Jan 20, 2027) for another opportunity, "not a result of any disagreement". Successor search under way [O: minor, but worth noting ahead of the FY audit] | [F] 8-K | [8-K](https://www.sec.gov/Archives/edgar/data/1780312/000149315226057290/form8-k.htm) |
| BKSY | **424B7 prospectus supplement** (filed 16:28 ET, after the close). It updates the selling stockholder on an existing PIPE resale registration: BMO Nesbitt replaces Armistice for **781,943 warrant shares** (~1.9%). Not a new issuance. **No news found for the +15% move** [O: sector beta / short covering] | [F] 424B7 | [424B7](https://www.sec.gov/Archives/edgar/data/1753539/000175353926000179/blacksky-pipesx3prospectus.htm) |
| MRVL | Form 144: officer Daniel Durn proposed selling 1,525 shares (~$265K) on Dec 18. Small. The Dec 17 S-4/A (Lumentum, shareholder vote Feb 9, 2027) was covered yesterday | [F] 144 | [144](https://www.sec.gov/Archives/edgar/data/1835632/000196530126000203/xsl144X01/primary_doc.xml) |
| CRDO | Form 4: CTO/director Cheng Chi Fung sold 19,846 shares at $89.73 (Dec 16) and 27,500 via the family trust at $98–107.5 (Dec 17, 10b5-1 plan). Still holds ~5.5M indirectly [O: routine plan selling, small vs holdings] | [F] Form 4 | [Form 4](https://www.sec.gov/Archives/edgar/data/1807794/000162828026080372/xslF345X06/wk-form4_1797627716.xml) |
| KTOS | Form 4: STC Division President Phillip Carrai sold 6,500 shares at ~$32.95–33.74 on Dec 15 (10b5-1 plan adopted Aug 2025). Routine | [F] Form 4 | [Form 4](https://www.sec.gov/Archives/edgar/data/1069258/000150940926000016/xslF345X06/wk-form4_1797550021.xml) |
| CRWV | **The Nasdaq-100 deletion takes effect before the open Mon Dec 21.** The index trade happened at today's close. No new filings | [F] | [Nasdaq](https://www.nasdaq.com/press-release/nasdaq-announces-annual-reconstitution-nasdaq-100-indexr-2026-12-12) |
| RKLB | No new filings today (the Iridium close 8-K and S-8 were yesterday). Commentary only ([Motley Fool on Relativity competition](https://www.fool.com/investing/2026/12/18/a-revived-relativity-space-could-make-rocket-lab-irrelevant/)) | — | EDGAR / Massive news |
| RDW, VELO, NBIS, OUST, KRMN | **No material news** | — | EDGAR / Massive news checked |

*No earnings were released today, including after hours, by any watchlist name.*

---

### 4. Technical update (daily close vs. SMAs) [F computed]

| Ticker | Close | 20 | 50 | 100 | 200 | RSI | MACD hist (trend) | ATR % | Read |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 727.31 | 718.08 ✅ | 742.00 ❌ | 754.42 ❌ | 735.88 ❌ | 51.4 | **+0.95 (turned positive)** | 1.9 | 735.9 (200-DMA) is the next test |
| QQQ | 677.83 | 648.34 ✅ | 678.13 ❌ (by 0.30) | 700.65 ❌ | 687.14 ❌ | 56.1 | +4.26 (rising) | 2.6 | **Closed above its 20-day high (676.5)**; sitting on the 50-DMA |
| SMH | 470.31 | 437.45 ✅ | 487.73 ❌ | 532.34 ❌ | 528.14 ❌ | 53.8 | +7.02 (rising) | 5.1 | Absorbed MU; 480 (20-day high) next |
| RKLB | 59.95 | 54.63 ✅ | 55.76 ✅ | 63.11 ❌ | 76.20 ❌ | 56.0 | +0.45 (rising) | 7.3 | Approaching the 61.4 range top |
| BKSY | 18.52 | 16.71 ✅ | 18.43 ✅ | 21.29 ❌ | 26.51 ❌ | 54.2 | **+0.15 (turned positive)** | 8.5 | **Reclaimed the 20- and 50-DMA in one day** |
| RDW | 6.64 | 6.47 ✅ | 7.47 ❌ | 9.35 ❌ | 10.55 ❌ | 48.1 | **+0.03 (turned positive)** | 8.5 | Reclaimed the 20-DMA |
| ASTS | 28.12 | 26.27 ✅ | 33.31 ❌ | 48.15 ❌ | 65.68 ❌ | 48.8 | +0.59 (rising) | 9.7 | **Reclaimed the 20-DMA**; 31.4 next |
| MRVL | 175.28 | 149.26 ✅ | 179.65 ❌ | 207.15 ❌ | 195.36 ❌ | 57.8 | +5.58 (rising) | 7.1 | Inside bar under the 50-DMA |
| MU | 806.55 | 715.49 ✅ | 791.85 ✅ | 882.47 ❌ | 802.42 ✅ | 54.7 | +21.3 (first decline) | 8.0 | **Hammer-like candle on the 50/200 cluster** |
| VELO | 2.72 | 3.07 ❌ | 4.83 ❌ | 8.34 ❌ | 11.85 ❌ | 36.4 | +0.10 | 15.6 | Still below all SMAs |
| NBIS | 106.17 | 94.57 ✅ | 130.18 ❌ | 176.97 ❌ | 179.66 ❌ | 49.7 | +3.77 (rising) | 10.8 | Pushing into the 105–117 supply zone |
| CRWV | 55.51 | 46.38 ✅ | 53.14 ✅ | 70.70 ❌ | 83.88 ❌ | 57.5 | +1.43 (rising) | 9.4 | **Reclaimed the 50-DMA** through the deletion trade |
| OUST | 30.14 | 28.64 ✅ | 30.83 ❌ | 35.23 ❌ | 33.98 ❌ | 51.2 | **+0.10 (turned positive)** | 8.8 | 30.8 (50-DMA) is the next test |
| KTOS | 33.49 | 31.00 ✅ | 35.09 ❌ | 42.93 ❌ | 52.69 ❌ | 52.9 | +0.58 (rising) | 5.2 | Upper half of the 30.7–34.15 base |
| CRDO | 102.42 | 102.14 ✅ (barely) | 133.04 ❌ | 171.30 ❌ | 179.38 ❌ | 45.9 | +2.35 (rising) | 10.8 | Retest held 98.4 |
| KRMN | 38.43 | 32.67 ✅ | 35.26 ✅ | 39.64 ❌ | 53.55 ❌ | 59.3 | +0.76 (rising) | 7.1 | **Broke out of the 32.8–37.3 range**; 100-DMA 39.6 overhead |

**Breakouts and breakdowns** (volume unverified except CRWV)
- **KRMN:** closed above 37.27, the prior 20-day high.
- **QQQ:** closed above its prior 20-day high (676.49) but not its 50-DMA.
- **BKSY:** reclaimed the 20- and 50-DMA together (+15%).
- **CRWV:** reclaimed its 50-DMA on ~0.89× RVOL [E].
- **SPY:** MACD histogram turned positive. MACD histograms also turned positive on BKSY, RDW and OUST.
- **MU:** no breakdown. It defended the 50/200-DMA intraday, and the intraday undercut of 780 recovered.
- **No breakdowns today.**

**Levels that changed**
- MU: support is now 764 (today's low), and 792–802 is the pivot (50/200-DMA and VWAP).
- KRMN: 37.3 has flipped from resistance to support.
- BKSY: 18.4 (50-DMA) is the new pivot.
- CRWV: support is now 53.1–54.1 (50-DMA and VWAP).
- RKLB: support is now 57–58 (today's midpoint), with 61.4 as resistance.
- SPY: support is now 714.7, with resistance at 735.9 and then 742.

---

### 5. Plan for the next session: Monday Dec 21 [O unless marked]

**Key events**
- **Mon Dec 21:** Nasdaq-100 changes take effect (CRWV out) [F]. FinanceCalendar shows no major US data scheduled [E].
- **Wed Dec 23:** Nov PCE + Q3 GDP third estimate, reported for Dec 23 [E: single preview source, [Thrive in Markets](https://thriveinmarkets.com/calendar/2026-12-21/)].
- **Thu Dec 24:** early close. **Fri Dec 25:** market closed.
- **Fed:** after Williams' hawkish comments today, watch for more Fed speakers. None are confirmed for Monday [E].
- MU dividend record date Dec 28. The ASTS BlueBird 14–16 launch is reported for ~Dec 30 (unconfirmed).

| Ticker | Signal | Entry zone / trigger | Stop | Targets | Note |
|---|---|---|---|---|---|
| **MU** | **POTENTIAL BUY / HOLD if triggered** | Hold of **792–805** on a 1H higher low. Stretch entry only on a retest of 775–785 | **764** close (tight) / 735 (original) | T1 **877**, T2 950 | Today's buyers defended the 50/200 cluster. A close below 764 voids it |
| **KTOS** | **BUY (triggered) / HOLD** | Add on a close above **34.2** on >1.5× volume. Otherwise hold | 29.9 | 38 / 43 | Cleanest risk on the list (ATR 5%) |
| **CRDO** | **HOLD (triggered)** | No add unless a 4H higher low forms above 100 | 86 (closing basis 95 [O: tighter alternative]) | 131 / 150 | Must hold the 20-DMA (102) |
| **KRMN** | **BUY (breakout) / wait for retest** | Retest of **37.0–37.5** (old resistance turned support) | 35.0 [O: raised from 32.4 for the breakout entry] | 39.7 (100-DMA) / 47.5 | Volume needs verifying Monday |
| ASTS | HOLD / MONITOR (speculative, triggered) | Hold above 27.5 | 23.4 (or 25.2, today's low) | 31.3 / 33.3 (50-DMA) | Launch risk ~Dec 30 |
| RKLB | WAIT | Pullback to **56.5–57.5** with a 1H higher low, or close >61.5 on >1.5× volume | 53.5 | 66 / 72 | Ran from the zone without us |
| MRVL | WAIT FOR RETEST | 162–168 | 152 | 180 / 195 | Inside day under the 50-DMA (179.7) |
| CRWV | WAIT | Retest of **51–53** (50-DMA) after the index supply clears | 47.5 | 56.9 / 63 | ~31% short interest [E]; squeeze-prone |
| NBIS | WAIT | 97–100 (20-DMA zone) | 89 | 117 / 130 | Into the 105–117 supply zone |
| OUST | HOLD / MONITOR (triggered, low R/R) | Close above 30.8 (50-DMA) to add | 27.5 | 34.7 | CES Jan 5–8 |
| BKSY | AVOID → WATCH | If it holds **18.4–18.5** through Monday, a starter on a pullback to 17.5–18.0 | 16.5 | 21.6 | One-day reversal; volume unverified |
| RDW | AVOID / HIGH RISK | Reassess above 7.5 (50-DMA) | — | — | Downtrend |
| VELO | AVOID / HIGH RISK | — | — | — | Below all SMAs |

**Market posture [O]:** selective "risk on".
- SPY needs to clear **735.9** and QQQ needs to clear **678.1**. Until they do, this is a relief rally into resistance, with a hawkish Fed backdrop and PCE on Wednesday.
- Favour the triggered, defined-risk names (KTOS, MU, CRDO, KRMN). Keep sizes at half and don't chase the space names after a +6–15% day.

---
*Sources: Twelve Data (`/quote`, `/time_series`); Massive (daily aggregates, `/v2/reference/news`); SEC EDGAR; Reuters via [Freedom 96.9](https://www.freedom969.com/business/stocks-rise-for-third-day-but-micron-stalls-chip-rally); [Motley Fool](https://www.fool.com/investing/2026/12/18/why-micron-stock-is-down-today/); [Thrive in Markets](https://thriveinmarkets.com/calendar/2026-12-21/). Prices are preliminary closes; recheck against live quotes. Not investment advice.*
