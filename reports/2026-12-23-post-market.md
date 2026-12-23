## 🌙 Post-Market Briefing: Wednesday, December 23, 2026

**Data notes (read first)**
- **Today's prices come from Twelve Data (fallback).** Massive refused same-day data on the current plan (`NOT_AUTHORIZED`). Closes are preliminary.
- **Indicators** use Massive daily bars (Sep 2025 → Dec 22) plus today's Twelve Data bar: SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9), ATR(14).
- **⚠️ Same-day volume is unreliable.** RVOL = Twelve Data volume ÷ 20-day Massive average. It is n/a where the feed is clearly partial (QQQ, SMH, RKLB, VELO). Tuesday's early figures were well off once final data arrived (table in section 4).
- **After-hours (AH) prices are early:** last refresh 16:43 ET. AH trading runs to 20:00 ET, and the feed shows no AH volume.
- **SEC filings:** I checked the EDGAR filing index for all 13 names at 16:41 ET. SEC.gov blocked the documents themselves, so contents are cited only where another source carried them.
- **Morning brief checked:** `reports/2026-12-23-market-intelligence.md` (branch `claude/pensive-clarke-t9xzxa`). **Extra candidates: KTOS, PL, COHR.** CRDO and AEHR are no longer tracked.
- **Labels:** **[F]** fact (sourced or computed) · **[E]** estimate or unconfirmed · **[O]** opinion. Educational analysis, not personalized advice.

---

