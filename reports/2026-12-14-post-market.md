## 🌙 Post-Market Briefing: Monday, December 14, 2026

**Data notes (read first)**
- **Session data source: Twelve Data** (`/quote` with extended hours, `/time_series` 1day and 5min). Massive returned `NOT_AUTHORIZED: "Attempted to request today's data before end of day"` for `/v1/open-close` and today's minute bars, so the fallback rule applied. **Massive daily aggregates** (Sep 2025 → Dec 11) were used for the SMA, RSI, MACD and ATR history, with today's Twelve Data close appended. Massive `/v2/reference/news` (350 articles since 00:00 UTC), the SEC EDGAR submissions API (13 companies, filings since Dec 12) and web search were used for news.
- **Retrieved:** 2026-12-14, 21:32–21:50 UTC (23:32–23:50 Bucharest). The market status was `extended-hours`.
- **⚠️ Volume caveat:** Twelve Data's intraday volume is **incomplete for several symbols** (for example RKLB 0.58M vs ~11M on a normal day, and QQQ, SMH and VELO similar). Where the feed volume is clearly partial, RVOL is shown as **n/a**. Where it looks consolidated, RVOL is marked "≈" and is approximate. **Closes are preliminary.** They will be re-checked against Massive's official EOD bars in tomorrow's morning brief.
- **After-hours (AH):** last extended-hours price and ET timestamp from Twelve Data. "—" means no AH trade in the feed (the extended price equals the close and the timestamp is 15:59).
- **Morning brief checked:** `reports/2026-12-14-market-intelligence.md` (branch `claude/pensive-clarke-pu90yx`). **Extra candidates: COHR, AVAV, PL.**
- **Labels:** **[F]** fact (sourced, or computed from the data) · **[E]** estimate / unconfirmed · **[O]** opinion. This is educational analysis, not personalised advice.

---

### 🧭 Three takeaways
1. **[F] A bearish reversal day.** Stocks opened higher and then sold off into the close. SPY −1.12% (707.55 open → 697.39, closing at the low of day), QQQ −1.37%, **SMH −2.86%** (high 435.40 → close 414.81, the low of day). **11 of the 16 symbols closed in the bottom 6% of their daily range.** SPY's MACD histogram is widening negative (−1.90 vs −1.10). After the bell, **Oracle beat** (FQ2 revenue $22.09B vs ~$21.3B est.; adj. EPS $2.04 vs $1.89; cloud infrastructure +146%), and ORCL traded ~+3–4% AH ([Benzinga](https://www.benzinga.com/markets/earnings/26/12/64145572/oracle-tops-q2-estimates-as-cloud-revenue-jumps-80), [Yahoo Finance](https://finance.yahoo.com/markets/stocks/article/oracle-beats-on-earnings-and-revenue-210729373.html)). **[O]** This offers some relief for AI-infrastructure sentiment tomorrow, but the trend is still down.
2. **[F] MU made a failed breakout ahead of Thursday's earnings.** It traded up to **806.34**, above both the 200-DMA (794.3) and the Dec 10 high (776.7), then **closed at 738.38, the low of day (−2.43%)**. The final 5-minute bar alone fell from 760.5 to 738.38 on ~2.9M shares. In after-hours it traded at 750.70 (16:34 ET). An insider filed a **Form 144** today to sell 57,088 shares (~$43.2M) (details in §3). **[O]** The breakout failed and the session was an outside reversal. No MU entry before Dec 17.
3. **[F] No setup was confirmed today.** OUST and PL traded into their entry zones, but neither confirmed. OUST closed **below** its zone (25.71), which weakens that setup. The news flow was mostly positive: **RKLB won a $591M Viasat/Equatys order for 160 satellite buses** (+1.9%, but it faded from 59.00), **CRWV filed an 8-K after the close for a $4.347B delayed-draw term loan** (AH +1.2%), and **BofA upgraded MRVL and COHR**. Both upgraded stocks gave up their intraday gains and closed near their lows.

---

