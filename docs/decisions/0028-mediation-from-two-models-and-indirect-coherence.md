# 0028. Mediation from two models, and the indirect effect checked for coherence

Date: 2026-11-25 · Status: accepted

## Context

- `mediation_simple` (ADR 0020) is regression-based mediation, the same setup as PROCESS model 4:
  M on X (path a) and Y on X and M (paths b and c′), plus Y on X (path c). It is not an SEM.
- Under ADR 0027, mediation had no model route. It is two models, so an author had to use formula
  + data + `test`, or pass a sufficient_stats object.
- ADR 0020 point 7 left the indirect effect a·b out of every check. The headline number of a
  mediation paper was therefore always "not checkable", even though its point estimate is an exact
  product of two coefficients the paper prints.
- lavaan path models on the same observed variables give the same path estimates, but ML standard
  errors (divisor n) and z tests. A regression check of a lavaan paper's SEs or p values could
  report a mismatch that is only an estimator difference.

## Decision

1. **Scope stays regression-based.** If the input or reported numbers indicate ML/SEM estimation
   (a lavaan fit, z tests for the paths, or the user declaring it), the test is not evaluable,
   with SEM as the reason. It is never checked as regression. SEM stays verdict-only (plan §3).
2. **Two-model input.** `sufficient_stats()`, `appendix()` and `reproduce()` accept the mediator
   model and the outcome model as two `lm` fits, for example
   `sufficient_stats(lm(M ~ X, d), lm(Y ~ X + M, d))`.
   - reprokit identifies the roles, not the argument order: the mediator model has one
     predictor X, and the outcome model has exactly X and the mediator model's response as
     predictors. A pair that fits neither order is refused.
   - Both fits must use the same cases: the same n and identical X values. The mediator values in
     the second fit must equal the first fit's response. Otherwise the request is refused with
     `abort_impossible()`.
   - Covariates, more mediators, weights or anything else outside the simple model give a
     not-evaluable verdict with a reason, never an error.
   - The result equals the formula route's object apart from `meta$route` (ADR 0026 point 5).
3. **Indirect effect: coherence of the point estimate.** This amends ADR 0020 point 7.
   - When a paper reports a, b and the indirect effect, `check_reported(test = "mediation")`
     checks that the reported indirect lies in the interval product of the rounding intervals of
     a and b. The status says it is coherent, or not coherent, with a·b.
   - This is arithmetic on printed numbers. It says nothing about significance.
   - The bootstrap CI of the indirect effect stays not checkable, and stays in `lost`. Sobel,
     Aroian and Goodman tests are still not computed or offered.
   - A standardized or partially standardized indirect effect is a different quantity. It is only
     checked when the paper's effect type is declared and the matching a and b are reported.
     Otherwise it is not evaluable.
   - On the share side, the appendix gives a·b computed from the stored summaries as a reproduced
     number. Its CI stays in block D with the reason.
4. **The c = c′ + a·b identity stays unused**, as ADR 0020 point 7 says. Point 3 needs only a and b.

## Consequences

- The false-positive gate covers the new relation. A simulated paper that reports a·b from the
  same fit must never be flagged.
- A paper whose indirect is a bootstrap mean, not the sample a·b, can be reported as not coherent.
  This is rare, because PROCESS, lavaan and Mplus all print the sample a·b. The status text says
  that a bootstrap mean is one possible reason.
- A validation script covers the coherence relation, and the round-trip covers the two-model route.
- Plan §5.3 lists the two-model route. Before the v1 tag.
