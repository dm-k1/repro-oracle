# 0039. Complementary statistics per test, and regression checked from its descriptives

Date: 2026-12-03 · Status: accepted (builds on 0036)

## Context
- The Check paper form has an "Other numbers" block: two rows, each a select over every quantity
  reprokit knows (minus those already in the form) and a free text box. The list is not per test:
  a t test is offered regression coefficients and chi-squared values.
- A quantity that does not apply makes `check_reported()` abort, and the app loses the whole check.
  The help text promises a per-number "does not apply".
- The registry already knows, per test, what complements the APA set: the additions the
  sufficient set needs (0032) and the conventional extras (0034). The coverage table is generated
  from them. The form does not use them.
- The regression family (simple, multiple, moderation) and simple mediation have no check from the
  descriptives. `r_all` and `xz` are accepted as single numbers and used by no relation. Means and
  SDs cannot be typed for regression. A predictor correlation matrix is rejected. Nothing
  recomputes b, SE or R² from correlations, SDs and n, although `lm_summarise()` stores exactly
  those moments and the appendix prints them.

## Decision
1. **Complementary statistics in the form.** "Other numbers" is replaced by a per-test
   "Complementary statistics" block. Its fields are the test's additions and extras that
   `check_reported()` can check, each a labelled box with a short note on what it adds. The APA
   set stays the main form, in bold. The list comes from the registry, the same source as the
   coverage table; it is not hand-kept in the app. A quantity with no relation is not offered.
2. **No dead ends.** The app never sends a quantity that does not apply. In R, `check_reported()`
   still rejects one, with the list of quantities it takes.
3. **Regression descriptives as input.** `check_reported()` accepts, for `lm_simple`, `lm`,
   `lm_moderation` and `mediation`: n, the mean and SD of every variable (outcome included), and
   the correlations among them, as a named matrix or a lower triangle. For moderation the product
   term X·Z is one more variable, as in the stored moments. The app shows a correlation grid
   for these, in the complementary block.
   - **One form for the regression family.** Simple regression, multiple regression and
     moderation keep their own menu entries (students look for them by name), but share one form:
     a variables table (mean and SD per variable, outcome included) with a correlation grid sized
     by the predictors, and a coefficients table. For simple regression the grid is the single
     r. For moderation it is X, Z and Y, with an optional row for the product term X·Z.
   - The usual table of means, SDs and correlations does not include X·Z, and its moments
     (which depend on third and fourth moments of X and Z) do not follow from that table. So for
     a moderation paper that prints only the usual table, the coefficients and R² are
     *unconfirmed* in the check from the descriptives, those of X and Z too, since the model
     includes X·Z. The result says the product term's correlations are needed; the check against
     the other results still applies.
   - Principle: what papers conventionally report for a test, reprokit can check.
4. **Relations from the descriptives.** New relations recompute, from those moments, every
   coefficient b and its SE, β, the intercept, R², adjusted R², F and the model p. These are
   check A in 0036, so regression and mediation get a check from the descriptives.
