## 🌙 Post-Market Briefing: Saturday, December 19, 2026 (weekend edition)

**Data notes (read first)**
- **US markets were closed today (Saturday).** No session took place, so this edition does three things:
  - finalizes **Friday Dec 18** with Massive end-of-day data, which last night's report (`2026-12-18-post-market.md`) couldn't get;
  - checks for weekend news and filings;
  - sets the plan for **Monday Dec 21**.
- **Prices:** Massive `/v1/open-close` and daily aggregates for Dec 18, plus 1-minute bars for the after-hours (AH) prints. The latest daily bar is Dec 18; there is no Dec 19 bar, which confirms no session. Massive worked this time, so I didn't need Twelve Data.
- **Indicators:** SMA 20/50/100/200, RSI(14, Wilder), MACD(12,26,9), ATR(14) and RVOL (vs the prior 20-day average volume), computed from Massive daily bars since Sep 2025.
- **News:** Massive `/v2/reference/news` since Dec 18 21:00 UTC, plus SEC EDGAR submissions for all 13 issuers (filings accepted since Dec 18 16:00 ET).
- **Retrieved:** 2026-12-19, 21:32–22:00 UTC.
- **Morning brief checked:** `reports/2026-12-19-market-intelligence.md` (branch `claude/pensive-clarke-y2mix3`, weekend edition). **The current extra candidates are KTOS, COHR and CRDO.** KRMN, an extra on Dec 18, is tracked once more below because it triggered Friday.
- **Labels:** **[F]** fact (sourced, or computed from the data) · **[E]** estimate / unconfirmed · **[O]** opinion. This is educational analysis, not personalized advice.

---

### 🧭 Three takeaways
1. **[F] Final EOD volume confirms Friday's moves.** Last night's report had no volume data; Massive EOD bars now provide it.
   - **MU's hammer on the 50/200-DMA cluster came on 1.71× RVOL** (70.3M shares).
   - **BKSY's +15% reclaim of the 50-DMA came on 1.75×.**
   - RKLB 1.53×, RDW 1.70×, KTOS 1.78×, KRMN 1.39×, ASTS 1.19×.
   - The weak spots are **NBIS (0.68×)** and **CRDO (0.89×)**: their bounces came on light volume.
2. **[F] No material news or filings over the weekend.**
   - The only filings after Friday's close: four **CRWV Form 4s from Magnetar** (call options **expired worthless** Dec 18; no share sales) ([Form 4](https://www.sec.gov/Archives/edgar/data/1769628/000110465926139254/tm2632242-1_4seq1.xml)).
   - Weekend MU coverage is commentary only.
3. **[O] Monday plan:** MU is the main long setup (hold **792–805**, buy zone 765–795, stop 764/725). KTOS adds on a close above **34.2**.
   - Don't chase the space names or CRWV. Its Nasdaq-100 deletion takes effect at Monday's open.
   - Macro risk comes **Wednesday: Nov PCE and Q3 GDP** [E], in a holiday-shortened week.

---

### 1. Session recap: no session Dec 19. Final figures for Fri Dec 18 [F]

