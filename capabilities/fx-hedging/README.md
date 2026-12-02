# FX hedging

This capability compares ways to convert a future EUR receivable into USD. The film-rights scenario concerns a U.S. film studio receiving €3,600,000 from a Spanish streaming platform in 273 days.

## Current deliverable

[Stage 1 executive brief](../../docs/briefs/2026-11-02-film-rights-hedge-brief.md) defines the exposure, hedge alternatives, assumptions, hypothesis, and analysis plan. Its calculations are preliminary scenario comparisons; the workbook and recommendation below supersede them.

- [Stage 2 model specification](spec.md): named-range contract, tab architecture, calculation flow, sensitivity plan, validation checks, and outputs, at the Nov 2 reference inputs.
- [Stage 3 workbook](model.xlsx): built by Claude Opus 5.5 from the spec (now v0.3); all §7 check figures pass on the Nov 2 inputs, and it now runs on the live Nov 30 inputs.
- [Stage 3 build audit](../../analysis/2026-12-01-film-rights-build-audit-analysis.md): four findings, two fixes, and the §7 benchmark results.
- [Stage 4 market-data memo](../../data/2026-12-01-film-rights-market-data-memo.md): live Nov 30 inputs with sources and timestamps, the bank quote vs CIP gap, and the FX Lab cross-check. The workbook now runs on these inputs.
- [Stage 5 validation](../../analysis/2026-12-01-film-rights-validation-analysis.md): independent LLM run, comparison and hand-verification tables, and spec retrospective ([raw LLM output](../../analysis/2026-12-01-film-rights-llm-run-output.md)).
- [Stage 5 decision memo](../../docs/decisions/2026-12-01-film-rights-hedge-decision-memo.md): recommends a EUR put at 1.0894.

## Conventions

EURUSD is quoted in USD per EUR. Preserve the assigned EUR amount and 273-day horizon. Label assumptions, teaching inputs, and sourced market observations distinctly. Include premium and financing treatment when comparing terminal USD proceeds.

## Source

[Course FX hedging project instructions](https://adamwstauffer.github.io/ai-lms/fx-hedging-stage1.html).
