## 🌙 Post-Market Briefing: Sunday, December 13, 2026 (weekend edition, no US session)

**Data notes (read first)**
- **US markets were closed today (Sunday).** Massive `/v1/marketstatus/now` returned `"market":"closed"` at 16:32 ET. The latest session is still **Fri Dec 11**. No new session to recap; no setup could trigger, stop out or hit a target today.
- This edition **re-verifies Friday's data** (all 16 symbols re-pulled from Massive daily aggregates; every close, high/low, RVOL and indicator matches Saturday's note), checks **filings and news from Sat Dec 12 ~17:00 ET → Sun Dec 13 ~17:00 ET**, and sets the plan for **Mon Dec 14**.
- **Sources:** Massive daily aggregates (adjusted, Sep 2025 → Dec 11), `/v1/open-close/{t}/2026-12-11`, Dec 11 1-minute bars (last after-hours print), `/v2/reference/news` (137 articles since Dec 12 21:00 UTC), SEC EDGAR submissions API (13 names, filings since Dec 11), web search. Twelve Data was not needed.
- **Retrieved:** 2026-12-13, 21:32–22:00 UTC (23:32–00:00 Bucharest).
- **Morning brief checked:** `reports/2026-12-13-market-intelligence.md` (branch `claude/pensive-clarke-82h39p`, not on this branch). **Today's extra candidates changed to KTOS, PL (Planet Labs) and ALAB (Astera Labs)**; CRDO and TER are dropped from the extras.
- **Labels:** **[F]** fact (sourced or computed from data) · **[E]** estimate / unconfirmed · **[O]** opinion. Educational analysis, not personalised advice.
- **Correction to Saturday's note:** it said BKSY was the only watchlist company to file after Friday's close. **CRWV also filed a Form 144** on Dec 11 (details in §3). It is a non-discretionary sell-to-cover and does not change the plan.

---

