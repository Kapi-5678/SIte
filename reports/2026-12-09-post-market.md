## 🌙 Post-Market Briefing: Wednesday, December 9, 2026

**Data notes (read first)**
- **Today's prices:** api.twelvedata.com `/quote?prepost=true` and 1-hour bars, pulled 16:32–16:42 ET (21:32–21:42 UTC, 23:32–23:42 Bucharest). Massive `/v1/open-close` and today's minute bars returned `NOT_AUTHORIZED` for the current day, so Twelve Data is the fallback for today's bar. History comes from Massive daily aggregates (adjusted), Sep 2025 → Dec 8.
- **After-hours (AH):** captured only about 35–40 minutes into the 16:00–20:00 ET session. A timestamp of 15:59 means no AH trade had printed yet. Later AH moves are **not** captured.
- **RVOL [E]:** the sum of today's Twelve Data hourly volumes divided by the Massive 20-day average. Twelve Data volumes were clearly incomplete or anomalous today for SPY, QQQ, SMH, RKLB, VELO, MU and NVDA (some hourly bars were 1–3% of normal, others had 10× spikes with no price move), so those show **n/a**.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9) and ATR(14), computed in-house with today's close appended.
- **Filings:** SEC EDGAR submissions API for all 13 names plus AVGO, for filings dated Dec 8 onward, checked at about 16:45 ET.
- **News:** Massive `/v2/reference/news` since Dec 8 21:00 UTC (law-firm spam filtered out), plus targeted web searches and primary sources (federalreserve.gov, SEC).
- **Morning brief graded:** `reports/2026-12-09-market-intelligence.md` (branch `claude/pensive-clarke-el3fik`). Its 3 extra candidates are **COHR, AVAV and FLY**.
- **Labels:** **[F]** fact (market data, filing or primary or reputable source) · **[E]** estimate, single-source or unverified · **[O]** my opinion. Information only, not personalised investment advice.

---

### 🧭 Three takeaways

