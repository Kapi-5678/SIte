## 🌙 Post-Market Briefing: Thursday, December 3, 2026

> **Sources and timing.**
> - **Today's prices:** **api.twelvedata.com** `/quote?prepost=true`, pulled about 16:35–16:45 ET. Massive again returned `NOT_AUTHORIZED` ("today's data before end of day") for `/v1/open-close`, and today's minute bars are outside the plan, so Twelve Data is the fallback for today's bar, as the routine allows.
> - **Price history:** Massive daily aggregates (adjusted, consolidated), Sep 2025 → Dec 2, plus today's Twelve Data bar. SMA 20/50/100/200, Wilder RSI(14), MACD(12,26,9) and ATR(14) are computed in-house from those candles.
> - **Filings:** SEC EDGAR submissions API, checked about 16:50 ET. Later filings are not covered.
> - **News:** Massive `/v2/reference/news` plus web sources, linked inline.
> - **Labels:** **[F]** fact from market data, a filing or a reputable outlet · **[E]** estimate, single-source or unverified · **[O]** my opinion or analysis. Not investment advice.
> - **Morning brief graded:** `2026-12-03-market-intelligence.md`. The 3 extra candidates are **SYM, FLY and COHR**.

---

### TL;DR

1. **[F] The semis bounce resumed.** SMH rose **+3.1% to 469.41**, back above its 20-day SMA (459.9). The SOX was +3.9% [E, secondary source]. QQQ rose +0.9%; SPY was flat (739.03).
   - **MU closed at 761.25 (+5.8%), above the morning's "$760 close" breakout trigger**, and printed 769.00 after hours.
   - **MRVL closed at 161.45 (+4.9%), above the $158 trigger, but volume was only ~0.96× average**, short of the 1.2× the setup required. This is a price-only trigger.
2. **[F] NBIS rose +12.3% to 114.90.** It closed above the $113 alternative trigger, but RVol was 0.81×, so the volume condition failed. Reported drivers: Rosenblatt reiterated its Buy rating ($304 PT), Jane Street's 5.8% stake, and new distribution partners **[E]**.
3. **[F] No pullback-zone entry triggered, and no stop was hit.**
   - **SYM fell −4.6% to 40.60.** Its low of 40.445 missed the 39.50–40.50 zone by about 6 cents. I found no news.
   - **BKSY slid −3.2% to 17.40**, its second down day after Investor Day, on 1.2× volume. It is about 3.5% above its 16.20–16.80 zone.
   - Tomorrow's event is **November payrolls at 08:30 ET** (consensus ~+88k [E]). The Dec 8–9 FOMC is priced for a 25 bp hike.

---

### 1. Session recap: Thu Dec 3 [F]

**How to read the table:**
- **RVol** is today's volume ÷ the 20-day average of Massive consolidated volume. "n/a" means Twelve Data's volume figure was clearly not consolidated (under ~10% of normal).
- **MU's RVol is flagged [E].** Twelve Data MU volume contained isolated block prints yesterday that looked like artifacts.
- **After-hours** is the last extended-hours print, in ET. "none" means the last trade was at 15:59.

| Ticker | Close | % chg | RVol | High | Low | After-hours (ET) |
|---|---|---|---|---|---|---|
| RKLB | 60.11 | +2.65% | n/a | 61.44 | 58.47 | 60.22 (+0.2%) @ 16:27 |
| **BKSY** | **17.40** | **−3.17%** | 1.20 | 18.08 | 17.23 | none (17.40 @ 15:59) |
| RDW | 7.34 | +3.38% | 1.08 | 7.56 | 7.07 | 7.32 (−0.3%) @ 16:10 |
| ASTS | 30.36 | +0.76% | 0.51 | 31.36 | 29.73 | 30.39 (+0.1%) @ 16:19 |
| **MRVL** | **161.45** | **+4.89%** | 0.96 | 165.76 | 155.51 | 162.44 (+0.6%) @ 16:33 |
| **MU** | **761.25** | **+5.80%** | 1.89 [E] | 774.80 | 736.01 | 769.00 (+1.0%) @ 16:38 |
| VELO | 3.58 | −4.02% | n/a | 3.84 | 3.58 | none (3.58 @ 15:59) |
| **NBIS** | **114.90** | **+12.29%** | 0.81 | 116.93 | 102.60 | 115.16 (+0.2%) @ 16:33 |
| CRWV | 54.61 | +4.80% | 0.60 | 56.93 | 51.53 | 54.81 (+0.4%) @ 16:30 |
| OUST | 34.10 | +2.43% | 0.79 | 34.71 | 33.01 | none (34.10 @ 15:59) |
| **SYM** | **40.60** | **−4.56%** | n/a | 42.82 | **40.445** | none (40.60 @ 15:59) |
| FLY | 22.82 | +2.93% | 0.40 [E] | 23.52 | 21.93 | 22.90 (+0.4%) @ 16:12 |
| **COHR** | **270.18** | **+3.66%** | **1.87** | **276.75** | 260.23 | 271.00 (+0.3%) @ 16:28 |
| SPY | 739.03 | +0.02% | 1.14 | 740.73 | 732.98 | 739.40 (+0.05%) @ 16:33 |
| QQQ | 672.10 | +0.88% | n/a | 675.45 | 663.46 | 672.86 (+0.1%) @ 16:30 |
| **SMH** | **469.41** | **+3.07%** | n/a | 473.66 | 454.73 | 470.60 (+0.3%) @ 16:26 |