### 1. Session recap: Mon Dec 14 [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|---|
| SPY | 697.39 | −1.12% | 711.64 | 697.35 | 0% | ≈2.2 (feed) | 699.85 | 16:32 |
| QQQ | 631.81 | −1.37% | 650.05 | 631.77 | 0% | n/a | 634.73 | 16:31 |
| SMH | 414.81 | −2.86% | 435.40 | 414.67 | 1% | n/a | 414.60 | 16:01 |
| RKLB | 56.89 | **+1.88%** | 59.00 | 55.46 | 40% | n/a | 56.85 | 16:27 |
| BKSY | 15.96 | −3.27% | 17.65 | 15.85 | 6% | ≈0.8 | — | — |
| RDW | 6.18 | **−7.55%** | 6.90 | 6.15 | 5% | ≈1.1 | — | — |
| ASTS | 23.40 | −2.14% | 24.77 | 22.78 | 31% | ≈0.7 | — | — |
| MRVL | 147.53 | −0.89% | 160.00 | 147.37 | 1% | ≈0.7 | 149.50 | 16:29 |
| MU | 738.38 | −2.43% | 806.34 | 738.38 | 0% | ≈1.9 | 750.70 | 16:34 |
| VELO | 2.73 | −5.21% | 3.02 | 2.73 | 0% | n/a | — | — |
| NBIS | 84.35 | +0.07% | 89.92 | 83.41 | 15% | ≈0.6 | 85.40 | 16:20 |
| CRWV | 39.56 | −2.92% | 44.70 | 39.52 | 1% | ≈0.9 | 40.02 | 16:33 |
| OUST | 25.71 | **−7.65%** | 28.27 | 25.58 | 5% | ≈1.0 | — | — |
| COHR (extra) | 252.04 | −1.48% | 275.20 | 251.46 | 2% | ≈1.3 | 254.13 | 16:23 |
| AVAV (extra) | 130.21 | −4.13% | 137.00 | 128.37 | 21% | ≈0.9 | — | — |
| PL (extra) | 11.77 | −0.72% | 12.79 | 11.38 | 27% | ≈1.3 | — | — |

*% chg is vs the Dec 11 close. RVOL = today's feed volume ÷ the 20-session Massive average. Index context [F]: the S&P 500 closed −1.2% at ~6,984 and the Nasdaq Composite −1.2% at ~23,308. Financials (JPM, GS) and megacap tech (NVDA −3.1%) led the decline ([Kiplinger](https://www.kiplinger.com/investing/stocks/dows-rebound-fails-as-jpmorgan-goldman-sachs-slump-stock-market-today), [CNBC](https://www.cnbc.com/2026/12/13/stock-market-today-live-updates.html)).*

---

### 2. Morning setups vs. today's tape [F]

| Ticker | Morning setup | What happened | Status |
|---|---|---|---|
| RKLB | Zone 53.00–54.30; confirm 1h higher low + VWAP; stop 49.50; alt: close >61.50 | Low 55.46. Gapped up on the contract and faded from 59.00 | **Not triggered** |
| BKSY | Zone 15.00–15.80, or close >17.60; stop 14.20 | Low 15.85 (5¢ above the zone). Intraday 17.65 > 17.60, but closed at 15.96 | **Not triggered** (breakout failed intraday) |
| RDW | No trade; revisit on close >7.56 | Fell to 6.18 | **Not triggered** |
| ASTS | Avoid; spec. sweep <22.50 then reclaim | Low 22.78, no sweep | **Not triggered** |
| MRVL | Zone 139–143; confirm 4h reversal + SMH >413; stop 131 | Low 147.37. Spiked to 160.00 on BofA, closed at the low | **Not triggered** |
| MU | No pre-earnings buy. Plan A close >793; Plan B 700–720 | High 806.34 (above 793), **close 738.38**. Low 738.38 never reached 720 | **Not triggered** (Plan A failed intraday) |
| VELO | Avoid | 2.73, at the low | n/a |
| NBIS | Avoid; watch 73.5–75.6 sweep | Low 83.41 | **Not triggered** |
| CRWV | Avoid until after Dec 18 | 39.56; 52-week low 37.40 intact | n/a |
| OUST | Zone 26.20–27.40; confirm 1h >28.30 **and** daily >29.45; stop 24.90 | **Traded through the zone (low 25.58)**, no confirmation, closed 25.71 below the zone | **Not triggered.** Zone hit, no entry. Stop not hit; setup weakened |
| COHR | Pullback 238–243, or close >277; stop 224 | High 275.20, low 251.46 | **Not triggered** |
| AVAV | Retest 122–128; stop 114 | Low 128.37 (37¢ above the zone) | **Not triggered** |
| PL | Zone 11.00–11.60; confirm 10.46 holds + close >12.40; stop 10.30 | **Low 11.38 (in the zone).** High 12.79 > 12.40, but closed at 11.77 | **Not triggered.** Zone hit, no confirmation |