### 🧭 Three takeaways
1. **[F] The market bounced, but space names did not join.** S&P 500 +0.82%, Nasdaq +1.14%, SMH +1.8%. CRWV (+6.6%) and COHR (+5.3%) led the list. ASTS fell 5.2%, BKSY 4.6% and VELO 5.7%.
2. **[F] Two of the morning setups triggered: COHR and PL.** COHR touched its zone only in the first 15 minutes, then closed at 261.82. PL is a weaker, zone-only trigger. BKSY, OUST and ASTS reached their zones without confirming. No stop or target was hit.
3. **[F] The chip bill is still unsigned.** Trump said it would "likely cause a large-scale trade war, and worse" ([StockTitan](https://www.stocktitan.net/articles/stock-market-today-live-december-23-2026)). **[O]** Tomorrow is a thin half-day before a three-day closure, so avoid opening large chip positions into it.

---

### 1. Session recap [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL (prelim.) | AH price | AH time (ET) |
|---|---|---|---|---|---|---|---|---|
| SPY | 734.46 | +0.79% | 734.82 | 726.94 | 95% | 0.88 | 735.44 (+0.1%) | 16:41 |
| QQQ | 677.21 | +1.20% | 677.74 | 666.41 | 95% | n/a | 678.50 (+0.2%) | 16:43 |
| SMH | 451.75 | +1.78% | 453.02 | 437.00 | 92% | n/a | 452.36 (+0.1%) | 16:34 |
| RKLB | 57.40 | +2.06% | 58.39 | 55.88 | 61% | n/a | 57.47 (+0.1%) | 16:40 |
| BKSY | 17.98 | −4.62% | 18.91 | 17.89 | 9% | 1.18 | no AH print | — |
| RDW | 6.29 | −1.41% | 6.52 | 6.19 | 30% | 0.84 | 6.29 (0.0%) | 16:02 |
| ASTS | 28.57 | **−5.16%** | 31.13 | 28.39 | 7% | 0.91 | 28.68 (+0.4%) | 16:33 |
| MRVL | 164.52 | +1.85% | 164.87 | 157.13 | 95% | 0.35 (suspect) | 164.67 (+0.1%) | 16:40 |
| MU | 770.41 | −0.45% | 778.65 | 755.44 | 64% | 1.32 (suspect) | 770.60 (0.0%) | 16:41 |
| VELO | 2.47 | **−5.73%** | 2.76 | 2.46 | 3% | n/a | no AH print | — |
| NBIS | 95.28 | +2.42% | 95.58 | 90.72 | 94% | 0.40 | no AH print | — |
| CRWV | 55.72 | **+6.60%** | 56.26 | 50.88 | 90% | 0.68 | 55.96 (+0.4%) | 16:41 |
| OUST | 28.80 | −2.83% | 29.89 | 28.59 | 16% | 0.63 | no AH print | — |
| KTOS (extra) | 33.89 | −1.63% | 35.00 | 33.71 | 14% | 0.67 | no AH print | — |
| PL (extra) | 12.82 | −1.73% | 13.29 | 12.69 | 21% | 0.72 | 12.82 (0.0%) | 16:02 |
| COHR (extra) | 261.82 | **+5.31%** | 262.00 | 239.45 | 99% | 1.13 | 262.30 (+0.2%) | 16:28 |

**Market context**
- **Indexes [F]:** S&P 500 7,378.44 (+0.82%), Nasdaq 25,028.96 (+1.14%), Dow 50,106.46 (+0.65%) ([CNBC](https://www.cnbc.com/2026/12/22/stock-market-today-live-updates.html)). VIX fell 9.6% to 15.68 ([TheStreet](https://pro.thestreet.com/stock-market-today/2026-12-23)).
- **Inflation [F]:** November core PCE was 3.4% y/y against 3.3% expected, the highest since November 2023. Headline was 3.8% against 3.7% ([Yahoo](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-23-dow-sp-500-nasdaq-090642629.html)). Some trackers had 3.4% as the core consensus.
- **Growth [F]:** Q3 GDP was unrevised at 4.3%. Durable goods fell 1.6%, worse than expected. New home sales were 562,000 against 650,000 expected. Jobless claims were 181,000 (TheStreet).
- **Rates [F]:** the 10-year yield is about 5.02–5.03%. Traders put the odds of a January Fed hike at 85% as of midday ([Motley Fool](https://www.fool.com/coverage/stock-market-today/2026/12/23/stock-market-midday-dec-23-markets-edge-higher-disney-sets-new-52-week-high/?source=iedfolrf0000001)).
- **Chips [F]:** Nvidia rose 4.4% after a New York Times report that SpaceX plans to buy about $250B of its chips (TheStreet, CNBC).

**US–China: two opposing headlines**
- **[F] Positive:** about 10 minutes before the close, the US said the trade truce is extended six months, to July 10, 2027 (TheStreet). It was due to end Jan 10.
- **[E] Negative:** Reuters reports that China is weighing export curbs, possibly a ban, in response to the chip bill. Rare-earth miners rose after hours on it (via CNBC).
- **[E] Bill deadline:** Trump has 10 days, excluding Sundays, from formal receipt ([Yahoo](https://finance.yahoo.com/technology/ai/articles/chip-export-bill-stands-lose-185030128.html)). Reports put that around Jan 1–2, but I could not confirm the receipt date.

---

### 2. This morning's setups vs. the tape [F]

"Triggered" means price traded in the zone and met any confirmation the brief stated. Where the brief stated none, I mark it **zone only**.

| Ticker | Morning setup | What happened | Status |
|---|---|---|---|
| **COHR** | 232–242 with a reversal candle; stop 216; T1 276 / T2 295 | Low 239.45 in the first 15 minutes, which closed at 250.40. The first 4H candle was a bullish reversal | **TRIGGERED**, but by confirmation price was well above the zone |
| **PL** | 12.30–12.80 retest; stop 11.40; T1 14.20 / T2 16 | Low 12.69, closed 12.82, just above the 50-DMA (12.69) | **TRIGGERED, zone only** |
| **BKSY** | (a) close >20.25 on >1.5×, or (b) 17.60–18.40 holding the 50-DMA; stop 16.40 | Low 17.89, closed 17.98, **below** the 50-DMA (18.35) | **Not triggered.** In zone, confirmation failed |
| **OUST** | 28–29 holding the 20-DMA, or close >30.50 on volume; stop 26.40 | Low 28.59, closed 28.80, **below** the 20-DMA (29.26) | **Not triggered.** In zone, confirmation failed |
| **ASTS** | 26.80–28.50 with a 4H higher low; stop 24.80 | Low 28.39. The second 4H candle made a lower low. Closed 28.57 | **Not triggered.** Touched the top of the zone, no reversal |
| **CRWV** | 47.50–49.50 retest; stop 44.40; T1 57.90 | Low 50.88, then rallied to 56.26 | **Not triggered.** It left without the retest |
| **RKLB** | 52.50–55.50; stop 49.80 | Low 55.88, closed 57.40 | **Not triggered.** Missed by 0.38 |
| **KTOS** | 32.20–33.20, or close >35.35 on volume; stop 30.20 | Range 33.71–35.00 | **Not triggered** |
| **MRVL** | 143–153, only after the bill outcome; stop 136 | Low 157.13, bill undecided | **Not triggered** |
| **MU** | 660–700 (alternative: hold of 742–748); stop 625 | Low 755.44 | **Not triggered** |
| **NBIS** | 83–87, then a close above the 20-DMA; stop 78.50 | Low 90.72 | **Not triggered** |
| **RDW** | 5.50–5.90 with a daily reversal; stop 5.20 | Low 6.19 | **Not triggered** |
| **VELO** | No trade | Closed 2.47, near the 2.35 low | **No setup** |

**Stops hit: none. Targets hit: none. Price invalidations: none.**

**If you acted on last night's plan instead** (its zones were different):
- **CRWV 50–52:** filled at the open and closed at 55.72. T1 is 58, the stop is 46.5.
- **MRVL 157.5–162:** filled, closed 164.52. **MU 755–775:** held a higher low (755.44) but did not retake 783.
- **OUST 28.8–29.6, BKSY 18.2–18.6, PL 12.7–13.1:** all filled and still open. OUST closed at the bottom of its zone, and BKSY closed below its zone. No stops were hit.

---

### 3. Earnings, filings and news

**Earnings:** none from the watchlist today.

| Ticker | Item |
|---|---|
| **CRWV** | **[F]** Altimeter's Brad Gerstner said on TV that his firm is long again and called the shares "too cheap to ignore." The same report cites a $4.3B financing at about 7.6%, and says Tuesday's Form 144 was a routine pre-planned sale ([Investing.com](https://investing.com/news/stock-market-news/why-is-coreweave-stock-rallying-today-93CH-5102821)). **[F]** On Dec 21 it announced a $6.1B, 140 MW data center in Mississippi ([CoreWeave](https://www.coreweave.com/ai-data-center-development/ellisville-mississippi)). **Risk:** a program to sell up to 35M new shares, and debt of about 8.9× equity ([24/7 Wall St](https://247wallst.com/investing/2026/12/23/coreweave-has-jumped-35-in-a-week-and-is-climbing-7-today-what-will-it-take-to-get-crwv-stock-back-to-70/)). |
| **RKLB** | **[F]** Launched the LOXSAT refueling-technology mission for Eta Space and NASA on its own Photon spacecraft. The payload mission is planned to last nine months ([Rocket Lab](https://www.globenewswire.com/news-release/2026/12/23/3426569/0/en/mission-success-rocket-lab-delivers-loxsat-launch-and-spacecraft-mission-for-eta-space-nasa.html)). |
| **BKSY** | **[F]** Three Form 4s (insider transactions) were filed Tuesday evening, contents not read. **[E]** They may relate to officer Brian O'Toole's Dec 21 notice to sell 60,000 shares (about $1.16M) under a pre-set plan ([Kalkine](https://kalkine.com/news/announcements/blacksky-officer-otoole-plans-to-sell-60000-shares-in-december-2026)). I found no news that explains today's drop. |
| **KTOS** | **[F]** Tuesday evening's 8-K and 424B3, not in the morning brief, register only **59,054 shares** for resale from a past acquisition holdback. This is immaterial and not a new cash raise ([Kalkine](https://kalkine.com/news/announcements/kratos-registers-59054-shares-for-resale-via-s-3-supplement)). |
| **MU** | **[F]** Filed extra proxy material (DEFA14A) this morning, and a Schedule 13G (large passive holder) was posted at 16:01 ET. Contents not read. |
| **MRVL** | **[F]** The Lumentum merger registration was declared effective (EDGAR index). No new company news. |
| **COHR** | No company-specific cause found. It rebounded with AI hardware stocks after Tuesday's 12.6% drop. |
| **ASTS** | No material news. I found no new information on a launch date or a definitive carrier agreement. |
| **RDW, VELO, NBIS, OUST, PL** | No material news. No filings dated today. |

**No 8-K, Form 4, S-3 or ATM filing dated Dec 23 appeared for any of the 13 names** as of 16:41 ET.

---

### 4. Technical update [F computed; "Read" is O]

✅ = close above the average, ❌ = below.

| Ticker | Close | 20 | 50 | 100 | 200 | RSI | MACD hist (prev) | ATR % | Read |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 734.46 | 721.27 ✅ | 739.20 ❌ | 753.90 ❌ | 736.72 ❌ | 54.3 | +3.76 (3.05) | 1.7 | Just under the 736.7–739.2 lid |
| QQQ | 677.21 | 654.68 ✅ | 673.80 ✅ | 700.18 ❌ | 688.19 ❌ | 55.5 | +5.68 (5.40) | 2.4 | **Retook the 50-DMA** |
| SMH | 451.75 | 441.20 ✅ | 479.32 ❌ | 529.71 ❌ | 529.09 ❌ | 49.4 | +6.27 (6.71) | 5.1 | Held the 20-DMA |
| RKLB | 57.40 | 56.32 ✅ | 55.29 ✅ | 62.86 ❌ | 76.02 ❌ | 51.3 | +0.30 (0.40) | 7.6 | Held the 20/50-DMA cluster |
| BKSY | 17.98 | 17.02 ✅ | 18.35 ❌ | 21.16 ❌ | 26.43 ❌ | 50.8 | +0.40 (0.43) | 8.5 | **Lost the 50-DMA** |
| RDW | 6.29 | 6.55 ❌ | 7.30 ❌ | 9.28 ❌ | 10.51 ❌ | 44.6 | +0.06 (0.07) | 8.7 | Drifting lower |
| ASTS | 28.57 | 27.22 ✅ | 32.15 ❌ | 47.26 ❌ | 64.80 ❌ | 49.2 | +1.06 (1.15) | 10.7 | Two weak closes after the news spike |
| MRVL | 164.52 | 154.37 ✅ | 173.47 ❌ | 206.51 ❌ | 196.49 ❌ | 51.7 | +3.99 (4.65) | 7.3 | Double low near 157; at Tuesday's high |
| MU | 770.41 | 736.10 ✅ | 779.31 ❌ | 880.64 ❌ | 808.33 ❌ | 51.0 | +11.68 (15.13) | 7.6 | Capped just below the 50-DMA |
| VELO | 2.47 | 2.99 ❌ | 4.50 ❌ | 8.10 ❌ | 11.70 ❌ | 33.5 | +0.10 (0.11) | 16.9 | Downtrend |
| NBIS | 95.28 | 95.63 ❌ | 123.17 ❌ | 173.93 ❌ | 179.69 ❌ | 44.9 | +3.00 (3.24) | 11.1 | Stopped just under the 20-DMA |
| CRWV | 55.72 | 48.00 ✅ | 51.59 ✅ | 70.02 ❌ | 83.58 ❌ | 56.9 | +1.75 (1.64) | 9.2 | **50-DMA held as support**; best momentum here |
| OUST | 28.80 | 29.26 ❌ | 30.37 ❌ | 34.95 ❌ | 34.11 ❌ | 47.8 | +0.27 (0.31) | 8.6 | **Lost the 20-DMA**; 28.46 low held |
| KTOS | 33.89 | 31.98 ✅ | 34.66 ❌ | 42.54 ❌ | 51.86 ❌ | 53.4 | +0.61 (0.67) | 4.9 | Rejected at the 50-DMA again |
| PL | 12.82 | 11.98 ✅ | 12.69 ✅ | 16.00 ❌ | 24.42 ❌ | 52.7 | +0.28 (0.32) | 7.5 | Sitting on the 50-DMA |
| COHR | 261.82 | 252.33 ✅ | 231.75 ✅ | 268.19 ❌ | 296.74 ❌ | 53.5 | +1.60 (2.72) | 8.9 | **Retook the 20-DMA**; 100-DMA is next |

**Breakouts on volume:** none. **Breakdowns:** BKSY lost its 50-DMA on about 1.2× volume (prelim.). No major swing low broke.

**Tuesday's volume, now final (corrects last night's table)**

| Ticker | Reported RVOL | Final RVOL |
|---|---|---|
| SPY | 1.97 | 0.73 |
| MU | 1.17 | 0.71 |
| RDW | 1.49 | 0.93 |
| MRVL | 1.23 | 0.90 |
| BKSY | 0.68 | 0.85 |
| COHR | not tracked | **1.61** |

**[O]** Tuesday's selloff was mostly light-volume. COHR was the exception, which argues for caution despite today's bounce.

**Levels that changed**
- **CRWV:** support rises to 50.9–51.6. Resistance is 58.0.
- **COHR:** 239.45 is new support. Resistance is 268 (100-DMA), then 276.
- **MRVL:** 157.1–157.5 is a two-day floor. Resistance is 165–170, then 173.5.
- **MU:** resistance is 779–783, then 808. Support is 755, then 748.
- **BKSY:** 18.35–18.40 turns into resistance. Support is about 17.0.
- **OUST:** 29.3 turns into resistance. Support is 28.46.
- **ASTS:** resistance is 31.1. The next support is 27.2 (20-DMA).

---

### 5. Plan for Thursday, December 24 [O]

**Half-day: stocks close at 13:00 ET. Markets are closed Friday, so the next full session is Monday, Dec 28.** R/R is measured from the middle of the zone, or from the trigger price. Confirmations should be on a closing basis.

| Ticker | Signal | Entry zone / trigger | Stop | T1 / T2 | R/R | Note |
|---|---|---|---|---|---|---|
| **CRWV** | **WAIT FOR RETEST / HOLD if filled** | 50.5–52.5 | 47.4 | 58 / 64 | 1.6 / 3.0 | Up about 35% in a week, so don't chase at 55.7. Alternative: a close >58 on volume |
| **COHR** | **HOLD if filled / WAIT FOR RETEST** | 247–253 | 238 | 276 / 295 | 2.2 / 3.8 | If filled at 239–242, consider lifting the stop to 238. High chip-bill risk |
| **RKLB** | **POTENTIAL BUY** | 52.5–55.5 after a bullish 4H reversal | 49.8 | 61.4 / 65.2 | 1.8 / 2.7 | Best relative strength among the space names today |
| **KTOS** | **POTENTIAL BUY** | 32.2–33.2, or a close >35.35 on volume | 30.2 | 37.8 / 41.7 | 2.0 / 3.6 | No direct chip-bill exposure. R/R is for the dip |
| **PL** | **HOLD if filled** | 12.5–12.8 while the 50-DMA (12.69) holds | 11.4 | 14.2 / 16.0 | 1.2 / 2.7 | T1 payoff is thin, so no rush to add |
| **ASTS** | **WAIT** | 26.8–28.5, then a 4H higher low and a move above ~29.1 | 24.8 | 33 / 35.5 | 1.9 / 2.8 | Closed at the lows; let it stabilize |
| **MU** | **MONITOR** | Close >783–785, or a dip to 660–700 | 744 / 625 | 877 / 950 (breakout); 806 / 877 (dip) | 2.2 / 4.0; 2.3 / 3.6 | The 200-DMA at 808 is the breakout's first hurdle |
| **MRVL** | **HOLD if filled; no new entry before the bill decision** | 157–160 | 151 | 173 / 195 | 1.9 / 4.9 | The most China-exposed name on the list |
| **OUST** | **HOLD if filled; no adds** | 28–29 after a close back above 29.3 | 26.4 | 31.6 / 34.7 | 1.5 / 3.0 | Downgraded: it lost the 20-DMA |
| **BKSY** | **WAIT** (downgraded) | 16.9–17.5, or a close >18.4 | 15.8 | 20.0 / 22.5 | 2.0 / 3.8 | R/R is for the dip |
| **NBIS** | **MONITOR** | 83–87, or a close >96 to reassess | 78.5 | 100 / 107 | 2.3 / 3.4 | R/R is for the dip |
| **RDW** | **MONITOR** | 5.5–5.9 with a daily reversal | 5.2 | 7.2 / 7.55 | 3.0 / 3.7 | A close <5.39 cancels the base |
| **VELO** | **AVOID** | — | — | — | — | Below 2.35 there is no chart support |

**Best two ideas:** CRWV on a pullback to 50.5–52.5, and KTOS at 32.2–33.2 or above 35.35. Neither is at its entry price now.

**Correlation warning:** CRWV, COHR, MU, MRVL and NBIS are largely one AI-hardware trade. Cap the combined size, because one bill headline can gap all of them over the long weekend.

**Key events Thursday (ET)**
- **09:30–13:00:** shortened stock session.
- **Data:** I found no confirmed major release. Jobless claims came out **today**, not Thursday as last night's report said. Some calendars still list them for Thursday ([The Optimist](https://theoptimist.news/stock-market-christmas-eve/)).
- **Fed speakers:** none on the Fed Board calendar through Dec 31. Federal offices are closed Thursday ([Federal Reserve](https://www.federalreserve.gov/newsevents/2026-december.htm)). It does not cover regional Fed presidents.
- **Earnings:** none from the watchlist.
- **Any time:** a signature or veto on the chip bill, or Chinese export curbs.
- **Next week:** Fed minutes on Wednesday, Dec 30 at 14:00.

**Market posture [O]: cautious, half-size or less.**
- **Better:** SPY closing above 736.7–739.2 with QQQ holding 673.8.
- **Worse:** SMH below 437 (this week's low) or SPY below 724.5 (Tuesday's low).

---
*Sources: Twelve Data; Massive (daily aggregates, news); SEC EDGAR filing index; and the outlets linked above. Recheck prices against live quotes before trading. Not investment advice.*
