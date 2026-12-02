<div style="border-top: 6px solid #024731; border-bottom: 1px solid #B2B2B2; padding: 12px 0; margin-bottom: 24px; font-family: 'Open Sans', Helvetica, Arial, sans-serif;">
  <div style="color: #024731; font-weight: 700; letter-spacing: 0.06em; text-transform: uppercase; font-size: 0.85rem;">University of Hawaiʻi at Mānoa · Shidler College of Business</div>
  <div style="color: #000000; font-weight: 700; font-size: 1.25rem; margin-top: 4px;">FIN 321: International Finance and Securities</div>
  <div style="color: #525252; font-weight: 400; font-size: 0.95rem;">FX Transaction Hedging Project — Technical Specification</div>
</div>

# Film-Rights Studio — FX Transaction Hedge Model · Technical Specification

> Technical specification for the FX transaction hedge model: the named-range contract, calculation flow and validation checks, precise enough that an AI or a colleague could build the workbook from this document alone. This spec is the input the Stage 3 AI-assisted build works from.

| Field | Value |
|------|------|
| **Created by** | Nicholas Cancimilla |
| **Updated by** | Nicholas Cancimilla |
| **Date Created** | 2026-12-01 |
| **Date Updated** | 2026-12-01 |
| **Version** | 0.3 |
| **LLM Used** | Claude Opus 5.5: sourced the Nov 2 market inputs, asked section-by-section questions, checked my arithmetic, arranged my answers in the template, and reviewed the draft for gaps |
| **Scenario** | 28, `film-rights` |
| **Reference date** | 2026-11-02 (Stage 2 start) |
| **Role** | Treasury Analyst |
| **Audience** | CFO |
| **Companion Workbook** | `capabilities/fx-hedging/model.xlsx` (Stage 3) |

---

## 1. Problem Statement

The studio has a €3.6 million receivable due in 273 days, and its functional currency is USD. Rates are quoted in dollars per euro, so a weaker euro means fewer dollars from the payment. The model will compare no hedge, a forward, a money-market hedge, and a euro put, with results measured in USD at settlement. This will help the CFO decide how much certainty is worth compared with keeping the upside for the Stage 5 decision memo.

---

## 2. Inputs — the named-range contract

Every market value below is **indicative, replaced with live data at Stage 4**. Assigned values are fixed by the scenario. No case-assigned interest rates exist, so the rates are sourced from the Stage 2 start date (2026-11-02) and labeled as assumptions.

| Named range | Description | Placeholder | Unit | Source (2026-11-02) | Status / Stage 4 |
|---|---|---:|---|---|---|
| `FC_AMT` | Foreign-currency receivable | 3,600,000 | EUR | Assigned, scenario 28 | Fixed, never changes |
| `T_DAYS` | Days to settlement | 273 | Days | Assigned, scenario 28 | Fixed, never changes |
| `S0_in` | Spot rate at inception | 1.1216 | USD per EUR | ECB euro reference rate | Indicative, replaced with live data at Stage 4 |
| `F0_in` | Forward rate | 1.1756 | USD per EUR | Assigned indicative forward (set 2026-10-18) | Indicative, replaced at Stage 4 by a live or interest-rate-implied forward |
| `R_USD` | USD interest rate | 3.95% | Annual %, ACT/360 | NY Fed SOFR (overnight) | Indicative, replaced with live data at Stage 4 |
| `R_FC` | EUR interest rate | 2.441% | Annual %, ACT/360 | ECB €STR (overnight) | Indicative, replaced with live data at Stage 4 |
| `K_PUT` | Put strike | 1.1216 | USD per EUR | Scenario: strike at spot (Nov 2 spot) | Kept |
| `K_CALL` | Call strike | 1.1216 | USD per EUR | Scenario: strike at spot (Nov 2 spot) | Kept |
| `PREM_PUT` | Put premium per EUR | 0.0224 | USD | Assigned | Kept fixed |
| `PREM_CALL` | Call premium per EUR | 0.0376 | USD | Assigned | Kept fixed |

### 2.1 Derived names

