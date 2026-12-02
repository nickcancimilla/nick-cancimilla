# Prompt log

## 2026-10-12

**What I asked:** Set up this portfolio repo: create the folder skeleton with
one-line placeholder READMEs, tailor AGENTS.md from the course baseline and my
resume, add a one-line CLAUDE.md pointer, start this log, put my resume into
RESUME.md as Markdown, leave my README.md bio untouched, and add a .gitignore.

**What you produced:** capabilities/, docs/briefs/, docs/decisions/, data/ and
analysis/figures/, each with a one-line README.md; AGENTS.md; CLAUDE.md;
.gitignore; this file. Claude also renamed RESUME to RESUME.md and formatted it
as Markdown, but I told it partway through not to change README or the resume,
so the rename and formatting were undone. RESUME and README.md are as I wrote
them. Nothing was committed.

**What was wrong and how it was caught:**
- My resume was missing from the prompt (the text ended at the divider). Claude
  noticed and used the RESUME file already in the repo instead.
- The web-fetch tool returned a paraphrase of the baseline's Naming section, not
  the exact text. Claude caught this and downloaded the page source to copy the
  section word for word.
- The first Markdown pass of RESUME.md changed the all-caps section headings to
  title case. A text diff against the original caught it. That change was
  undone anyway when the resume was reverted.

## 2026-10-12 (same session, continued)

**What I asked:** Grade my Phase 0 submission (open in Brave), then rename
RESUME to RESUME.md.

**What you produced:** A checklist review of the live repo against the Stage 0
deliverable list. Then RESUME renamed to RESUME.md, with its content unchanged.

**What was wrong and how it was caught:**
- Claude could only read Brave, not scroll it, so it couldn't see my submitted
  text and graded the repo on GitHub instead. It said so in its answer.
- The review caught that the resume file had no .md extension. The checklist
  requires RESUME.md at the root, and the file was renamed to fix it.
- The review also caught that README.md has no engagement index yet. It is
  still open: I write that part myself.

## 2026-10-12 (same session, continued)

**What I asked:** Fix the missing engagement index in README.md.

**What you produced:** An "Engagements" table (engagement, capability, brief,
decision) with one "None yet" row, added below my bio. The bio is unchanged.

**What was wrong and how it was caught:**
- The first check that the bio was unchanged failed because of how macOS `cmp`
  handles a byte count. It was rerun a different way and the bio matched byte
  for byte.

## 2026-11-02

**What I asked:** Help prepare my FIN-321 Stage 1 executive brief on FX hedging
(scenario 28, film-rights): confirm my scenario, check the arithmetic, create a
draft, and create capabilities/fx-hedging/README.md if the instructions require it.

**What you produced:** Confirmed the scenario inputs against scenarios.md; a
calculation note (baseline $4,232,160 at the indicative 1.1756; a 5% weaker
euro costs $211,608; the put costs $80,640); the brief's frontmatter and
template scaffold; a checklist; and capabilities/fx-hedging/README.md, which
the Stage 1 checklist requires. Claude did not draft the brief's text, because
AGENTS.md and the course rules say the brief is mine to write first.

**What was wrong and how it was caught:**
- The scenario was not in my first message. Claude asked for it, and I pasted
  my instructor's email, which Claude checked against scenarios.md.
- The Chrome extension was not connected, so Claude could not read the tab I
  pointed it to. The pasted email made reading the tab unnecessary.

## 2026-11-02 (same session, continued)

**What I asked:** For Claude to write the Stage 1 brief draft. Claude declined to
write it, so instead it interviewed me section by section and critiqued each of
my answers. Then I asked it to create the draft file.

**What you produced:** docs/briefs/2026-11-02-film-rights-hedge-brief.md: my
own answers pasted unchanged into the template, plus frontmatter, a References
list, a corrected ECB link (Croatian page to English page), and TODO comments
listing the fixes still to make. Claude also pulled the ECB EURUSD reference rate
for 2026-11-02 (1.1216) and checked every figure in my answers.

**What was wrong and how it was caught:**
- My ECB link pointed to the Croatian-language page; Claude caught it.
- Claude said a fairly priced put would make expected proceeds "roughly equal"
  to the forward's. I caught that this holds only for discounted risk-neutral
  values, not real-world expected proceeds.

## 2026-11-02 (same session, continued)

