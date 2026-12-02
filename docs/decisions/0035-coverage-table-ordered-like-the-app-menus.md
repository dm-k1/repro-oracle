# 0035. The coverage table is grouped and ordered like the app's menus

Date: 2026-12-02 · Status: accepted

## Context
- `coverage_table()` sorted rows by each handler's internal `family` label (not shown) and then
  alphabetically by analysis name, so the order looked arbitrary: chi-squared tests sat between
  regressions, and one-sample t came before independent t.
- The app's test menus (`inst/app/text/tests.yml`) group the tests as Compare means,
  Relationships and Counts, in an order chosen for readers. That order makes more sense, and
  the Help → Coverage tab shows the table right next to those menus.

## Decision
1. A handler's `family` is the group shown in the menus: "Compare means", "Relationships" or
   "Counts".
2. `coverage_table()` gains a first column, `group`, and lists rows by group in that order,
   and within a group in the menus' order: independent t, paired t, one-sample t, one-way
   ANOVA, factorial ANOVA; Pearson r, simple, multiple and moderation regression, simple
   mediation; chi-squared independence, chi-squared goodness of fit. Handlers not in that list
   (added later, or registered in tests) come after them, by group and then by name.
3. A test (`test-app-text.R`) checks that the table's order and groups match `tests.yml`, so
   neither can drift from the other.

## Consequences
- + The documentation, the README table and the app list the tests in the same order.
- − The order is stated in two places (the registry's order list and `tests.yml`); the test
  ties them together.
- − A new column in an exported data frame. Nothing has been released.