1. **[F] The Fed hiked 25 bp to 4.00–4.25% (12–0), and the dots now show about two more hikes in 2027.** The 2027 median rose to **4.6%** from 4.1% in September, and 2028 to 4.1% from 3.9% ([statement](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm), [SEP table](https://www.federalreserve.gov/monetarypolicy/fomcprojtabl20261209.htm)). Indices dipped about 0.9% intraday on the projections, then recovered to flat. SPY closed +0.04% at 724.63 (low 714.54), QQQ +0.60%, and the 10-year eased to about 4.94% ([Yahoo live](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-9-dow-sp-500-nasdaq-091741216.html)) [E for the yield]. **[O]** A hawkish path was mostly priced in. Thursday's CPI is now the real test.
2. **[F] Chips ripped: SMH +3.0%, MU +11.1%, MRVL +4.9%.** **COHR triggered** this morning's setup: it opened inside the 220–228 zone (low 225.32), and the first 1H bar closed at 242.66, above the 235 confirmation. It closed at 240.85. **FLY's zone also filled** (low 20.30, close 20.99), but that came on an intraday reversal from 22.75. **MRVL** ran away without touching its 139–144 zone (close 153.94, at the high of the day). AVAV (+33.9% to 140.06, RVOL about 12×) never offered the 112–117 retest.
3. **[F] Broadcom beat and guided above consensus after the close, but the AH reaction is muted.** FQ4 revenue was **$35.4B (+97%)**, with AI semiconductor revenue of **$22.3B (+245%)**. Non-GAAP EPS was $3.91. **FQ1 guidance is about $38.7B with AI at $26.0B** ([8-K Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000089/avgo-11012026x8kxex99.htm)). That compares with a reported consensus of $34.9B revenue, $3.83 EPS and $36.98B FQ1 guidance ([Investing.com](https://za.investing.com/news/stock-market-news/broadcom-surges-as-ai-chip-growth-drives-strongerthanexpected-outlook-4620469)) [E]. AVGO was **315.00 (−0.4%) at 16:41 ET**, after reports of +2.9% earlier in AH. **[O]** The fundamentals are a clear positive for MRVL and COHR, but the AH tape says "priced in" for now. Don't chase tomorrow's open before the 8:30 ET CPI print.

---

### 1. Session recap: Wed Dec 9 [F]

| Ticker | Close | % chg | High | Low | RVOL [E] | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|
| SPY | 724.63 | +0.04% | 727.64 | 714.54 | n/a | 725.22 | 16:36 |
| QQQ | 653.64 | +0.60% | 655.32 | 641.65 | n/a | 653.01 | 16:33 |
| SMH | 435.63 | +3.01% | 436.04 | 419.88 | n/a | 437.15 | 16:19 |
| RKLB | 58.08 | +1.65% | 59.53 | 56.74 | n/a | 58.50 | 16:17 |
| BKSY | 16.82 | +4.67% | 16.99 | 16.00 | 1.83× | — | — |
| RDW | 6.89 | +2.99% | 7.06 | 6.68 | 1.23× | 6.92 | 16:02 |
| ASTS | 26.92 | −0.96% | 28.11 | 25.75 | 0.61× | 27.01 | 16:02 |
| MRVL | 153.94 | +4.87% | 154.00 | 146.40 | 0.75× | 153.90 | 16:35 |
| MU | 739.09 | +11.12% | 739.76 | 664.01 | n/a (high) | 738.00 | 16:40 |
| VELO | 3.11 | +17.14% | 3.11 | 2.67 | n/a | — | — |
| NBIS | 100.12 | +8.20% | 100.17 | 91.89 | 1.37× | 102.00 | 16:40 |
| CRWV | 46.96 | +4.67% | 47.80 | 44.72 | 0.58× | 47.79 | 16:39 |
| OUST | 29.72 | +2.70% | 29.95 | 28.26 | 0.53× | — | — |
| COHR | 240.85 | +4.49% | 244.07 | 225.32 | 0.50× | 241.95 | 16:40 |
| AVAV | 140.06 | +33.85% | 142.30 | 121.05 | 12.4× | — | — |
| FLY | 20.99 | −2.14% | 22.75 | 20.30 | 0.66× | — | — |
| *AVGO (ref)* | 316.41 | +1.40% | 318.05 | 306.69 | 0.95× | 315.00 | 16:41 |
| *NVDA (ref)* | 132.96 | +2.39% | 134.39 | 128.76 | n/a | 128.76 | 16:41 |

- **[F] Breadth:** risk-on in AI hardware and in neoclouds that had been hit hard. MU, NBIS, CRWV, MRVL, COHR, VELO and SMH all closed at or near their highs of the day. Only ASTS and FLY fell.
- **[F] Closing strength:** MU, MRVL, NBIS, VELO and SMH all **closed within 0.1% of their highs**, which suggests buyers were still in control into the bell. Most of the move came in the last hour, after the Fed.
- **[E]** NVDA was −3.2% AH at 16:41 ET on a single Twelve Data print. I found no cause; it is worth checking before the open, since it would weigh on SMH.
- **[F] MU volume:** Twelve Data hourly volumes show an unusually heavy session, but the feed is unreliable today. Yahoo describes the move as "+8%+ after a buyback restriction expired."

---

### 2. Morning setups: graded [F prices / O judgement]

| Ticker | Morning plan | Today's range | Zone reached? | Confirmation? | Stop / target hit? | Status |
|---|---|---|---|---|---|---|
| RKLB | Zone 54.50–56.00; stop 52; alt breakout >61.50 on 1.3× | 56.74–59.53 | No (low 0.74 above) | Breakout: no | No | **Not triggered** |
| BKSY | AVOID; actionable only on a close >18.00 | 16.00–16.99 | — | No (close 16.82) | 14.60 intact | **Not triggered** |
| RDW | No trade; upgrade on a close >7.60 on 1.5× | 6.68–7.06 | — | No | — | **Not triggered** |
| ASTS | AVOID; reconsider on a close >31.50 | 25.75–28.11 | — | No | — | **Not triggered** |
| MRVL | Zone 139–144; confirm on AVGO hold + 1H close >148.60; stop 132 | 146.40–154.00 | **No** (low 2.40 above) | The 148.6 reclaim happened, but without a zone fill | No | **Not triggered** (missed; ran to 153.94) |
| MU | No trade before Dec 17; breakdown <650 | 664.01–739.76 | — | — | 650 intact | **Not triggered** (no-trade plan held) |
| VELO | AVOID | 2.67–3.11 | — | — | — | **No trade** (+17% bounce, no news found) |
| NBIS | AVOID; watch a daily reclaim of 105 | 91.89–100.17 | — | No (close 100.12) | 89.4 intact | **Not triggered** |
| CRWV | AVOID | 44.72–47.80 | — | — | 40.6 intact | **No trade** |
| OUST | Zone 26.80–27.60 on a reversal candle; stop 25.40 | 28.26–29.95 | No (low 0.66 above) | — | No | **Not triggered** |
| **COHR** | Zone 220–228; confirm 218.66 holds + 1H close >235; stop 209 | 225.32–244.07 | **Yes** (open 225.90) | **Yes**: the 09:30 1H bar closed at 242.66 | Stop no; T1 255 not yet (high 244.07) | **✅ TRIGGERED** |
| AVAV | Wait for a 112–117 retest; stop 104 | 121.05–142.30 | No (low 4.05 above) | — | — | **Not triggered** (gap-and-go; the hypothetical T2 of 138.4 was exceeded) |
| **FLY** | Zone 20.40–21.00; stop 19.40 | 20.30–22.75 | **Yes** (from 11:30 ET) | Zone setup, no extra confirmation required | Stop no (low 20.30 vs 19.40) | **✅ TRIGGERED** (weak close) |

**Summary:** 2 triggered (COHR, FLY), 0 invalidated, 0 stops, 0 targets. MRVL and AVAV moved favourably **without** offering the planned entries.
- **[O]** COHR from a ~226–228 fill is +5.6–6.6% on day one. If entered on the confirmation close (242.66), it is −0.7%.
- **[O]** FLY's fill came on a stall from 22.75. It closed back inside the zone at 20.99, so its entry quality is lower.

---

### 3. Earnings, filings and news (Dec 8 late → Dec 9 AH)

**Watchlist**
- **RKLB:** No material news. Only opinion and sector pieces ([Motley Fool, Pentagon satellite-services spend](https://www.fool.com/investing/2026/12/09/pentagon-buy-usd13-billion-worth-satellite-services-spacex-take-96-percent/)). No SEC filings.
- **BKSY:** No material news. No filings.
- **RDW:** No material news. No filings.
- **ASTS:** No material news. No filings.
- **MRVL:** No material news. Its move tracked the chip rally and the AVGO run-up. No filings.
- **MU:** **[E]** Today was the first day Micron could buy back stock under its **$35.16B authorization** (the CHIPS Act restriction expired). No execution has been confirmed, and there is no 8-K ([Motley Fool](https://www.fool.com/investing/2026/12/09/micron-s-expanded-buyback-can-start-on-dec-9-here-s-what-i-think-of-the-stock-now/), [24/7 Wall St](https://247wallst.com/investing/2026/12/07/micron-can-start-buying-back-up-to-35-billion-of-stock-on-wednesday/)). Earnings are **Thu Dec 17 after the close** [F]. No filings.
- **VELO:** No material news found to explain the +17% move. No filings. **[O]** It looks like an oversold short-covering bounce.
- **NBIS:** No material news. No filings. The move tracked the neocloud and chip rally.
- **CRWV:** **[F] 8-K (Items 8.01/9.01, filed after the close):** the $3.0B offering **closed Dec 9**, with **net proceeds of about $2,960.4M**. Each share or pre-funded warrant came with one detachable 5-year warrant ([8-K](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000490/crwv-20261207.htm)). This confirms the dilution already flagged; there are no new terms.
- **OUST:** No material news. No filings.

**Extra candidates**
- **COHR:** No material news. No filings. The move came with the chip rally.
- **AVAV:** **[F]** The stock rose +33.9% after Tuesday's FQ2 beat-and-raise: revenue $549.5M, non-GAAP EPS $0.89, record $2.0B funded backlog, FY27 EPS guidance raised to $3.50–3.82 ([8-K Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1368622/000110465926135575/avav-ex99d1.htm)). The **10-Q** for the quarter ended Oct 31 was also filed ([10-Q](https://www.sec.gov/Archives/edgar/data/1368622/000110465926135657/avav-20261031x10q.htm)). Analyst target changes are not verified.
- **FLY:** No material news. No filings.

**Sector and macro**
- **AVGO earnings:** see takeaway 3 ([8-K](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000089/avgo-20261209.htm)). The dividend was raised 11% to $0.72. Cash is $28.6B. FQ4 free cash flow was $13.3B.
- **FOMC:** see takeaway 1. Yahoo's live blog attributes the press conference to Chair Kevin Warsh ("The committee will deliver price stability…") [E].
- **Adobe** reported after the close. It is not on the watchlist, and its numbers have not been verified here.

---

### 4. Technical update (daily, close Dec 9) [F computed / O read]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI | MACD hist | Read [O] |
|---|---|---|---|---|---|---|---|---|
| SPY | 724.63 | 730.69 | 751.27 | 756.86 | 735.20 | 43.9 | +0.98 | Below all MAs; the 714.5 low held |
| QQQ | 653.64 | 656.64 | 692.87 | 703.59 | 685.87 | 45.9 | +2.42 | Just under SMA20; 657 is the trigger |
| SMH | 435.63 | 451.88 | 514.14 | 540.93 | 527.14 | 43.0 | +2.07 | Strong day, still about 3.6% under SMA20 |
| RKLB | 58.08 | 55.20 | 57.87 | 63.76 | 76.69 | 53.2 | +0.84 | **First close above SMA50** since the downtrend began; MACD almost back to zero |
| BKSY | 16.82 | 18.78 | 19.18 | 21.70 | 26.70 | 44.1 | −0.23 | Two up days off 14.77; still below every MA |
| RDW | 6.89 | 6.85 | 8.05 | 9.53 | 10.65 | 46.5 | +0.12 | **Reclaimed SMA20** by a hair, on 1.2× volume |
| ASTS | 26.92 | 28.20 | 38.13 | 50.51 | 67.95 | 39.7 | +0.76 | Rejected at 28.1, under SMA20 |
| MRVL | 153.94 | 147.57 | 196.06 | 209.63 | 192.62 | 46.6 | +4.50 | **Closed above SMA20** at the high of the day; 148.6 is now support |
| MU | 739.09 | 705.37 | 832.91 | 891.31 | 789.57 | 50.0 | +12.77 | **Reclaimed SMA20 (705)** with a +11% wide-range bar; 761–775 is next |
| VELO | 3.11 | 3.48 | 5.85 | 8.84 | 12.15 | 37.0 | +0.11 | Bounce from a 52-week low; under SMA20 |
| NBIS | 100.12 | 103.06 | 150.25 | 184.00 | 179.79 | 43.1 | +3.31 | Closed at the high; 103–105 is resistance |
| CRWV | 46.96 | 48.54 | 59.03 | 72.65 | 85.18 | 45.3 | +0.79 | Under SMA20 (48.5) |
| OUST | 29.72 | 30.40 | 32.90 | 35.83 | 33.74 | 47.2 | +0.21 | Rebound held 28.26; under SMA20 |
| COHR | 240.85 | 226.99 | 241.96 | 269.48 | 296.75 | 52.2 | +3.54 | Testing SMA50 (242); a close above opens 254/276 |
| AVAV | 140.06 | 104.58 | 117.88 | 138.33 | 161.51 | 67.6 | +4.10 | **Breakaway gap** on about 12× volume, above SMA50/100; SMA200 at 161.5 |
| FLY | 20.99 | 21.30 | 20.18 | 21.36 | 26.66 | 50.9 | +0.07 | Upper-wick reversal from 22.75; holding SMA50 (20.2) |

**Breakouts and breakdowns on volume [F/E]**
- **AVAV:** a breakout above the 127.7 20-day high and SMA50/100, on about 12× volume.
- **MU:** a reclaim of SMA20 on heavy volume (exact RVOL n/a).
- **BKSY:** up on 1.8× volume, but no level broken yet.
- **No breakdowns today.**

**Levels that changed**
- RKLB support is now 57.9 (SMA50), then 56.7. Resistance 59.5, then 61.4.
- MRVL support 148.6, then 146.4. Resistance 154, then 165.8.
- MU support 705, then 664. Resistance 761–775, then 789.6.
- COHR support 234–235 (today's 1H lows), then 225.3. Resistance 244, then 254.4.
- AVAV support 128.5 (old high), then 121.05 (gap-day low). Resistance 142.3, then 161.5.

---

### 5. Plan for tomorrow (Thu Dec 10) [O unless marked]

| Ticker | Signal | Entry zone | Stop | Targets | Notes |
|---|---|---|---|---|---|
| RKLB | 🟢 POTENTIAL BUY | 56.00–57.50 (retest of SMA50 / 56.7 low) **or** a close >61.50 on 1.3× | 53.80 | 61.40 / 68.20 | From 56.75: +8.2% / +20.2% vs −5.2% → R/R 1.6 / 3.9 |
| BKSY | 🔴 AVOID → watch | Only on a close >18.00 | 15.90 | 19.30 / 21.50 | Volume improving |
| RDW | 🟡 HOLD / MONITOR | Upgrade on a close >7.60 on 1.5× | 6.40 | 8.05 / 8.70 | Now above SMA20 |
| ASTS | 🔴 AVOID | Close >31.50 | — | — | Dec 30 launch [E] |
| MRVL | 🟢 POTENTIAL BUY (pullback) | 147.50–150.00 (SMA20 / 148.6 retest) | 139.00 | 165.50 / 174.50 | From 148.75: +11.3% / +17.3% vs −6.6% → R/R 1.7 / 2.6. Don't chase 154+ into CPI |
| MU | 🟡 HOLD / MONITOR | No new entry before Dec 17 earnings | (holders: 700 close) | 775 / 789 | Buyback support [E]; binary event |
| VELO | 🔴 AVOID | — | — | — | Reassess only on a close >3.50 (SMA20) |
| NBIS | 🔴 AVOID → watch | Close >105 | — | 116.9 | Nasdaq-100 reconstitution Fri [E] |
| CRWV | 🔴 AVOID | — | — | — | Dilution closed; index removal risk Fri [E] |
| OUST | 🟡 POTENTIAL BUY (limit) | 26.80–27.60 on a reversal candle, **or** a close >30.90 | 25.40 (zone) / 29.00 (breakout) | 30.80 / 34.40 | Unchanged |
| **COHR** | 🟢 **HOLD (triggered)** | Add only on a hold of 234–236 | **Raise to 218.50** (below the Dec 7 sweep low) | 255.00 / 276.00 | A close above SMA50 (242) confirms |
| AVAV | 🟠 WAIT FOR RETEST | 128.00–132.00 (old high / gap support) | 120.50 | 150.00 / 161.50 | From 130: +15.4% / +24.2% vs −7.3% → R/R 2.1 / 3.3. Gaps this size often partly fill |
| **FLY** | 🟡 **HOLD (triggered)** | No add | 19.40 | 23.50 / 27.00 | A close <20.18 (SMA50) is an early warning |

**Key events (all times ET)**
- **Thu Dec 10, 8:30 am: November CPI** and weekly jobless claims [F, calendar]. With the 2027 dots now at 4.6%, a hot core print (≥0.3% m/m) would hit long-duration names hardest (NBIS, CRWV, ASTS, RKLB). Waller has floated larger moves [E, from the morning brief].
- **Thu Dec 10:** the Fed blackout ends after today's meeting. **No confirmed Fed-speaker schedule was found** [E].
- **Thu Dec 10:** AVGO's full reaction at the open (read-through for MRVL and COHR). I could not confirm an Oracle report date [E].
- **Fri Dec 11:**
  - Government funding (CR) deadline [E]. It matters for AVAV and RDW.
  - **Nasdaq-100 reconstitution announcement** after the close. Reported CRWV removal risk; NBIS is borderline [E].
- **Thu Dec 17:** MU earnings after the close [F]. **Fri Dec 18:** quad witching.

**Posture [O]:** Selective, with no new chasing into CPI.
- Manage the two live positions: COHR with its stop raised to 218.5, and FLY with its stop at 19.40.
- Leave limit orders only at the RKLB, MRVL and AVAV pullback zones.
- Half-size until SMH reclaims its SMA20 (451.9).

---

*Disclaimer: automated research for information only, not personalised investment advice. Prices are delayed end-of-day and partial after-hours data, not real-time. Verify before trading.*
