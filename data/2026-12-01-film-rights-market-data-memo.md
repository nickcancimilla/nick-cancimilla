---
type: memo
title: "Market Data Memo: Film-Rights FX Hedge Workbook"
scenario: film-rights
engagement: fx-hedging
capability: fx-hedging
date: 2026-12-01
status: committed
llm_used: "Claude Opus 5.5: retrieved the market data, entered it in the workbook, ran the FX Lab cross-check, and arranged my sourcing decisions in this memo"
---

# Market Data Memo: Film-Rights FX Hedge Workbook

| Field | Value |
|------|------|
| **Created by** | Nicholas Cancimilla |
| **Date Created** | 2026-12-01 |
| **Data as of** | 2026-11-30 market close |
| **Retrieved** | 2026-12-02 08:18 UTC (2026-12-01 22:18 HST) |
| **Workbook** | [`capabilities/fx-hedging/model.xlsx`](../capabilities/fx-hedging/model.xlsx) |

## Data date

I began Stage 4 on 2026-12-01. When I retrieved the data, the Dec 1 Treasury bill rates and the Dec 1 ECB yield curve were not yet published, so I used the 2026-11-30 close for every input. That keeps spot and both rates from the same close, which matters for the parity check. The ECB Dec 1 spot (1.0907) was available but is not used.

## Inputs

