# 0031. Cross-complete statistics, and appendix extras from the model

Date: 2026-11-25 · Status: accepted

## Context

- Papers often print statistics APA does not require for that test, such as R², η² or r². Readers
  then type them into `check_reported()`. Today a name reprokit does not know is a usage error.
  A known name that does not apply to the test, such as r2 for χ², is silently accepted as "not
  checkable".
- Coverage is uneven:
  - R² is checked for lm. η², which is the same quantity, is only a convention variant for ANOVA.
  - t tests and Pearson accept η² and r², but the appendix does not print them.
  - adj_r2, omega2 and d_z are variants, not quantity names.
  - No effect-size CI is supported anywhere.
- The appendix prints numbers recomputed from the stored summaries (R/appendix.R `appendix_values`).
  At input time the model is checked against that recompute to 1e-8 (`match_problem`). The author
  expects to see the model's own output, formatted to APA.
- The report stays about the APA set and the sufficient set. reprokit does not become a general
  model printer.

## Decision

1. **Cross-complete set.**
   - A statistic that APA requires, or that is standard, for one v1 test is supported for every v1
     test it applies to. Examples:
     - the R² family: R², adjusted R², η², partial η², ω², r²;
     - the d family: d, d_z, d_av, g;
     - the model F;
     - the CI of the test statistic or effect.
   - Each family member gets a quantity name.
   - Statistics outside the set (AIC, residual SE, SS/MS tables) are not accepted.
2. **Checking.**
   - `check_reported()` accepts exactly the cross-complete set for the test, and checks every
     accepted number.
   - Where the convention is ambiguous, the relation does not falsify (status "not
     reproducible"), as for d today.
   - A name that does not apply to the test is a usage error (`abort_input()`) that lists the names
     that do apply.
   - An unknown name stays a usage error.
3. **Appendix extras, opt-in.**
   - `appendix(x, ..., extra = character())` takes extra names, or `"all"`.
   - Only members of the cross-complete set that apply to the test and that the stored summaries
     determine are offered. Any other name is a usage error that lists the valid extras.
   - `coverage_table()` gets an `extras` column.
   - The default appendix is unchanged.
4. **Printed numbers come from the model; the recompute is the guard.**
   - When `x` is a model or result, the appendix prints the fit's own values, formatted to APA.
   - reprokit recomputes every printed number from the stored summaries. If any differs by more
     than 1e-8 (scaled), `appendix()` refuses.
   - Readers can repeat the same recompute from the appendix.
   - When `x` is a sufficient_stats object built from data, the recomputed values are printed.
5. **The validation covers every new relation.**
   - Honest simulated papers print the new quantities, and the false-positive gate stays at 0.
   - Planted errors cover each new falsifying relation, including Student df against n.

## Consequences

- New quantity names, relations, appendix rows and an `extra` argument. NEWS, the help pages and
  the README document them.
- Accepting an inapplicable name becomes an error. This is a behaviour change, but nothing has
  been released.
- The app can offer extras as checkboxes, which the collaborator adapts.
