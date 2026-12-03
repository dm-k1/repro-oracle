# 0037. A practice dataset for every test in Publish data

Date: 2026-12-03 · Status: accepted

## Context
- Publish data asks for the data first (CSV, model, reported numbers or a practice dataset) and the
  test second. Picking a practice dataset presets its test.
- There are three practice datasets: a one-way ANOVA and two paired t tests. A student who wants
  to practise a correlation, a factorial ANOVA, a chi-squared test or a regression has nothing.
- Two of the three (7 and 9 rows) exist to show the small-n refusal ("the summaries would be close
  to the raw data"). Having too few participants to share safely is not one of the things the class
  assignment sets out to teach, and it hides the verdict and appendix the students should study.
- The three regression tests (simple, multiple, moderation) have no CSV route: they can only be
  shared as a model saved from R (.rds), because `sufficient_stats()` takes them as a fitted `lm`.

## Decision
1. **The flow stays.** Data first, then the test and its columns, then the reason. Picking a
   practice dataset presets its test, columns and options, as it already did; reordering the steps
   was considered and rejected as a larger change than the problem needs.
2. **A practice dataset for every test.** Twelve fictional datasets, one per test, made by
   `data-raw/make-practice-data.R` with a fixed seed, all offered under "Practice dataset".
3. **Ample n.** Every practice dataset passes the disclosure check with room to spare: at least 20
   per group or cell (non-empty chi-squared cells too), and at least 60 in total, so it passes even
   when the student raises the smallest safe group size to 10. The verdict a student sees depends
   on the test, not on the sample size. The small-n examples are dropped; their stories are kept
   with larger samples where they still work.
4. **A CSV route for regression.** The three regression tests get column pickers (outcome and
   predictors; for moderation the predictor and the moderator). The app fits the model with
   `stats::lm()` and passes the fitted model to `sufficient_stats()`, as the .rds route does.
   reprokit itself is unchanged.
5. A test checks, for every practice dataset, that its verdict is its `expected_verdict`, that the
   disclosure check passes at a threshold of 10, and that every test in the menu has exactly one
   practice dataset.

## Consequences
- + Students can practise publishing for every test they can check, and always reach a verdict
  and an appendix.
- − The small-n refusal is no longer demonstrated by a practice dataset; it remains in the help
  text and in the package tests.
- − The Practice tab grows from three to twelve datasets; its intro and the tests that pin the
  practice ids change.