**Tape read:**
- **[E] Index closes:** S&P 500 7,405 (+0.06%), Nasdaq 24,773 (+0.34%), Dow 51,156 (−0.20%, snapping a 7-day win streak), Russell 2000 −0.09%. The SOX rose +3.9% ([Investrade](https://investrade.com/market-review-december-03-2026/)). A second source has the S&P slightly negative at 7,397.70 ([Business Upturn](https://businessupturn.com/usa/money/us-markets/us-stocks-end-mixed-on-thursday-as-tech-provides-modest-offset/)), so treat these as preliminary.
- **[E] Macro data**, single secondary source ([Investrade](https://investrade.com/market-review-december-03-2026/)); verify against DOL and ISM:
  - Initial jobless claims were **181k** against an estimate of 195k, the lowest since 1969.
  - ISM Services for November was **55.8** against 54.6, but its employment component fell into contraction.
  - October factory orders rose +1.0%.
  - [O] Strong claims plus firm services activity reinforces the hike narrative for Dec 9.
- **[E] Cross-currents:**
  - An NSA post-quantum encryption advisory hit Bitcoin (as much as −14% intraday) and crypto stocks, and lifted cybersecurity and quantum names.
  - Jensen Huang testified before the Senate Banking Committee on export controls and the Megaspeed diversion allegations; Nvidia stayed weak ([Yahoo live](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-3-dow-sp-500-nasdaq-crypto-encryption-nvidia-ceo-jensen-huang-173424234.html)).
- **[O] This was a semis/AI-infra rotation day.** Memory, optics and neoclouds led (MU, COHR, MRVL, NBIS, CRWV) even with Nvidia lagging. Breadth was poor: the Dow and Russell were red.

---

### 2. This morning's setups: graded

| Ticker | Morning plan | What happened [F] | Status |
|---|---|---|---|
| **RKLB** | Zone 54.0–55.5, stop 49.90. Alt: close above 61.90 on RVol above 1.3 | Low 58.47; high 61.44; close 60.11 (above the 50-day SMA, 59.15) | ❌ **Not triggered** |
| **BKSY** | Zone 16.20–16.80 on a hammer. Alt: reclaim of 20.00 | Low 17.23; close 17.40 | ❌ **Not triggered** (zone ~3.5% below) |
| **RDW** | Zone 6.40–6.65, stop 5.75 | Low 7.07; high 7.56 (below the 7.75 resistance) | ❌ **Not triggered** |
| **ASTS** | Zone 27.00–28.50. Alt: close above 32.60 on RVol above 1.3 | Low 29.73; high 31.36 (rejected at 31.3–32.6); close 30.36 | ❌ **Not triggered** |
| **MRVL** | Zone 146–150, **or** a close above 158 on RVol above 1.2. Stop 138.50 | Low 155.51 (zone not reached). **Close 161.45 > 158, RVol 0.96** | ⚠️ **Partially triggered: price yes, volume no.** Not a confirmed entry under the rules |
| **MU** | Zone 690–705 (stop 645, T1 760), **or** a daily close above 760 | Low 736.01; **close 761.25 > 760**; after-hours 769 | ✅ **Breakout alternative triggered** (by $1.25, marginal). The zone was not reached, so there was no zone entry |
| **VELO** | No trade; revisit on a close above 4.70 | Close 3.58 | — No setup |
| **NBIS** | Zone 90–94, stop 83. Alt: close above 113 on volume | Low 102.60; **close 114.90 > 113 on RVol 0.81** | ⚠️ **Partially triggered: price yes, volume no** |
| **CRWV** | Zone 48.00–49.50; no new longs before ~Dec 11 | Low 51.53; close 54.61 | ❌ **Not triggered** |
| **OUST** | Zone 31.00–31.80. Alt: close above 34.40 on RVol above 1.3 | Low 33.01; high 34.71; close 34.10 | ❌ **Not triggered** (34.10 is below 34.40) |
| **SYM** | Zone 39.50–40.50, or a close above 45.70. Stop 37.40 | **Low 40.445**; close 40.60 | ❌ **Not triggered, by $0.055** |
| **FLY** | Zone 20.50–21.30, stop 18.90 | Low 21.93; high 23.52 (tagged the 23.45 resistance) | ❌ **Not triggered** |
| **COHR** | Zone 245–250, stop 229 | Low 260.23; high 276.75 | ❌ **Not triggered** |

**Invalidations:** none. No watchlist name closed below a stop or invalidation level.

---

### 3. Earnings, filings and news (today, incl. after-hours)

**Earnings:** None on the watchlist today or after hours. **[F]**

**SEC filings (EDGAR, through ~16:50 ET):**
- **No 8-K, S-3, 424B or ATM filings on any watchlist name today. [F]**
- **MRVL — Form 425 (Dec 3, 11:03 ET):** transcript of the Murphy/Hurlston (Lumentum CEO) fireside chat at the UBS conference. Deal communication only, no new terms ([SEC](https://www.sec.gov/Archives/edgar/data/1835632/000110465926133996/tm2630233d8_425.htm)). **[F]**
- **NBIS — two Form 4s (Dec 3):**
  - CFO Maria del Dado Alonso Sanchez sold 404 shares at $103.61, an automatic sale to cover RSU withholding taxes ([SEC](https://www.sec.gov/Archives/edgar/data/1513845/000151384526000160/xslF345X06/form4.xml)).
  - John Boynton sold 8,306 shares at $100.00 under a 10b5-1 plan adopted Mar 6, 2026, and holds 390,381 shares afterward ([SEC](https://www.sec.gov/Archives/edgar/data/1513845/000151384526000158/xslF345X06/form4.xml)).
  - **[O]** Both sales are routine and immaterial.
- **Filed after yesterday's close (not in the morning brief):**
  - **COHR:** Form 4. CTO Julie Eng sold 607 shares at $250 under a 10b5-1 plan ([SEC](https://www.sec.gov/Archives/edgar/data/820318/000089914026001431/xslF345X06/form4.xml)).
  - **SYM:** Form 144. An officer proposed selling 1,838 shares (~$76k) ([SEC](https://www.sec.gov/Archives/edgar/data/1837240/000195004726011807/xsl144X01/primary_doc.xml)).
  - **[O]** Both are immaterial. RKLB's CFO 10b5-1 Form 4 and NBIS's Jane Street 13G were covered yesterday.

**News:**
- **MU:** Goldman Sachs **upgraded MU to Buy** and cut its PT to $1,100 from $1,250. Goldman sees DRAM tightness through CY27 and flags uncertainty about CY28 demand ([Investrade](https://investrade.com/market-review-december-03-2026/)). **[E, single secondary source]** This reverses the tone of yesterday's BNP downgrade. Earnings are **Dec 17** [F].
- **NBIS / CRWV:** Rosenblatt kept its Buy rating and $304 PT on NBIS and called the Microsoft data-center delay "temporary." NBIS also expanded enterprise distribution through CDW and TD SYNNEX. SemiAnalysis's Dylan Patel said the neoclouds have "struck gold" ([Benzinga](https://www.benzinga.com/trading-ideas/movers/26/12/63838066/nebius-group-stock-is-surging-thursday-whats-going-on), [TipRanks](https://www.tipranks.com/news/why-is-nebius-stock-climbing-today-december-3), [24/7 Wall St](https://247wallst.com/investing/2026/12/03/nebius-surges-10-coreweave-gains-6-after-dylan-patel-says-theyve-struck-gold-iren-rises-3/)). **[E]**
- **MRVL:** No company news beyond the 425. **[O]** The move looks like sector beta (SOX +3.9%) plus continued post-earnings accumulation.
- **COHR:** No company-specific news found. It moved with optics and semis.
- **RKLB, BKSY, RDW, ASTS, VELO, OUST, SYM, FLY:** **No material news.** I could not find a BKSY Investor Day recap with new targets; check BlackSky IR.

---

### 4. Technical update (daily close incl. today) [F, computed]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI | MACD hist (Δ) | ATR % | Note |
|---|---|---|---|---|---|---|---|---|---|
| RKLB | 60.11 | 54.95 | 59.15 | 64.28 | 77.00 | 56.0 | +1.10 (↑) | 7.8 | **First close above the 50-day SMA**; volume unknown |
| BKSY | 17.40 | 19.99 | 19.72 | 21.95 | 26.78 | 43.2 | −0.23 (flat) | 9.4 | Lower low on 1.2× volume; testing 17.2–17.3 support |
| RDW | 7.34 | 6.98 | 8.41 | 9.61 | 10.68 | 49.8 | +0.16 (↑) | 8.6 | Above the 20-day SMA; 7.75–7.83 overhead |
| ASTS | 30.36 | 29.40 | 40.82 | 51.79 | 69.08 | 45.4 | +1.13 (↑) | 10.9 | Rejected at 31.3; low volume |
| MRVL | 161.45 | 146.79 | 204.79 | 211.42 | 191.20 | 48.6 | +5.43 (↑) | 9.1 | **Broke the 155.5–158 pivot**; next 164–169 / 174.5 |
| MU | 761.25 | 705.14 | 862.36 | 897.94 | 783.94 | 50.8 | +15.57 (↑) | 8.4 | **Closed above 750–760 resistance** on ~1.9× volume [E]; 200-day SMA at 784 next |
| VELO | 3.58 | 4.02 | 6.49 | 9.15 | 12.28 | 37.2 | +0.18 | 14.5 | Bounce failing below the 20-day SMA |
| NBIS | 114.90 | 109.93 | 161.50 | 187.44 | 179.89 | 46.9 | +3.91 (↑) | 13.0 | **Reclaimed the 20-day SMA**; light volume |
| CRWV | 54.61 | 48.68 | 62.31 | 73.76 | 86.14 | 52.4 | +1.75 (↑) | 11.2 | Above 53–54; next 58, then 62 (50-day SMA) |
| OUST | 34.10 | 31.51 | 33.83 | 36.08 | 33.51 | 55.4 | +0.66 (↑) | 9.1 | **Closed above the 50-day and 200-day SMAs** (no volume) |
| SYM | 40.60 | 36.69 | 39.00 | 40.48 | 45.57 | 57.9 | +0.99 (↓) | 6.1 | Sitting on the 100-day SMA; histogram rolling |
| FLY | 22.82 | 21.25 | 20.36 | 21.30 | 26.65 | 57.4 | +0.20 (↑) | 8.9 | Tested the 23.45–23.5 resistance |
| COHR | 270.18 | 219.39 | 246.09 | 271.33 | 296.90 | 60.5 | +9.46 (↑) | 9.0 | **New 20-day high (276.75) on 1.9× volume**; closed just under the 100-day SMA |
| SPY | 739.03 | 734.32 | 754.67 | 757.79 | 734.43 | 49.6 | +2.51 (↑) | 1.8 | Above the 20-day and 200-day SMAs, below the 50-day |
| QQQ | 672.10 | 659.40 | 700.03 | 705.72 | 684.97 | 50.3 | +4.58 (↑) | 2.8 | Below the 200-day SMA (685) |
| SMH | 469.41 | 459.89 | 527.97 | 546.46 | 526.81 | 48.1 | +5.40 (↑) | 5.6 | **Back above the 20-day SMA** |

**Breakouts and breakdowns on volume:**
- **COHR and MU:** genuine volume-backed breakouts. **[F/O]**
- **MRVL and NBIS:** price breakouts on average or below-average volume. [O] Lower conviction.
- **BKSY:** a breakdown to new 2-week lows on above-average volume. [O] Negative.
- **SYM:** a −4.6% drop to its 100-day SMA with no news, on unknown volume.

**Levels that changed:**
- **MRVL:** 155.5–158 flips from resistance to support.
- **MU:** 750–760 flips from resistance to support.
- **NBIS:** the 109.9 20-day SMA is now support.
- **COHR:** 276.75 is new resistance; 260 is support.
- **RKLB:** the 59.15 50-day SMA is now support.
- **OUST:** 33.5–33.8 (200-day and 50-day SMAs) is now support.

---

### 5. Plan for Friday, Dec 4 [O, unless labeled]

| Ticker | Signal | Entry zone | Stop | T1 / T2 | R/R (T1/T2) | Notes |
|---|---|---|---|---|---|---|
| **MRVL** | 🟢 **POTENTIAL BUY on retest** | **155.5–158.5** (old pivot) | 147.50 | 174 / 190 | 1.8 / 3.5 | Close above 166 on RVol above 1.2 is an add/confirm. Stays the top fundamental + technical setup |
| **MU** | 🟡 **Breakout triggered, buy the retest; small size** | **740–760** | 705 | 827 / 862 | 1.7 / 2.5 | Don't chase the 769 after-hours print. The 200-day SMA (784) is the first test. **Dec 17 earnings is binary** |
| **COHR** | ⏸ **WAIT FOR RETEST** | **255–260** | 239 | 290 / 297 | 1.8 / 2.1 | Or a close above 277 on RVol above 1.3. Has to clear the 100-day SMA (271) |
| **NBIS** | 👀 **HOLD / MONITOR** | 108–111 (20-day SMA retest) | 99.50 | 124 / 132.5 | 1.5 / 2.3 | Light-volume breakout; ATR is 13%. Nasdaq-100 reconstitution ~Dec 11 [E] |
| **RKLB** | ⏸ **WAIT FOR RETEST** | **57.0–58.5** | 54.40 | 64.5 / 68.2 | 2.0 / 3.1 | Or a close above 61.90 on volume. Raised from 54–55.5 |
| **OUST** | ⏸ **WAIT FOR RETEST** | **32.5–33.5** (50/200-day SMAs) | 30.80 | 36.5 / 38.9 | 1.6 / 2.7 | Raised from 31–31.8. Or a close above 34.80 on RVol above 1.3 |
| **SYM** | ⏸ **WATCH: at the zone** | **39.5–40.5** (needs a hammer or 50-day SMA hold at 39.0) | 37.40 | 45.6 / 50.0 | 2.2 / 3.8 | One cent of follow-through puts it in the zone. Unexplained −4.6% means no blind bids |
| **FLY** | 🟡 **POTENTIAL BUY on pullback** | 20.5–21.3 | 18.90 | 25.2 / 27.0 | 2.1 / 3.0 | Unchanged. A close above 23.50 opens 25.2 |
| **ASTS** | 🟡 **POTENTIAL BUY on pullback** | 27.0–28.5 | 24.90 | 32.6 / 36.7 | 1.7 / 3.1 | Unchanged. Dec 30 launch [E] |
| **CRWV** | 👀 **HOLD / MONITOR** | 48.5–50.0 | 43.40 | 58 / 62.3 | 1.7 / 2.6 | No new longs before the Nasdaq-100 decision (~Dec 11) [E] |
| **RDW** | 👀 **HOLD / MONITOR** | 6.90–7.05 (20-day SMA) | 6.35 | 7.80 / 8.60 | 1.3 / 2.6 | Raised from 6.40–6.65. Alt: close above 7.85 on RVol above 1.3 |
| **BKSY** | 👀 **HOLD / MONITOR (weakening)** | 16.20–16.80 on a hammer only | 14.50 | 19.9 / 23.7 | 1.7 / 3.6 | A close below 17.2 targets 16.1–16.4 |
| **VELO** | 🔴 **AVOID** | — | — | — | — | Revisit only on a close above 4.70 with volume |

R/R is measured from the middle of the entry zone.

**Key events tomorrow (Fri Dec 4):**
- **08:30 ET: November nonfarm payrolls.** Consensus ~+88k against +165k prior, with unemployment at 4.1% [E] ([Investrade](https://investrade.com/market-review-december-03-2026/)). The morning brief had ~90k.
  - [O] A hot print (>150k) raises the odds of a 50 bp hike. That would hit high-ATR names (NBIS, CRWV, ASTS, VELO) hardest.
  - [O] A soft print (<50k) could extend the semis bounce.
- **Fed speakers:** none expected. The pre-FOMC blackout runs through Dec 9 [E: standard blackout window].
- **Watchlist earnings:** none. Coming up: PL Dec 10 [E], the Nasdaq-100 reconstitution announcement ~Dec 11 [E], the FOMC decision Dec 9, and MU earnings Dec 17 [F].
- **Possible headlines:** more Nvidia/Megaspeed headlines after the Senate testimony; the MRVL–Lumentum S-4 timeline.

**[O] Stance: still selective.** Today's semis strength carried weak breadth (Dow and Russell red) and went into a Fed hike plus a payrolls print. Prefer **retests of today's breakout levels** (MRVL 155.5–158.5, MU 740–760, COHR 255–260) over chasing after-hours prices, and size down ahead of 08:30 ET.

*This is market research, not personalized investment advice. Prices are Dec 3, 2026 closes from Twelve Data. Index levels from secondary sources are preliminary.*