**What I asked:** Review my brief (a Word draft, then a Markdown version from my
Codex submission package), add the AI attribution, put it in the repo, push it,
and submit on Lamaku.

**What you produced:** Reviews of both versions (word count, arithmetic,
checklist). Copied the Markdown brief and the package's
capabilities/fx-hedging/README.md into the repo. The package README replaced
the shorter one Claude had made, and the brief replaced the earlier scaffold.
Added the llm_used field and the LLM Used line, crediting Codex (planning,
calculations, drafting) and Claude (input checks, ECB spot rate, arithmetic
verification, critique). Changed the ECB link from the Croatian page to the
English one.

**What was wrong and how it was caught:**
- The Markdown version had dropped all AI attribution, though the Word version
  credited Codex with drafting. Claude caught it in review and restored it.
- The ECB link had reverted to the Croatian page; Claude caught it in review.

## 2026-12-01

**What I asked:** Check the newer feedback, then work through the Stage 2 model
specification. Claude asked me questions section by section, and I answered and
made the design decisions. Then I asked Claude to put my answers into the
template and clean up the formatting.

**What you produced:** capabilities/fx-hedging/spec.md, my answers arranged
under the eight required sections, using the Nov 2 inputs I chose (ECB spot
1.1216, SOFR 3.95%, €STR 2.441%, which Claude fetched). Claude checked every
figure I computed. Claude also updated capabilities/fx-hedging/README.md to
link the spec.

**What was wrong and how it was caught:**
- The Nov 22 review that Lamaku points to does not exist on GitHub: there is no
  review/2026-11-22 branch, file, or pull request. Claude found this by checking
  the branches and pull requests. It is still unresolved, and I need to ask my
  instructor.
- Draft to fix, example 1: my calculation flow used `S_T` for both the base case
  and every sensitivity row. Claude's review said one named range can't be
  both. I split it into `S_T_BASE = S0_in` for the strategy tabs and
  `GRID_S_T = S0_in * (1 + shock)` for each Sensitivity row, driven by
  `STEP_FRAC = 1%`.
- Draft to fix, example 2: my parity check said "should be near zero". Claude
  said that isn't testable. I added `PARITY_OK = ABS(PARITY_GAP) < 0.01` with a
  PASS/FAIL display, made the assigned-forward gap (+$149,034.66) informational
  rather than pass/fail, and added a loan-repayment check.
- Claude's formula for the average put-vs-forward gap mixed positive shortfalls
  with a negative result. I caught it and used put minus forward throughout.
- At assembly, Claude marked three remaining gaps as REVIEW FIX items for me to
  accept or reject: the extension table had no range, three outputs had no
  expected values, and the base-case put equals the floor (expected, since the
  strike equals spot).

## 2026-12-01 (same session, continued)

**What I asked:** Start Stage 3: have AI build `capabilities/fx-hedging/model.xlsx`
from my committed spec (v0.1).

**What you produced:** model.xlsx with the 11 tabs from spec §3, named ranges for
all ten inputs, the derived names, each calculation step and every `OUT_` output,
formulas only, and the four-color legend applied. The money market is in three
named steps. The Sensitivity tab runs −5% to +5% in `STEP_FRAC` steps with a
chart, an off-chart call payoff column, and a −10% to +10% extension table.
The Checks tab has the parity and loan checks plus each §7 benchmark with its
tolerance and PASS/FAIL. Claude recalculated the workbook in Excel: all nine
benchmarks, both checks, the error count and the formula check pass. It also
updated capabilities/fx-hedging/README.md to link the workbook.

**What was wrong and how it was caught:**
- The "all outputs are formulas" check showed `#NAME?` in Excel. The build
  library wrote `ISFORMULA` without the `_xlfn.` prefix Excel needs. Claude
  caught it by reading the recalculated values and fixed it.
- The error-count check missed that `#NAME?` because its range didn't cover
  the Checks results or Cover. The range was widened to include both.
- Two build choices go beyond the spec: `GRID_STEPS` (5) and `EXT_STEPS` (10)
  name the grid half-widths, so no constants are typed into grid formulas. They
  are listed on the Notes tab for my audit.
- Recalculation test: with `S0_in` set to 1.15 the outputs updated, parity
  still passed, and the money-market benchmark showed FAIL, as it should for
  non-original inputs. After restoring 1.1216, every check passed again.

