# Analyze methods in context

Use this decision guide only for methods actually implemented. Choose assumptions relevant to the specification and claim. Verify specialized background against authoritative sources when needed, citing separately from the paper.

## Interpretation

- Separate estimator, specification, design, and estimand. Do not infer a causal estimand from an estimator label.
- Explain variation remaining after all controls/FE. Additive unit FE remove time-invariant unit differences, not all changing confounders.
- A pooled-versus-FE F-test concerns intercepts. It is not a Hausman or exogeneity test.
- Lagging a regressor alone does not resolve endogeneity. Distinguish calendar lags from adjacent observed rows after subsampling.
- Separate statistical significance, economic size, identification, precision, and external validity. Nonsignificance does not prove no effect.
- Do not invent diagnostic values, commands/options, instrument counts, or clustering levels.

## Context-specific prompts

| Method | Inspect and explain |
| --- | --- |
| OLS / static FE | Relevant conditional exogeneity, within variation, rank/support. Explain strict exogeneity for standard static FE with respect to the entire regressor path, including past/current/future values, and feedback threats. Separate inference from identification. |
| Dynamic FE | Lagged outcome, short-panel bias, timing and any corrective procedure. Do not relabel dynamic FE as GMM. |
| IV / 2SLS | Endogenous regressor, instruments, relevance/strength, exclusion/exogeneity argument. Discuss monotonicity/LATE only when applicable. Significant first-stage F need not indicate strong instruments. Overidentification non-rejection does not prove exclusion. |
| Difference / system GMM | Equations, transformation, endogenous/predetermined/exogenous classification, calendar lag mapping, steps and robust inference. System GMM adds level-equation moment restrictions. Inspect AR tests, Hansen/Sargan, instrument count, difference-in-Hansen and sensitivity where relevant. Do not extrapolate reported diagnostics to every later table. |
| DiD / event study | Treatment, comparison, timing, anticipation, parallel trends, interference and composition. In staggered settings inspect heterogeneity, comparison groups, estimator and event-time support. Non-rejected pretrends do not establish parallel counterfactual trends. |
| RDD | Running variable, threshold, assignment/take-up, sharp/fuzzy target, bandwidth/order, continuity, manipulation, density/balance diagnostics and local interpretation. |
| Matching / weighting | Target effect/population, covariates/timing, overlap, balance, unconfoundedness, trimming and inference. Observed balance cannot establish no unobserved confounding. |
| Heckman / selection | Selection/outcome equations, excluded variable/rationale, functional-form/distribution assumptions and correction. A generic selection concern is not a Heckman model. |
| Synthetic control | Treated unit, donors, prefit, weights, timing, contamination, placebos/inference and scope. |
| Logit/probit/Tobit/Cox/Fama-MacBeth/quantile/other | Target, interpretation/marginal effects, model-specific distribution/link/censoring/proportional-hazard conditions as applicable, estimator and inference. Verify unfamiliar cases. |

## Diagnostic language

Distinguish actual result, authors' interpretation, background meaning, and independent assessment. Prefer “non-rejection at 10%, exact p-value not stated” to “assumption passes.” Identify untestable premises separately from unreported diagnostics. Mark inapplicable tests rather than demanding them.