| Ticker | Close | % chg | High | Low | RVOL (20d) | Last AH print | AH time (ET, Fri) |
|---|---|---|---|---|---|---|---|
| SPY | 727.39 | +1.15% | 728.45 | 714.69 | 1.72 | 728.41 (+0.14%) | 19:59 |
| QQQ | 677.90 | +1.57% | 678.00 | 663.33 | 1.15 | 679.26 (+0.20%) | 19:59 |
| SMH | 470.61 | +0.50% | 471.09 | 453.92 | 0.87 | 470.96 (+0.07%) | 19:57 |
| RKLB | 59.93 | +5.60% | 60.18 | 55.19 | 1.53 | 60.00 (+0.12%) | 19:59 |
| BKSY | 18.51 | **+15.26%** | 18.55 | 15.59 | 1.75 | 18.20 (−1.67%) | 19:42 |
| RDW | 6.66 | +9.00% | 6.66 | 5.93 | 1.70 | 6.62 (−0.57%) | 19:57 |
| ASTS | 28.12 | +8.32% | 28.14 | 25.21 | 1.19 | 28.10 (−0.07%) | 19:58 |
| MRVL | 175.20 | −0.84% | 176.91 | 169.47 | 1.23 | 175.55 (+0.20%) | 19:59 |
| MU | 806.37 | **−6.22%** | 812.74 | 764.38 | 1.71 | 804.30 (−0.26%) | 19:59 |
| VELO | 2.72 | +0.37% | 2.94 | 2.52 | 2.17 | 2.73 (+0.37%) | 19:56 |
| NBIS | 106.17 | +3.74% | 106.78 | 100.16 | **0.68** | 106.88 (+0.67%) | 19:59 |
| CRWV | 55.51 | +7.56% | 55.84 | 50.40 | 1.62 | **56.45 (+1.69%)** | 19:59 |
| OUST | 30.15 | +3.97% | 30.22 | 27.70 | 1.26 | 30.33 (+0.60%) | 19:55 |
| KTOS | 33.49 | +2.76% | 33.54 | 32.11 | 1.78 | 33.62 (+0.40%) | 19:59 |
| COHR | 293.34 | +2.08% | 295.19 | 279.50 | 0.98 | 294.30 (+0.33%) | 19:59 |
| CRDO | 102.41 | −4.41% | 105.70 | 98.33 | 0.89 | 103.45 (+1.02%) | 19:59 |
| KRMN | 38.44 | +7.1% | 38.47 | 35.51 | 1.39 | — | — |

**Corrections to last night's preliminary Twelve Data figures** [F]
- MU closed at 806.37 (reported 806.55) and RKLB at 59.93 (59.95). Other differences are ≤$0.10.
- The CRWV RVOL estimate of ~0.89× was wrong. The full-day volume of 95.9M (with the index closing cross) gives **1.62×**.

---

### 2. Morning setups (Dec 19 brief) vs. the tape

The Dec 19 brief was written from Friday's close, and **no session has happened since.** **Every setup in it is "Not triggered (market closed)".** None was invalidated: AH and overnight prints all stayed inside Friday's ranges.

**Friday's triggers (from the Dec 18 report), re-checked against EOD volume:**

| Ticker | Dec 18 status | Volume check | Updated status |
|---|---|---|---|
| ASTS | Triggered (close >27.5), volume unverified | 1.19× | **Triggered.** Volume adequate but not strong |
| KRMN | Triggered (close >37.3), volume unverified | 1.39× | **Triggered.** Volume below the usual 1.5× bar [O: treat as a half-size position] |
| KTOS | Triggered (zone filled) | 1.78× | **Triggered.** Accumulation volume |
| CRDO | Triggered (zone filled) | 0.89× | **Triggered.** Weak volume on the bounce |
| MU | Triggered late, with qualifications | 1.71× | **Triggered.** Defended on heavy volume |
| OUST | Triggered (monitor-grade) | 1.26× | Triggered |
| Others | Not triggered | — | Unchanged |

**Stops hit: none. Invalidated: none.**

---

### 3. Earnings, filings and material news (Fri Dec 18 16:00 ET → Sat Dec 19)

