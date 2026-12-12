# Complete card fields

These fields belong in Markdown and speaker notes. A visible slide can condense them while retaining its question, evidence, interpretation, necessary qualification, and source. Flag unavailable fields explicitly.

## O: Overview

- Title, authors, publication year, journal, supplied version. Distinguish online-first and volume years.
- Core research question in 1-2 sentences, preferably a question.
- Motivation: literature gap, puzzle, or policy/practical problem and importance.
- 3-5 author-claimed contributions, the literature each addresses, and novelty relative to the predecessors the paper identifies. Do not independently certify a priority claim.
- One-sentence principal conclusion qualified to match the evidence.

## D: Data and replication planning

An inventory maps source -> information -> variables/analysis -> D/V/M/T IDs. Include auxiliary sources and footnote-only sources used for instruments/robustness. Exclude databases merely named in cited studies.

For each actual dataset/source:

| Field | Extract |
| --- | --- |
| Identity | Provider, product/module, release/vintage, access date and source location where reported |
| Records | Raw unit, frequency, geography/entities, source coverage versus analysis period |
| Contribution | Raw fields and outcomes/exposures/controls/instruments/linking information actually used |
| Identifiers | Source IDs, merge keys, industry/geographic codes, concordances and changes |
| Preparation | Aggregation, duplicates, hand coding, missingness, currencies/prices, timing and transformations |
| Linkage | Direction/cardinality, time alignment, conflict rules, match quality, unmatched records |
| Limits | Reporting gaps, measurement/selection concerns and paper-stated access constraints |
| Replication gaps | Unreported details needed to rebuild this contribution |

Sample-construction cards trace initial universe -> integration -> exclusions -> transformations -> baseline sample -> method-specific samples. Preserve reported ordering. Mark a reconstructed order as assessment. Distinguish entity counts from observations. Capture balance, zero denominators, truncation versus winsorization, calendar versus observed-row lags, and subgroup eligibility when relevant. Do not assume familiar vendor field names or matching keys.

## V: Variables

Outcomes: `Variable | Definition/formula and units | Source | Economic meaning | Tables`.

Core explanatory/treatment/instrument variables: add `Expected sign and paper-based reason`. Preserve denominators, reference categories, timing, aggregation, interactions, and instrument construction. Do not assign an instrument a positive expected sign by default. Include alternative outcome definitions and changing roles, such as an exposure becoming an outcome.

Controls may be compact on slides, but their definitions, sources, transformations and timing belong in notes/Markdown for replication planning. Include descriptive-only variables needed for main-text tables, labeling their role.

## H: Theory and hypotheses

One card per paper-discussed hypothesis/prediction. Preserve original labels. Navigation IDs do not imply the authors formally numbered hypotheses. Label an inferred prediction `(implicit)` and cite its textual basis.

Include statement, 2-3 steps of mechanism, directional prediction and variables, competing theory if present, how evidence distinguishes them, T links, and supported/rejected/mixed conclusion. Distinguish consistency with a mechanism from direct identification. A comparison card may align competing theories' predictions.

## M: Methods

- Author's exact method name and precise technical description, preserving ambiguity.
- Every relevant table/panel/column. Identify unnumbered columns by left-to-right position.
- Purpose, author-stated problem, estimator, research design, stated target quantity, and comparison supplying variation.
- Paper equation and every symbol. If no equation is printed, mark that fact. A helpful reconstructed equation must be labeled background/reconstruction and identify introduced notation.
- Fixed effects, remaining variation, standard-error adjustment and cluster level. “Robust” alone does not identify clustering or a software command.
- Implementation as applicable: groups, dates, instruments, thresholds, matching variables, weights, bandwidths, steps, instrument matrix, lag choices.
- Assumption matrix: `Assumption | Author argument | Actual diagnostic and location | Result | Unresolved issue`. Distinguish unreported, undiscussed, not directly testable, and inapplicable.
- Author-admitted weaknesses and separately labeled independent assessment.
- Introductory PhD intuition explaining why the method helps and what it still requires.

## T: Every main-text table

One card per table in paper order, including every panel. Do not fabricate regression fields for descriptive tables.

Common: original number/title, question, role in argument, sample/differences, variables, D/V/H/M links, evidence, conclusion, limitations, source locator.

Descriptive/correlation/data tables: units, N, coverage/missingness, notable distributions/relationships and implications. A correlation matrix is neither a causal test nor a complete multicollinearity diagnostic.

Regressions: outcomes, core regressors, specifications by column, FE, standard errors, coefficients, reported SE/statistic and stars/p-values, economic magnitudes, changes across columns and conclusion. Cover all specification families/panels and material exceptions. List N by column in notes/Markdown. Controls absent from the displayed rows may still be included.

For calculated magnitudes show coefficient x change in X, unit conversions, and any relative-to-mean denominator. Preserve conflicts with prose. Significance in one subgroup and nonsignificance in another does not itself establish a difference. Do not recover exact estimates from 0.00.

## S: Optional synthesis

Map the evidence chain. Where useful/requested, include 3 seminar/exam questions with brief suggested answers. Label instructor judgments as assessment. Include replication priorities and remaining uncertainty.