5. **Sound ranges, derived mathematically.** Each printed number stands for its rounding interval,
   intersected with its domain; a correlation matrix must also be positive definite. Ranges are
   derived as the engine already derives them (corners where a function is proven monotone, plus
   its stationary points in closed form), never by sampling or numerical optimisation:
   - one predictor (simple regression, mediation's a path): b, SE, β, R² and F are monotone in each
     input or have a known stationary point (r = 0), so the range is exact;
   - two predictors (mediation's b and c' paths, a multiple regression with two predictors): each coefficient is linear
     in the outcome correlations and a ratio in the predictor correlation whose derivative is a
     quadratic, so the range is exact from its closed-form roots;
   - three or more predictors: a proven perturbation bound on the inverse correlation matrix (the
     Neumann series bound ||Δ(R⁻¹)|| ≤ ||R⁻¹||² ||ΔR|| / (1 − ||R⁻¹|| ||ΔR||)) gives a range that
     contains the exact one. It is wider only when predictors are highly correlated, and wider means
     silent, never a false flag. When the bound's condition fails, the relation is "not evaluable"
     (0010).
6. **Evidence.** The relations reuse the formulas the appendix already uses to reproduce b, SE, t,
   R² and F from the moments (`source_reproduce()`), which the round-trip tests prove exact; no
   new point formulas are written. What is new is only the range through the rounding intervals,
   so the evidence is the existing gate: `check-false-positives.R` gains regression and mediation
   designs (correct papers rounded as printed must never be flagged) and must pass before release,
   and `check-planted-errors.R` reports how often the new relations catch errors.
7. **What reprokit outputs, it can check.** For every test, everything the appendix prints (the
   APA set, the sufficient set and the conventional extras) is accepted by `check_reported()` and
   reached by at least one relation; for moderation that includes the product term's moments,
   which the appendix prints. Two tests enforce it: a registry test that no printed quantity is
   unreached, and a round trip that feeds an appendix's printed numbers back into
   `check_reported()` and expects every number verified or coherent, never inconsistent and never
   "not checkable". Part 1 states the rule and lists today's gaps (regression and mediation
   moments); part 2 closes them, and the test is strict from then on.
8. **One protocol per test.** Each test is one handler: its APA set, its sufficient set, its
   conventional extras and its relations. Output and input follow from that one declaration: the
   appendix prints the APA set plus the additions the sufficient set needs plus the extras; the
   form asks for the APA set, clearly, plus exactly those additions and extras as complementary
   fields; and `check_reported()` checks all of them (point 7).

## Phasing
- **Part 1** is points 1 and 2: the form and the no-dead-ends rule, with the quantities that
  already have relations. It is finished on its own: merged, with tests, R CMD check and CI green,
  and the hosted app working.
- **Part 2** is points 3 to 7: matrix input, the new relations, the correlation grid and the
  evidence. Its package side (input, relations, ranges, evidence) is built in parallel on top
  of 0036, whose check from the descriptives it extends; it is merged only after part 1 has
  passed, and the grid joins the block part 1 built.
- **Review.** After part 2, a review of the package and the app for legibility and efficiency
  (duplicated logic across handlers, the registry-to-form path, the cost of the range
  computations and of the false-positive gate), with refactors that keep every test and the gate
  green.

## Consequences
- + The form asks only for numbers reprokit can use, and says why each one helps.
- + Regression and mediation papers that print a correlation table, as many do, are checked from
  the descriptives, not only for internal coherence.
- − New quantity shapes (matrix and per-variable input) in the vocabulary, the arity checks and the
  app form; tests that pin "Other numbers" change.
- − Sound interval bounds through a matrix inverse are wide for highly correlated predictors, so
  some papers are "not evaluable" rather than checked.
- − The false-positive gate's runtime grows.
- The gate's minimum checked share for the six moments groups is calibrated, not the 0.80 default:
  the share observed in validation run 47190812132 minus 5, rounded down to a multiple of 5
  (simple 0.95, k2 0.80, k3plus 0.85, moderation with product 0.80, without product 0.60,
  mediation 0.70). The no-product group sits lowest because without the product term's descriptives
  fewer numbers are checkable.
- Point 7 is met (2026-12-04). Every number the appendix prints is used by at least one relation,
  apart from two declared kinds that are not gaps:
  - (a) The correlation matrix (`r_all`) and the product term's moments (`xz`) are used element by
    element. The relations take every mean, SD and pairwise correlation, and the product term is
    one more variable. The registry counts a matrix as used only when every element is used. The
    round trip passes the printed means, SDs and correlation matrix to `check_reported()`.
  - (b) Numbers that cannot be checked from summary statistics stay printed, with a declared reason
    (`not_checkable`): Pearson's means and SDs, because r, t, p and the CI do not depend on them;
    and the indirect effect's CI, which is a bootstrap interval that depends on the cases.

  The list of work still to do is empty. A test fails if a printed number is neither used nor
  declared.