| Name | Definition |
|---|---|
| `T_YRS` | `T_DAYS / 360` |
| `S_T_BASE` | `S0_in` (base case used on the strategy tabs) |
| `STEP_FRAC` | 1% (sensitivity step) |
| `GRID_S_T` | `S0_in * (1 + shock)` per sensitivity row |
| `GRID_STEPS` | 5 (main grid half-width in steps: −5% to +5%) |
| `EXT_STEPS` | 15 (extension table half-width in steps: −15% to +15%; the table has 2 × `EXT_STEPS` + 1 rows) |

---

## 3. Tab Architecture

| Tab | Purpose |
|---|---|
| Cover | Explain the model, scenario, and reference date. Holds the named gray summary outputs (§8). |
| Legend/Key | Explain abbreviations, units, and how to tell inputs from formulas. Colors: Yellow = inputs · Blue = assumptions · Green = formulas · Gray = outputs, applied throughout. |
| Inputs | Keep the values, sources, dates, and placeholder labels together. |
| Unhedged | Show what the studio gets by converting the euros at settlement. Base case only; scenarios stay on Sensitivity. |
| Forward | Show the locked-in dollar amount. |
| Money Market | Show borrowing euros, converting and investing the dollars, then repaying with the receivable. |
| Put | Show when to exercise and the proceeds after premium financing. |
| Call | Purchased call, with an explanation of why it doesn't hedge this receivable. Kept separate from the four-strategy comparison. |
| Sensitivity | −5% to +5% in 1% steps, all four strategies, one chart; a separate call payoff column; a separate extension table for a wider range. |
| Checks | Keep the parity check and §7 rules in one place. |
| Notes & Assumptions | Explain the rates, premium timing, limitations, and Stage 4 updates. |

---

## 4. Assumptions & Constraints

- **Quote convention:** USD per EUR.
- **Rate basis:** ACT/360 for both currencies, simple interest.
- **Rate placeholders:** overnight SOFR and €STR stand in for the 273-day rates.
- **Premium timing:** premiums paid today, financed at the USD rate.
- **Excluded:** fees, spreads, taxes, and counterparty risk. These are limitations, noted on the Notes & Assumptions tab.
- **Parity treatment:** check money market against the implied forward. Show the assigned-forward gap separately and explain it in the audit. Don't force any required check to pass.
- **Precision:** full precision in formulas, display dollars to cents. No `ROUND()` in calculation cells; only round how numbers display.
- **Sign convention:** positive = dollars received. Subtract premiums.

---

## 5. Calculation Flow

`S_T` = spot at settlement. Use `S_T_BASE` (= `S0_in`) on the strategy tabs and each row's `GRID_S_T` on Sensitivity.

**Unhedged**
```
USD_UNHEDGED = FC_AMT * S_T
```

**Forward**
```
USD_FORWARD = FC_AMT * F0_in
```

**Money market** (each step its own named cell)
```
Borrow euros:  MM_BORROW_FC = FC_AMT / (1 + R_FC * T_YRS)
Convert:       MM_USD_NOW   = MM_BORROW_FC * S0_in
Invest:        USD_MM       = MM_USD_NOW * (1 + R_USD * T_YRS)
```
Use the receivable to repay the euro loan and interest.

**Put**
```
FV_PREM_PUT = PREM_PUT * FC_AMT * (1 + R_USD * T_YRS)
Exercise if S_T < K_PUT
USD_PUT     = FC_AMT * MAX(S_T, K_PUT) - FV_PREM_PUT
PUT_FLOOR   = FC_AMT * K_PUT - FV_PREM_PUT
BE_PUT_VS_FWD = F0_in + FV_PREM_PUT / FC_AMT
```

**Call** (purchased call)
```
FV_PREM_CALL = PREM_CALL * FC_AMT * (1 + R_USD * T_YRS)
Exercise if S_T > K_CALL
CALL_PAYOFF  = FC_AMT * MAX(S_T - K_CALL, 0)
USD_CALL     = FC_AMT * S_T + CALL_PAYOFF - FV_PREM_CALL   (receivable plus call)
```
Doesn't protect this receivable from a weaker euro. Keep separate from the four-strategy comparison.

