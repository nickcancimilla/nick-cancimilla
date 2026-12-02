---
type: analysis
title: "Stage 5 Validation: Film-Rights FX Hedge Model"
scenario: film-rights
engagement: fx-hedging
capability: fx-hedging
date: 2026-12-01
status: committed
llm_used: "Grok Bot (independent run on the spec and market-data memo only); Claude Opus 5.5 (ran the Grok session, compared outputs, checked the hand arithmetic, and arranged my decisions in this note)"
---

# Stage 5 Validation: Film-Rights FX Hedge Model

| Field | Value |
|------|------|
| **Created by** | Nicholas Cancimilla |
| **Date Created** | 2026-12-01 |
| **Workbook** | [`capabilities/fx-hedging/model.xlsx`](../capabilities/fx-hedging/model.xlsx), live Nov 30 inputs |
| **Independent run** | Grok Bot, prompt and raw output in [`2026-12-01-film-rights-llm-run-output.md`](2026-12-01-film-rights-llm-run-output.md) |
| **Documents given to the LLM** | [Spec](../capabilities/fx-hedging/spec.md) and [market-data memo](../data/2026-12-01-film-rights-market-data-memo.md), pinned to commit b4c5bec |

## 1. Independent LLM run

I gave the Grok bot a single prompt with links to exactly two documents, pinned to commit b4c5bec: the spec (v0.2) and the market-data memo. It got no follow-up messages or corrections. It is not a blank session: the bot had a two-question onboarding exchange before this run, with nothing about the project. The full prompt and output are in the appendix.

## 2. Comparison: LLM vs workbook

Live inputs: S0 = 1.0894, F0 = 1.1756, R_USD = 4.39%, R_FC = 2.9067274734%, K = 1.0894, 273 days.

| Item | S_T | LLM | Workbook | Difference | Diagnosis |
|---|---|---:|---:|---:|---|
| Forward | any | $4,232,160.00 | $4,232,160.00 | 0 | Agree |
| MM step 1: borrow EUR | — | €3,522,358.50 | €3,522,357.78 | €0.72 | Spec/memo gap: rounded `R_FC` (see D1) |
| MM step 2: convert | — | $3,837,257.35 | $3,837,256.57 | $0.78 | Same as D1 |
| MM step 3: invest | — | $3,965,002.85 | $3,965,002.04 | $0.81 | Same as D1 |
| CIP-implied forward | — | 1.101390 | 1.101389 | 0.000001 | Same as D1 |
| Quote − CIP (USD) | — | +$267,157.15 | +$267,157.96 | $0.81 | Same as D1 |
| Put premium at settlement | — | $83,324.57 | $83,324.57 | 0 | Agree |
| Call premium at settlement | — | $139,866.25 | $139,866.25 | 0 | Agree |
| Put-vs-forward break-even | — | 1.198746 (+10.04%) | 1.198746 | 0 | Agree; exposed D2 |
| Unhedged | −5% (1.034930) | $3,725,748.00 | $3,725,748.00 | 0 | Agree |
| Unhedged | 0% (1.089400) | $3,921,840.00 | $3,921,840.00 | 0 | Agree |
| Unhedged | +5% (1.143870) | $4,117,932.00 | $4,117,932.00 | 0 | Agree |
| Put | −5% | $3,838,515.43 | $3,838,515.43 | 0 | Agree |
| Put | 0% | $3,838,515.43 | $3,838,515.43 | 0 | Agree |
| Put | +5% | $4,034,607.43 | $4,034,607.43 | 0 | Agree |
| Receivable plus call | −5% | $3,585,881.75 | $3,585,881.75* | 0 | Agree |
| Receivable plus call | 0% | $3,781,973.75 | $3,781,973.75 | 0 | Agree |
| Receivable plus call | +5% | $4,174,157.75 | $4,174,157.75* | 0 | Agree (payoff $196,092.00 matches the Sensitivity call column) |
| Parity / loan checks | — | PASS / €0.00 | PASS / €0.00 | 0 | Agree |

\* The workbook shows the call only at the base case plus a payoff column on Sensitivity, as the spec asks. The ±5% values are workbook cells combined: unhedged + call payoff − `FV_PREM_CALL`.

### Discrepancies

**D1. Money market off by $0.81: spec/memo ambiguity, not a workbook or LLM formula error.** The memo's inputs table shows `R_FC` rounded to 2.9067%, while the workbook uses the full sourced value, 2.9067274734%. Rerunning the money market with 2.9067% gives exactly the LLM's $3,965,002.85 and $267,157.15; the full value gives the workbook's $3,965,002.04 and $267,157.96. The LLM also said its figures were "at full precision" and told me to fix the memo. That's wrong: it only had the rounded input. Its formulas were right.

