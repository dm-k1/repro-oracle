# 0026. Sharing from fitted results (aov, t.test, cor.test, chisq.test)

Date: 2026-11-25 · Status: accepted

## Context

- Plan §5.3 decides "both" input routes: fitted model objects where possible (lm, glm, aov) and
  formula + data for tests whose result objects lack the data. Both routes must produce the same
  object.
- At 0.1.0 only `lm` was accepted as a fitted object. aov was promised but missing, and every
  other test needed the formula, the test name and every choice typed again, although the author
  has already run the analysis.
- The base R results differ in what they hold:
  - **aov** keeps its model frame, so the data are inside.
  - **chisq.test** keeps the observed table (and the expected counts), which is the sufficient set.
  - **t.test and cor.test** (`htest`) do not keep the data. They do record the choices: the
    method (Student, Welch, paired, one-sample; Pearson, Spearman, Kendall), `alternative`,
    `conf.level` and `null.value`. chisq.test records the continuity correction in its method.

## Decision

**In one line:** `sufficient_stats()` and `triage()` accept aov, t.test, cor.test and chisq.test
results. Choices recorded in the result are read from it. A result without data needs `data`, and
reprokit checks that the result follows from that data before it accepts it.

1. **aov.** A one-factor aov goes to `anova_oneway`; a two-factor between aov with the full
   crossing (A, B, A:B) goes to `anova_factorial`. Anything else (covariates, Error() strata,
   weights, more factors) is triaged as not evaluable with a reason, never forced into a handler.
   The SS type is not read from the fit: an aov fit does not contain it (it is chosen when the
   table is made). ADR 0025 applies.
2. **chisq.test.** The observed table is taken from the result. Independence or goodness of fit and
   the continuity correction are read from the method. For goodness of fit the H0 proportions are
   expected / n. A simulated p value (`simulate.p.value = TRUE`) cannot be reproduced exactly: the
   verdict is not summaries-suffice, and the reason says so.
3. **t.test and cor.test.** The caller passes `data`. reprokit rebuilds the call from the result
   (`data.name`, method, `null.value`) and recomputes the test from `data`.
   - Student or Welch, paired, one-sample, tails, CI level and mu are read from the result. The
     appendix records them as the author's choices, "read from the t.test result".
   - Spearman and Kendall are not v1 tests: triage says so.
   - If `data.name` cannot be mapped to columns of `data`, the request is refused with
     `abort_impossible()` and the message points to the formula route.
4. **Match check.** Every route from a result reproduces the test from the stored summaries and
   compares it with the result's own statistic, df and p (scaled difference < 1e-8, ADR 0005). A
   mismatch is refused with `abort_impossible()` ("the result does not follow from this data").
   This catches wrong data, subsets and mis-parsed names. `triage()` reports it as a verdict
   reason and does not error.
5. **Same object.** A result route and the formula route for the same analysis give identical
   sufficient-statistics objects, apart from a field that records the route. Tests and the
   round-trip validation assert this.

## Consequences

- Plan §5.3 is now true for aov. It also covers htest results with `data`.
- The app's .rds upload accepts every result that holds its data (lm, aov, chisq.test).
- New NEWS bullets. The release tag waits for this.

## Amendment (2026-11-25)

The interface parts are superseded by `0027-one-share-verb-one-check-verb.md`: results go into
`sufficient_stats()` and `appendix()`, and `triage()` is internal. `reproduce()` is internal too (`0029-reproduce-is-internal.md`). The matching
rules above (points 1–5) stand.