### 🧭 Three takeaways
1. **[F] Another quiet weekend: no 8-K, S-3/424B, 10-Q or earnings release from any of the 13 names.** The only new item found is a **CRWV CFO Form 144** (64,857 shares, ~$2.74M, mandatory sell-to-cover for RSU tax withholding, filed Dec 11) ([EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1769628&type=144)). Weekend headlines were opinion pieces only. The "FCC approves 1 million SpaceX AI satellites" story circulating for RKLB/ASTS is **a Nov 25 decision, not new news** ([Via Satellite](https://satellitetoday.com/connectivity/2026/11/25/fcc-approves-spacexs-1-million-satellite-orbital-data-center-constellation)).
2. **[O] Monday is the first test of CRWV after its Nasdaq-100 deletion (effective Dec 21).** Friday's AH print of 41.28 likely predates the announcement. Expect pressure into the **Dec 18** rebalance close; 37.40 (52-week low) is the magnet. AVOID.
3. **[O] The week hinges on MU (Thu Dec 17 after the close). No watchlist name is inside an entry zone at Friday's close.** Closest: **KTOS** 32.41 (zone 30.5–32.0), **MRVL** 148.86 (zone 142–147), **RKLB** 55.84 (zone 53–55), **PL** 11.85 (zone 11.2–11.8). Use buy limits inside zones only; regime stays DEFENSIVE / SELECTIVE (SPY below all four MAs).

---

### 1. Session recap: no session today. Reference is Fri Dec 11 official close + after-hours [F]

| Ticker | Close | % chg | High | Low | Close in range | RVOL | Last AH print | Time (ET) | vs close |
|---|---|---|---|---|---|---|---|---|---|
| SPY | 705.29 | +0.25% | 711.43 | 701.79 | 37% | 1.04 | 708.11 | 19:59 | +0.40% |
| QQQ | 640.57 | +1.26% | 645.28 | 631.68 | 66% | 1.00 | 642.46 | 19:59 | +0.30% |
| SMH | 427.03 | +3.27% | 430.00 | 413.06 | 82% | 1.05 | 428.97 | 19:59 | +0.45% |
| RKLB | 55.84 | −1.46% | 57.30 | 54.04 | 55% | 0.79 | 56.22 | 19:59 | +0.68% |
| BKSY | 16.50 | −0.24% | 16.59 | 14.93 | 95% | **1.90** | 16.99 | 19:50 | +2.97% |
| RDW | 6.69 | −1.18% | 6.87 | 6.51 | 50% | 1.09 | 6.71 | 19:59 | +0.29% |
| ASTS | 23.91 | −4.09% | 24.81 | 23.58 | 27% | 0.66 | 24.02 | 19:58 | +0.46% |
| MRVL | 148.86 | +2.54% | 150.98 | 142.34 | 75% | 0.65 | 149.80 | 19:59 | +0.63% |
| MU | 756.75 | +6.62% | 764.42 | 719.56 | 83% | 1.17 | 765.10 | 19:59 | +1.10% |
| VELO | 2.88 | −0.35% | 2.97 | 2.74 | 62% | 0.90 | 2.98 | 19:34 | +3.47% |
| NBIS | 84.29 | −6.58% | 91.50 | 82.78 | 17% | 0.76 | 85.14 | 19:59 | +1.01% |
| CRWV | 40.75 | −7.24% | 44.64 | 40.62 | 3% | 0.87 | 41.28 | 19:59 | +1.30% |
| OUST | 27.84 | +0.58% | 28.15 | 26.00 | 86% | 0.94 | 28.10 | 19:59 | +0.93% |
| KTOS | 32.41 | −1.58% | 33.37 | 32.25 | 14% | 0.83 | 32.67 | 19:59 | +0.80% |
| **PL** (new extra) | 11.85 | −4.13% | 11.90 | 10.46 | 97% | **4.26** | 11.88 | 19:59 | +0.25% |
| **ALAB** (new extra) | 187.07 | +4.22% | 188.19 | 174.36 | 92% | 0.72 | 188.00 | 19:59 | +0.50% |

*RVOL = Friday volume ÷ prior 20-session average. AH = last 1-minute bar close 16:00–20:00 ET, matching Massive's `afterHours` field. PL's −4.1% is vs. Thursday's close; it opened at 11.05 after a post-earnings gap down and rallied to close near the high.*

---

### 2. Morning setups (from `2026-12-13-market-intelligence.md`) [F]

**No US session today, so every setup is NOT TRIGGERED. None is invalidated.** All carry over to Monday (§5).

| Ticker | Morning setup | Status |
|---|---|---|
| RKLB | 53.0–54.5; stop 50.5; T1 61.4 / T2 64.5 | Not triggered (no session) |
| BKSY | No trade; spec 14.9–15.5 retest, stop 13.9 | Not triggered |
| RDW | No entry; watch 5.4–5.8 hold / 8.05 reclaim | Not triggered |
| ASTS | Avoid | n/a |
| MU | 700–720 or post-earnings confirmation; stop 650 | Not triggered (by design, pre-earnings) |
| MRVL | 142–146; stop 133 | Not triggered |
| VELO / NBIS / CRWV | Avoid | n/a |
| OUST | 25.5–26.5 hold w/ 4H reversal; stop 24.4 | Not triggered |
| KTOS | 31.0–32.0; confirm close >33.4; stop 29.2 | Not triggered |
| PL | 11.2–11.8; confirm 4H hold 11.2 + break 12.4; stop 10.3 | Not triggered |
| ALAB | 168–176 retest w/ 4H reversal; stop 158 | Not triggered |

---

### 3. Earnings, filings and material news (Sat ~17:00 ET → Sun ~17:00 ET) [F]

**EDGAR (13 names, filings since Dec 11):** no 8-K, 10-Q, S-3, 424B or 13D/G. Only BKSY Form 4s (covered Saturday) and the CRWV Form 144 below.

| Ticker | News |
|---|---|
| RKLB | No material news. Weekend items are opinion ([Motley Fool, Neutron price prediction](https://www.fool.com/investing/2026/12/13/prediction-rocket-lab-stock-price-when-neutron-finally-launches/)). The FCC/SpaceX 1M-satellite piece ([Motley Fool](https://www.fool.com/investing/2026/12/13/the-fcc-just-approved-1-million-spacex-ai-satellites-heres-what-it-means-for-rocket-lab-and-ast-spacemobile/)) refers to a **Nov 25** FCC grant ([Light Reading](https://lightreading.com/satellite/fcc-greenlights-spacex-plan-to-deploy-up-to-1m-ai-satellites)), already known. |
| BKSY | No material news (Form 4 tax sales covered Saturday). |
| RDW | No material news. |
| ASTS | No material news (see the FCC/SpaceX note above; not new). |
| MRVL | No material news. |
| MU | No company news. Opinion pieces on buybacks / stock split ([Motley Fool](https://www.fool.com/investing/2026/12/13/micron-could-buy-back-150-billion-own-stock-end-2027-should-you-buy-stock-before/)). [F] A law-firm "investigation" release targets **SK hynix**, not MU ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/12/3420333/0/en/skhy-investigation-sk-hynix-inc-investors-are-encouraged-to-contact-kessler-topaz-meltzer-check-llp.html)). Earnings Thu Dec 17 after the close. |
| VELO | No material news. |
| NBIS | No material news. |
| CRWV | **[F] Form 144 (filed Dec 11 after the close):** CFO Nitin Agrawal, **64,857 shares, ~$2.74M** aggregate market value, sale date Dec 11 via Morgan Stanley. The filing states the shares are sold under a **mandatory, non-discretionary sell-to-cover arrangement** for RSU tax withholding ([EDGAR](https://www.sec.gov/Archives/edgar/data/1769628/000195004726012148/primary_doc.xml)). [O] Mechanical, not a signal. Opinion piece on OpenAI's revenue shortfall ([Motley Fool](https://www.fool.com/investing/2026/12/13/what-openai-revenue-shortfall-means-for-amazon-and-alphabet/)) keeps the neocloud-financing narrative alive. |
| OUST | No material news. |
| KTOS | No material news. |
| PL | No material news since the Dec 10 earnings / €450.8M contract (covered in the morning brief). |
| ALAB | No material news. |

**Macro:** No new weekend macro event found. The CR funding the government through Mar 19 (Senate-passed Friday) remains the latest; I did not find confirmation of the President's signature in this run [E — check Monday].

---

### 4. Technical update (daily, Fri Dec 11 close; unchanged since no new bars) [F indicators / O read]

| Ticker | Close | SMA20 | SMA50 | SMA100 | SMA200 | RSI14 | MACD hist (prior) | Read [O] |
|---|---|---|---|---|---|---|---|---|
| SPY | 705.29 | 725.29 | 748.92 | 756.00 | 735.34 | 36.8 | −1.10 (−0.42) | Below all MAs; bearish momentum widening. 711.4 / 725 resistance, 686.75 support |
| QQQ | 640.57 | 651.37 | 688.70 | 702.18 | 686.11 | 43.0 | +0.77 (+1.06) | Below all MAs; positive histogram fading |
| SMH | 427.03 | 443.48 | 506.41 | 537.63 | 527.15 | 42.5 | +1.25 (+0.94) ↑ | Best index momentum; 443 (20DMA) is the test |
| RKLB | 55.84 | 54.31 | 57.32 | 63.50 | 76.54 | 49.9 | +0.59 (+0.74) | Above 20DMA, higher low 52.9; 57.3 then 61.4 overhead |
| BKSY | 16.50 | 18.07 | 18.99 | 21.57 | 26.66 | 43.0 | −0.11 (−0.17) | Hammer on 1.9× vol at the 14.6–15.0 base |
| RDW | 6.69 | 6.70 | 7.90 | 9.48 | 10.63 | 44.4 | +0.11 (+0.12) | Pinned to 20DMA; range 6.46–7.56 |
| ASTS | 23.91 | 27.08 | 36.79 | 49.75 | 67.35 | 34.5 | +0.40 (+0.58) | Lower highs; 22.50 last support |
| MRVL | 148.86 | 145.61 | 191.29 | 208.38 | 193.29 | 45.0 | +3.69 (+3.90) | Holding 20DMA; 157.4 lower high |
| MU | 756.75 | 698.21 | 818.99 | 886.67 | 792.68 | 51.6 | +14.80 (+12.34) ↑ | Strongest structure; 764–796 resistance |
| VELO | 2.88 | 3.30 | 5.54 | 8.68 | 12.07 | 35.0 | +0.11 (+0.11) | Downtrend; 2.65 low |
| NBIS | 84.29 | 97.62 | 144.38 | 181.40 | 179.61 | 37.8 | +2.12 (+2.81) | Below 89.4; 75.6 / 73.5 next |
| CRWV | 40.75 | 46.91 | 57.21 | 71.87 | 84.63 | 39.2 | +0.21 (+0.56) | Closed at the low; 37.40 next |
| OUST | 27.84 | 29.43 | 32.39 | 35.59 | 33.82 | 43.8 | −0.05 (+0.04) | MACD hist just flipped negative; 26.00 swing low |
| KTOS | 32.41 | 30.69 | 36.09 | 43.69 | 54.08 | 48.2 | +0.70 (+0.69) | Above 20DMA, higher lows; 33.4–34.9 resistance |
| PL | 11.85 | 11.69 | 13.40 | 16.65 | 24.93 | 47.0 | +0.18 (+0.17) | **4.3× volume sweep-and-reclaim** of 10.46; back above 20DMA; 12.4 / 13.0–13.4 overhead |
| ALAB | 187.07 | 202.68 | 249.65 | 278.92 | 263.05 | 42.5 | +0.51 (+0.35) | Below 20/50; +4.2% on light volume (0.72×); 167–175 support |

*SMA on closes, RSI(14) Wilder, MACD(12,26,9); computed from Massive adjusted daily bars.*

**Levels that changed:** none (no new prints). Friday's level changes stand. Notable volume signals remain **BKSY (1.9×) and PL (4.3×) reversals**; the **CRWV/NBIS breakdowns were on below-average volume**.

---

### 5. Plan for Monday, Dec 14 [O unless marked]

**Regime: DEFENSIVE / SELECTIVE.** Half size, buy limits inside zones, confirmation required. Go/no-go lines: **SPY 711.4** and **SMH 443**; reclaiming both on volume upgrades the regime. No new semis positions before MU (Dec 17) except a MRVL retest.

Where the morning brief and Saturday's post-market plan differed, this table reconciles them.

| Ticker | Signal | Entry zone | Confirmation | Stop | T1 / T2 |
|---|---|---|---|---|---|
| **RKLB** | **POTENTIAL BUY** | 53.0–55.0 | 1H higher low above 52.9, or close >57.5 on volume | 50.5 | 61.4 / 64.5 |
| BKSY | POTENTIAL BUY (speculative) | 15.0–16.0 | Hold 15.0 + 1H higher low, or close >17.55 | 14.4 | 18.0 / 19.0 |
| RDW | HOLD / MONITOR | none (6.00 retest only) | Close >7.56 on volume | 6.15 (existing) | 7.55 / 7.90 |
| ASTS | AVOID | — | Reclaim 27.1 on volume | — | — |
| **MRVL** | **POTENTIAL BUY on retest** | 142–147 | 1H/4H higher low holding 142 | 133 | 157.4 / 165.8 |
| **MU** | **WAIT** (no pre-earnings position) | Post-earnings only, or 700–720 pullback | Gap-and-hold >796, or hold >700 after print | 650 | 819 / 887 |
| VELO | AVOID | — | — | — | — |
| NBIS | AVOID → WATCH | — | Sweep of 73.5–75.6 + reclaim, or close >92 | 69 | 92 / 97.6 |
| **CRWV** | **AVOID** | — | Not before Dec 18 rebalance; then reclaim 44.6 | — | — |
| OUST | HOLD / WAIT | 25.5–26.8 | 4H reversal inside zone | 24.4 | 29.4 / 32.4 |
| **KTOS** | **POTENTIAL BUY** | 30.5–32.0 | 1H higher low in zone, or close >33.4 on volume | 29.2 | 36.1 / 40.0 |
| PL | WAIT → POTENTIAL BUY | 11.2–11.8 | 4H hold 11.2 + break >12.4 | 10.3 | 13.4 / 14.06 |
| ALAB | HOLD / MONITOR | 168–176 | Held retest + 4H reversal | 158 | 202.7 / 249.6 |

**Key events this week** [E unless marked]:
- **Mon Dec 14:** first session after the Nasdaq-100 announcement (CRWV out; NBIS, RKLB stay) [F]. No major data; no watchlist earnings.
- **Tue Dec 15:** November PPI, Empire State (8:30 ET); Fed Vice Chair Bowman testifies to Senate Banking (10:00 ET).
- **Wed Dec 16:** Retail sales, industrial production, flash PMIs, NAHB; Bowman speech (9:00 ET); OUST at Northland Growth Conference [F, per Q3 release].
- **Thu Dec 17:** **MU FQ1 FY27 earnings after the close** [F] ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/11/19/3407102/14450/en/micron-technology-to-report-fiscal-first-quarter-results-on-december-17-2026.html)); housing starts, Philly Fed, jobless claims.
- **Fri Dec 18:** Quad witching and Nasdaq-100 rebalance at the close (CRWV selling) [F].
- **Dec 21:** index changes effective [F]. **~Dec 30:** ASTS BlueBirds 14–16 on Falcon 9 [Reported].

---
*Facts are sourced and labelled. Zones, stops, targets and signals are [O] opinion based on Friday's data. Not personalised investment advice. No intraday monitoring runs between briefings.*