**No stop was hit and no target reached. No setup is invalidated.** OUST is the closest to invalidation: it is 3.3% above its 24.90 stop.

---

### 3. Earnings, filings and material news (Dec 14, including after hours)

- **RKLB [F] Material, positive.** Viasat selected Rocket Lab to build **160 Flatellite satellite buses** for Equatys, the Viasat/Space42 direct-to-device and MSS constellation, plus InterMission ground software. The contract is worth **$591M**, with options worth about $1B more that are **not guaranteed**. It is Flatellite's first commercial constellation order, and service is targeted for the end of 2029 ([Yahoo/press release](https://finance.yahoo.com/technology/articles/rocket-lab-selected-viasat-build-133000213.html), [Investing.com](https://www.investing.com/news/stock-market-news/rocket-lab-stock-rises-on-591m-viasat-satellite-bus-contract-5085469), [StockTitan](https://www.stocktitan.net/news/RKLB/rocket-lab-selected-by-viasat-to-build-160-satellite-buses-for-22t433driptk.html)). No SEC filing.
- **CRWV [F] 8-K filed 16:04 ET (Item 1.01).** A subsidiary (CoreWeave Financing DDTL IV-V) signed a **$4.347B delayed-draw term loan** led by Morgan Stanley and MUFG to fund GPU capex for a customer contract. Pricing is **SOFR + 3.00%**, draws are available until Sep 30, 2027, maturity is Dec 11, 2032, the DSCR covenant is ≥1.15×, and the parent guarantees only "bad acts" (limited recourse) ([EDGAR 8-K](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm)). **[O]** A contract-backed, non-dilutive financing at a moderate spread. It eases the "neocloud can't fund itself" narrative a little, but it adds leverage. It does not change the Nasdaq-100 deletion flow (Dec 18 close).
- **MU [F] Form 144 filed today.** Scott J. DeBoer proposes to sell **57,088 shares (~$43.2M)** via LPL Financial around **Dec 16**. The shares are stock awards from Oct 2025 ([EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000723125&type=144)). **[O]** This is a routine notice of sale and a modest negative for sentiment, not a signal. Earnings remain **Thu Dec 17 after the close**.
- **MRVL and COHR [F]: BofA upgraded both to Buy** on AI optics and networking demand. COHR's target is $325. BofA also named MU among its 2027 chip picks ([Investing.com MRVL](https://www.investing.com/news/analyst-ratings/marvell-stock-rating-upgraded-to-buy-by-bofa-on-ai-infrastructure-growth-93CH-5085016), [Investing.com COHR](https://www.investing.com/news/analyst-ratings/bofa-securities-upgrades-coherent-stock-rating-on-ai-networking-demand-93CH-5085014), [Seeking Alpha](https://seekingalpha.com/news/4682099-marvell-coherent-lattice-semiconductor-upgraded-by-bank-of-america)). **[F]** Both stocks closed near their lows despite the upgrades (MRVL 160.00 → 147.53, COHR 275.20 → 252.04).
- **Sector [F]: Oracle FQ2 beat after the bell** (see takeaway 1). This is a read-through for CRWV, NBIS, MU and MRVL.
- **BKSY, RDW, ASTS, VELO, NBIS, OUST, AVAV, PL:** **No material news.** EDGAR shows no filings since Dec 12, and Massive news had only commentary and opinion pieces.

---