**Checks**
```
F_IMPLIED            = S0_in * (1 + R_USD * T_YRS) / (1 + R_FC * T_YRS)
PARITY_GAP           = USD_MM - FC_AMT * F_IMPLIED
PARITY_OK            = ABS(PARITY_GAP) < 0.01            -> show PASS or FAIL
LOAN_GAP             = MM_BORROW_FC * (1 + R_FC * T_YRS) - FC_AMT
LOAN_OK              = ABS(LOAN_GAP) < 0.01              -> show PASS or FAIL
ASSIGNED_FORWARD_GAP = USD_FORWARD - USD_MM              -> informational, not pass/fail
```

---

## 6. Sensitivity Plan

- `STEP_FRAC` = 1%. Generate shocks from `-GRID_STEPS * STEP_FRAC` (−5%) to +5% using that step (11 rows).
- `GRID_S_T = S0_in * (1 + shock)`. Each row's calculations use that row's spot.
- Columns: unhedged, forward, money market, put (the four strategies), plus a separate call payoff column using `FC_AMT * MAX(row spot - K_CALL, 0)`. Keep it off the chart.
- **Chart:** one chart. Show the CFO how much each strategy pays as the euro changes, which ones lock in dollars, and what the put protection costs.
- **Extension table:** separate from the main grid. Shocks from `-EXT_STEPS * STEP_FRAC` (−15%) to +15% in 1% steps, so the put-vs-forward break-even falls inside it (+6.87% at the Nov 2 inputs, +10.04% at the Nov 30 live inputs). Off the main chart.

---

## 7. Validation Rules (check figures)

These expected numbers apply to the original Nov 2 inputs. Fixed benchmark checks only apply with the original inputs.

| Check | Expected | Tolerance |
|---|---:|---|
| Forward (`USD_FORWARD`) | $4,232,160.00 | $0.01 |
| Money market (`USD_MM`) | $4,083,125.34 | $0.01 |
| Premium at settlement (`FV_PREM_PUT`) | $83,055.50 | $0.01 |
| Put floor (`PUT_FLOOR`) | $3,954,704.50 | $0.01 |
| Implied forward (`F_IMPLIED`) | 1.134201484 | 0.000000001 |
| Break-even (`BE_PUT_VS_FWD`) | 1.198671 | 0.000001 |
| Parity gap and loan gap | 0, both PASS | within the tolerances above |
| Assigned-forward gap | +$149,034.66 | Informational, not pass/fail. Expected because the assigned forward differs from the rate implied by the placeholder interest rates. |
| Unhedged (`USD_UNHEDGED`, base) | $4,037,760.00 | $0.01 |
| Call premium at settlement (`FV_PREM_CALL`) | $139,414.60 | $0.01 |
| Receivable plus call (`USD_CALL`, base) | $3,898,345.40 | $0.01 |

At the base case `OUT_PUT` equals `OUT_PUT_FLOOR` ($3,954,704.50) because `K_PUT` equals the Nov 2 spot. That is expected, not an error.

General rules:
- No spreadsheet errors. All outputs are formulas.
- Change `S0_in` temporarily and check that the grid and results update, then restore it.

---

## 8. Outputs

Gray summary cells on Cover, linked to the calculations. Separate output names, so existing names are not reused. The five strategy outputs show the base case.

| Output name | Content |
|---|---|
| `OUT_UNHEDGED` | Unhedged, base case |
| `OUT_FORWARD` | Forward |
| `OUT_MM` | Money market |
| `OUT_PUT` | Put, base case |
| `OUT_CALL` | Labeled as illustrative receivable plus purchased call |
| `OUT_PUT_FLOOR` | Put floor |
| `OUT_BE_PUT_VS_FWD` | Put-vs-forward break-even |
| `OUT_PARITY_GAP` | Parity gap |
| `OUT_ASSIGNED_FORWARD_GAP` | Clearly labeled as informational |
| `OUT_PARITY_STATUS` | PASS / FAIL |
| `OUT_LOAN_STATUS` | PASS / FAIL |

---

## Appendix A — Change Log

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1 | 2026-12-01 | Nicholas Cancimilla | Initial draft |
| 0.2 | 2026-12-01 | Nicholas Cancimilla | Stage 3 audit: added `GRID_STEPS` and `EXT_STEPS` to §2.1 and §6 so the grids hold no typed constants |
| 0.3 | 2026-12-01 | Nicholas Cancimilla | Stage 5 validation: widened the extension table to ±15% (`EXT_STEPS` = 15) because the live break-even (+10.04%) fell outside ±10% |