## 2026-12-01 (same session, continued)

**What I asked:** Write the Stage 3 audit note for me, then commit, push, and
submit Phase 3.

**What you produced:** Claude declined to write the note's judgments, since
AGENTS.md says analyses are mine, and asked me three audit decisions instead:
keep `GRID_STEPS`/`EXT_STEPS` and add them to the spec, record the `#NAME?` bug
as two findings, and list the §7 benchmarks as confirmed. It then arranged those
decisions in analysis/2026-12-01-film-rights-build-audit-analysis.md, updated
spec.md to v0.2, and updated the workbook to cite v0.2, each in its own commit.

**What was wrong and how it was caught:**
- Claude was about to submit Phase 3 with only the workbook. It read the Stage 3
  page first, found that the audit note and individually committed fixes are
  required, and stopped to ask.
- The two `#NAME?` fixes happened before the first workbook commit, so they have
  no separate commits. The audit note says so instead of claiming otherwise.

## 2026-12-01 (same session, continued)

**What I asked:** Start Stage 4: retrieve live market data, populate the
workbook, and prepare the market-data memo.

**What you produced:** Claude pulled the ECB spot, Treasury bill rates (FRED),
the ECB AAA yield curve, SOFR, and €STR, and computed CIP forwards for each rate
choice. I made four decisions: Nov 30 close for all inputs, an interpolated
T-bill rate (4.39%) and the ECB AAA 9-month rate (2.9067%), keeping the bank's
1.1756 quote and reporting the gap, and gating the §7 benchmarks. Claude
committed the gate as a structural fix, entered the live values through the
input cells in Excel, verified the outputs by hand, ran the FX Lab cross-check,
and arranged my decisions in data/2026-12-01-film-rights-market-data-memo.md.

**What was wrong and how it was caught:**
- Dec 1 Treasury and ECB yield-curve data weren't published yet when the data
  was pulled. Claude found this when the downloads came back empty and offered
  the Nov 30 close for every input.
- With live inputs, every §7 benchmark would have shown FAIL. The gate now
  shows "N/A: live inputs" instead; this was committed before population and
  still passes on the Nov 2 inputs.
- The FX Lab's put was $2,684.57 higher and it flagged a −$267,158 "parity
  gap". Claude traced the first to premium financing (my spec) versus paying
  the premium today (the lab), and the second to the lab comparing against the
  bank's quote rather than the CIP forward.
- Claude flagged that the T-bill rate is on a bank-discount basis and the ECB
  rate is continuously compounded, while the workbook uses ACT/360 simple
  interest. It sized the effect (about $4,600 on the gap), and the memo records
  it as a limitation.

## 2026-12-01 (same session, continued)

**What I asked:** Run Stage 5: the independent LLM run (through my Grok bot
"nick"), the comparison and hand verification, the decision memo, and repo
polish.

**What you produced:** Claude sent one fixed prompt to the Grok bot with links
to exactly two documents (spec and market-data memo, pinned to commit b4c5bec),
with no coaching, and I pasted back the full output. Claude saved the prompt and
raw output in analysis/2026-12-01-film-rights-llm-run-output.md, built the
comparison and hand-verification tables, and widened the extension table to ±15%
(spec v0.3) as its own commit. I made the judgment calls: recommend the put,
because the quote gap means the forward's lead isn't real and I want to keep the
euro upside; treat the premium as acceptable insurance; and make full-precision
inputs the spec v2 change. Claude arranged those decisions in the validation
analysis and the decision memo, and updated the README engagement index and
project section (bio unchanged) and the capability README.

**What was wrong and how it was caught:**
- The Grok bot said the memo's money market was $0.81 off "at full precision".
  Claude reran both values and showed the bot had used R_FC rounded to 2.9067%
  from the memo's table. The workbook was right; the memo's rounding was the
  gap. It is now the spec v2 lesson in my retrospective.
- The bot correctly found that the live break-even (+10.04%) fell outside the ±10%
  extension table. It was fixed in spec v0.3.
- In a question to me, Claude gave the put's break-even against a fairly priced
  forward as about 1.1124. It caught its own error before writing the memo; the
  correct value is 1.124535 (+3.22%).
- The "nick" bot wasn't a blank session (it had a two-question onboarding
  exchange), and the market-data memo includes the workbook's results. Both are
  recorded in the validation analysis.