### 4. Technical update (daily close vs. SMAs, RSI 14, MACD 12/26/9) [F, computed]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI | MACD hist (prev) | Read |
|---|---|---|---|---|---|---|---|---|
| SPY | 697.39 | 722.44 | 747.47 | 755.59 | 735.39 | 34.1 | −1.90 (−1.10) | Below all; bearish reversal; Nov 20 low 686.75 is next |
| QQQ | 631.81 | 648.96 | 686.34 | 701.58 | 686.23 | 40.7 | +0.09 (+0.77) | Below all; MACD about to cross down |
| SMH | 414.81 | 439.88 | 502.10 | 535.97 | 527.20 | 40.3 | +0.80 (+1.25) | Bearish engulfing; holding 413 (Fri low) by 1.8 pts |
| RKLB | 56.89 | 54.08 | 56.98 | 63.37 | 76.48 | 51.5 | +0.54 (+0.59) | Above 20; at 50-DMA; MACD above signal |
| BKSY | 15.96 | 17.68 | 18.87 | 21.50 | 26.65 | 41.1 | −0.10 (−0.11) | Rejected at 17.65; below all |
| RDW | 6.18 | 6.62 | 7.81 | 9.45 | 10.62 | 39.5 | +0.06 (+0.11) | **Breakdown** below 20-DMA and the 6.46 range low |
| ASTS | 23.40 | 26.62 | 36.09 | 49.39 | 67.07 | 33.7 | +0.27 (+0.40) | 7th straight lower close; 52-week low 22.50 |
| MRVL | 147.53 | 145.15 | 188.79 | 207.76 | 193.62 | 44.4 | +3.39 (+3.69) | Upper wick to 160; holding 20-DMA |
| MU | 738.38 | 696.22 | 812.26 | 884.15 | 794.31 | 50.0 | +14.73 (+14.80) | **Failed 200-DMA breakout**; outside reversal |
| VELO | 2.73 | 3.23 | 5.37 | 8.61 | 12.03 | 33.7 | +0.10 (+0.11) | 3% above the 52-week low (2.65) |
| NBIS | 84.35 | 96.05 | 141.21 | 180.03 | 179.57 | 37.8 | +1.73 (+2.12) | Below all; flat day |
| CRWV | 39.56 | 46.23 | 56.21 | 71.45 | 84.43 | 38.2 | −0.06 (+0.21) | **MACD crossed down**; faded from 44.70 |
| OUST | 25.71 | 29.04 | 32.02 | 35.47 | 33.85 | 39.9 | −0.24 (−0.05) | **Breakdown** below 26.00 sweep low |
| COHR | 252.04 | 230.10 | 238.02 | 267.52 | 296.60 | 54.9 | +3.03 (+3.19) | Rejected at 100-DMA / 275; above 20/50 |
| AVAV | 130.21 | 106.74 | 117.53 | 137.81 | 159.70 | 59.8 | +5.25 (+5.69) | Pulling back toward the gap retest zone |
| PL | 11.77 | 11.59 | 13.29 | 16.55 | 24.87 | 46.5 | +0.18 (+0.18) | Above 20-DMA; rejected at 12.79 |

**Breakouts and breakdowns on volume [F]**
- **Breakdowns:** **RDW** (−7.6%, RVOL ≈1.1, lost the 20-DMA and the 6.46–7.16 range; next support 6.06, then 5.39). **OUST** (−7.7%, RVOL ≈1.0, broke below the Dec 11 sweep low of 26.00; next support is the Nov 25 low at 22.25).
- **Failed breakouts:** **MU** (806 → 738, RVOL ≈1.9), **BKSY** (17.65 → 15.96), **COHR** (275 → 252, RVOL ≈1.3). **[O]** Supply is overwhelming every rally in this tape.
- **No upside breakout on volume** in any name today.