**D2. Break-even outside the extension table: spec error, found by the LLM.** Spec §6 sized the extension table at ±10% so the Nov 2 break-even (+6.87%) would fall inside it. With live data the break-even is +10.04%, just outside. The LLM caught this. Fixed in spec v0.3 by widening the table to ±15% (`EXT_STEPS` = 15), commit 872823e. The table now shows put minus forward changing sign between +10% (−$1,460.57) and +11% (+$37,757.83).

**D3. Recommendation: different judgment, not an error.** The LLM recommended the forward, conditional on 1.1756 being tradeable. I recommend the put (see the decision memo). Both of us read the quote as probably stale; we weigh upside participation differently.

## 3. Hand verification

Calculator arithmetic in named-range notation, live inputs. `T_YRS` = `T_DAYS` / 360 = 273 / 360 = 0.758333…

**H1. Forward:** `USD_FORWARD` = `FC_AMT` × `F0_in` = 3,600,000 × 1.1756 = **$4,232,160.00**. Workbook: $4,232,160.00. ✓

**H2. Money market, three steps**

| Step | Arithmetic | Result | Workbook |
|---|---|---:|---:|
| EUR factor | 1 + `R_FC` × `T_YRS` = 1 + 0.029067274734 × 0.758333… | 1.0220426833 | — |
| 1. Borrow EUR | `FC_AMT` / factor = 3,600,000 / 1.0220426833 | €3,522,357.78 | €3,522,357.78 ✓ |
| 2. Convert | 3,522,357.78 × `S0_in` 1.0894 | $3,837,256.57 | $3,837,256.57 ✓ |
| USD factor | 1 + `R_USD` × `T_YRS` = 1 + 0.0439 × 0.758333… | 1.0332908333 | — |
| 3. Invest | 3,837,256.57 × 1.0332908333 | $3,965,002.04 | $3,965,002.04 ✓ |
| Loan check | 3,522,357.78 × 1.0220426833 | €3,600,000.00 | gap €0.00 ✓ |

**H3. Put floor net of financed premium (S_T = −5% = 1.034930)**

| Step | Arithmetic | Result | Workbook |
|---|---|---:|---:|
| Premium today | `PREM_PUT` × `FC_AMT` = 0.0224 × 3,600,000 | $80,640.00 | — |
| Premium at settlement | 80,640.00 × 1.0332908333 | $83,324.57 | $83,324.57 ✓ |
| Exercise? | S_T 1.034930 < `K_PUT` 1.0894 → exercise | sell at 1.0894 | — |
| Proceeds | 3,600,000 × 1.0894 − 83,324.57 = 3,921,840.00 − 83,324.57 | $3,838,515.43 | $3,838,515.43 ✓ |

**H4. CIP forward and quote gap:** `F_IMPLIED` = 1.0894 × 1.0332908333 / 1.0220426833 = **1.101389**. Gap = 1.1756 − 1.101389 = **0.074211**, × 3,600,000 = **$267,157.96**. Workbook: 1.101389 / $267,157.96. ✓

All four reconcile to the workbook to the cent.

## 4. Spec retrospective

**What the LLM got wrong or had to guess, and what it says about my documents:**

- **It used a rounded input (D1).** My spec says to keep full precision in formulas, but nothing says the documents must pass inputs at full precision. The memo's inputs table rounded `R_FC` to four decimals, the LLM used what it was given, and its money market came out $0.81 off. The workbook was right, but an auditor using only my documents would get a different number. **v2 change:** state every input at full precision in the memo's inputs table, and name the authoritative source for each value (the memo table, not a rounded display).
- **The extension range was hard-wired (D2).** I sized §6 around one break-even (+6.87%) instead of around whatever the inputs produce. It broke as soon as live data moved the break-even to +10.04%. The LLM found it, not my audit. Fixed in v0.3 (±15%); a v2 should make sure the range always covers the break-even.
- **The test wasn't fully clean.** My market-data memo includes a "Populated results" table with the workbook's outputs, so the LLM could have copied answers instead of computing them. It didn't copy the money market (it got $0.81 different), which suggests it computed from inputs, but the memo still leaked answers into a test meant to be independent. Future memos should keep results separate from inputs.

## 5. Repo polish

Done in the closing commits: README engagement index updated with every stage artifact, repo description set, repo confirmed public, prompt-log.md updated through Stage 5.
