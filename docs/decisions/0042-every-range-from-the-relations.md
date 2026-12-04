# 0042. Every range comes from the relations, with no numerical search

Date: 2026-12-04 · Status: accepted (applies 0039 point 5 to every test; amends 0041 point 7)

## Context
- 0039 point 5 states how ranges are derived: corners where a function is proven monotone, plus
  its stationary points in closed form, "never by sampling or numerical optimisation". Where no
  closed form exists (regression with three or more predictors) a proven outer bound is used:
  wider means silent, never a false flag.
- An audit of `R/` (2026-12-04) found that every test follows this, except in two places:
  1. **The independent t-test's CI from the descriptives** (`interior_extrema()` in
     `R/infra-relations.R`, used through `welch_extrema` in `R/handler-t_independent.R`). It
     calls `stats::optimize()` twice per candidate point, about 5,000 evaluations per check, and
     runs for the Student variant too, where it is not needed. It takes about two thirds of a
     t-test check (0.17–0.22 s against about 0.04 s for a regression check).
  2. **The implied-r direction** (`solve_for()`, the "which r would fit" range for the paired
     t-test and the correlation CIs). It evaluates the relation at 2001 grid points over r.
- The mathematics of the Welch CI, with a = sd1²/n1, b = sd2²/n2, se = √(a+b), Welch df(a, b), and
  half-width h = q(df)·se:
  - Student: df is fixed and se is increasing in both SDs, so the corners are exact. The search
    adds nothing.
  - Welch: along each SD, h is quasi-convex. It is increasing, or decreasing and then increasing.
    So its maximum over a box is always at a corner, and the only interior extremum is a single
    minimum. A scan of 1,836 designs (n from 2 to 100, SD ratios from 0.01 to 100, three levels)
    found no case with more than one extremum; the non-monotone cases all had min(n) ≤ 10.
  - That minimum is a root of an equation in the derivative of the t quantile with respect to df,
    which has no closed form. This is the only range in reprokit without one.

## Decision
1. **No numerical search anywhere in the engine.** No `optimize()`, `optim()`, `uniroot()`,
   grids, sampling or trial evaluations to find a range or an implied value. Every range is
   corners, closed-form stationary points, or a proven outer bound. This holds for every test, so
   all tests work the same way.
2. **Student CI: corners only.** The Student variant gets no stationary search, because it is
   monotone. Results are identical.
3. **Welch CI: corners plus a proven bound.** The maximum of h is at the corners. For the
   minimum, the lower end of h is the smaller of the corner minimum and q(df_max)·se_min. Here
   df_max is the box's exact maximum Welch df (corners plus the closed-form peak the engine already
   derives), and se_min is the box's minimum se, at a corner. Because q decreases in df and se ≥
   se_min, this bound is never above the true minimum. It equals the true minimum when the corner
   with the smallest se also has the largest df. Otherwise the CI range is wider. Measured by
   `inst/validation/check-closed-form-ranges.R` (validation run 47237561420): the range equals the
   old one in 5,546 of 16,200 Welch boxes, and is at most 0.0246 wider (0.0153 in the boxes that
   contain the minimum). Wider means silent, never a false flag. No derivative of the t quantile
   is evaluated.
4. **Implied r: closed-form inversion.** For the paired t-test, sd_diff² = sd1² + sd2² −
   2·r·sd1·sd2 is linear in r. For the correlation CI, tanh(atanh(r) ± z/√(n−3)) inverts
   directly. So the feasible set for r follows from the interval ends of the other inputs, with no
   grid. Where an inversion cannot be proven, the relation gives no implied r. That is a
   limitation, not a flag.
5. **Evidence.** For the cases where the old method was exact, the new ranges are identical within
   numerical tolerance. The new range always contains the old one. This is shown by a validation
   script comparing old and new on a grid of designs (including n of 2–10, extreme SD ratios and
   boxes containing the minimum), and by the false-positive gate and the planted-errors run in
   CI. Every planted error the old method caught is still caught, or the script names it.

## Consequences
- + Every test computes its ranges the same way, as 0039 intended. A range is reproducible from
  the formulas alone.
- + The t-test checks become several times faster (most of their time is the search), in the app
  and in the gate.
- − Where a Welch rounding box does not have its smallest se and largest df at the same corner,
  the CI check is less strict, by up to 0.0246 on the CI bound in the validation grid. Such a case
  is silent rather than flagged.
- 0041 point 7 said "the CI ranges are not a bottleneck". For the gate as a whole that was right
  (3%), but per t-test check the search dominates; this ADR takes it out.