**Levels that changed**
- RKLB: support is now **55.46** (today's low) and 54.08 (20-DMA). Resistance is **59.00** (today's high), then 61.44.
- MU: **806.34** is the new resistance (today's high). 738 is short-term support, then 720 and 696 (20-DMA).
- MRVL: resistance is now **157–160** (today's rejection).
- BKSY: resistance 17.65. OUST: former support 26.0–27.4 is now **resistance**.
- CRWV: today's high of 44.70 is a lower high; support 37.40.
- PL: resistance 12.79; today's low of 11.38 is a higher low vs 10.46.

---

### 5. Plan for Tue Dec 15

**Regime [O]:** **DEFENSIVE.** SPY is below all four SMAs and today's session reversed lower from the open. The Nov 20 low (686.75) is 1.5% away. A break below it opens the next leg down. Use **≤⅓–½ normal size**, buy limits only inside the zones, and act only on confirmation. ORCL's AH beat may lift the open. **Do not chase a gap-up**, since today's gap-up open was fully sold.

| Ticker | Signal | Entry zone | Confirmation | Stop | T1 / T2 | Notes |
|---|---|---|---|---|---|---|
| **RKLB** | 🟡 POTENTIAL BUY | **54.00–55.50** (raised: today's low + 20-DMA) | 1h higher low + reclaim of session VWAP | 50.50 | 61.40 / 68.25 | From 54.75: −7.8% / +12.1% / +24.7% → **R/R 1.6 / 3.2** [F calc]. Alternate: close >59.00 on volume. Fresh $591M contract [F] |
| **BKSY** | 🟡 POTENTIAL BUY (spec., ½ size) | 15.00–15.80 | 4h higher low; 14.62 holds | 14.20 | 17.65 / 19.15 | From 15.40: R/R 1.9 / 3.1 |
| **RDW** | 🔴 AVOID (downgraded) | — | Reclaim 6.62 (20-DMA) first; a real trigger is a close >7.56 | — | — | Breakdown on volume |
| **ASTS** | 🔴 AVOID | Spec. only: a sweep below 22.50 and a close back above | Volume ≥1.5× | below the sweep low | ~26.6 (20-DMA) | Launch NET Dec 30 [E] |
| **MRVL** | 🟡 POTENTIAL BUY | 139–143 | 4h reversal candle + SMH >413 | 131 | 157 / 165.75 | From 141: R/R 1.6 / 2.5. BofA upgrade [F] |
| **MU** | ⚪ HOLD / MONITOR | Plan B: 700–720 (pre-earnings) | 4h reversal in the zone | 650 | 806 / 900 | Plan A (post-earnings): close >806.50 on volume, then buy the retest. No new full position before Dec 17 |
| **VELO** | 🔴 AVOID | — | — | — | — | Near the 52-week low |
| **NBIS** | 🔴 AVOID | Watch 73.5–75.6 | Sweep and reclaim on volume | below the sweep | 96 (20-DMA) | ORCL read-through may help the open [O] |
| **CRWV** | 🔴 AVOID until after Dec 18 | — | Reassess after Dec 21 if 37.40 holds | — | — | $4.35B DDTL 8-K [F]; MACD bearish cross |
| **OUST** | ⚪ WAIT (downgraded from 🟡) | New: 22.25–23.50 (Nov 25 base) **or** a reclaim close >27.40 | Daily reversal on volume | 21.40 | 27.40 / 29.05 | Holders: the 24.90 stop stands. Northland conference Dec 16 [F, IR calendar] |
| **COHR** | 🟡 POTENTIAL BUY | 238–243 | 4h reversal; 50-DMA holds | 224 | 275 / 300 | From 241: R/R 2.0 / 3.5. BofA Buy, $325 target [F] |
| **AVAV** | 🔵 WAIT FOR RETEST | 122–128 | 1h higher low in the zone | 114 | 147.60 / 160 | Today's low of 128.37 missed the zone by 37¢ |
| **PL** | 🟡 POTENTIAL BUY | 11.00–11.60 | Close >12.40 (failed today at 12.79) | 10.30 | 13.40 / 15.60 | From 11.30: R/R 2.1 / 4.3 |

**Key events [F unless marked]** ([Newsquawk week ahead](https://www.newsquawk.com/headlines/week-in-focus---14-18th-dec-2026-highlights-include-ecb-boe-boj-us-ppi-us-retail-sales-china-activity-data-and-japanese-inflation))
- **Tue Dec 15:** **US PPI (Nov), 08:30 ET / 15:30 Bucharest.** A softer headline is expected on lower fuel prices. **NY Fed Empire Manufacturing (Dec), 08:30 ET.** The Trump–Xi meeting at the G20 in Miami (Busan trade-truce follow-up) is a headline risk for semiconductors. **Fed speakers: none confirmed for Tuesday** [E]. No watchlist earnings.
- **Wed Dec 16:** US Retail Sales (Nov) and Industrial Production. OUST at the Northland Growth Conference. MU's Form 144 sale is dated around this day.
- **Thu Dec 17:** **MU FQ1-27 earnings after the close** (call 4:30 pm ET). ECB (a 25 bp hike expected), BoE (a hike or hold), housing starts and Philly Fed.
- **Fri Dec 18:** **Quad witching + Nasdaq-100 rebalance at the close** (CRWV is removed). BoJ (a 25 bp hike expected).

---

### 🔔 Alert log
- **[Material, positive] RKLB**: $591M Viasat/Equatys award. Close 56.89 (+1.9%). **No action.** Price is above the entry zone. Wait for a pullback to 54.0–55.5 or a close >59.
- **[Material, neutral to positive] CRWV**: 8-K for a $4.347B delayed-draw term loan. AH 40.02 (16:33 ET). **No action.** Index-deletion flow dominates until Dec 18.
- **[Informational] MU**: insider Form 144 (~$43M) plus a failed 200-DMA breakout. **No action** before Dec 17.
- **[Setup] OUST and PL** traded into their entry zones without confirmation. **No entries.**

*All prices are from Twelve Data's Dec 14 session feed, retrieved 21:32–21:50 UTC. Indicators were computed from Massive daily aggregates plus today's close. Nothing here is a live quote or a recommendation to trade.*
