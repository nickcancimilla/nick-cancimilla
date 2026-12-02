# FX hedging

This capability compares ways to convert a future EUR receivable into USD. The film-rights scenario concerns a U.S. film studio receiving €3,600,000 from a Spanish streaming platform in 273 days.

## Current deliverable

[Stage 1 executive brief](../../docs/briefs/2026-11-02-film-rights-hedge-brief.md) defines the exposure, hedge alternatives, assumptions, hypothesis, and analysis plan. Its calculations are preliminary scenario comparisons; the workbook and final recommendation are planned for later stages.

- [Stage 2 model specification](spec.md): named-range contract, tab architecture, calculation flow, sensitivity plan, validation checks, and outputs, at the Nov 2 reference inputs.
- [Stage 3 workbook](model.xlsx): built by Claude Opus 5.5 from spec v0.1 (updated to v0.2 after audit) at the Nov 2 indicative inputs. All §7 check figures pass in Excel.
- [Stage 3 build audit](../../analysis/2026-12-01-film-rights-build-audit-analysis.md): four findings, two fixes, and the §7 benchmark results.
- [Stage 4 market-data memo](../../data/2026-12-01-film-rights-market-data-memo.md): live Nov 30 inputs with sources and timestamps, the bank quote vs CIP gap, and the FX Lab cross-check. The workbook now runs on these inputs.

## Planned files

- `../../analysis/`: Stage 5 validation.
- `../../docs/decisions/`: Stage 5 hedge decision memo.

## Conventions

EURUSD is quoted in USD per EUR. Preserve the assigned EUR amount and 273-day horizon. Label assumptions, teaching inputs, and sourced market observations distinctly. Include premium and financing treatment when comparing terminal USD proceeds.

## Source

[Course FX hedging project instructions](https://adamwstauffer.github.io/ai-lms/fx-hedging-stage1.html).
