## 🌙 Post-Market Briefing: Wednesday, December 16, 2026

**Data notes (read first)**
- **Session data source: Twelve Data.** I used `/quote` with extended hours for close, high, low and the after-hours price, and `/time_series` 30-min regular-hours bars for VWAP and intraday structure. Massive again returned `NOT_AUTHORIZED: "Attempted to request today's data before end of day"` for `/v1/open-close` and today's bars, so the fallback rule applied.
- **Indicator history:** Massive daily aggregates (Sep 2025 → Dec 15), with today's Twelve Data close appended, feed the SMA, RSI(14), MACD(12,26,9) and ATR(14).
- **News sources:** Massive `/v2/reference/news` (574 articles since Dec 15 21:00 UTC), the SEC EDGAR submissions API (13 issuers, filings since Dec 15) and web search.
- **Retrieved:** 2026-12-16, 21:32–21:45 UTC (23:32–23:45 Bucharest).
- **⚠️ Volume caveat:** Twelve Data volume is **clearly partial** for RKLB, BKSY, VELO, QQQ and SMH (for example RKLB 1.36M vs ~10M+ normal). RVOL for those is **n/a**. Elsewhere it is marked "≈". **Closes are preliminary** (last regular-hours trade). Tomorrow's morning brief should re-check them against Massive EOD bars.
- **After-hours (AH):** last extended-hours print and its ET time. "—" means no AH print in the feed.
- **Morning brief checked:** `reports/2026-12-16-market-intelligence.md` (branch `claude/pensive-clarke-8mrimi`). **Extra candidates: KTOS, AVAV, PL.**
- **Labels:** **[F]** fact (sourced, or computed from the data) · **[E]** estimate / unconfirmed / single-source · **[O]** opinion. This is educational analysis, not personalised advice.

---