| Named range | Value | Source | Timestamp | Proxy or computation |
|---|---:|---|---|---|
| `FC_AMT` | €3,600,000 | Scenario 28 | Assigned | None |
| `T_DAYS` | 273 | Scenario 28 | Assigned | None |
| `S0_in` | 1.0894 USD per EUR | ECB euro reference rate, [data-api.ecb.europa.eu](https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A) `EXR/D.USD.EUR.SP00.A` | 2026-11-30, ~16:00 CET fixing | None |
| `F0_in` | 1.1756 USD per EUR | Bank's quote: the scenario's indicative forward | Set 2026-10-18 | Kept as the quote; CIP comparison below |
| `R_USD` | 4.39% | U.S. Treasury bills via FRED: 6-month [`DTB6`](https://fred.stlouisfed.org/series/DTB6) 4.36%, 1-year [`DTB1YR`](https://fred.stlouisfed.org/series/DTB1YR) 4.42% | 2026-11-30 close | Linear interpolation to 273 days. 273 is the midpoint of 182 and 364 days, so 4.36% + 0.5 × 0.06% = 4.39% |
| `R_FC` | 2.9067% | ECB euro-area AAA government yield curve, 9-month spot rate, [`YC/B.U2.EUR.4F.G_N_A.SV_C_YM.SR_9M`](https://data-api.ecb.europa.eu/service/data/YC/B.U2.EUR.4F.G_N_A.SV_C_YM.SR_9M) | 2026-11-30 close | None: published at the 9-month tenor |
| `K_PUT` | 1.0894 | Scenario convention: strike at spot | 2026-11-30 | Set equal to live `S0_in` |
| `K_CALL` | 1.0894 | Scenario convention: strike at spot | 2026-11-30 | Set equal to live `S0_in` |
| `PREM_PUT` | $0.0224 per EUR | Scenario 28 | Assigned | **Assumption:** kept because retail FX option quotes are unreliable |
| `PREM_CALL` | $0.0376 per EUR | Scenario 28 | Assigned | **Assumption:** kept because retail FX option quotes are unreliable |

## Rate choices

- **`R_USD`, interpolated Treasury bill:** a government rate matched to the 273-day tenor; neither bill alone matches it.
- **`R_FC`, ECB AAA 9-month:** a government rate published at exactly the 9-month tenor, so no interpolation is needed.
- Stage 2 used overnight SOFR (3.95%) and €STR (2.441%) as placeholders. They are replaced because overnight rates don't match a 9-month exposure.

**Convention limitation:** the workbook treats both rates as ACT/360 simple interest. The T-bill rate is quoted on a bank-discount basis, and the ECB spot rate is continuously compounded. Converted, they would be about 4.541% and 2.898%. That would move the CIP forward from 1.101389 to 1.102680 and lower the quote's gap by about $4,600. The inputs are entered as sourced; this is noted for Stage 5.

## Bank quote vs CIP-implied forward

The CIP-implied forward is `F0 = S0 × (1 + R_USD × 273/360) / (1 + R_FC × 273/360)` = 1.0894 × 1.0332908 / 1.0220427 = **1.101389**.

| | Rate | USD on €3.6M |
|---|---:|---:|
| Bank quote (`F0_in`) | 1.175600 | $4,232,160.00 |
| CIP-implied (`F_IMPLIED`) | 1.101389 | $3,965,002.04 |
| **Gap (quote − CIP)** | **+0.074211** | **+$267,157.96** |

I kept the quote, as Stage 4 requires. The quote is about 6.7% above the CIP forward and pays the studio $267,158 more than a money-market hedge at the same rates. A gap that size is too large to be a real arbitrage, so I'm flagging it for Stage 5 rather than treating the forward's advantage as reliable. At Nov 2 inputs the gap was $149,035; it grew because the euro weakened from 1.1216 to 1.0894 while the quote stayed fixed.

## Populated results

| Output | Nov 2 placeholders | Nov 30 live |
|---|---:|---:|
| Unhedged (base) | $4,037,760.00 | $3,921,840.00 |
| Forward | $4,232,160.00 | $4,232,160.00 |
| Money market | $4,083,125.34 | $3,965,002.04 |
| Put (base = floor) | $3,954,704.50 | $3,838,515.43 |
| Put premium at settlement | $83,055.50 | $83,324.57 |
| Receivable plus call (base) | $3,898,345.40 | $3,781,973.75 |
| Put-vs-forward break-even | 1.198671 | 1.198746 |

I verified these values with an independent hand calculation, and they match to the cent.

## Checks re-run with live data

- **Parity** (money market vs CIP forward): gap $0.00, PASS. The inputs were not changed to make it pass.
- **Loan repayment:** gap €0.00, PASS.
- **Assigned-forward gap:** +$267,157.96, informational (see above).
- **§7 benchmarks:** "N/A: live inputs" (see the structural fix below).
- **Error count:** 0, PASS. **All outputs are formulas:** PASS.
- **Sensitivity:** recalculates around the new spot. The grid runs from 1.03493 (−5%) to 1.14387 (+5%), and the chart updates.

## Structural fix

With live inputs, the §7 benchmark rows would all show FAIL, because they only apply to the Nov 2 inputs. I added a gate before populating (commit 2fe7f41). A `BENCH_ACTIVE` flag compares every input to the Nov 2 set: the benchmarks show PASS/FAIL only when all inputs match and "N/A: live inputs" otherwise. On the Nov 2 inputs all nine benchmarks still pass. The same commit adds `QUOTE_VS_CIP` (`F0_in − F_IMPLIED`) so the gap is reported as a rate as well as in USD. Population then changed only the input cells and their source labels (commit b7b9638).

## FX Lab cross-check

I entered the same live inputs in the [FX Hedging Lab](https://adamwstauffer.github.io/ai-lms/fxlab.html).

| Item | Workbook | FX Lab | Result |
|---|---:|---:|---|
| Forward | $4,232,160.00 | $4,232,160 | Match |
| MM step 1: borrow EUR | €3,522,358 | €3,522,358 | Match |
| MM step 2: convert | $3,837,257 | $3,837,257 | Match |
| MM step 3: invest | $3,965,002.04 | $3,965,002 | Match |
| Implied forward | 1.101389 | 1.1014 | Match |
| Unhedged grid, −5% to +5% | $3,725,748 to $4,117,932 | Same | Match |
| Put at or below the strike | $3,838,515.43 | $3,841,200 | Differs by $2,684.57 |
| "Parity gap" | $0.00 (vs CIP) and +$267,157.96 (vs quote) | −$267,158 (vs quote) | Different definitions |

**Resolutions:**
- **Put:** the lab subtracts the premium paid today ($80,640). My spec finances the premium to settlement at `R_USD` ($83,324.57). The difference is exactly the financing cost and is constant across the grid. Neither model is wrong. The workbook follows my spec's premium-timing decision.
- **Parity:** the lab compares the money market with the bank's quoted forward and flags the difference. My workbook compares the money market with the CIP forward (zero, PASS) and reports the quote's gap separately. The lab's −$267,158 is my assigned-forward gap with the opposite sign. It shows the quote gap, not a formula error.