| Ticker | Item | Type | Source |
|---|---|---|---|
| CRWV | Four Form 4s from **Magnetar Financial** (10% holder), filed ~19:46–19:49 ET Fri: call options **expired unexercised and worthless Dec 18**, because CRWV was below the strike. No open-market sales | [F] Form 4 | [Form 4 #1](https://www.sec.gov/Archives/edgar/data/1769628/000110465926139254/tm2632242-1_4seq1.xml) |
| MU | Weekend commentary only, including [Motley Fool Q1 takeaways](https://www.fool.com/earnings/takeaways/2026/12/19/micron-3-key-takeaways-for-long-term-investors/?source=iedfolrf0000001). No new filings. (The Dec 17 S-3ASR shelf was covered in the Dec 18 report) | — | Massive news |
| MRVL | Commentary only ([Motley Fool, "stocks to double up on for 2027"](https://www.fool.com/investing/2026/12/19/the-top-stocks-to-double-up-on-for-2027-amd-mrvl/?source=iedfolrf0000001)) | — | Massive news |
| BKSY, CRDO, MRVL | The 424B7 (resale prospectus update), the Form 4 and the Form 144 were filed Friday ~16:00–16:30 ET and **already covered in the Dec 18 report** | [F] | Dec 18 report |
| RKLB, RDW, ASTS, VELO, NBIS, OUST, KTOS, COHR | **No material news** | — | EDGAR / Massive news checked |

*No earnings releases. EDGAR does not process filings on weekends.*

---

### 4. Technical update (Fri Dec 18 final close) [F computed]

| Ticker | Close | 20 | 50 | 100 | 200 | RSI | MACD hist | ATR % | Read |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 727.39 | 718.09 ✅ | 742.00 ❌ | 754.42 ❌ | 735.88 ❌ | 51.5 | +0.96 ↑ | 1.9 | 735.9 (200-DMA) is the next test |
| QQQ | 677.90 | 648.34 ✅ | 678.13 ❌ (−0.23) | 700.65 ❌ | 687.14 ❌ | 56.2 | +4.26 ↑ | 2.6 | AH 679.26 was above the 50-DMA |
| SMH | 470.61 | 437.47 ✅ | 487.74 ❌ | 532.34 ❌ | 528.14 ❌ | 53.8 | +7.04 ↑ | 5.1 | Light volume (0.87×) |
| RKLB | 59.93 | 54.63 ✅ | 55.76 ✅ | 63.11 ❌ | 76.20 ❌ | 55.9 | +0.45 ↑ | 7.3 | Into 60.7–61.4 resistance on 1.53× volume |
| BKSY | 18.51 | 16.71 ✅ | 18.43 ✅ | 21.29 ❌ | 26.51 ❌ | 54.1 | +0.15 ↑ | 8.5 | **Reclaim of the 50-DMA confirmed on volume** (1.75×). AH faded to 18.20 |
| RDW | 6.66 | 6.47 ✅ | 7.47 ❌ | 9.35 ❌ | 10.55 ❌ | 48.3 | +0.03 ↑ | 8.6 | Closed on its high, 1.70× |
| ASTS | 28.12 | 26.27 ✅ | 33.31 ❌ | 48.15 ❌ | 65.68 ❌ | 48.8 | +0.59 ↑ | 9.7 | 31.4 next |
| MRVL | 175.20 | 149.25 ✅ | 179.65 ❌ | 207.15 ❌ | 195.36 ❌ | 57.8 | +5.58 ↑ | 7.1 | Inside day under the 50-DMA |
| MU | 806.37 | 715.48 ✅ | 791.85 ✅ | 882.47 ❌ | 802.42 ✅ | 54.7 | +21.3 (rolling) | 8.0 | **Hammer on 1.71× volume** at the 50/200 cluster |
| VELO | 2.72 | 3.07 ❌ | 4.83 ❌ | 8.34 ❌ | 11.85 ❌ | 36.4 | +0.10 | 15.4 | 2.17× volume, no follow-through |
| NBIS | 106.17 | 94.57 ✅ | 130.18 ❌ | 176.97 ❌ | 179.66 ❌ | 49.7 | +3.77 ↑ | 10.8 | **Rally on 0.68× volume.** Fading volume into 105–117 supply |
| CRWV | 55.51 | 46.38 ✅ | 53.14 ✅ | 70.70 ❌ | 83.88 ❌ | 57.5 | +1.43 ↑ | 9.4 | 50-DMA reclaim on 1.62×. AH 56.45, near 56.93 resistance |
| OUST | 30.15 | 28.64 ✅ | 30.83 ❌ | 35.23 ❌ | 33.98 ❌ | 51.2 | +0.10 ↑ | 8.8 | 30.8 (50-DMA) next |
| KTOS | 33.49 | 31.00 ✅ | 35.09 ❌ | 42.93 ❌ | 52.69 ❌ | 52.9 | +0.58 ↑ | 5.2 | Pressing 34.15 on 1.78× volume |
| COHR | 293.34 | 242.55 ✅ | 233.66 ✅ | 268.24 ✅ | 296.51 ❌ | 65.0 | +5.67 ↑ | 7.7 | Testing the 200-DMA (296.5) |
| CRDO | 102.41 | 102.14 ✅ (barely) | 133.04 ❌ | 171.30 ❌ | 179.38 ❌ | 45.8 | +2.35 ↑ | 10.8 | Holding the 20-DMA on light volume |

**Breakouts/breakdowns:** no new ones (no session). Friday's **BKSY** 50-DMA reclaim and **KRMN** range breakout are now volume-checked (1.75× and 1.39×). **No breakdowns.**

**Levels that changed:** none versus the Dec 18 report. The MU pivot is still 792–805, with support at 764.

---

### 5. Plan for Monday Dec 21 [O unless marked]

**Key events**
- **Mon Dec 21:** Nasdaq-100 reconstitution takes effect (CRWV out, Anthropic and others in) [F]. No major US data scheduled [E].
- **Wed Dec 23:** Nov PCE + Q3 GDP (third estimate) [E: dates from a single calendar source; verify].
- **Thu Dec 24:** early close (13:00 ET) [E: verify on the NYSE calendar]. **Fri Dec 25:** closed.
- **Fed:** Williams (NY Fed) leaned hawkish Friday. No Fed speakers confirmed for Monday [E].
- **ASTS:** company target for initial US carrier coverage **by Dec 31** [F: company guidance]. The BlueBird launch is reported for ~Dec 30 [E].
- **Earnings:** none on the watchlist this week [E].

| Ticker | Signal | Entry zone / trigger | Stop | Targets | Note |
|---|---|---|---|---|---|
| **MU** | **POTENTIAL BUY / HOLD if in** | Hold **792–805** on a 1H higher low. Better entry 765–795 if 764 holds | 764 close (tight) / 725 | 877 / 950–990 | Hammer on 1.71× volume. Holders should watch the S-3ASR shelf |
| **KTOS** | **BUY (triggered) / HOLD** | Add on a close above **34.2** on >1.5× volume | 29.9–30.9 | 38 / 43–44 | Best risk/reward (ATR 5%) |
| **KRMN** | HOLD (half size) | Retest of 37.0–37.5 | 35.0 | 39.7 / 47.5 | Breakout volume only 1.39× |
| **CRDO** | HOLD (triggered) | No add unless a 4H higher low forms above 100 | 86 (closing basis 95) | 127.5–131 / 148–150 | Weak bounce volume (0.89×) |
| **RKLB** | WAIT | Pullback **55.5–57.5**, or close >61.5 on >1.5× volume, then a retest | 52.5–53.5 | 61.4–66 / 68–72 | At resistance |
| **COHR** | WAIT FOR RETEST | 276–285 | 255 | 341.8 / 380 | Don't buy into the 200-DMA (296.5) |
| MRVL | WAIT FOR RETEST | 162–168 | 148–152 | 180–195 / 210 | Inside day below the 50-DMA (179.7) |
| ASTS | HOLD / MONITOR (spec, triggered) | Hold above 27.5. Re-entry 25.5–26.5 | 23.4 / 22.8 | 31.4 / 33.3 | Binary event: the Dec 31 coverage target |
| BKSY | WATCH → starter on a pullback | 17.0–18.0 if 18.4 holds early Monday | 15.0–16.5 | 19.15 / 21.6–23.7 | AH faded −1.7%; insiders sold Dec 10 |
| CRWV | WAIT | Retest of 51–53.5 after the index supply clears | 46–47.5 | 56.9–62 / 64 | AH +1.7%; ~31% short interest [E]; squeeze risk both ways |
| NBIS | WAIT | 92–100 | 82–89 | 117 / 130 | 0.68× volume: distrust the bounce |
| OUST | HOLD / MONITOR | Close above 30.8 to add | 27.5 | 34.7 | CES Jan 5–8 [E] |
| RDW | AVOID / HIGH RISK | Range buy only at 5.6–6.0 | 5.25 | 7.16 / 7.56 | ATM overhang |
| VELO | AVOID / HIGH RISK | — | — | — | Below all SMAs |

**Market posture [O]:** selective "risk on", sized at half.
- SPY must clear **735.9** (200-DMA) and QQQ must close above **678.1** (50-DMA) to confirm the turn. Friday's AH prints (728.41 / 679.26) lean constructive.
- Expect a thin holiday tape. Use limit orders at support and avoid Monday-open chasing, especially in the space names after a +6–15% day and in CRWV after the index exit.

---
*Sources: Massive (`/v1/open-close`, daily and 1-minute aggregates, `/v2/reference/news`); SEC EDGAR (submissions API, Form 4 XML); Motley Fool (linked). Prior context: `reports/2026-12-18-post-market.md`, `reports/2026-12-19-market-intelligence.md`. Not investment advice. Targets and stops are technical reference levels.*