### 🧭 Three takeaways
1. **[F] The market held its November low and semis led a broad rebound.**
   - SPY rose **+1.09% to 696.09**. The low of 687.76 held the Nov 20 low of 686.75, and the close was in the top quarter of the range.
   - QQQ rose +1.99%. **SMH rose +5.44% to 431.87**, right under its 20-DMA (435.85).
   - Catalyst: **Micron disclosed an ~$8.5B multi-year Apple commitment** for LPDDR5X built in Manassas, VA [E: reported by Motley Fool, not yet checked against a Micron release] ([Fool](https://www.fool.com/investing/2026/12/16/micron-lands-usd8-5-billion-deal-with-apple-a-day-before-earnings-is-the-stock-a-buy/)).
   - **MU rose +7.74% to 800.76** (high 811.11) and traded at **808.00 in AH (16:31 ET)**. **Earnings are tomorrow after the close.**
   - The neoclouds squeezed: **CRWV +14.2%** (closed at the high, above 47) and **NBIS +9.1%**.
2. **[F] RKLB's pullback setup failed.**
   - The stock fell −5.65% to 53.80. It traded **through the 53.5–55.5 entry zone and below the 51.40 stop (low 50.53)** before printing any confirmation, so the setup is **invalidated**.
   - Cause [E]: dilution worries after the FCC approval ([Fool midday](https://www.fool.com/coverage/stock-market-today/2026/12/16/stock-market-midday-dec-16-markets-muted-micron-gains-6/)).
   - **[F] An 8-K filed Dec 15 confirms that all regulatory approvals are in and the Iridium deal is expected to close "on or about December 17"** ([SEC 8-K](https://www.sec.gov/Archives/edgar/data/1819994/000175392626002424/g086076_8k.htm)).
   - **[O]** The afternoon VWAP reclaim (closing 53.80 vs VWAP ~52.98) is a constructive start, but this is now a new setup, not the old one.
3. **[F] Three candidate setups triggered, all on dips inside their zones:**
   - **KTOS:** low 30.69 in the 30.60–31.50 zone, close 31.52.
   - **AVAV:** low 119.27 in the 118–122 zone, then reversed and reclaimed VWAP to close 123.52.
   - **PL:** low 11.25, close 11.79 in the 11.30–11.80 zone.

   All stops are intact.
   - **ASTS** and **BKSY** made **new 52-week lows intraday** (21.74 and 14.33) but closed back above their key levels.
   - **VELO** made another 52-week low (2.35).
   - **[O] Tomorrow is binary:** MU's print after the close decides whether today's semi and neocloud bounce extends.

---

### 1. Session recap: Wed Dec 16 [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL (20d) | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|---|
| SPY | 696.09 | **+1.09%** | 698.62 | 687.76 | 77% | ≈1.4 | 696.81 | 16:31 |
| QQQ | 639.02 | +1.99% | 641.86 | 627.95 | 80% | n/a | 639.70 | 16:26 |
| SMH | 431.87 | **+5.44%** | 436.01 | 419.12 | 75% | n/a | — | — |
| RKLB | 53.80 | **−5.65%** | 56.62 | 50.53 | 54% | n/a | — | — |
| BKSY | 15.16 | −1.81% | 15.76 | **14.33** | 58% | n/a | — | — |
| RDW | 5.58 | −4.20% | 5.89 | 5.50 | 22% | ≈1.0 | 5.62 | 16:05 |
| ASTS | 23.00 | +0.11% | 23.53 | **21.74** | 71% | ≈1.4 | 23.04 | 16:06 |
| MRVL | 159.14 | **+6.69%** | 161.14 | 151.70 | 79% | ≈0.8 | 159.00 | 16:16 |
| MU | 800.76 | **+7.74%** | 811.11 | 777.70 | 69% | ≈1.5 | **808.00** | 16:31 |
| VELO | 2.44 | −2.79% | 2.56 | **2.35** | 41% | n/a | — | — |
| NBIS | 93.38 | **+9.13%** | 94.24 | 84.87 | 91% | ≈0.8 | 93.25 | 16:20 |
| CRWV | 47.11 | **+14.24%** | 47.47 | 42.96 | 92% | ≈1.1 | 46.94 | 16:31 |
| OUST | 26.35 | +3.33% | 26.98 | 25.00 | 68% | ≈0.7 | — | — |
| KTOS (extra) | 31.52 | −2.99% | 32.76 | 30.69 | 40% | ≈0.7 | — | — |
| AVAV (extra) | 123.52 | −3.14% | 127.58 | 119.27 | 51% | ≈0.7 | — | — |
| PL (extra) | 11.79 | −0.38% | 11.97 | 11.25 | 74% | ≈1.2 | — | — |

*% chg is vs the Dec 15 close (which matches Massive). **Bold** lows are new 52-week lows. Macro [E, single source, midday]: November retail sales came in "little changed". The 10-year yield was ~4.87% (+3 bp). Energy led and industrials lagged ([Fool](https://www.fool.com/coverage/stock-market-today/2026/12/16/stock-market-midday-dec-16-markets-muted-micron-gains-6/)). I could not verify official index closes, so none are quoted.*

---

### 2. Morning setups vs. today's tape [F]

| Ticker | Morning setup | What happened | Status |
|---|---|---|---|
| RKLB | Zone 53.50–55.50; confirm 4H higher low + 1H VWAP reclaim; stop 51.40 | Opened 56.62, sold straight into the zone, **broke 51.40 by 10:30 ET**, and hit a low of 50.53 at 12:30. A higher low (50.58) and VWAP reclaim came only at ~14:00 (≈53.0–53.8) | **Invalidated.** The stop level broke before confirmation |
| BKSY | 14.70–15.40 only on a 4H reversal **holding 14.6**; stop 14.10 | Broke 14.6 to **14.33** (new 52-week low), then recovered to 15.16 (above VWAP 14.96) | **Not triggered.** The hold condition failed; stop 14.10 not hit |
| RDW | No trade; revisit only on a hold of 5.39 + close >6.55 | Low 5.50, close 5.58 | **Not triggered** |
| ASTS | Buy only on a close >24.85; **close <22.50 = breakdown** | Low **21.74** (new 52-week low) but **closed 23.00** | **Not triggered.** No closing breakdown (sweep and reclaim) |
| MRVL | Zone 140–145 + confirmation; stop 133.50 | Low 151.70, rallied to 159.14 | **Not triggered** (ran away from the zone) |
| MU | No pre-print trade. Bull path = **daily close >806** then retest 780–800 | High **811.11**, close **800.76** (below 806). AH 808 | **Not triggered.** Intraday only, no close above 806 |
| VELO | Avoid | New 52-week low 2.35 | n/a (avoid confirmed) |
| NBIS | Zone 76–80 on a hold of 75.6; stop 72.50 | Low 84.87, close 93.38 | **Not triggered** |
| CRWV | Zone 37.50–39.50, **or a daily close >47 on volume** | Low 42.96. **Closed 47.11 on ≈1.1× RVOL**, then 46.94 in AH | **Alternative trigger met, marginally.** Volume is only average and AH slipped back under 47. Needs follow-through |
| OUST | Zone 22.30–23.50; stop 21.20 | Low 25.00 | **Not triggered** |
| KTOS | Zone 30.60–31.50, or a close >34.20; stop 28.90 | Low **30.69** (11:00 ET), close 31.52 ≈ VWAP 31.53 | **Triggered** (zone entry). Open, stop intact |
| AVAV | 118–122 on a 4H bullish reversal; stop 111 | Low **119.27**, reclaimed VWAP ~13:30–14:00 at ≈123.5, close 123.52 | **Triggered** (reversal confirmed, fill ≈123.5, above the zone). Stop intact |
| PL | Zone 11.30–11.80; stop 10.40 | Low **11.25**, close 11.79 above VWAP 11.54 | **Triggered** (zone entry). Stop intact |
| SPY (risk gate) | <686.75 = risk-off; add only above ~705 | Low 687.76 held; close 696.09 | Risk-off trigger **not hit**. "Add" gate (705) **not met** |

---

### 3. Earnings, filings and material news (today + after-hours)

- **MU:** **[E]** ~$8.5B multi-year Apple commitment for LPDDR5X (Apple modems) from the Manassas fab. Production is expected from 2028, and Micron is adding >$1B of capacity there. The shares rose ~6–8% on the news ([Fool](https://www.fool.com/investing/2026/12/16/micron-lands-usd8-5-billion-deal-with-apple-a-day-before-earnings-is-the-stock-a-buy/), [Fool midday](https://www.fool.com/coverage/stock-market-today/2026/12/16/stock-market-midday-dec-16-markets-muted-micron-gains-6/)). I found no Micron 8-K today. **[F] FQ1 FY27 earnings are Thu Dec 17 after the close** (call at 16:30 ET / 23:30 Bucharest). No other MU filings today.
- **RKLB:** **[F] 8-K (filed Dec 15, 21:28 ET, Items 7.01/8.01):** the FCC approved the Iridium acquisition. "All required regulatory approvals… have now been received". The deal is **expected to close on or about Dec 17, 2026** ([SEC](https://www.sec.gov/Archives/edgar/data/1819994/000175392626002424/g086076_8k.htm)). This turns the morning's "unconfirmed" closing date into **confirmed**. **[E]** Today's drop was attributed to dilution fears from the stock component.
- **CRWV:**
  - **[F]** Nasdaq announced on Dec 11 that CRWV will be **removed from the Nasdaq-100 before the open on Mon Dec 21**. That implies index-fund selling into Friday's (Dec 18) close ([Fool](https://www.fool.com/investing/2026/12/15/coreweave-is-about-to-be-dropped-from-the-nasdaq-100-here-s-where-i-stand-on-the-stock/)).
  - **[F]** Form 4s filed Dec 15. CFO Agrawal sold 64,857 shares at $42.27 on Dec 11 **to cover tax withholding on RSU vesting**, which is routine ([SEC](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000498/xslF345X06/form4.xml)).
  - No new 8-K today. I found no company-specific news behind today's +14%. **[O]** It looks like sector beta off MU/SMH plus a short squeeze.
- **MRVL:** **[F]** Form 4s (filed today). The CFO (Durn) and the President of the Data Center Group (Bharathi) had **shares withheld for taxes at $149.16 on RSU vesting**. These are not open-market sales and are not material ([SEC](https://www.sec.gov/Archives/edgar/data/1835632/000162828026079636/xslF345X06/wk-form4_1797451512.xml), [SEC](https://www.sec.gov/Archives/edgar/data/1835632/000162828026079582/xslF345X06/wk-form4_1797449931.xml)). No company news. Today's +6.7% looks like sector-driven.
- **AVAV:** **[F]** Form 144 (Dec 15) and Form 4 (Dec 16). The CAO sold **100 shares at $130.63** under a 10b5-1 plan. Immaterial ([SEC](https://www.sec.gov/Archives/edgar/data/1368622/000179026126000022/xslF345X06/form4-12162026_071210.xml)).
- **PL:** **[F]** Zacks moved PL to Rank #2 (Buy). That is a quant rating, not a sell-side upgrade ([Zacks](https://www.zacks.com/stock/news/3046461/planet-labs-pbc-pl-upgraded-to-buy-here-s-why)). Otherwise no material news.
- **VELO:** Only the routine director RSU Form 4s from Dec 15 (already covered this morning). **No material news.**
- **BKSY, RDW, ASTS, NBIS, OUST, KTOS:** **No material news** today (no 8-K, S-3/ATM or Form 4 on EDGAR; only commentary pieces in the news feed).
- **No watchlist earnings today. No S-3 or ATM filings found for any watchlist name.**

---

### 4. Technical update (daily close vs. SMAs, momentum) [F computed / O interpretation]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (Δ) | Note |
|---|---|---|---|---|---|---|---|---|
| SPY | 696.09 | 718.06 | 744.09 | 754.65 | 735.48 | 36.1 | −2.63 (↑ from −2.78) | Below all MAs. Nov low held |
| QQQ | 639.02 | 646.31 | 681.34 | 700.57 | 686.51 | 44.1 | −0.05 (↑) | Bull MACD cross about to happen |
| SMH | 431.87 | 435.85 | 493.60 | 533.29 | 527.42 | 45.3 | +1.66 (↑) | +5.4%, testing SMA20 |
| RKLB | 53.80 | 54.00 | 56.23 | 63.17 | 76.33 | 46.5 | +0.23 (↓) | **Lost SMA20/50.** New swing low 50.53 |
| BKSY | 15.16 | 16.95 | 18.60 | 21.37 | 26.58 | 38.2 | −0.12 (≈) | Double bottom broke intraday (14.33) |
| RDW | 5.58 | 6.50 | 7.62 | 9.39 | 10.58 | 34.5 | −0.03 (↓, turned negative) | 5.39 52-week low is 3.5% away |
| ASTS | 23.00 | 26.11 | 34.58 | 48.71 | 66.40 | 33.1 | +0.14 (↓) | New 52-week low 21.74, closed back above 22.50 |
| MRVL | 159.14 | 145.86 | 183.79 | 207.01 | 194.37 | 50.8 | +3.71 (↑) | Above SMA20. Range top 165.76 |
| MU | 800.76 | 701.91 | 800.98 | 881.40 | 798.07 | 55.6 | +17.61 (↑) | **Closed above the 200-DMA**, level with the 50-DMA. AH 808 |
| VELO | 2.44 | 3.14 | 5.08 | 8.46 | 11.94 | 31.3 | +0.07 (≈) | New 52-week low 2.35 |
| NBIS | 93.38 | 94.34 | 135.14 | 178.06 | 179.58 | 43.0 | +2.10 (↑) | Closed at 91% of range, just under SMA20 |
| CRWV | 47.11 | 45.66 | 54.40 | 70.91 | 84.11 | 48.5 | **+0.31 (bull cross)** | **Reclaimed SMA20** and the 47 lid |
| OUST | 26.35 | 28.55 | 31.27 | 35.29 | 33.90 | 41.9 | −0.33 (≈) | Below all MAs |
| KTOS | 31.52 | 30.69 | 35.44 | 43.19 | 53.23 | 44.9 | +0.56 (↓) | Held SMA20 on the pullback |
| AVAV | 123.52 | 108.59 | 116.89 | 137.29 | 158.77 | 54.9 | +3.61 (↓) | Gap retest held 119.3 |
| PL | 11.79 | 11.51 | 13.04 | 16.37 | 24.73 | 46.6 | +0.17 (≈) | Held SMA20, higher low intact (11.25 > 10.46) |

**Breakouts and breakdowns on volume [F]:**
- **CRWV** closed above 47 resistance and its SMA20 on ≈1.1× RVOL. That is average volume, so it is a weak-quality breakout [O].
- **MU** pushed above 806 intraday on ≈1.5× RVOL but closed below it. AH is above it.
- **ASTS** broke its 52-week low on ≈1.4× RVOL and reversed (a possible capitulation wick [O]).
- **RKLB** broke below the 52.91 swing low (volume unknown).

**Changed levels:**
- **RKLB:** new support 50.53; 52.91 is now resistance-turned-pivot.
- **BKSY:** support is now 14.33.
- **ASTS:** support is now 21.74.
- **VELO:** low is now 2.35.
- **MU:** 811.11 is the new pre-print high.
- **SPY:** 686.75 is confirmed as twice-tested support.

---

### 5. Plan for tomorrow (Thu Dec 17) [O unless marked]

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | Notes |
|---|---|---|---|---|---|
| RKLB | **HOLD / MONITOR** (from Potential Buy) | New setup: **52.5–54.0** only on a hold above 50.53 + 1H VWAP reclaim (ref 53.25), or a close >57.0 | 49.80 | 57.0 / 61.4 | R/R 1.1 / 2.4 (weak to T1). Iridium close ~Dec 17 [F]; watch the share issuance |
| BKSY | HOLD / MONITOR | Only a daily close >17.30, or a higher low above 14.33 + reclaim of 15.80 | 13.90 | 17.30 / 19.15 | No trade at 15 |
| RDW | AVOID | Revisit only if 5.39 holds and it closes >6.50 | — | — | |
| ASTS | HOLD / MONITOR (tilting avoid) | Close >24.85 on RVOL >1.2 | 21.50 | 27.95 / 31.36 | Close <21.74 = breakdown. Dec 30 launch [E] |
| MRVL | HOLD / MONITOR | Breakout: close >166 on RVOL >1.2 → buy retest 160–164. Pullback: 148–152 with a 4H higher low | 151.5 (breakout) / 143 (pullback) | 186 / 200 | MU read-through Thu night |
| MU | **HOLD — no pre-print trade** | **Bull:** after the print, a daily close >811 → buy retest 780–806. **Bear:** a gap down that holds 654–665 on a closing basis | 740 / 610 | 905 / 990 (bull) · 760 / 806 (bear) | Implied move ≈ ±7% [E, from the morning brief] |
| VELO | AVOID | — | — | — | Active breakdown |
| NBIS | HOLD / MONITOR | A close >95 on RVOL >1.2 → buy retest 91–94; old zone 76–80 still valid on a flush | 84.5 | 105 / 116.9 | Litigation overhang (morning brief) |
| CRWV | **POTENTIAL BUY (half size, needs follow-through)** | Buy a retest of **45.5–46.5** (SMA20) holding above 44.5, or a second close >47.5 | 42.80 | 54.4 / 56.9 | R/R ≈2.9 / 3.8 from 45.75. **NDX deletion flows into the Fri Dec 18 close** [F]. Heavy debt [F] |
| OUST | HOLD / MONITOR | 22.30–23.50 on a hold and reversal (unchanged) | 21.20 | 28.55 / 31.30 | |
| KTOS | **ACTIVE (triggered)** | Hold. Add on a close >34.20 on volume | 28.90 | 35.70 / 43.40 | Trail to 30.0 if it closes >34.2 |
| AVAV | **ACTIVE (triggered ≈123.5)** | Hold. No add until it closes >127.6 | 111.00 | 147.60 / 164.10 | Gap low 119.27 is the line to watch |
| PL | **ACTIVE (triggered)** | Hold within 11.30–11.80 | 10.40 | 13.10 / 14.90 | R/R moderate (1.3 / 2.9) |

**Key events, Thu Dec 17 (ET) [F/E per calendar sources]:**
- **08:30:**
  - Initial jobless claims
  - Philly Fed (Dec)
  - Housing starts and permits (Nov)
  - Import prices
- **Central banks:**
  - Bank of England decision (07:00 ET)
  - **ECB decision** (08:15 ET) and Lagarde press conference (08:45 ET)
- **Other events:**
  - Commerce Secretary Lutnick testifies at Senate Banking
  - Accenture reports before the open
  - **Micron (MU) after the close** (call 16:30 ET), plus Nike
- **Fed speakers:** none confirmed for Dec 17 [E].
- **Deal:** RKLB–Iridium close expected ~Dec 17 [F, from the 8-K].
- **Fri Dec 18:**
  - **Quad witching**
  - **Nasdaq-100 / S&P rebalance** (CRWV out)
  - BoJ decision
  - Final UMich sentiment

Sources: [stockhub weekly calendar](https://stockhub.kr/en/insights/macro-weekly-20261214), [TD upcoming releases](https://economics.td.com/domains/economics.td.com/documents/reports/bottom-line/tables/2026-12-11/upcoming.htm). Confirm times locally.

**Stance [O]:** **Cautious / selective.** SPY held its November low, a positive first step. The add gate remains a **SPY reclaim of ~705**. Keep risk small into MU's print, and don't initiate new semi positions before the print.

*Not investment advice. Prices are preliminary feed data. Re-check against official EOD bars and live quotes before any order.*
